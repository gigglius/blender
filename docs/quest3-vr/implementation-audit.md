# Quest 3 port: implementation audit

Status: source-backed feasibility findings. This is not a claim of a working Android build or Quest runtime.

## Confirmed in this branch

- `WITH_XR_OPENXR` is an existing Blender CMake option and defaults to enabled in the inspected root `CMakeLists.txt`.
- `intern/ghost/intern/GHOST_Xr.cc` contains Blender's existing OpenXR-facing GHOST implementation.
- `source/blender/windowmanager/xr/intern/wm_xr_session.cc` owns window-manager XR session setup, state, navigation, and drawing data.
- `source/blender/windowmanager/xr/intern/wm_xr_action.cc` contains existing XR action handling.
- The current XR session path is tied to Blender's window-manager and GHOST context. A loader library alone cannot supply the Android activity, native window, Vulkan binding, lifecycle, or rendering integration.

## Android platform blocker

The inspected `intern/ghost/CMakeLists.txt` selects platform source files for Apple, UNIX, and Windows. Its UNIX branch adds Unix system paths and desktop platform dependencies; the inspected platform selection does not define an Android GHOST system/window implementation. The root build configuration also exposes desktop window-system options such as X11 and Wayland. Therefore, treating Android as ordinary desktop UNIX is not a valid Quest port.

The supplied `blender-5.3.0-android.apk` is recorded separately as an ARM64 packaging/dependency reference. Its bundled `libopenxr_loader.so` is not proof of a Quest OpenXR session or stereo rendering.

## Required implementation sequence

1. **GHOST Android backend:** introduce Android-specific system/window/context and event/lifecycle handling, selected explicitly by CMake. Keep X11, Wayland, Cocoa, and Win32 selection unchanged.
2. **Android app host:** provide an Android NativeActivity/SDL-compatible host, Gradle packaging, asset/data paths, and lifecycle handoff to Blender. Resolve the actual source provenance of the reference APK before reusing its packaging assumptions.
3. **OpenXR Android bootstrap:** initialize the Android loader with the app's VM/activity context; create instance/system/session; handle READY, STOPPING, loss, pause, and resume.
4. **Vulkan runtime binding:** obtain the runtime-required Vulkan instance/device extensions and physical device through the OpenXR Vulkan requirements path; synchronize queue use with Blender's GPU backend.
5. **Stereo viewport:** connect OpenXR frame timing, located views, per-eye swapchain images, and view/projection matrices to Blender's viewport draw pipeline. Do not merely duplicate a mono image.
6. **Controller modeling workspace:** map Quest Touch actions to Blender-native selection, transform, tool, undo/redo, and sculpt operators. Preserve Blender context, dependency-graph updates, and undo semantics.
7. **Packaging and CI:** build ARM64 APKs reproducibly, validate package contents, then separately test runtime launch, both eyes, controller input, thermal behavior, and frame pacing on Quest 3.

## Immediate engineering boundary

The next code milestone should be the Android GHOST backend and build-system platform split. Adding a speculative Android workflow before that backend and its dependency graph exist would create a knowingly failing build and would not move the project toward a working headset app.

## Acceptance gates

- Desktop configurations continue selecting and building their existing backends.
- An Android ARM64 build configures without X11/Wayland assumptions.
- The Android app reaches a valid GHOST window/context and initializes Blender.
- OpenXR starts on Quest 3 and submits two independently rendered views.
- Controller edits invoke Blender-native operators and can be undone.
- CI build success is not reported as Quest hardware validation.
