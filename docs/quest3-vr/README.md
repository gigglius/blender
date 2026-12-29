# Blender Quest 3 VR Port

Status: architecture and source audit started. This document is a plan, not a claim that an Android build or native Quest modeling mode already works.

## Goals

- Preserve Blender's existing desktop behavior and its current OpenXR scene-inspection path.
- Add an immersive, controller-driven modeling workspace for Meta Quest 3.
- Target Android ARM64 and the Quest OpenXR runtime.
- Keep changes isolated on the `quest3-vr` branch until they are buildable and reviewed.

## Source audit: confirmed entry points

- `intern/ghost/intern/GHOST_Xr.cc`: GHOST's OpenXR-facing C API; creates XR contexts, starts/ends sessions, and dispatches session view drawing.
- `source/blender/windowmanager/xr/intern/wm_xr_session.cc`: window-manager XR session lifecycle and session callbacks.
- `source/blender/windowmanager/xr/intern/wm_xr_action.cc`: XR action-set and action-state management, exposed for RNA/Python use.
- `source/blender/windowmanager/CMakeLists.txt`: window-manager source registration and build integration.
- `intern/ghost/CMakeLists.txt`: GHOST platform and graphics backend source registration.

## Implementation phases

1. **Platform feasibility and dependency audit**
   - Identify whether the current GHOST platform layer has an Android window/system implementation in this source revision.
   - Audit SDL/window ownership assumptions, Android activity lifecycle, input, filesystem paths, threading, and required third-party libraries.
   - Confirm Vulkan and OpenXR loader availability for Android ARM64; do not assume desktop OpenXR loader configuration is reusable on Quest.

2. **Native Quest application shell**
   - Add Android ARM64 packaging and lifecycle integration without changing desktop targets.
   - Initialize the Quest OpenXR runtime from the Android application context.
   - Handle instance/system discovery, session READY/STOPPING transitions, pause/resume, swapchains, and frame timing.
   - Integrate Vulkan device/queue selection with the OpenXR runtime requirements.

3. **Immersive rendering**
   - Render the Blender scene independently for both OpenXR views using runtime-provided poses and FOVs.
   - Preserve Blender's dependency graph and viewport draw pipeline where feasible.
   - Profile GPU memory, shader cost, and frame pacing on Quest 3 before enabling expensive features.

4. **Interactive modeling**
   - Add controller action maps for selection, grab/move, rotate, scale, two-hand transforms, tool activation, undo/redo, and menus.
   - Route edits through Blender's existing operators, context, dependency graph, and undo system rather than duplicating mesh-editing logic.
   - Add VR-specific gizmos and floating panels as a new workspace/editor mode.

5. **Sculpting and advanced tools**
   - Add controller-driven sculpt strokes, brush settings, symmetry, and haptics.
   - Add accessible UV/material/timeline workflows incrementally.
   - Retain desktop keyboard/mouse workflows and allow project interchange.

6. **CI and validation**
   - Add a GitHub Actions Android ARM64 build only after the dependency/toolchain path is established.
   - Run host-side compile/tests and package validation in CI.
   - Treat runtime launch, stereo correctness, controller interaction, and sustained Quest 3 performance as hardware-validation requirements.

## First engineering milestones

- Map the current GHOST platform abstraction and identify the minimum Android backend surface.
- Trace the existing XR session draw callback through the window manager to the GPU viewport.
- Trace XR controller actions into Blender's event/operator system.
- Produce a minimal Quest app that opens an OpenXR session and clears both eyes before attempting full Blender UI or modeling.

## Acceptance criteria

- Existing desktop Blender builds and behavior remain unaffected.
- Quest 3 launches a native Android ARM64 package and enters an OpenXR session.
- Both eyes receive correctly posed, independently rendered views.
- Controller selection and object transforms invoke Blender-native operations and participate in undo.
- A reproducible CI build exists, with hardware test results clearly distinguished from compile-only success.
