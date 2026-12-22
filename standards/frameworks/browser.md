# Browser markup, styles and scripts

Apply these rules to HTML, CSS and JavaScript that runs in a browser, including markup and scripts inside templates and components. Use the [shared engineering standards](../engineering.md) and the applicable [Blazor](blazor.md), [React](react.md) or [TypeScript](../languages/typescript.md) guidance.

## Markup and layout

- Use native controls, descriptive links, associated form labels and a logical heading order. Keep keyboard focus visible. Identify invalid fields and connect them to actionable messages.
- Use real buttons for actions, with an explicit type inside forms. Verify what happens when the user presses Enter. Preserve submitted values after recoverable errors where safe.
- Scope styles to the intended elements. Check narrow and wide layouts, zoom, long labels and keyboard navigation. Preserve reading order when rearranging a layout. Honor reduced motion preferences for nonessential movement.
- Give informative images a text alternative, name the action of an image-only control and use empty alt text for decorative images. Provide a text equivalent of complex visual information.

## Browser behavior

- Render untrusted data as text. Use the project's context-appropriate encoding or approved sanitizer when HTML is necessary. Validate URL destinations and schemes. Treat browser storage, hidden fields and disabled controls as user-controlled.
- Give event handlers, timers, observers and requests an owner. Remove them or cancel work when the owner goes away. Avoid duplicate registration after navigation. Leave framework-managed DOM updates to the framework.
- Check HTTP status before treating a `fetch` response as success. Handle network errors, invalid content and cancellation separately. Ignore obsolete results and keep the next action available after a failure.
- Keep browser-only scripts in the project's supported language. Follow the TypeScript requirement in [section 2](../engineering.md#2-selecting-companion-guides) for React and Node.js code.

## Testing and review

Exercise affected behavior in supported browsers. For a search form, navigate away and back, submit with the keyboard and verify only one request starts. Test an HTTP error, a lost connection and a late result after a newer search. Check accessible names, focus and feedback with the rendered controls.

See [W3C form labels](https://www.w3.org/WAI/tutorials/forms/labels/), [image alternatives](https://www.w3.org/WAI/tutorials/images/) and [MDN's Fetch guide](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch).
