# PowerShell conventions

Apply these rules to PowerShell scripts, modules, tests and runnable PowerShell snippets in deployment runbooks alongside the [shared engineering standards](../engineering.md).

## Scripts and runbooks

- Identify the supported PowerShell edition, version, OS and required tools. State the working directory and prerequisites for pasted commands. Resolve script-relative paths from `$PSScriptRoot` in script files. Avoid dependencies on interactive profiles, aliases or previous sessions.
- Use full command names, descriptive verb-noun function names and typed parameters with validation. Keep pipeline results separate from progress and diagnostic messages.
- Use `-LiteralPath` where supported for literal filenames. Validate destinations before writing or deleting. Pass validated arguments separately to a trusted executable. Avoid evaluating command strings and keep secrets out of command lines, transcripts and errors.
- Separate inspection from changes. Verify the authorized target before a deployment and stop on a mismatch. For advanced functions that support previews, guard each mutation, including calls to external tools, with `$PSCmdlet.ShouldProcess($target, $action)`. Declaring `SupportsShouldProcess` alone does not protect native commands.

## Errors and process status

- Use `-ErrorAction Stop` or a scoped preference when a cmdlet error must reach `catch`. Restore changed locations, preferences and temporary state in `finally` without obscuring the original failure.
- Handle failure to start a native tool separately. After a direct invocation that returns normally, capture `$LASTEXITCODE` immediately and interpret it using that tool's contract.
- With [`Start-Process`](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/start-process), use `-PassThru` to obtain the process object and check its `ExitCode` after completion. Test quoting because `-ArgumentList` joins array elements into a single string.
- Account for `$PSNativeCommandUseErrorActionPreference` where supported. It can turn a nonzero status into an error before explicit handling runs. Scope any adjustment to the affected invocation. For example, [`kubectl diff`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_diff/) returns 0 for no change, 1 for differences and greater than 1 for failure.
- Stop dependent steps on failure. Propagate errors to the caller and return a failing process status from an unsuccessful command-line entry point. Bound waits and verify actual state before retrying an interrupted deployment.

## Testing and review

- Parse scripts and runnable snippets with the supported PowerShell versions. Exercise them in a clean session using temporary paths and test doubles for external services. Include paths with spaces and wildcard characters.
- Simulate a missing tool, each documented exit status, a wrong target and an interrupted run. Verify that failures block subsequent changes, previews perform no writes and reruns preserve completed work. Keep tests independent of live credentials.

See Microsoft Learn on [native argument parsing](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_parsing), [automatic variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_automatic_variables) and [preference variables](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_preference_variables).
