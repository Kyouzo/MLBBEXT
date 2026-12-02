# MLBBEXT

Android native project using JNI and Android NDK build files. Tracked sources include ImGui rendering backends, Android drawing and touch helpers, Vulkan support, and memory utilities. The repository also contains generated ARM64 build outputs.

## Repository layout

- `jni/src/` contains native implementation files.
- `jni/include/` contains headers and platform support code.
- `jni/Android.mk` and `jni/Application.mk` contain NDK build metadata.
- `compile.sh` is a project build script.
- `obj/local/arm64-v8a/` contains tracked build outputs.

The repository does not document its application purpose, verified prerequisites, or supported application versions.