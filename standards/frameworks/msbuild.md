# MSBuild, .NET publishing and configuration

Apply these rules to solutions, project files, imported targets, publish profiles and .NET configuration alongside the [shared standards](../engineering.md). Use the [.NET guide](dotnet.md) for runtime behavior and the [WiX guide](wix.md) for Windows installers.

## Establish the build

- Inventory affected projects, including tools, migrations and test executables outside the solution. Check solution configuration mappings, SDK selection, imported properties and targets, package versions and project references.
- Match the supported target frameworks, runtime identifiers, configurations and architectures. For a shared library targeting two frameworks, verify both and their affected consumers. Check conditional references and platform-specific assets.
- Inspect custom targets, imports and external commands before running a build. Identify steps that sign, upload, deploy, migrate data or alter a machine. Isolate those effects or hold the affected step unless authorized.
- Give custom targets explicit dependencies and appropriate inputs and outputs. Quote paths, use consistent working directories and propagate failures from subprocesses. Keep intermediate and publish outputs separate across targets.

## Non-SDK projects and local references

- For non-SDK projects, check explicit [source and resource items](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/overview#default-includes-and-excludes) when adding, moving or removing files. Verify the required MSBuild toolset, imported targets and [.NET Framework](dotnet-framework.md) targeting pack where applicable.
- Identify the package format for each project. Restore the recorded `packages.config` versions using [NuGet.exe](https://learn.microsoft.com/en-us/nuget/consume-packages/package-restore) or [MSBuild 16.5 or later](https://learn.microsoft.com/en-us/nuget/reference/msbuild-targets) with `RestorePackagesConfig` enabled for the restore target. The `dotnet` CLI does not support this restore. Verify the restored paths against references and imports.
- For local vendor assemblies, check the approved source, version, architecture and redistribution rights. Inspect the [`Reference` metadata](https://learn.microsoft.com/en-us/visualstudio/msbuild/common-msbuild-project-items), including `HintPath` and `Private` (Copy Local). Verify the actual resolved file and packaged output. Keep host-supplied contracts out of the package unless required. Report missing prerequisites without committing machine-specific paths or substituting unrelated binaries.

## Configuration and artifacts

- Identify which providers supply each setting and which value wins in the target environment. Validate required settings before use. Keep environment-specific credentials, signing keys and private publish settings out of source and build logs.
- Treat JSON settings and update manifests as contracts. Check required fields, supported versions and the handling of unknown values. Validate the destination, version and authenticity of update artifacts through the approved trust mechanism before installation.
- Verify the effective framework, architecture, deployment mode and output paths for each publish profile. Check trimming, single-file packaging and native dependencies on the target platform where used. Inspect the output for unintended databases, test fixtures, private settings, keys and tooling.

## Testing and review

Compare clean and incremental builds. Exercise relevant publish outputs in an isolated environment. For a desktop tool and service built together, verify each package contains the intended architecture and versions. Run standalone checks by their own entry points and confirm a failed check produces a failing result. A solution build alone cannot establish that those checks ran.

See Microsoft's [MSBuild targets](https://learn.microsoft.com/en-us/visualstudio/msbuild/msbuild-targets), [publishing](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-publish) and [configuration](https://learn.microsoft.com/en-us/dotnet/core/extensions/configuration) guidance.
