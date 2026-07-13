# Contract: Async Loading

Use this contract when data is unknown at first render: account, credits, settings, selection, history, provider state, remote records, or permissions.

## Invariant

Unknown data must not render as a false final state. Render skeletons or explicit loading states until the data has resolved or intentionally fallen back.

## Common Failures

- Settings briefly show `Guest`, then switch to the real account.
- Credits briefly show `not configured`, then switch to the real credit balance.
- Theme or skin flashes a default color before the real color loads.
- History or selection shows an empty state even though it is only still loading.

## Rules

- Every async region needs an explicit loaded state.
- Unknown regions initialize as loading, not as empty states.
- Use skeletons for structurally unknown content.
- Use button spinners or inline progress for direct actions such as send, verify, refresh, and test.
- Skeleton tint should use the current skin/theme token.
- Disable shimmer under `prefers-reduced-motion: reduce`.

## Acceptance Checks

- The first visible frame is either a skeleton or correct real content.
- The UI does not flash the wrong account, empty state, configuration, or theme.
- Skeleton dimensions are close to the final layout and avoid layout shift.
- Failure fallback is a real final state and is not confused with loading.
