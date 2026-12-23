---
name: async-ui-state
description: 'Model asynchronous UI work with RemoteData: distinct initial, pending, success, and failure states enforced by types. Use when adding or changing UI data fetching, async forms or actions, or replacing loading flags and nullable data or errors.'
license: MIT
---

# Async UI state with RemoteData

Represent each UI-visible async operation as one state value, not independent loading flags and optional data or errors. Use the language's discriminated unions, enums with associated values, or sealed types to make invalid combinations unrepresentable where possible.

| State   | Meaning                             | Payload     |
| ------- | ----------------------------------- | ----------- |
| Initial | No request has started or UI reset  | None        |
| Pending | A request is in progress            | None        |
| Success | The request completed successfully  | Result      |
| Failure | The request completed with an error | Typed error |

Reuse the project's existing RemoteData type or framework result if it represents these distinctions. Otherwise, define a small local type or use a suitable library such as [abraham/remotedata](https://github.com/abraham/remotedata). A dependency is not required. For example, in TypeScript:

```ts
type RemoteData<T, E> =
  { status: 'initial' } | { status: 'pending' } | { status: 'success'; data: T } | { status: 'failure'; error: E };
```

## Apply

- Initialize to `initial`, enter `pending` when work starts, and settle to `success` or `failure`. Retrying starts a new pending operation. Normalize errors at the async boundary using the project's error handling conventions; do not turn failures into empty successes.
- Render from the state with exhaustive matching where the language supports it. Read data only from a success variant and errors only from a failure variant. Empty results are still success; initial and pending are not empty results.
- Keep independent operations separate. If requests can overlap, use the framework's cancellation or stale-response handling so an older completion cannot overwrite the current state.
- Preserve existing UX. If refreshing intentionally keeps previous data visible, represent that explicitly, for example with a `refreshing` variant carrying previous data, or reuse the framework's typed refresh model. Do not reintroduce contradictory flags.

## Verify

Run the project's type check and focused UI tests. Verify initial, pending, successful (including empty, where relevant), and failed rendering, plus retry or stale responses when the change affects them.
