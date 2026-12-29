# GHOST CMake findings for Android / Quest 3

Inspected on the `quest3-vr` branch from the actual `intern/ghost/CMakeLists.txt`.

## Existing source selection

- The common GHOST source list includes the generic system, window, event, and context abstractions.
- Platform selection has branches for headless, SDL, Cocoa, X11/Wayland, and Win32.
- The X11/Wayland branch adds desktop libraries and source files.
- On non-Apple UNIX, the file adds `GHOST_ContextEGL.cc` when the OpenGL backend is enabled and selects `GHOST_SystemPathsUnix.cc`.
- There is no Android-specific GHOST system, window, context, or system-path selection in this file.

## Existing OpenXR compile definitions

When `WITH_XR_OPENXR` is enabled, the OpenXR source list is added. The platform-definition block currently selects:
- Win32 definitions for Windows.
- `XR_OS_LINUX` for `UNIX AND NOT APPLE`.
- Wayland and Xlib/EGL platform definitions when their respective desktop options are enabled.

Android must not accidentally inherit the Linux desktop OpenXR platform definitions merely because Android satisfies a broad UNIX test. The Quest implementation needs Android OpenXR platform declarations and Android loader initialization using the Android application context. Vulkan graphics binding also needs to use the OpenXR-required Vulkan instance/device path.

## Safe CMake implementation requirements

1. Add an explicit Android branch before generic UNIX handling.
2. Add Android GHOST source files only in that branch; do not compile X11, Wayland, DBus, or Unix desktop path assumptions into the Quest target.
3. Add Android OpenXR platform definitions and required NDK includes/libraries in the Android branch; retain Linux definitions for Linux.
4. Require Vulkan for the Quest target and validate the Android OpenXR loader/runtime integration rather than assuming the desktop OpenXR SDK library arrangement.
5. Keep the existing desktop branches unchanged and add a configure/build matrix that checks at least Linux desktop and Android ARM64 configurations.

## Why no speculative source switch was made

A CMake-only switch to SDL or to Android OpenXR defines would still leave missing Android lifecycle, native window, input, path, and GPU-context behavior. The Android GHOST backend must be implemented and tested as a coherent platform layer before advertising a Quest APK build as supported.
