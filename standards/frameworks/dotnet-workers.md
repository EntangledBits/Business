# .NET workers and hosted services

Apply these rules to .NET Generic Host applications, hosted background services, Windows Services, scheduled one-shot workers and their tests alongside the [shared engineering standards](../engineering.md) and [.NET runtime guide](dotnet.md). Apply the [C# conventions](../languages/csharp.md) to C# code and tests.

## Host and service lifetime

- Identify what owns startup, scheduling and shutdown. Validate required settings before accepting work. Keep `StartAsync` short and make readiness explicit. Starting with [.NET 10](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task), all of `BackgroundService.ExecuteAsync` runs in the background. Never depend on its first statements completing before other services start.
- A service registered with `AddHostedService` is a singleton. Create a [dependency injection scope](https://learn.microsoft.com/en-us/dotnet/core/extensions/scoped-service) for each unit of work that needs scoped dependencies. Give concurrent jobs separate scopes and await their work before disposing those scopes.
- Track the full processing loop through the task returned by `ExecuteAsync`. On shutdown, stop accepting work and drain or cancel active jobs within the host's shutdown budget. Preserve base startup and shutdown behavior when overriding `BackgroundService` methods.

## Scheduling and recovery

- Decide what happens when a run takes longer than its interval. Await each iteration where overlap is unsafe. Timer callbacks can overlap, and a process-local guard cannot prevent another instance from starting the same job.
- For queued or restartable work, record completion only after the required effects succeed. Make replay safe if the process exits between performing an action and recording completion. Recovery must work even if `StopAsync` never ran.
- For jobs that send email or call external services, distinguish confirmed, rejected and unknown outcomes for each destination. Reconcile uncertain results before a retry. Test with a local capture service or a fake transport and synthetic recipients.
- For a [one-shot worker](https://learn.microsoft.com/en-us/dotnet/core/extensions/workers), return the scheduler's expected exit code for success or failure. If a dedicated host waits for shutdown, signal `IHostApplicationLifetime.StopApplication()` when finished. A worker inside a shared host must respect the other services' lifetimes.
- For [Windows Services](https://learn.microsoft.com/en-us/dotnet/core/extensions/windows-service), use the configured service lifetime. Resolve application files from the content root and check permissions under the service identity. Distinguish a requested stop from a failure that should trigger service recovery. A clean host shutdown can leave recovery actions unused.

## Testing and review

- Use controllable time to exercise slow runs, missed intervals and retry exhaustion. Simulate interruption after a side effect and verify that replay avoids duplicate effects.
- Exercise [host startup and shutdown](https://learn.microsoft.com/en-us/dotnet/core/extensions/generic-host) with invalid settings and active work. Verify scope disposal and the outcome visible to the scheduler or service manager. Check that a one-shot process terminates on both success and failure.
