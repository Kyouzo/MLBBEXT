# MLBBEXT

## Overview

Android native C++ project using JNI and Android NDK build metadata. The tracked sources combine Android UI/rendering components, input helpers, math types, and application-specific native code. Generated ARM64 build outputs are also committed.

## Architecture

- `jni/src/main.cpp` is the main native source and connects the project’s platform, UI, math, and application components.
- `jni/src/` contains native implementation files, including Android drawing/touch and ImGui backends.
- `jni/include/` contains Android platform, rendering, math, and support headers.
- `jni/Android.mk` defines the `rsa` module and selects OpenGL rendering by default; Vulkan support is also present.
- `jni/Application.mk` and `compile.sh` provide build metadata and a project script.
- `obj/local/arm64-v8a/` contains tracked ARM64 build outputs.

## Compatibility

The repository does not document its application purpose, verified NDK version, supported device matrix, or compatible application versions. Treat generated objects as build artifacts, not proof of current source compatibility.