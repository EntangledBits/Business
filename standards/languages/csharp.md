# C# conventions

Apply these rules to C# source and tests alongside the [shared engineering standards](../engineering.md). For .NET projects, also apply the [.NET runtime guide](../frameworks/dotnet.md).

## Formatting

- Use actual tab characters for indentation, as configured in `.editorconfig`.
- If a C# file being modified uses spaces for indentation, correct the indentation to tabs.
- Do not replace spaces used for alignment or contained within string literals.
- File-reading tools may display tabs visually as spaces. Always use actual tab characters when editing `*.cs` files.
- If a string match or file edit fails, verify the raw whitespace before retrying.
- Place opening braces on new lines (`csharp_new_line_before_open_brace = all`).
- Respect the remaining formatting rules defined in `.editorconfig`.

## Naming and declarations

- Prefer `var` for implicit local variable declarations where supported.
- Prefix interfaces with `I` (e.g., `IEventsDB`).
- Use PascalCase for types and non-field members.
- Follow established project conventions for field names, local variables, and parameters.
- Use descriptive names that clearly communicate purpose.
- Avoid unnecessary abbreviations and ambiguous identifiers.
- Suffix asynchronous methods with `Async`, except where framework contracts require otherwise.

## Asynchronous code and error handling

- Prefer `async/await` whenever operations can be performed asynchronously.
- Properly await asynchronous operations and handle their exceptions.
- Avoid `async void` except where required by event handlers or framework contracts.
- Prefer returning `Task` or `Task<T>` from asynchronous methods.
- Handle exceptions inside required `async void` event handlers so faults cannot escape to the UI synchronization context.
- Restore loading and busy states and release resources on success, failure and cancellation. Use `finally`, `using` or `await using` as appropriate.
- Rethrow with `throw;` to preserve the original stack trace. Avoid `throw ex;` because it resets the trace. When translating an exception, retain the original as the inner exception.

## Review

Verify formatting in the actual diff, including tabs and brace placement. Check for missing `await` statements, exceptions escaping event handlers and resources left undisposed on cancellation.
