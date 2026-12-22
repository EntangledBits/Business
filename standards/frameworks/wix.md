# WiX and Windows Installer

Apply these rules to WiX source, MSI packages and Burn bundles alongside the [shared standards](../engineering.md) and [MSBuild guide](msbuild.md).

## Packaging and upgrades

- Identify the WiX SDK, schema, extensions and supported Windows targets. Verify each project against its configured toolset. Check the actual build inputs and generated file lists for each platform and configuration.
- Preserve component identity and key paths according to Windows Installer servicing rules. Avoid assigning the same resource to competing components. Check installation scope, directory ownership, registry view and architecture together.
- Trace product and bundle upgrade identities, version comparisons and supported upgrade paths. Review removal order, downgrade handling and rollback behavior. Avoid unintended removal of user data, configuration or a shared prerequisite.
- For services, verify the executable path, account, permissions, dependencies and start, stop and removal conditions. Include upgrades with the service already running and a file locked.
- Prefer installer tables and built-in actions. For a required custom action, define execution context, conditions, failure handling and recovery. Prevent secrets from reaching command lines and logs.
- For bundles, check package detection, order, payload verification, offline behavior, cancellation and restart handling. Verify the final package contents, required signatures and provenance of external binaries before distribution.

## Testing and review

Run applicable package validation and investigate warnings. Explain any necessary suppression and verify the affected rule separately. Use authorized disposable Windows environments for installation tests. Exercise clean install, repair, upgrade from a supported prior release, failed upgrade, rollback and uninstall. Check service state, version, files and retained data after each applicable path. Report untested platforms and actions.

See [Windows Installer components](https://learn.microsoft.com/en-us/windows/win32/msi/organizing-applications-into-components) and the WiX references for [major upgrades](https://docs.firegiant.com/wix/schema/wxs/majorupgrade/), [service control](https://docs.firegiant.com/wix/schema/wxs/servicecontrol/) and [bundles](https://docs.firegiant.com/wix/schema/wxs/bundle/).
