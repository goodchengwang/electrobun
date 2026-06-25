# BrowserWindow minWidth / minHeight Design

**Date**: 2026-06-25
**Status**: Draft
**Author**: GoodCheng

## Overview

Add `minWidth` / `minHeight` support to `BrowserWindow`, matching Electron's semantics:

- Constructor options: `{ minWidth: 640, minHeight: 400 }`
- Runtime API: `setMinimumSize(width, height)` and `getMinimumSize()`
- Constraints apply to the **content area** (webview), not the window frame — same as Electron
- Constraints are enforced at the **OS native level**, so both programmatic resizing and user manual dragging are restricted

## Architecture

```
User JS
  │  constructor({ minWidth, minHeight })
  │  win.setMinimumSize(w, h) / getMinimumSize()
  ▼
TypeScript: BrowserWindow.ts
  • WindowOptionsType: add minWidth?/minHeight?
  • Class properties + setMinimumSize()/getMinimumSize()
  • Pass values via ffi.request.createWindow()
  • setSize/setFrame clamp as defense-in-depth
  ▼  FFI
Zig Core: main.zig
  • createWindow() signature gains min_width/min_height
  • WindowState stores min_width/min_height
  • New exports: setWindowMinSize(), getWindowMinSize()
  • Calls native setWindowMinSize after window creation
  ▼  Dynamic symbol lookup
Native Layer (3 platforms)
  • macOS: [NSWindow setContentMinSize:]
  • Windows: handle WM_GETMINMAXINFO
  • Linux: gtk_window_set_geometry_hints / X11 WM_NORMAL_HINTS
  • New export: setWindowMinSize(window, minWidth, minHeight)
```

## Layer-by-Layer Design

### 1. TypeScript API (`package/src/bun/core/BrowserWindow.ts`)

**WindowOptionsType** — add two optional fields:

```ts
minWidth?: number;   // 0 or undefined = no constraint
minHeight?: number;
```

**defaultOptions** — no defaults (optional feature, default = unconstrained).

**BrowserWindow class** — add properties:

```ts
minWidth: number = 0;
minHeight: number = 0;
```

**Constructor** — parse options, store on `this`, pass to `init()` → `ffi.request.createWindow()`.

**New methods:**

```ts
setMinimumSize(width: number, height: number) {
    this.minWidth = width;
    this.minHeight = height;
    return ffi.request.setWindowMinSize({ winId: this.id, minWidth: width, minHeight: height });
}

getMinimumSize(): { width: number; height: number } {
    return { width: this.minWidth, height: this.minHeight };
}
```

**setSize/setFrame clamp** — as a defense-in-depth layer, clamp width/height to min values before calling native:

```ts
setSize(width: number, height: number) {
    const w = this.minWidth ? Math.max(width, this.minWidth) : width;
    const h = this.minHeight ? Math.max(height, this.minHeight) : height;
    // ... existing native call with clamped values
}
```

### 2. FFI Bindings (`package/src/bun/proc/native.ts`)

**`_ffiImpl.request.createWindow`** — add `minWidth`/`minHeight` to params and pass them as the last two arguments to `core_.symbols.createWindow(...)`.

**`_ffiImpl.request`** — add two new methods:

```ts
setWindowMinSize: (params: { winId: number; minWidth: number; minHeight: number }) => { ... },
getWindowMinSize: (params: { winId: number }) => { ... },
```

**`core` FFI symbol table** — add:

```ts
setWindowMinSize: {
    args: [FFIType.u32, FFIType.f64, FFIType.f64],
    returns: FFIType.void,
},
getWindowMinSize: {
    // Returns f64 pair — use Float64Array output buffers
    args: [FFIType.u32, FFIType.ptr, FFIType.ptr],
    returns: FFIType.void,
},
```

**`ffi.request.createWindow`** — FFI signature update: add two `FFIType.f64` to `createWindow` args (appended at end).

### 3. Zig Core FFI (`package/src/core/main.zig`)

**`WindowState`** — add fields:

```zig
min_width: f64 = 0,
min_height: f64 = 0,
```

**`createWindow` export** — add two `f64` parameters at end of signature:

```
min_width: f64, min_height: f64
```

After successful window creation, if `min_width > 0` or `min_height > 0`, call native `setWindowMinSize`:

```zig
if (min_width > 0 or min_height > 0) {
    const set_min_size = lookupNativeSymbol(SetWindowMinSizeFn, "setWindowMinSize") orelse return 0;
    set_min_size(window_ptr, min_width, min_height);
}
```

**New exports:**

```zig
export fn setWindowMinSize(window_id: u32, min_width: f64, min_height: f64) void {
    // Update WindowState
    // Call native setWindowMinSize(window_ptr, min_width, min_height)
}

export fn getWindowMinSize(window_id: u32, out_width: *f64, out_height: *f64) void {
    // Read from WindowState, write to output pointers
}
```

### 4. Native Wrapper — macOS (`nativeWrapper.mm`)

**Add internal `setWindowMinSize` function:**

```objc
void setWindowMinSize(NSWindow *window, double minWidth, double minHeight) {
    if (!window) return;
    [window setContentMinSize:NSMakeSize(
        minWidth > 0  ? minWidth : 0,
        minHeight > 0 ? minHeight : 0
    )];
}
```

Use `setContentMinSize:` (not `setMinSize:`) — this restricts the **content area**, matching Electron's behavior. Setting both to 0 removes the constraint.

**`createWindowWithFrameAndStyleFromWorker`** — add `minWidth`/`minHeight` params. After window creation, call `setWindowMinSize` if values are positive.

### 5. Native Wrapper — Windows (`nativeWrapper.cpp`)

**`WindowData` struct** — add:

```cpp
double minWidth = 0;
double minHeight = 0;
```

**`WndProc`** — handle `WM_GETMINMAXINFO`:

```cpp
case WM_GETMINMAXINFO: {
    MINMAXINFO* mmi = (MINMAXINFO*)lParam;
    WindowData* data = GetWindowData(hwnd);
    if (data && (data->minWidth > 0 || data->minHeight > 0)) {
        RECT rc = {0, 0, (LONG)data->minWidth, (LONG)data->minHeight};
        AdjustWindowRectEx(&rc, GetWindowLong(hwnd, GWL_STYLE),
                          FALSE, GetWindowLong(hwnd, GWL_EXSTYLE));
        if (data->minWidth > 0)
            mmi->ptMinTrackSize.x = rc.right - rc.left;
        if (data->minHeight > 0)
            mmi->ptMinTrackSize.y = rc.bottom - rc.top;
    }
    break;
}
```

`AdjustWindowRectEx` converts content-area size to total window size (including chrome), ensuring the content area is at least the specified minimum.

**Export `setWindowMinSize`:**

```cpp
ELECTROBUN_EXPORT void setWindowMinSize(NSWindow *window, double minWidth, double minHeight) {
    HWND hwnd = reinterpret_cast<HWND>(window);
    if (!IsWindow(hwnd)) return;
    WindowData* data = GetWindowData(hwnd);
    if (!data) return;
    data->minWidth = minWidth;
    data->minHeight = minHeight;
}
```

**`createWindowWithFrameAndStyleFromWorker`** — add `minWidth`/`minHeight` params. Store in `WindowData` after creation.

### 6. Native Wrapper — Linux (`nativeWrapper.cpp`)

**Export `setWindowMinSize`:**

```cpp
ELECTROBUN_EXPORT void setWindowMinSize(void* window, double minWidth, double minHeight) {
    if (!window) return;
    dispatch_sync_main_void([=]() {
        if (GTK_IS_WIDGET(window)) {
            GtkWidget* gtkWindow = static_cast<GtkWidget*>(window);
            if (GTK_IS_WINDOW(gtkWindow)) {
                GdkGeometry hints = {};
                hints.min_width = (minWidth > 0) ? (gint)minWidth : -1;
                hints.min_height = (minHeight > 0) ? (gint)minHeight : -1;
                hints.flags = GDK_HINT_MIN_SIZE;
                gtk_window_set_geometry_hints(
                    GTK_WINDOW(gtkWindow), NULL, &hints, hints.flags
                );
            }
        } else {
            // X11 path
            X11Window* x11win = static_cast<X11Window*>(window);
            if (x11win && x11win->display && x11win->window) {
                XSizeHints hints;
                hints.flags = PMinSize;
                hints.min_width = (minWidth > 0) ? (int)minWidth : 0;
                hints.min_height = (minHeight > 0) ? (int)minHeight : 0;
                XSetWMNormalHints(x11win->display, x11win->window, &hints);
            }
        }
    });
}
```

**`createWindowWithFrameAndStyleFromWorker`** — add `minWidth`/`minHeight` params. Call `setWindowMinSize` after creation if values are positive.

Note: GTK's `GdkGeometry` `min_width`/`min_height` apply to the content area, consistent with Electron. Set to `-1` to clear the constraint (GTK convention).

## Error Handling

- Invalid values (`NaN`, negative, `Infinity`): clamp to 0 at the TypeScript layer before passing down. `minWidth ≤ 0` or `minHeight ≤ 0` means "no constraint".
- Window no longer exists: all native functions check for null/valid window pointer before proceeding, consistent with existing patterns.
- `getMinimumSize()` in JS: reads from local properties only (no FFI round-trip needed), always safe.

## Testing

Add kitchen tests in `kitchen/src/tests/window.test.ts`:

1. **Constructor sets min size** — create window with `{ minWidth: 640, minHeight: 400 }`, verify properties stored
2. **setMinimumSize/getMinimumSize** — runtime get/set cycle
3. **setSize clamps** — call `setSize(100, 100)` on a window with `minWidth: 200, minHeight: 200`, verify frame is at least 200×200
4. **getMinimumSize returns stored values** — after `setMinimumSize(500, 300)`, `getMinimumSize()` returns `{ width: 500, height: 300 }`

## Files Changed

| File | Changes |
|------|---------|
| `package/src/bun/core/BrowserWindow.ts` | Options, properties, `setMinimumSize`/`getMinimumSize`, clamp in `setSize`/`setFrame` |
| `package/src/bun/proc/native.ts` | FFI bindings for `setWindowMinSize`/`getWindowMinSize`, `createWindow` signature update |
| `package/src/zig-sdk/electrobun.zig` | `WindowOptions` fields, `createWindow` call updated |
| `package/src/core/main.zig` | `WindowState` fields, `createWindow` signature, `setWindowMinSize`/`getWindowMinSize` exports |
| `package/src/native/macos/nativeWrapper.mm` | `setWindowMinSize` using `setContentMinSize:`, `createWindowWithFrameAndStyleFromWorker` signature update |
| `package/src/native/win/nativeWrapper.cpp` | `WindowData` fields, `WM_GETMINMAXINFO` handler, `setWindowMinSize`, signature update |
| `package/src/native/linux/nativeWrapper.cpp` | `setWindowMinSize` using GTK/X11 APIs, signature update |
| `kitchen/src/tests/window.test.ts` | New tests |
