---
name: container-release
description: Use for small container-release changes, image size, entrypoints, copied files and runtime behavior.
---

1. Read the Dockerfile, application entrypoint, build script and image checker. Keep the required image format and output path.
2. Use only the requested base image and avoid installing build tools in the final stage.
3. Copy only files needed at runtime. Remove package caches and build-time secrets.
4. Preserve the exact command, port, user and report output required by the task.
5. Search final image layers/config for forbidden keys or build artifacts.
6. Rebuild twice with changed inputs if the task is secret-sensitive.
