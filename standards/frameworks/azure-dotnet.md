# Azure integrations in .NET

Use these rules with the [.NET guide](dotnet.md) and [shared standards](../engineering.md) for Azure SDK clients, Blob Storage and application telemetry. Keep changes to identities, infrastructure, access and live data within their separate authorizations.

## Identity and client lifetime

- Confirm the intended tenant, resource endpoint and identity for each environment. Prefer an approved managed or workload identity when supported. Keep production credential selection predictable and verify that developer credentials cannot silently take over.
- Request only the data operations the application needs. Keep credentials and signed URLs out of logs, diagnostics and user-facing errors. Distinguish authentication failures from insufficient permissions.
- Reuse thread-safe SDK clients with the same configuration. Keep mutable per-request options and models isolated. Bound transfer concurrency, memory and retries across both SDK and application layers. Pass cancellation through to supported operations.

## Storage and telemetry

- Define how a write handles an existing blob. Use conditional creation or an ETag condition when lost updates matter. On conflict, reconcile with the current state before retrying.
- For a backup upload, verify completion and integrity before marking it successful or removing the source. Reconcile interrupted transfers against the intended object and version. Preserve a recoverable copy if completion is uncertain.
- Collect only approved telemetry. Use correlation identifiers and sanitized outcomes. Keep customer content and credentials out of events, URLs and exception details. Verify that telemetry failures do not obscure the original operation.

## Testing and review

Use synthetic data and test doubles or a suitable emulator for local checks. Cover denied access, expired credentials, conflicting writes, interrupted uploads and a retry after an unknown outcome. Verify access boundaries and service-specific behavior only in an authorized environment. Identify which checks still need the real identity or service.

See Microsoft's guidance on [credential chains](https://learn.microsoft.com/en-us/dotnet/azure/sdk/authentication/credential-chains), [client lifetime](https://learn.microsoft.com/en-us/dotnet/azure/sdk/thread-safety) and [blob concurrency](https://learn.microsoft.com/en-us/azure/storage/blobs/concurrency-manage).
