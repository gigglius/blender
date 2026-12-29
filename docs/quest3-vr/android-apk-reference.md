# Android APK reference artifact

The project received a user-supplied file named `blender-5.3.0-android.apk`. It was inspected locally as an APK archive.

## Verified archive facts

- File size: 296.1 MiB (310,? bytes; rounded display size).
- Archive: ZIP/APK readable.
- Native ABI present: `arm64-v8a`.
- Native shared libraries found: 40.
- Blender native library: `lib/arm64-v8a/libblender.so`.
- OpenXR loader library: `lib/arm64-v8a/libopenxr_loader.so`.
- SDL library: `lib/arm64-v8a/libSDL3.so`.
- Android Gradle Plugin metadata: 9.2.0.
- SHA-256: `0ab0d8455f05c927a8cdeed0426171a2222a9ae98d01768f62287507f2748e1b`.

## How this artifact will be used

Treat this APK as a **reference Android build** for dependency inventory and packaging comparison while developing the Quest 3 port. In particular, compare its ARM64 native libraries, asset layout, Android packaging, and OpenXR loader inclusion against the source build.

The presence of `libopenxr_loader.so` does **not** prove that the APK creates an OpenXR instance, starts a Quest runtime session, renders stereo views, or supports VR controllers. Those behaviors must be verified separately on device.

## Storage note

The APK is approximately 296 MiB. It is intentionally not committed to Git history: large binary builds do not belong in the source tree, and the GitHub file-size limit for ordinary Git objects is 100 MB. Keep the original APK as a build/reference artifact and publish distributable builds as release assets or CI artifacts when an upload path is available.

Package ID, version code, minimum SDK, target SDK, signing identity, and Quest 3 runtime compatibility have not been confirmed from this inspection.
