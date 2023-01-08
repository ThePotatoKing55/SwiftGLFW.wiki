This guide introduces the OpenGL and OpenGL ES context related functions of GLFW.

# Context objects

Creating a window with `GLFWWindow.init` also creates an underlying context, which is destroyed along with the window or when `GLFWSession.terminate()` is called. See [Window creation](Window-Guide#window-creation) for more information.

Note that Vulkan does not have a context and the Vulkan instance is created by the Vulkan API. If you're using Vulkan, disable context creation by setting the `clientAPI` to `.noAPI`.

## Context creation hints

There are a number of hints, specified using `GLFWWindow.hints`, related to what kind of context is created. See context related hints in the window guide.

## Context object sharing

When creating a window and its OpenGL or OpenGL ES context with `GLFWWindow.init`, you can specify another window whose context the new one should share its objects (textures, vertex and element buffers, etc.) with.

```swift
let secondWindow = try GLFWWindow(width: 640, height: 480, title: "Second Window", sharedContext: firstWindow.context)
```

Object sharing is implemented by the operating system and graphics driver. On platforms where it is possible to choose which types of objects are shared, GLFW requests that all types are shared.

See the relevant chapter of the [OpenGL](https://www.opengl.org/registry/) or [OpenGL ES](https://www.khronos.org/opengles/) reference documents for more information. The name and number of this chapter unfortunately varies between versions and APIs, but has at times been named Shared Objects and Multiple Contexts.

## Offscreen contexts

GLFW doesn't support creating contexts without an associated window. However, contexts with hidden windows can be created with the `visible` window hint.

```swift
GLFWWindow.hints.visible = false
let offscreenWindow = try GLFWWindow(width: 640, height: 480, title: "")
let offscreenContext = offscreenWindow.context
```

The window never needs to be shown and its context can be used as a plain offscreen context. Depending on the window manager, the size of a hidden window's framebuffer may not be usable or modifiable, so framebuffer objects are recommended for rendering with such contexts.

You should still [process events](Input-Guide#event-processing) as long as you have at least one window, even if none of them are visible.

> **macOS**:  
> A menu bar is created alongside the first window. This is not desirable, for example, when writing a command-line only application. Menu bar creation can be disabled with the `cocoaMenuBar` init hint.

## Windows without contexts

You can disable context creation by setting the `clientAPI` hint to `noAPI`. Windows without contexts must not have `context.makeCurrent()` or `swapBuffers()` called on them.

# Current context

Before you can make OpenGL or OpenGL ES calls, you need to have a current context of the correct type. A context can only be current for a single thread at a time, and a thread can only have a single context current at a time.

When moving a context between threads, you must make it non-current on the old thread before making it current on the new one.

The context of a window is made current with `makeCurrent`.

```swift
window.context.makeCurrent()
```

The current context is accessible through `GLFWContext.current`.

```swift
let currentContext = GLFWContext.current
```

The `context.swapInterval` function requires the context to be current.

# Buffer swapping

See [Buffer swapping](Window-Guide#buffer-swapping) in the window guide.