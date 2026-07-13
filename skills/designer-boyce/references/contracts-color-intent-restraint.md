# Contract: Color Intent And Restraint

Use this contract for product tools, enterprise software, pricing pages, dashboards, admin surfaces, filters, icons, CTAs, and data-heavy interfaces.

## Invariant

Color must carry intent. It is not a default way to make an interface feel richer.

In tools, enterprise products, and productivity surfaces, color should be restrained because users need to scan, judge, and act. Multi-color UI is appropriate only when color has a clear semantic, content, or atmospheric role.

## Color Roles

- Brand color: use for primary actions, active state, the product's signature capability, or a controlled accent system.
- Semantic color: use for success, warning, error, risk, permission, or status.
- Content color: use when color is the data itself, such as swatches, chart series, or color filters.
- Atmosphere color: use when the product's positioning genuinely needs mood, play, youth, entertainment, children, games, or a cute consumer tone.

## Common Failures

- Category icons use different colors even though the colors do not encode meaning.
- Brand color is used on every important number, making the page loud instead of clear.
- A tool or enterprise surface uses playful multi-color accents that compete with the user's task.
- Decorative color makes users wonder whether a value, icon, or category has hidden semantic meaning.

## Rules

- In utility and enterprise UI, default to neutral structure and one controlled accent.
- Use typography, spacing, weight, and hierarchy before reaching for brand color.
- Reserve brand color for primary action, active state, or the product's defining capability.
- Only use multiple accent colors when they map to real semantic/content differences or the product intentionally needs a playful atmosphere.
- If color does not change the user's interpretation or next action, remove it or make it neutral.

## Acceptance Checks

- A user can tell which color is brand/action, which is semantic, and which is content data.
- Neutral black or foreground text can carry the most important monetary or metric value without losing emphasis.
- Decorative icons do not introduce false meaning.
- The product feels calm enough for repeated work.
- Any multi-color treatment has a named reason beyond visual variety.

## Example

On an Upgrade pricing calculator, it is tempting to make the final largest amount use the brand color because it is the most important number.

The better version may be neutral black with stronger size and weight. The amount still reads as the highest-priority element, while the page feels calmer, more stable, and more trustworthy. In this case, typography carries emphasis better than color.
