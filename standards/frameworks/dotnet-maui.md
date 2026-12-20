# .NET MAUI development

Apply these rules to .NET MAUI work, including XAML, alongside the [shared engineering standards](../engineering.md) and the [.NET runtime guide](dotnet.md). Apply the [C# conventions](../languages/csharp.md) to C# code and tests.

Follow established MVVM best practices. UI responsiveness is a mandatory architectural requirement.

## Views

- Views are responsible for presentation and user interface behavior.
- Keep business logic out of XAML code-behind.
- Use data binding for communication between views and view models.
- Use commands for user-triggered operations where appropriate.
- Use compiled bindings with `x:DataType` where applicable.
- Limit code-behind to behavior that is inherently specific to the view.
- Never perform blocking or computationally expensive application processing within views.
- Maintain responsive user interactions, navigation, scrolling, and animations.

## View models

- View models are responsible for presentation state and presentation logic.
- Keep view models independent of concrete views and UI controls.
- Use dependency injection to access services.
- Avoid placing business logic in view models that belongs in application or domain services.
- Properly implement property change notifications.
- Use asynchronous commands for asynchronous operations.
- Prevent unintended concurrent or duplicate command execution.
- Handle loading, error, and empty states appropriately.
- Ensure view models can be independently unit tested without requiring the user interface.
- Keep expensive computations and blocking operations out of UI-thread execution paths.
- Support cancellation of long-running operations where appropriate.
- Properly handle asynchronous exceptions.
- Ensure background operations do not improperly update inactive or disposed views.
- Use dependency-injected dispatching abstractions where appropriate to maintain testability.

## Services and models

- Keep business logic within appropriate services or domain components.
- Separate data access, presentation, and business logic.
- Abstract platform-specific functionality behind appropriate interfaces.
- Keep models independent of views.
- Prefer existing project-approved MVVM libraries and patterns rather than introducing competing implementations.
- Services must not unnecessarily depend on the UI thread.
- Services must not directly manipulate UI controls.
- Use asynchronous APIs for I/O-bound operations.
- Ensure services intended for concurrent access are thread-safe.

## UI thread

Follow section 5 of the [shared engineering standards](../engineering.md). The main UI thread must be reserved for UI-related operations and lightweight presentation logic.

- Never perform blocking or long-running operations on the main UI thread.
- Execute CPU-intensive processing on background threads.
- Perform database operations asynchronously.
- Perform network requests asynchronously.
- Perform file operations asynchronously.
- Perform expensive data transformations, parsing, serialization, calculations, and other computational workloads outside the UI thread.
- Use background execution for synchronous non-UI operations that could block the UI thread.
- Do not block the UI thread while waiting for background operations to complete.
- Minimize the amount of work performed on the UI thread.
- Only marshal execution back to the UI thread when required for UI updates or framework-specific operations.
- Use appropriate MAUI dispatching mechanisms, such as `MainThread.InvokeOnMainThreadAsync` or `IDispatcher`, when UI-thread access is required.
- Ensure UI-bound collections and state are updated safely on the appropriate thread.
- Avoid unnecessary switching between background threads and the UI thread.
- Ensure navigation, animations, scrolling, and user interactions remain responsive during background operations.
- Do not assume that using `async/await` automatically moves CPU-intensive processing away from the UI thread.

## Asynchronous commands

- Use asynchronous commands for operations involving services, databases, network requests, or long-running processing.
- Maintain appropriate loading and busy states.
- Prevent unintended duplicate command execution.
- Support cancellation of long-running operations where appropriate.
- Properly handle exceptions raised by asynchronous commands.
- Ensure loading and busy states are restored after success, failure, or cancellation.
- Do not allow background operations to improperly update disposed or inactive views.
- Keep thread-management and dispatching concerns appropriately abstracted to maintain MVVM separation and unit testability.
- Use existing dependency-injected dispatching abstractions where available.
- Ensure view models remain independently unit testable without requiring the MAUI UI runtime.

## Verification

Review the MVVM boundaries and verify that no blocking or computationally expensive work was introduced on the UI thread. Exercise affected commands on success, failure and cancellation. Verify that a superseded operation cannot overwrite newer state. Use integration, UI or performance tests when unit tests cannot establish responsiveness or thread affinity.
