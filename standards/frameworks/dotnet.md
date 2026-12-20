# .NET runtime conventions

Apply these rules to .NET projects and their tests alongside the [shared engineering standards](../engineering.md) and the applicable language guide.

## Tasks and scheduling

- Offload CPU-intensive operations when needed to protect UI responsiveness or satisfy an explicit execution policy, using `Task.Run` or an appropriate bounded scheduler.
- CPU-intensive work already executing on an appropriate background worker may execute synchronously there. Do not add nested `Task.Run`, extra threads, or asynchronous wrappers without a demonstrated need.
- Do not unnecessarily wrap naturally asynchronous I/O operations in `Task.Run`.
- Do not use `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` to synchronously wait for asynchronous operations.
- Do not use `Thread.Sleep` in asynchronous workflows. Use `Task.Delay` instead.
- Prefer `Task.WhenAll` when multiple independent asynchronous operations must complete.

## Cancellation and execution context

- Support `CancellationToken` for long-running and cancellable operations.
- Propagate cancellation tokens throughout asynchronous call chains where supported.
- Treat `OperationCanceledException` as normal cancellation only when it corresponds to the intended cancellation of that operation. Preserve unrelated failures.
- Use `ConfigureAwait(false)` where appropriate in context-independent library and service code.
- Do not use `ConfigureAwait(false)` indiscriminately in code that requires subsequent UI-thread access.

## Testing and review

- Asynchronous unit tests must return `Task` and properly await the operations being tested.
- Check for missed awaits, synchronous waits, unnecessary `Task.Run` calls and incorrect synchronization context handling.
- Verify that faults, cancellation and timeouts follow the ownership and cleanup requirements in sections 5 and 11 of the shared standards.
