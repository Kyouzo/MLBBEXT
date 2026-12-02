# MLBBEXT

## Overview

Android native C++ project using JNI and Android NDK build metadata. The tracked sources combine Android UI/rendering components, input helpers, math types, and application-specific native code. Generated ARM64 build outputs are also committed.

## Native components

- `jni/src/main.cpp` connects application logic with platform, UI, math, and rendering components.
- `jni/src/` contains Android drawing/touch code and ImGui backend implementations.
- `jni/include/` contains Android platform, rendering, math, and support headers.
- Rendering support includes Android OpenGL and Vulkan components; `jni/Android.mk` selects OpenGL by default.
- `jni/Android.mk` defines the `rsa` module and compiles as C++17.
- `jni/Application.mk` and `compile.sh` provide build metadata and a project script.
- `obj/local/arm64-v8a/` contains tracked ARM64 build outputs.

## Compatibility

The repository does not document its application purpose, verified NDK version, supported device matrix, or compatible application versions. Treat generated objects as build artifacts, not proof of current source compatibility.