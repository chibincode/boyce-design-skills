# Contract: Motion And Feedback

Use this contract for hover states, expand/collapse, loading animation, generation states, transitions, and direct action feedback.

## Invariant

Motion must explain state change or active work. Decorative motion should not run forever.

## Common Failures

- Expand/collapse has no transition because transition is only defined on hover or active state.
- Hover-in is smooth, but hover-out snaps back.
- Decorative attention animation keeps looping after it has served its purpose.
- A button-level action is represented as a whole-block skeleton, so the feedback granularity is wrong.
- A native or third-party rendered surface flashes during motion because the host view swaps between a cached snapshot and a live view.

## Rules

- Put transitions on the base selector so entry and exit both animate.
- Specify transition properties directly; avoid `transition: all`.
- Use spinners or inline progress for direct actions such as send, verify, refresh, and test.
- Use skeletons only for structurally unknown content.
- An attention animation for an empty selection can play once when the window opens; do not loop it forever.
- Respect reduced motion.
- For motion inside hosted rendering layers such as maps, canvases, webviews, or native SDK markers, treat the host's snapshot/update lifecycle as part of the animation design. If a cached snapshot must become a live view, test that handoff on the real surface before tuning easing or duration.

## Acceptance Checks

- Hover, press, expand, and collapse all have reversible feedback.
- Loading distinguishes "content is unknown" from "an operation is in progress".
- Decorative animation stops after content loads or after the affordance has been communicated.
- Hosted-renderer transitions do not flash, blank, or jump on the first selected frame.
