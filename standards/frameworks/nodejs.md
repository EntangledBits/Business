# Node.js runtime conventions

Write Node.js services, workers, command-line tools, scripts and tests in [TypeScript](../languages/typescript.md). Follow the [shared engineering standards](../engineering.md). Using Node.js to build or test a browser application does not make the application itself Node.js code.

## TypeScript execution

- For files without JSX, use `.ts` by default. Use `.mts` for explicit ES modules and `.cts` for explicit CommonJS modules when the project's toolchain requires them. For JSX, use `.tsx` and a JSX transform. Node's built-in type stripping cannot run `.tsx` files.
- Convert existing JavaScript as you change it and update the affected package scripts, imports and test discovery.
- Match the execution path to the supported Node.js versions. If the project ships compiled JavaScript, verify the emitted paths and extensions. If it runs TypeScript directly, check that the runtime supports the syntax and import paths. Node's built-in type stripping ignores `tsconfig.json` and does not type-check code.
- Validate environment variables, request bodies and job payloads before passing them to typed services. For example, parse and range-check a port number before starting a listener.

## Packages and runtime boundaries

- Use the project's supported Node.js version and configured package manager in local development and CI. Update the project's lockfile with that package manager when dependencies change, and use its reproducible install command in CI.
- Follow the package's ES module or CommonJS conventions. Keep file extensions and imports consistent with the package configuration and supported Node.js versions. Preserve the public entry points callers use when changing package exports.
- Keep Node-only imports, including filesystem and process APIs, behind runtime boundaries when sharing code with browser clients.

## Event loop, streams and shutdown

- Use asynchronous I/O on request, job and other concurrent paths. Keep callbacks and promise continuations short. Profile slow paths under representative load and use a bounded worker pool when CPU-intensive work would otherwise block the event loop.
- Return or await promises so callers can observe failures. At request, job and command-line boundaries, report errors through the established response, job or exit-status mechanism. Preserve the original cause when translating errors.
- Use `pipeline` from `node:stream/promises` or the project's equivalent for stream chains so backpressure, completion and failure are handled together. Observe completion and pass an `AbortSignal` where the API supports it.
- For HTTP streams, complete source setup and handle setup errors before sending headers or connecting the response to `pipeline`. Wait for the source to open only if it requires an asynchronous open step. An [`fs.ReadStream`](https://nodejs.org/api/fs.html#fscreatereadstreampath-options) given an existing file descriptor emits no `'open'` event.
- A failed pipeline can destroy the socket even before headers go out. Stop the producer, release resources and report the failure. Send an error response only if headers are unsent and both response and socket are still writable. Abort any unfinished partial response without writing again.
- Handle `EventEmitter` `'error'` events and release affected resources. Catch rejections in ordinary async listeners or enable `captureRejections`. Callers cannot await listeners through `emit()`.
- Keep `'error'` handlers synchronous. When `captureRejections` emits `'error'`, it does not catch rejections from that handler. Give asynchronous cleanup to an explicit owner that observes completion and handles failures without masking the original error.
- In long-running processes, respond to the shutdown signals used by the deployment environment. Stop accepting work and close owned resources within the shutdown deadline. For command-line failures, set `process.exitCode` and let pending output finish before the process exits.

## Process and input boundaries

- Bound the size and duration of externally supplied data before expensive parsing or processing so a single request cannot monopolize the event loop or memory.
- When launching subprocesses, pass the executable and validated arguments separately with the shell disabled. Keep server-only environment values out of browser build output and diagnostics.

## Testing and review

- Type-check source and tests, then exercise entry points with the project's supported Node.js versions. After converting a test file, confirm the test runner still discovers and executes its cases.
- Test rejected promises, cancellation and shutdown. Verify that shutdown finishes within its deadline and releases registered listeners, timers and connections.
- For a streaming export, simulate a slow client that disconnects midway. Verify that buffering stays bounded, the producer stops and the job reports the interruption.

See the Node.js guides to [running TypeScript](https://nodejs.org/api/typescript.html), [event loop performance](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop), [streams](https://nodejs.org/api/stream.html) and [rejection handling](https://nodejs.org/api/events.html#capture-rejections-of-promises).
