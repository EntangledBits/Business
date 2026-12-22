# React development

Write React components, Hooks and tests in [TypeScript](../languages/typescript.md). Follow the [shared engineering standards](../engineering.md) and also apply the [Node.js guide](nodejs.md) to React code that runs on Node.js.

## TypeScript and JSX

- Use `.tsx` for every file containing JSX. For files without JSX, use `.ts` unless the [Node.js toolchain](nodejs.md#typescript-execution) requires `.mts` or `.cts` for code running on Node.js. Convert existing `.jsx` and `.js` files when changing React code.
- Define props and callback signatures with a type or interface. Use `React.ReactNode` for children when the component accepts any renderable content. Let inline handlers infer event types and give extracted handlers the specific event type for the control.
- Type state explicitly when its initial value is too narrow. For example, use `useState<Order | null>(null)` for an order that loads later. Handle the missing order before reading its fields.

## Components and state

- Use PascalCase for component names. Name custom Hooks with `use` followed by a capital letter, as in `useOnlineStatus`.
- Keep rendering free of side effects. Treat props and state as immutable snapshots. When queuing updates based on earlier state, use a functional update such as `setCount(previous => previous + 1)` or a reducer.
- Compose focused components through props and `children`. Extract custom Hooks for reusable logic that needs React Hooks, and keep ordinary calculations in plain functions.
- Call Hooks such as `useState` and `useEffect` at the top level of function components or custom Hooks, before any early returns. When passing a dependency array, include every reactive value the Hook's callback references.
- Derive values from current props and state during render. Keep state with the closest owner that needs to coordinate it and avoid storing the same value in multiple places.
- Give list items stable keys from their data. Avoid array indexes when items can be inserted, removed or reordered, and avoid generating new keys during render.

## Events and effects

- Run actions caused by a user interaction in its event handler. Reserve effects for synchronization with systems outside React, such as subscriptions, timers or browser APIs.
- Clean up subscriptions and timers when the effect stops. Cancel obsolete requests where supported and prevent late results from overwriting newer state.
- When hydrating server-rendered HTML, generate matching output on the server and the initial client render. Read browser-only values after hydration where needed.

## User-facing behavior and performance

- Use native controls with accessible names where they meet the interaction requirements. Verify keyboard access and preserve or restore focus when a view changes.
- Render untrusted strings as text. Use `dangerouslySetInnerHTML` only for approved rich content that has passed through the project's HTML sanitizer.
- Use the project's error boundaries to show a fallback when a subtree fails to render. Handle event-handler and request failures where the action runs, and provide useful feedback and a way to recover when available.
- Profile slow interactions before adding memoization. Recheck the same interaction after the change to verify the improvement.

## Testing and review

- Test outcomes through rendered controls and observable state. Exercise keyboard interactions, loading, empty, error and recovery states where the change affects them.
- Confirm the type check covers JSX, component callers, custom Hooks and tests. Run the project's build to verify the JSX transform.
- Reorder editable lists and verify that edits stay with the correct item. Check cleanup on unmount and remount. Exercise hydration when the change affects server-rendered output.
- For a search box, start two searches and resolve the newer request first. Verify that the older response cannot replace the newer results.

See [Using TypeScript with React](https://react.dev/learn/typescript), the [Rules of React](https://react.dev/reference/rules) and [guidance on when to use Effects](https://react.dev/learn/you-might-not-need-an-effect).
