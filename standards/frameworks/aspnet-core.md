# ASP.NET Core development

Apply these rules to ASP.NET Core hosts, controllers, Razor Pages, APIs, tests and related `.http` requests alongside the [shared engineering standards](../engineering.md) and [.NET runtime guide](dotnet.md). Apply the [C# conventions](../languages/csharp.md) to C#, the [browser guide](browser.md) to markup, styles and browser scripts, and the [Blazor guide](blazor.md) to Razor components.

## Request handling

- Keep routes, HTTP methods, binding sources and response contracts explicit. Preserve clients' expectations for status codes, headers, serialization and validation errors. Use the project's error format, such as Problem Details for APIs.
- Bind only fields the caller may supply. Use focused input models and map permitted changes to stored records. Check `ModelState.IsValid` in page handlers and MVC actions unless the pipeline already rejects invalid requests. Verify validation for minimal APIs on the target framework.
- Pass `RequestAborted` to cancellable work tied to the request. When work must survive a disconnect, hand off the necessary data to a [supervised worker](dotnet-workers.md). Never retain `HttpContext` or request-scoped services for that work.

## Access and hosting

- Check the effective middleware order, including automatic registrations and branches. Resolve routing before endpoint authorization, authenticate before authorizing and enforce policies before serving protected content. Keep protected files outside public static file locations.
- Check which authentication scheme and policy protect each endpoint. In Razor Pages, `[Authorize]` applies at page level. It cannot secure individual handler methods. Where access differs, split endpoints or enforce additional checks within the handler.
- For record-specific permissions, check the authenticated principal against the actual resource and operation before disclosing or changing data. Use the application's [resource authorization](https://learn.microsoft.com/en-us/aspnet/core/security/authorization/resource-based) policy where available.
- Keep GET requests free of state-changing actions. Validate [antiforgery tokens](https://learn.microsoft.com/en-us/aspnet/core/security/anti-request-forgery) on state-changing browser requests that rely on automatically sent credentials such as cookies. Restrict CORS to required origins, methods and headers. CORS grants no application permissions.
- Behind a proxy, accept [forwarded headers](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/proxy-load-balancer) only from trusted hops. Resolve the external scheme and validate the host before generating redirects or callback URLs.

## Testing and review

- Exercise the configured pipeline with [integration tests](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests). Cover invalid input, missing antiforgery tokens, anonymous requests, another user's record and authorized access as applicable. Verify rejected requests leave protected data unchanged.
- Disable automatic redirects when checking authentication responses. Verify expected page redirects and API responses for missing credentials and insufficient permissions. [.NET 10 changed cookie defaults for known API endpoints](https://learn.microsoft.com/en-us/dotnet/core/compatibility/aspnet-core/10/cookie-authentication-api-endpoints).
- Default [`.http` requests](https://learn.microsoft.com/en-us/aspnet/core/test/http-files) to an explicit local server and synthetic data. Keep credentials outside tracked files. Mark requests with side effects and check the resolved target, dependencies and test data before sending only the intended requests within approved scope. Verify the response and resulting state.
