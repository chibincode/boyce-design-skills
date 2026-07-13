# Contract: Meaningful Visibility And Density

Use this contract for helper labels, counters, metadata, utility actions, dense cards, and empty states.

## Invariant

Only show information when it helps the user's current decision. Hide helper metadata in empty or low-information states unless it communicates an exception.

## Common Failures

- An empty selection shows `0/2800`, adding noise before the user has done anything.
- A narrow drawer shows too many helper labels and squeezes the main task.
- Repeated card actions use text buttons and crowd the card.
- Empty states carry too much visual weight and distract from the primary action.

## Rules

- Hide counters and metadata when there is no subject content.
- Reveal helper information when content exists, values are changing, or limits are exceeded.
- Use exception styling for invalid or over-limit states.
- Use icon-only controls for repeated card actions, with accessible labels and tooltips.
- Keep utility information below the hierarchy of primary task copy.

## Acceptance Checks

- Empty states stay calm and point toward the primary action.
- Selected or content-filled states show necessary constraints.
- Over-limit states are visible without extra explanation.
- Narrow surfaces are not crowded by secondary information.
