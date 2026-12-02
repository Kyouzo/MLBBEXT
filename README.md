# MLBBEXT

## Overview

Android native C++ project using JNI and Android NDK build metadata. The tracked sources combine Android UI/rendering components, input helpers, math types, and application-specific native code. Generated ARM64 build outputs are also committed.

## Project behavior

The native application connects Android drawing and touch handling with an ImGui interface. Its math and rendering helpers support the application’s screen-space presentation. The build files retain both OpenGL and Vulkan rendering components; OpenGL is selected by default in `Android.mk`.

## Main components

- `jni/src/main.cpp` contains the main native application logic.
- `jni/src/Android_draw/` and `jni/src/Android_touch/` contain drawing and input components.
- `jni/src/ImGui/` and `jni/include/ImGui/` contain ImGui sources, headers, and Android graphics backends.
- `jni/src/Memory/` and `jni/include/Memory/` contain shared native support utilities.
- `jni/src/` also contains vector, quaternion, matrix, icon, and formatting helpers.
- `jni/Android.mk` defines the `rsa` module and compiles as C++17; `jni/Application.mk` and `compile.sh` provide build metadata.
- `obj/local/arm64-v8a/` contains tracked ARM64 build outputs.

## Compatibility and status

The repository does not document its application purpose, verified NDK version, supported device matrix, or compatible application versions. Treat generated objects as build artifacts, not proof of current source compatibility.