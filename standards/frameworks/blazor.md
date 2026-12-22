# Blazor development

Apply these rules to Razor components (`.razor`), component code, JavaScript interop and tests alongside the [shared engineering standards](../engineering.md) and [.NET runtime guide](dotnet.md). Apply the [C# conventions](../languages/csharp.md) to C#, the [browser guide](browser.md) to markup, styles and browser scripts, and the [ASP.NET Core guide](aspnet-core.md) to web hosts and endpoints.

## Rendering and state

- Identify the effective [render mode](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/render-modes) and whether the component prerenders. Static server rendering cannot handle interactive component events. Pass serializable data across a static-to-interactive boundary.
- Treat parameters as parent-owned inputs. Keep local edits separate and use typed `EventCallback<T>` to report changes. Refresh data that depends on changing parameters in `OnParametersSetAsync` when the relevant values change.
- Account for separate prerendered and interactive instances. Initialization can run twice. Keep rendering free of side effects and guard against duplicate writes during initialization. Reuse initial data through the project's state persistence mechanism when appropriate. Keep sensitive values out of browser-visible state.
- In Interactive Server, scoped services can live for the whole circuit across navigations. Keep user state out of shared singletons and avoid relying on a current `HttpContext` in interactive handlers.
- Use `AuthorizeView` for display. Enforce [authorization](https://learn.microsoft.com/en-us/aspnet/core/blazor/security/) for protected operations on every server path, including direct service calls during server rendering and API calls from the browser.

## Lifecycle and interop

- Leave state safe to render before each incomplete await. Parameters may change or the component may be disposed before the continuation. Check that the result still belongs to the active component and operation.
- Return `Task` from asynchronous event handlers. Handle recoverable faults at the action boundary. Use `InvokeAsync` for external notifications that update the component, request a render when needed and unsubscribe on disposal.
- Initialize DOM-dependent interop in `OnAfterRenderAsync` once the target element exists. Guard one-time setup against rerenders. Keep JavaScript mutations separate from DOM managed by Blazor.
- Release owned JS and .NET interop references. Handle `JSDisconnectedException` during server circuit teardown. When DOM removal requires cleanup, use a browser-side mechanism such as `MutationObserver` because the element or connection may already be gone during component disposal.

## Testing and review

- Exercise the actual render mode. Verify the first interactive action after prerendering, navigation with new parameters and a late result after disposal. Check that reinitialization leaves one active subscription and produces no duplicate writes.
- Use browser tests for DOM integration and server disconnect or reconnect behavior. Verify that separate circuits cannot see each other's private state and that protected operations remain secure when called directly.

See Microsoft's [component lifecycle](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/lifecycle), [synchronization context](https://learn.microsoft.com/en-us/aspnet/core/blazor/components/synchronization-context) and [JavaScript interop](https://learn.microsoft.com/en-us/aspnet/core/blazor/javascript-interoperability/) guidance.
