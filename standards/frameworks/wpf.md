# WPF development

Apply these rules to Windows Presentation Foundation (WPF) applications, hosted views, XAML and tests alongside the [shared engineering standards](../engineering.md) and [.NET runtime guide](dotnet.md). Apply the [C# conventions](../languages/csharp.md) to C# code and tests. Include the [.NET Framework guide](dotnet-framework.md) for projects targeting that runtime.

## Views, bindings and commands

- Follow the project's MVVM conventions. Keep layout, templates, focus and view-specific behavior in XAML or code-behind. Expose presentation state and commands through a view model that can be tested without constructing a window.
- Check the inherited `DataContext` and binding paths, especially inside templates. Set the binding mode and `UpdateSourceTrigger` to match when edits should take effect. By default, `TextBox.Text` updates the source on lost focus. Ensure keyboard submission uses the intended value even when focus stays in the field.
- Notify bindings when properties or dependent values change. Use collection notifications for additions and removals and property notifications on editable items. Updating an existing item does not automatically raise a collection change.
- Keep `CanExecute` fast and refresh command availability when selection, validation or busy state changes. Route buttons and equivalent keyboard gestures through the same command where applicable. Make validation errors accessible without relying on color alone.

## Hosted dialogs and controls

- Follow the host's dialog and focus conventions. Set the appropriate [window owner](https://learn.microsoft.com/en-us/dotnet/api/system.windows.window.owner) before showing a modal dialog. Keep changes provisional until the user confirms. Verify cancellation, window close and reopening without retaining the previous selection.
- Place dialogs on the intended monitor within its working area. When using Windows Forms [screen information](https://learn.microsoft.com/en-us/dotnet/api/system.windows.forms.screen.fromhandle?view=windowsdesktop-10.0), identify the monitor from the host window where appropriate. Check the host's [DPI awareness](https://learn.microsoft.com/en-us/windows/win32/hidpi/high-dpi-desktop-application-development-on-windows) and map device coordinates to WPF layout units only when needed. Test different scaling levels, a secondary monitor and a change of display while the host is open.
- For third-party controls, verify the host's supported control version, themes and resource dictionaries. Check keyboard navigation, selection, validation and when an edited cell commits. Exercise confirmation while the editor still has focus and cancellation with an edit pending.

## Dispatcher and lifetime

- Use the owning control's `Dispatcher` or the project's equivalent abstraction for UI access from other threads. Prefer short, synchronous callbacks and await the dispatcher operation.
- Avoid `async void` dispatcher callbacks. With a `Func<Task>` callback, `Dispatcher.InvokeAsync` returns a `DispatcherOperation<Task>`. Await the operation to obtain the inner task, then await that task to observe completion and failures.
- Prepare large results away from the dispatcher. Apply changes to UI-bound collections on their owning thread using manageable batches. Preserve virtualization for large lists and keep item-specific state with the item when containers are recycled.
- A control can unload and load again, including after a theme change. Pair activation with deactivation, avoid duplicate handlers and release long-lived subscriptions and timers when their owner is finished. Check lifetime again inside queued callbacks before applying updates.

## Testing and review

- Test view model notifications, validation, command availability and failed or cancelled operations independently. Verify that edits and selection stay with the correct items after sorting or scrolling.
- Run WPF integration or UI checks on Windows with the required UI thread and dispatcher. Inspect binding errors, test keyboard submission before changing focus and exercise repeated loading and closing while work is pending.

See Microsoft's [data binding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/data/), [commanding](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/commanding-overview), [threading](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/advanced/threading-model) and [control lifetime](https://learn.microsoft.com/en-us/dotnet/api/system.windows.frameworkelement.unloaded) guidance.
