# BrowserWindow minWidth / minHeight Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add `minWidth`/`minHeight` constructor options and `setMinimumSize()`/`getMinimumSize()` runtime API to BrowserWindow, enforcing content-area minimum size at the OS native level across macOS, Windows, and Linux.

**Architecture:** Values flow from TypeScript API → FFI bindings → Zig Core → native wrappers (macOS `setContentMinSize:`, Windows `WM_GETMINMAXINFO`, Linux `gtk_window_set_geometry_hints` / X11 hints). The JS layer also clamps `setSize`/`setFrame` as defense-in-depth.

**Tech Stack:** TypeScript, Zig, C++ (Windows/Linux), Objective-C++ (macOS), Bun FFI

---

### Task 1: TypeScript — BrowserWindow API

**Files:**
- Modify: `package/src/bun/core/BrowserWindow.ts`

- [ ] **Step 1: Add `minWidth`/`minHeight` to `WindowOptionsType`**

In `WindowOptionsType` (line 14-49), add two optional fields before `hidden?: boolean` (line 43):

```ts
export type WindowOptionsType<T = undefined> = {
    trafficLightOffset?: {
        x: number;
        y: number;
    };
    activate?: boolean;
    title: string;
    frame: {
        x: number;
        y: number;
        width: number;
        height: number;
    };
    url: string | null;
    html: string | null;
    preload: string | null;
    viewsRoot: string | null;
    renderer: "native" | "cef";
    rpc?: T;
    styleMask?: {};
    titleBarStyle: "hidden" | "hiddenInset" | "default";
    transparent: boolean;
    passthrough: boolean;
    hidden?: boolean;
    // Minimum content size — 0 or undefined means no constraint
    minWidth?: number;
    minHeight?: number;
    navigationRules: string | null;
    sandbox: boolean;
};
```

- [ ] **Step 2: Add `minWidth`/`minHeight` class properties**

In the `BrowserWindow` class body, after the `frame` property (line 116-126), add:

```ts
minWidth: number = 0;
minHeight: number = 0;
```

- [ ] **Step 3: Parse options in constructor and pass to init**

In the constructor (line 134-155), before `this.init(options)`, add:

```ts
this.minWidth = options.minWidth ?? 0;
this.minHeight = options.minHeight ?? 0;
```

- [ ] **Step 4: Pass `minWidth`/`minHeight` through `init()` to `createWindow`**

In the `init()` method (line 157-248), add `minWidth`/`minHeight` to the `ffi.request.createWindow` call params object (after `trafficLightOffset`):

```ts
init({
    rpc,
    styleMask,
    titleBarStyle,
    transparent,
    hidden,
    activate,
    minWidth,
    minHeight,
}: Partial<WindowOptionsType<T>>) {
    const windowId = ffi.request.createWindow({
        title: this.title,
        url: this.url || "",
        frame: {
            width: this.frame.width,
            height: this.frame.height,
            x: this.frame.x,
            y: this.frame.y,
        },
        styleMask: { ... },
        titleBarStyle: titleBarStyle || "default",
        transparent: transparent ?? false,
        hidden: hidden ?? false,
        activate: activate ?? true,
        trafficLightOffset: this.trafficLightOffset,
        minWidth: minWidth ?? 0,
        minHeight: minHeight ?? 0,
    });
    // ... rest unchanged
```

- [ ] **Step 5: Add `setMinimumSize()` and `getMinimumSize()` methods**

Add after `getSize()` (line 373-376):

```ts
/**
 * Set the minimum content size of the window.
 * Pass 0 to remove a constraint.
 */
setMinimumSize(width: number, height: number) {
    this.minWidth = width;
    this.minHeight = height;
    return ffi.request.setWindowMinSize({ winId: this.id, minWidth: width, minHeight: height });
}

/**
 * Get the current minimum content size.
 */
getMinimumSize(): { width: number; height: number } {
    return { width: this.minWidth, height: this.minHeight };
}
```

- [ ] **Step 6: Add defense-in-depth clamp to `setSize` and `setFrame`**

Modify `setSize` (line 350-354):

```ts
setSize(width: number, height: number) {
    const w = this.minWidth > 0 ? Math.max(width, this.minWidth) : width;
    const h = this.minHeight > 0 ? Math.max(height, this.minHeight) : height;
    this.frame.width = w;
    this.frame.height = h;
    return ffi.request.setWindowSize({ winId: this.id, width: w, height: h });
}
```

Modify `setFrame` (line 356-359):

```ts
setFrame(x: number, y: number, width: number, height: number) {
    const w = this.minWidth > 0 ? Math.max(width, this.minWidth) : width;
    const h = this.minHeight > 0 ? Math.max(height, this.minHeight) : height;
    this.frame = { x, y, width: w, height: h };
    return ffi.request.setWindowFrame({ winId: this.id, x, y, width: w, height: h });
}
```

- [ ] **Step 7: Commit**

```bash
git add package/src/bun/core/BrowserWindow.ts
git commit -m "feat: add minWidth/minHeight options and setMinimumSize/getMinimumSize API to BrowserWindow"
```

---

### Task 2: TypeScript — FFI Bindings in native.ts

**Files:**
- Modify: `package/src/bun/proc/native.ts`

- [ ] **Step 1: Add `setWindowMinSize` to FFI `core` symbol table**

After the `setWindowSize` entry (line 262-265), add:

```ts
setWindowMinSize: {
    args: [FFIType.u32, FFIType.f64, FFIType.f64],
    returns: FFIType.void,
},
getWindowMinSize: {
    args: [FFIType.u32, FFIType.ptr, FFIType.ptr],
    returns: FFIType.void,
},
```

- [ ] **Step 2: Add `minWidth`/`minHeight` params to `createWindow` FFI signature**

In the `core` symbol table, the `createWindow` entry (lines 159-181), add two `FFIType.f64` at the end of the args array (after the last callback — `FFIType.function` for key_handler, before `]`):

```ts
createWindow: {
    args: [
        FFIType.f64,
        FFIType.f64,
        FFIType.f64,
        FFIType.f64,
        FFIType.u32,
        FFIType.cstring,
        FFIType.bool,
        FFIType.cstring,
        FFIType.bool,
        FFIType.bool,
        FFIType.f64,
        FFIType.f64,
        FFIType.function,
        FFIType.function,
        FFIType.function,
        FFIType.function,
        FFIType.function,
        FFIType.function,
        FFIType.f64,  // minWidth — new
        FFIType.f64,  // minHeight — new
    ],
    returns: FFIType.u32,
},
```

- [ ] **Step 3: Add `minWidth`/`minHeight` to `_ffiImpl.request.createWindow`**

In the `_ffiImpl.request.createWindow` function (line 1183-1284), add to the destructured params:

```ts
createWindow: (params: {
    // ... existing fields ...
    trafficLightOffset?: {
        x: number;
        y: number;
    };
    minWidth?: number;   // new
    minHeight?: number;  // new
}): number => {
    const {
        url: _url,
        title,
        frame: { x, y, width, height },
        styleMask: { ... },
        titleBarStyle,
        transparent,
        hidden = false,
        activate = true,
        trafficLightOffset = { x: 0, y: 0 },
        minWidth = 0,   // new
        minHeight = 0,  // new
    } = params;

    // ... existing styleMask calculation ...

    const windowId = core_.symbols.createWindow(
        x, y, width, height,
        styleMask,
        toCString(titleBarStyle),
        transparent,
        toCString(title),
        hidden,
        activate,
        trafficLightOffset.x,
        trafficLightOffset.y,
        windowCloseCallback,
        windowMoveCallback,
        windowResizeCallback,
        windowFocusCallback,
        windowBlurCallback,
        windowKeyCallback,
        minWidth,   // new — appended at end
        minHeight,  // new — appended at end
    );
    // ... rest unchanged
```

- [ ] **Step 4: Add `setWindowMinSize` and `getWindowMinSize` to `_ffiImpl.request`**

Add after `setWindowButtonPosition` (around line 1494-1502):

```ts
setWindowMinSize: (params: {
    winId: number;
    minWidth: number;
    minHeight: number;
}) => {
    const { winId, minWidth, minHeight } = params;
    const windowPtr = getWindowPtr(winId);

    if (!windowPtr) {
        throw `Can't set minimum window size. Window no longer exists`;
    }

    core_.symbols.setWindowMinSize(winId, minWidth, minHeight);
},

getWindowMinSize: (params: {
    winId: number;
}): { width: number; height: number } => {
    const { winId } = params;
    const windowPtr = getWindowPtr(winId);

    if (!windowPtr) {
        return { width: 0, height: 0 };
    }

    const widthBuf = new Float64Array(1);
    const heightBuf = new Float64Array(1);

    core_.symbols.getWindowMinSize(winId, ptr(widthBuf), ptr(heightBuf));

    return {
        width: widthBuf[0]!,
        height: heightBuf[0]!,
    };
},
```

- [ ] **Step 5: Commit**

```bash
git add package/src/bun/proc/native.ts
git commit -m "feat: add FFI bindings for setWindowMinSize/getWindowMinSize and createWindow minWidth/minHeight params"
```

---

### Task 3: Zig SDK — electrobun.zig

**Files:**
- Modify: `package/src/zig-sdk/electrobun.zig`

- [ ] **Step 1: Update `CreateWindowFn` type alias**

In the type alias block (line 561), update `CreateWindowFn` to add `f64, f64` at the end:

```zig
const CreateWindowFn = *const fn (f64, f64, f64, f64, u32, [*:0]const u8, bool, [*:0]const u8, bool, bool, f64, f64, ?WindowCloseHandler, ?WindowMoveHandler, ?WindowResizeHandler, ?WindowFocusHandler, ?WindowBlurHandler, ?WindowKeyHandler, f64, f64) callconv(.C) u32;
```

- [ ] **Step 2: Add `SetWindowMinSizeFn` and `GetWindowMinSizeFn` type aliases**

After `GetWindowFrameFn` (line 584), add:

```zig
const SetWindowMinSizeFn = *const fn (u32, f64, f64) callconv(.C) void;
const GetWindowMinSizeFn = *const fn (u32, *f64, *f64) callconv(.C) void;
```

- [ ] **Step 3: Add `min_width`/`min_height` fields to `WindowOptions` struct**

In the `WindowOptions` struct (line 86-96), add after `callbacks`:

```zig
pub const WindowOptions = struct {
    title: []const u8,
    frame: Rect,
    style: WindowStyle = .{},
    title_bar_style: []const u8 = "default",
    transparent: bool = false,
    hidden: bool = false,
    activate: bool = true,
    traffic_light_offset: TrafficLightOffset = .{},
    callbacks: WindowCallbacks = .{},
    min_width: f64 = 0,
    min_height: f64 = 0,
};
```

- [ ] **Step 4: Add `set_window_min_size`/`get_window_min_size` to `CoreSymbols` struct**

After `get_window_frame: GetWindowFrameFn,` (line 695), add:

```zig
        set_window_min_size: SetWindowMinSizeFn,
        get_window_min_size: GetWindowMinSizeFn,
```

- [ ] **Step 5: Add `lib.lookup` entries for the new symbols**

After the `get_window_frame` lookup (line 824), add:

```zig
                .set_window_min_size = lib.lookup(SetWindowMinSizeFn, "setWindowMinSize") orelse return error.MissingCoreSymbol,
                .get_window_min_size = lib.lookup(GetWindowMinSizeFn, "getWindowMinSize") orelse return error.MissingCoreSymbol,
```

- [ ] **Step 6: Pass `min_width`/`min_height` to `create_window` call**

In `createWindow` function (line 955-1002), add two new arguments at the end of the `self.symbols.create_window(...)` call:

```zig
const window_id = self.symbols.create_window(
    options.frame.x,
    options.frame.y,
    options.frame.width,
    options.frame.height,
    style_mask,
    title_bar_style_z.ptr,
    options.transparent,
    title_z.ptr,
    options.hidden,
    options.activate,
    options.traffic_light_offset.x,
    options.traffic_light_offset.y,
    options.callbacks.close,
    options.callbacks.move,
    options.callbacks.resize,
    options.callbacks.focus,
    options.callbacks.blur,
    options.callbacks.key,
    options.min_width,
    options.min_height,
);
```

- [ ] **Step 7: Add `setWindowMinSize` and `getWindowMinSize` SDK methods**

After `setWindowSize` method (around line 1094), add:

```zig
pub fn setWindowMinSize(self: *Core, window_id: u32, min_width: f64, min_height: f64) !void {
    self.symbols.set_window_min_size(window_id, min_width, min_height);
    try self.ensureLastCallSucceeded();
}

pub fn getWindowMinSize(self: *Core, window_id: u32) !struct { width: f64, height: f64 } {
    var width: f64 = 0;
    var height: f64 = 0;
    self.symbols.get_window_min_size(window_id, &width, &height);
    try self.ensureLastCallSucceeded();
    return .{ .width = width, .height = height };
}
```

- [ ] **Step 8: Commit**

```bash
git add package/src/zig-sdk/electrobun.zig
git commit -m "feat: add min_width/min_height to WindowOptions and setWindowMinSize/getWindowMinSize SDK methods"
```

---

### Task 4: Zig Core FFI — main.zig

**Files:**
- Modify: `package/src/core/main.zig`

- [ ] **Step 1: Add `min_width`/`min_height` to `WindowState` struct**

In `WindowState` (line 45-54), add after `key_handler`:

```zig
const WindowState = struct {
    ptr: WindowPtr,
    transparent: bool,
    close_handler: ?WindowCloseHandler,
    move_handler: ?WindowMoveHandler,
    resize_handler: ?WindowResizeHandler,
    focus_handler: ?WindowFocusHandler,
    blur_handler: ?WindowBlurHandler,
    key_handler: ?WindowKeyHandler,
    min_width: f64 = 0,
    min_height: f64 = 0,
};
```

- [ ] **Step 2: Update `createWindow` export — add `min_width`/`min_height` params**

In the `createWindow` export function signature (line 1874-1893), add two params at the end:

```zig
export fn createWindow(
    x: f64,
    y: f64,
    width: f64,
    height: f64,
    style_mask: u32,
    title_bar_style: [*:0]const u8,
    transparent: bool,
    title: [*:0]const u8,
    hidden: bool,
    activate: bool,
    traffic_light_offset_x: f64,
    traffic_light_offset_y: f64,
    close_handler: ?WindowCloseHandler,
    move_handler: ?WindowMoveHandler,
    resize_handler: ?WindowResizeHandler,
    focus_handler: ?WindowFocusHandler,
    blur_handler: ?WindowBlurHandler,
    key_handler: ?WindowKeyHandler,
    min_width: f64,
    min_height: f64,
) u32 {
```

- [ ] **Step 3: Update `CreateWindowFn` type inside `createWindow`**

Update the `CreateWindowFn` type (line 1896-1913) to include the two new f64 params at the end:

```zig
const CreateWindowFn = *const fn (
    u32,
    f64,
    f64,
    f64,
    f64,
    u32,
    [*:0]const u8,
    bool,
    f64,
    f64,
    ?WindowCloseHandler,
    ?WindowMoveHandler,
    ?WindowResizeHandler,
    ?WindowFocusHandler,
    ?WindowBlurHandler,
    ?WindowKeyHandler,
    f64,
    f64,
) callconv(.C) WindowPtr;
```

- [ ] **Step 4: Store `min_width`/`min_height` in `WindowState` and call native**

In the `window_registry.put` call (line 1945-1958), add the new fields:

```zig
window_registry.put(window_id, .{
    .ptr = null,
    .transparent = transparent,
    .close_handler = close_handler,
    .move_handler = move_handler,
    .resize_handler = resize_handler,
    .focus_handler = focus_handler,
    .blur_handler = blur_handler,
    .key_handler = key_handler,
    .min_width = min_width,
    .min_height = min_height,
}) catch |err| { ... };
```

After `state.ptr = window_ptr;` (line 1994), add the call to native `setWindowMinSize`:

```zig
state.ptr = window_ptr;
state.min_width = min_width;
state.min_height = min_height;
window_registry_mutex.unlock();

if (min_width > 0 or min_height > 0) {
    const SetWindowMinSizeFn = *const fn (WindowPtr, f64, f64) callconv(.C) void;
    if (lookupNativeSymbol(SetWindowMinSizeFn, "setWindowMinSize")) |set_min_size| {
        set_min_size(window_ptr, min_width, min_height);
    }
}
```

- [ ] **Step 5: Update `create_window` call in `createWindow`**

In the `create_window(...)` call (line 1961-1978), pass the new params at the end:

```zig
const window_ptr = create_window(
    window_id,
    x, y, width, height,
    style_mask,
    title_bar_style,
    transparent,
    traffic_light_offset_x,
    traffic_light_offset_y,
    windowCloseTrampoline,
    windowMoveTrampoline,
    windowResizeTrampoline,
    windowFocusTrampoline,
    windowBlurTrampoline,
    windowKeyTrampoline,
    min_width,
    min_height,
);
```

- [ ] **Step 6: Add `setWindowMinSize` export**

Add after `unmaximizeWindow` (around line 2050):

```zig
export fn setWindowMinSize(window_id: u32, min_width: f64, min_height: f64) void {
    clearLastError();
    const SetWindowMinSizeFn = *const fn (WindowPtr, f64, f64) callconv(.C) void;
    const window = requireWindowPtr(window_id) orelse return;
    const set_window_min_size = lookupNativeSymbol(SetWindowMinSizeFn, "setWindowMinSize") orelse return;

    window_registry_mutex.lock();
    if (window_registry.getPtr(window_id)) |state| {
        state.min_width = min_width;
        state.min_height = min_height;
    }
    window_registry_mutex.unlock();

    set_window_min_size(window, min_width, min_height);
}
```

- [ ] **Step 7: Add `getWindowMinSize` export**

Add after `setWindowMinSize`:

```zig
export fn getWindowMinSize(window_id: u32, out_width: *f64, out_height: *f64) void {
    clearLastError();
    window_registry_mutex.lock();
    defer window_registry_mutex.unlock();
    if (window_registry.getPtr(window_id)) |state| {
        out_width.* = state.min_width;
        out_height.* = state.min_height;
    } else {
        out_width.* = 0;
        out_height.* = 0;
    }
}
```

- [ ] **Step 8: Commit**

```bash
git add package/src/core/main.zig
git commit -m "feat: add min_width/min_height to createWindow, WindowState, setWindowMinSize/getWindowMinSize exports"
```

---

### Task 5: macOS Native Wrapper

**Files:**
- Modify: `package/src/native/macos/nativeWrapper.mm`

- [ ] **Step 1: Add `setWindowMinSize` export function**

Add after the `setWindowSize` function (line 7714-7726):

```objc
extern "C" void setWindowMinSize(NSWindow *window, double minWidth, double minHeight) {
    runOnMainThreadAsyncVoid(^{
        if (!window) return;
        [window setContentMinSize:NSMakeSize(
            minWidth > 0 ? (CGFloat)minWidth : 0,
            minHeight > 0 ? (CGFloat)minHeight : 0
        )];
    });
}
```

- [ ] **Step 2: Update `createWindowWithFrameAndStyleFromWorker` signature**

In the function signature (line 7489-7504), add `minWidth`/`minHeight` params at the end (before the closing `)`):

```objc
extern "C" NSWindow *createWindowWithFrameAndStyleFromWorker(
  uint32_t windowId,
  double x, double y,
  double width, double height,
  uint32_t styleMask,
  const char* titleBarStyle,
  bool transparent,
  double trafficLightOffsetX,
  double trafficLightOffsetY,
  WindowCloseHandler zigCloseHandler,
  WindowMoveHandler zigMoveHandler,
  WindowResizeHandler zigResizeHandler,
  WindowFocusHandler zigFocusHandler,
  WindowBlurHandler zigBlurHandler,
  WindowKeyHandler zigKeyHandler,
  double minWidth,
  double minHeight
  ) {
```

- [ ] **Step 3: Call `setContentMinSize:` inside the main thread block**

After the hidden titleBarStyle block (after line 7555, before the `});` at line 7556 that closes `runOnMainThreadSyncVoid`), add: (the code must be inside the `runOnMainThreadSyncVoid` block):

```objc
        // Apply minimum content size if specified
        if (minWidth > 0 || minHeight > 0) {
            [window setContentMinSize:NSMakeSize(
                minWidth > 0 ? (CGFloat)minWidth : 0,
                minHeight > 0 ? (CGFloat)minHeight : 0
            )];
        }
```

- [ ] **Step 4: Suppress unused parameter warnings**

If `minWidth`/`minHeight` are not used in non-macOS paths (not applicable here since this is macOS-only), no suppression needed. But the `createNSWindowWithFrameAndStyle` call does not need these params — they're only used via the `[window setContentMinSize:]` call above.

- [ ] **Step 5: Commit**

```bash
git add package/src/native/macos/nativeWrapper.mm
git commit -m "feat: add setContentMinSize support and minWidth/minHeight params to macOS createWindow"
```

---

### Task 6: Windows Native Wrapper

**Files:**
- Modify: `package/src/native/win/nativeWrapper.cpp`

- [ ] **Step 1: Add `minWidth`/`minHeight` to `WindowData` struct**

In the `WindowData` typedef (line 4676-4685), add after `chromeStyle`:

```cpp
typedef struct {
    uint32_t windowId;
    WindowCloseHandler closeHandler;
    WindowMoveHandler moveHandler;
    WindowResizeHandler resizeHandler;
    WindowFocusHandler focusHandler;
    WindowBlurHandler blurHandler;
    WindowKeyHandler keyHandler;
    ChromeStyle chromeStyle;
    double minWidth = 0;
    double minHeight = 0;
} WindowData;
```

- [ ] **Step 2: Add `WM_GETMINMAXINFO` handler to `WindowProc`**

In the `WindowProc` function `switch` statement (starting at line 4821), add a new case before `case WM_CLOSE:` (line 4956):

```cpp
        case WM_GETMINMAXINFO: {
            if (data && (data->minWidth > 0 || data->minHeight > 0)) {
                MINMAXINFO* mmi = (MINMAXINFO*)lParam;
                RECT rc = {0, 0, (LONG)data->minWidth, (LONG)data->minHeight};
                AdjustWindowRectEx(&rc, GetWindowLong(hwnd, GWL_STYLE),
                                  FALSE, GetWindowLong(hwnd, GWL_EXSTYLE));
                if (data->minWidth > 0)
                    mmi->ptMinTrackSize.x = max(mmi->ptMinTrackSize.x, (LONG)(rc.right - rc.left));
                if (data->minHeight > 0)
                    mmi->ptMinTrackSize.y = max(mmi->ptMinTrackSize.y, (LONG)(rc.bottom - rc.top));
            }
            break;
        }
```

- [ ] **Step 3: Add `setWindowMinSize` export function**

Add after the `setWindowSize` function (line 9805-9810):

```cpp
ELECTROBUN_EXPORT void setWindowMinSize(NSWindow *window, double minWidth, double minHeight) {
    HWND hwnd = reinterpret_cast<HWND>(window);
    if (!IsWindow(hwnd)) return;
    WindowData* data = (WindowData*)GetWindowLongPtr(hwnd, GWLP_USERDATA);
    if (!data) return;
    data->minWidth = minWidth;
    data->minHeight = minHeight;
}
```

- [ ] **Step 4: Update `createWindowWithFrameAndStyleFromWorker` signature**

In the function signature (line 9315-9329), add two params at the end:

```cpp
ELECTROBUN_EXPORT HWND createWindowWithFrameAndStyleFromWorker(
    uint32_t windowId,
    double x, double y,
    double width, double height,
    uint32_t styleMask,
    const char* titleBarStyle,
    bool transparent,
    double trafficLightOffsetX,
    double trafficLightOffsetY,
    WindowCloseHandler zigCloseHandler,
    WindowMoveHandler zigMoveHandler,
    WindowResizeHandler zigResizeHandler,
    WindowFocusHandler zigFocusHandler,
    WindowBlurHandler zigBlurHandler,
    WindowKeyHandler zigKeyHandler,
    double minWidth,
    double minHeight) {
```

- [ ] **Step 5: Store `minWidth`/`minHeight` in `WindowData` after allocation**

In the `WindowData` initialization block (line 9349-9358), after setting `data->keyHandler`, add:

```cpp
        data->keyHandler = zigKeyHandler;
        data->minWidth = minWidth;
        data->minHeight = minHeight;
```

- [ ] **Step 6: Commit**

```bash
git add package/src/native/win/nativeWrapper.cpp
git commit -m "feat: add WM_GETMINMAXINFO handler, setWindowMinSize, and minWidth/minHeight to Windows createWindow"
```

---

### Task 7: Linux Native Wrapper

**Files:**
- Modify: `package/src/native/linux/nativeWrapper.cpp`

- [ ] **Step 1: Add `minWidth`/`minHeight` to `X11Window` struct**

In the `X11Window` struct (line 217-234), add after `transparent`:

```cpp
    bool transparent = false;
    double minWidth = 0;
    double minHeight = 0;
```

- [ ] **Step 2: Add `setWindowMinSize` export function**

Add after the `setWindowSize` function (line 10496-10513):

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
            X11Window* x11win = static_cast<X11Window*>(window);
            if (x11win && x11win->display && x11win->window) {
                x11win->minWidth = minWidth;
                x11win->minHeight = minHeight;

                XSizeHints hints;
                memset(&hints, 0, sizeof(hints));
                hints.flags = PMinSize;
                hints.min_width = (minWidth > 0) ? (int)minWidth : 0;
                hints.min_height = (minHeight > 0) ? (int)minHeight : 0;
                XSetWMNormalHints(x11win->display, x11win->window, &hints);
                XFlush(x11win->display);
            }
        }
    });
}
```

- [ ] **Step 3: Update `createWindowWithFrameAndStyleFromWorker` signature**

In the function signature (line 6786-6789), add two params at the end:

```cpp
ELECTROBUN_EXPORT void* createWindowWithFrameAndStyleFromWorker(
    uint32_t windowId, double x, double y, double width, double height,
    uint32_t styleMask, const char* titleBarStyle, bool transparent,
    double trafficLightOffsetX, double trafficLightOffsetY,
    WindowCloseCallback closeCallback, WindowMoveCallback moveCallback,
    WindowResizeCallback resizeCallback, WindowFocusCallback focusCallback,
    WindowBlurCallback blurCallback, WindowKeyHandler keyCallback,
    double minWidth, double minHeight) {
```

- [ ] **Step 4: Pass `minWidth`/`minHeight` to `createX11Window`/`createGTKWindow`**

Update the `createX11Window` call (line 6795) to pass the new params:

```cpp
    if (isCEFAvailable()) {
        return createX11Window(windowId, x, y, width, height, "Window",
            closeCallback, moveCallback, resizeCallback, focusCallback,
            blurCallback, keyCallback, titleBarStyle, transparent,
            minWidth, minHeight);
    } else {
        return createGTKWindow(windowId, x, y, width, height, "Window",
            closeCallback, moveCallback, resizeCallback, focusCallback,
            blurCallback, keyCallback, titleBarStyle, transparent,
            minWidth, minHeight);
    }
```

- [ ] **Step 5: Update `createGTKWindow` and `createX11Window` signatures**

Update `createGTKWindow` signature (line 6628-6630):

```cpp
ELECTROBUN_EXPORT void* createGTKWindow(uint32_t windowId, double x, double y,
    double width, double height, const char* title,
    WindowCloseCallback closeCallback, WindowMoveCallback moveCallback,
    WindowResizeCallback resizeCallback, WindowFocusCallback focusCallback,
    WindowBlurCallback blurCallback, WindowKeyHandler keyCallback,
    const char* titleBarStyle = nullptr, bool transparent = false,
    double minWidth = 0, double minHeight = 0) {
```

Inside `createGTKWindow`, after the transparency handling block (around line 6685), add:

```cpp
        // Apply minimum window size if specified
        if (minWidth > 0 || minHeight > 0) {
            GdkGeometry hints = {};
            hints.min_width = (minWidth > 0) ? (gint)minWidth : -1;
            hints.min_height = (minHeight > 0) ? (gint)minHeight : -1;
            hints.flags = GDK_HINT_MIN_SIZE;
            gtk_window_set_geometry_hints(
                GTK_WINDOW(window), NULL, &hints, hints.flags
            );
        }
```

Update `createX11Window` similarly — find its declaration and add `double minWidth = 0, double minHeight = 0`. Inside, after window creation, store on the X11Window struct and call `XSetWMNormalHints`.

- [ ] **Step 6: Commit**

```bash
git add package/src/native/linux/nativeWrapper.cpp
git commit -m "feat: add setWindowMinSize (GTK/X11) and minWidth/minHeight to Linux createWindow"
```

---

### Task 8: Kitchen Tests

**Files:**
- Modify: `kitchen/src/tests/window.test.ts`
- Modify: `kitchen/src/test-framework/types.ts`
- Modify: `kitchen/src/test-framework/executor.ts`

- [ ] **Step 1: Add `minWidth`/`minHeight` to kitchen `WindowOptions`**

In `kitchen/src/test-framework/types.ts`, add to the `WindowOptions` interface (line 49-65):

```ts
export interface WindowOptions {
  url?: string;
  html?: string;
  preload?: string;
  rpc?: any;
  width?: number;
  height?: number;
  x?: number;
  y?: number;
  title?: string;
  titleBarStyle?: TitleBarStyle;
  trafficLightOffset?: { x: number; y: number };
  renderer?: 'cef' | 'native';
  hidden?: boolean;
  activate?: boolean;
  sandbox?: boolean;
  minWidth?: number;
  minHeight?: number;
}
```

- [ ] **Step 2: Pass `minWidth`/`minHeight` through kitchen executor**

In `kitchen/src/test-framework/executor.ts`, in the `createWindow` function (line 107-126), add `minWidth`/`minHeight` to the `BrowserWindow` constructor call (after `sandbox`):

```ts
      createWindow: async (options: WindowOptions): Promise<TestWindow> => {
        const win = new BrowserWindow({
          title: options.title || `Test: ${testId}`,
          url: options.url || undefined,
          html: options.html || undefined,
          preload: options.preload || undefined,
          renderer: options.renderer || 'cef',
          hidden: options.hidden || false,
          activate: options.activate ?? true,
          frame: {
            width: options.width || 800,
            height: options.height || 600,
            x: options.x ?? 100,
            y: options.y ?? 100,
          },
          rpc: options.rpc,
          titleBarStyle: options.titleBarStyle,
          trafficLightOffset: options.trafficLightOffset,
          sandbox: options.sandbox || false,
          minWidth: options.minWidth,
          minHeight: options.minHeight,
        });
```

- [ ] **Step 3: Add test: constructor stores minWidth/minHeight**

Add to the `windowTests` array in `kitchen/src/tests/window.test.ts`:

```ts
defineTest({
    name: "Window minWidth/minHeight constructor options",
    category: "BrowserWindow",
    description: "Test that minWidth/minHeight options are stored",
    async run({ createWindow, log }) {
        const win = await createWindow({
            url: "views://test-harness/index.html",
            title: "Min Size Test",
            width: 800,
            height: 600,
            minWidth: 640,
            minHeight: 400,
            renderer: 'cef',
        });

        expect(win.window.minWidth).toBe(640);
        expect(win.window.minHeight).toBe(400);
        log(`minWidth: ${win.window.minWidth}, minHeight: ${win.window.minHeight}`);
    },
}),
```

- [ ] **Step 4: Add test: setMinimumSize/getMinimumSize roundtrip**

```ts
defineTest({
    name: "Window setMinimumSize / getMinimumSize",
    category: "BrowserWindow",
    description: "Test runtime get/set minimum size",
    async run({ createWindow, log }) {
        const win = await createWindow({
            url: "views://test-harness/index.html",
            title: "SetMinSize Test",
            width: 800,
            height: 600,
            renderer: 'cef',
        });

        win.window.setMinimumSize(500, 300);
        const minSize = win.window.getMinimumSize();
        expect(minSize.width).toBe(500);
        expect(minSize.height).toBe(300);
        log(`Minimum size set to ${minSize.width}x${minSize.height}`);
    },
}),
```

- [ ] **Step 5: Add test: setSize clamps to minimum**

```ts
defineTest({
    name: "Window setSize respects minimum size",
    category: "BrowserWindow",
    description: "Test that setSize clamps to minWidth/minHeight",
    async run({ createWindow, log }) {
        const win = await createWindow({
            url: "views://test-harness/index.html",
            title: "Clamp Test",
            width: 800,
            height: 600,
            minWidth: 300,
            minHeight: 200,
            renderer: 'cef',
        });

        await new Promise((resolve) => setTimeout(resolve, 300));

        log("Trying to setSize to 100x100 (below minimum)");
        win.window.setSize(100, 100);
        await new Promise((resolve) => setTimeout(resolve, 300));

        const frame = win.window.getFrame();
        log(`Actual frame: ${frame.width}x${frame.height}`);
        expect(frame.width).toBeGreaterThanOrEqual(300);
        expect(frame.height).toBeGreaterThanOrEqual(200);
    },
}),
```

- [ ] **Step 6: Commit**

```bash
git add kitchen/src/tests/window.test.ts kitchen/src/test-framework/types.ts kitchen/src/test-framework/executor.ts
git commit -m "test: add minWidth/minHeight kitchen tests and executor plumbing"
```

---

### Task 9: Build and Verify

**Files:**
- (none — build output verification)

- [ ] **Step 1: Build the project**

Run from `package/` directory:

```bash
cd package && bun dev
```

Expected: Build succeeds with no compilation errors across TypeScript, Zig, and native code.

- [ ] **Step 2: Run kitchen window tests**

```bash
# In the kitchen app window, run:
# Window minWidth/minHeight constructor options
# Window setMinimumSize / getMinimumSize
# Window setSize respects minimum size
```

Expected: All three new tests pass; existing window tests still pass.

- [ ] **Step 3: Verify native-level enforcement**

Manual verification: create a window with `minWidth: 400, minHeight: 300`, try to drag-resize it smaller than 400×300. The OS should prevent it.

- [ ] **Step 4: Commit any fixes**

If needed after testing.

---

## Summary

| Task | Files | Description |
|------|-------|-------------|
| 1 | `BrowserWindow.ts` | TS API: options, properties, setMinimumSize/getMinimumSize, clamp |
| 2 | `native.ts` | FFI bindings: createWindow sig update, setWindowMinSize/getWindowMinSize |
| 3 | `electrobun.zig` | Zig SDK: WindowOptions fields, createWindow call, SDK methods |
| 4 | `main.zig` | Zig Core: WindowState, createWindow export, new exports |
| 5 | `nativeWrapper.mm` | macOS: setContentMinSize, signature update |
| 6 | `nativeWrapper.cpp` (win) | Windows: WindowData, WM_GETMINMAXINFO, setWindowMinSize, sig |
| 7 | `nativeWrapper.cpp` (linux) | Linux: GTK/X11 setWindowMinSize, signature update |
| 8 | `window.test.ts` | Kitchen tests |
| 9 | — | Build + verify |

**Build order matters:** Zig Core (Task 4) must build before Zig SDK (Task 3) can use the new exports, but the SDK uses the Zig source directly so build order is: Core → SDK → Native → TypeScript → Kitchen. In practice, `bun dev` handles this automatically.
