# .NET Framework libraries and extensions

Apply these rules to .NET Framework projects and tests alongside the [shared standards](../engineering.md) and [.NET runtime guide](dotnet.md). Use the [C# guide](../languages/csharp.md) for C# and [MSBuild](msbuild.md) for project files, references and configuration.

## Establish compatibility

- Check the evaluated [`TargetFrameworkVersion`](https://learn.microsoft.com/en-us/visualstudio/msbuild/msbuild-target-framework-and-target-platform) or [SDK-style target](https://learn.microsoft.com/en-us/dotnet/standard/frameworks) such as `net48`. Compile against the matching [reference assemblies](https://learn.microsoft.com/en-us/dotnet/framework/install/guide-for-developers). Report missing build prerequisites without retargeting the project.
- Record the supported Windows and host versions, process architecture and [installed runtime](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed). Later 4.x releases [update earlier versions in place](https://learn.microsoft.com/en-us/dotnet/framework/install/versions-and-dependencies). Check [support dates](https://learn.microsoft.com/en-us/lifecycle/products/microsoft-net-framework) separately from host compatibility. Flag unsupported combinations and propose any migration separately.
- Preserve public signatures and assembly identity for existing consumers. Check which assemblies the host supplies and how it locates private dependencies. Loading separate copies of a contract assembly in [different load contexts](https://learn.microsoft.com/en-us/dotnet/framework/deployment/best-practices-for-assembly-loading) can make matching types incompatible.
- Check the effective configuration of the host's application domain. A host may ignore [binding redirects](https://learn.microsoft.com/en-us/dotnet/framework/configure-apps/redirect-assembly-versions) in a library's `.dll.config` even when the test runner honors them. Verify the assembly versions actually loaded. Change shared configuration only within authorized scope and check affected consumers.

## Discovery and host callbacks

- For the [Managed Extensibility Framework (MEF)](https://learn.microsoft.com/en-us/dotnet/standard/mef/) in `System.ComponentModel.Composition`, follow the host's catalog and discovery rules. Limit discovery to trusted sources. Match the [contract type and name](https://learn.microsoft.com/en-us/dotnet/standard/mef/attributed-programming-model-overview-mef). Check the expected number of matches, required metadata keys and value types, and part creation policy. Keep constructors lightweight and wait for composition before using property imports.
- Check each callback's thread, reentrancy, return value and deadline. If the host requires an immediate decision, return it before leaving the callback without blocking on a task. Defer work only when the contract allows it and an owner observes completion and faults. Use the required thread for host services and [WPF controls](wpf.md). Follow the host's error contract for recoverable failures.
- Isolate per-session state even in shared parts. On deactivation, stop accepting work, detach handlers, cancel pending operations and reject late updates. Release owned resources once outstanding work finishes. Leave host services and container-owned parts to their owners. Avoid changing process-wide settings or installing global handlers from an extension.

## Testing and review

- Exercise the built library from a representative consumer. For MEF, compose the packaged assembly with the host's import contract and catalog rules. Assert which exports match and activate the selected part. Cover missing dependencies, incompatible metadata and duplicate matches for a single import.
- Run the packaged extension in an authorized, isolated test host matching the supported version, architecture and configuration. Verify startup, a real callback, failure handling, repeated activation and shutdown with work pending. Check for duplicate handlers and effects on other extensions. Report harness results separately and identify any unverified host behavior.
