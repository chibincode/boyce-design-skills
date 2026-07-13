# Contract: Intent-First Default States

Use this contract for command palettes, global search, empty panels, launchers, onboarding starts, and AI-assisted creation/search surfaces.

## Invariant

A default state should start from the user's likely intent, not from the system's internal structure.

The first screen should answer: "What can I do next?" before it asks the user to understand filters, taxonomy, settings, or implementation categories.

## Common Failures

- A command palette opens with every filter/category exposed, making the user learn the system before acting.
- An AI search surface hides the natural-language entry behind an empty/result-not-found state.
- A default panel shows configuration controls instead of helping the user begin.
- Popular filters become the main experience even when the product's real strength is intent-to-result translation.

## Rules

- Start from the user's mental state at the moment they open the surface.
- If the user likely has a vague idea, expose prompts/examples before taxonomy.
- Use system structure as a secondary accelerator, not the primary default.
- Remove duplicated AI CTAs if the footer or primary action already provides the same path.
- Preserve the product's distinctive capability in the default state; do not copy generic command-palette patterns blindly.

## Acceptance Checks

- A new user can start without understanding the product's classification system.
- The default state demonstrates the product's core capability in one glance.
- Examples are specific enough to teach input shape, but short enough to scan.
- Secondary filters help refinement without overpowering the main intent path.
- Empty/default states feel like a product entry point, not a waiting room.

## Example

For UIBook Command+K, `Start with an idea` should be the default panel's main section because UIBook's core flow is:

design intent -> AI interpretation -> structured filters -> curated UI inspiration

`Popular filters` can remain as a helper, but it should not be the first subject of the panel.
