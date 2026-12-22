# Docker image conventions

Apply these rules to Dockerfiles, build contexts and container image builds alongside the [shared engineering standards](../engineering.md). For .NET images, also follow the [.NET guide](dotnet.md).

## Build inputs and stages

- Identify the Dockerfile, context root, build target and output used by the project. Resolve local `COPY` paths from the context root. Keep credentials, local settings and host build output out of the context with the applicable `.dockerignore`.
- Use named stages to separate build tools from the runtime. Copy only the required artifacts into the final stage. When caching dependency restore, include all inputs that can change resolution, such as referenced projects, shared build properties, lockfiles and package source settings.
- Use trusted base images compatible with the project's version policy. Make the exact images used for a release traceable. Supply private feed credentials through [build secret mounts](https://docs.docker.com/build/building/secrets/) and keep their contents out of arguments, logs, caches and layers.

## Target platform and runtime

- Distinguish the platform running the builder (`BUILDPLATFORM`) from the requested output (`TARGETPLATFORM`). For example, an AMD64 builder can produce a `linux/arm64` image. Check the final base image, executable and native libraries against the target OS, architecture and system libraries.
- When cross-compiling with a compatible .NET SDK, run the SDK stage on `$BUILDPLATFORM`, declare `ARG TARGETARCH` inside that stage and select the same target for restore and publish. Use a matching runtime identifier when the architecture alone is insufficient. Leave the final stage on the target platform.
- Match the [.NET image type](https://learn.microsoft.com/en-us/dotnet/core/docker/container-images) to the publish mode and required frameworks. A framework-dependent ASP.NET Core service needs the ASP.NET Core runtime. Check native dependencies and globalization support before changing image variants.
- Prefer a non-root runtime identity and grant write access only where required. Use an exec-form entry point so the application receives stop signals. Check the actual listening address and port against the deployment settings. `EXPOSE` alone cannot configure the listener or publish a port.

## Testing and review

- Check the stage graph and context exclusions locally. In an isolated build, change a referenced project's dependency and verify that restore runs again. Check that host binaries and synthetic test credentials are absent from the result.
- Inspect the image platform and exercise startup, a representative request or job, and shutdown on a compatible runner. Record any emulation and untested targets. Keep registry pushes and deployments outside local checks.

See Docker's [multi-stage builds](https://docs.docker.com/build/building/multi-stage/) and [multi-platform builds](https://docs.docker.com/build/building/multi-platform/) and Microsoft's [.NET cross-compilation guidance](https://devblogs.microsoft.com/dotnet/improving-multiplatform-container-support/).
