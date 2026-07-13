# Contract: Design-System Sync

Use this contract when a project has both a design-system or preview page and real product UI.

## Invariant

The design-system page is the decision surface, not a separate fake product. Approved states must sync back to real product surfaces.
For serious UI work, first establish or identify a design-system, preview, or component-matrix page where tokens, component states, and product flows can be reviewed before production polishing.

## Common Failures

- Design-system examples look polished but use a different structure than production.
- A hand-written lookalike component matrix is visually close but drifts from production markup, state, labels, and interaction.
- Preview, inline UI, and side panel diverge after one style change.
- Production has a state that the state switcher cannot preview.
- The product is changed first and the design system is patched later, so the design system loses its decision role.
- Design-system shell selectors make a component look correct only in the review page; production lacks those selectors and drifts.
- Screenshots look aligned, but computed CSS differs because selector specificity, inheritance, or theme variables differ.

## Rules

- Make visual decisions in design-system states before syncing real surfaces.
- If a project lacks a design-system or preview page, create or identify one before deep UI polishing unless the task is a tiny one-off fix.
- Keep examples as close as possible to production markup and state logic.
- Do not hand-write lookalike component matrices that drift from production unless they are clearly marked as concept exploration.
- Do not let design-system wrapper selectors, such as broad `strong`, `button`, or page-shell rules, create component styling that production does not share. Durable component styling must live on explicit component selectors.
- For real UI polishing, prefer `review shell + isolated real-runtime frame`: the parent page owns the matrix, language, theme, and density controls; the component itself is rendered by the real product script or component.
- Multilingual state must initialize through real runtime storage/state. Do not let the parent page directly rewrite static copy inside an iframe.
- When real components are interactive, preview states must be recoverable. Provide at least per-scenario Reset; closeable overlays, drawers, and settings should auto-restore or have a clear reload entry.
- Stagger multiple real-runtime iframe loads so concurrent initialization does not crash the preview.
- Representative states should cover empty, selected, loading, error, pending, result, settings, history, and overlays.
- After direction is approved, sync token, spacing, motion, and state behavior into all real surfaces.
- For shadcn-based web apps, treat extracted design-system assets as upstream evidence and the shadcn theme as downstream implementation synthesis. The theme builder maps the design language into semantic tokens; it does not replace the need to inspect the real product or review the integrated app.
- For drift-prone surfaces, add automated parity checks for critical selectors, tokens, and states so future UI changes fail fast when design-system and production CSS diverge.
- Verify at least the design system and one real product surface.

## Acceptance Checks

- The state switcher can preview the behavior being discussed.
- Design-system component DOM, state, copy, and interaction come from real product runtime, or are clearly marked as concept exploration.
- Language switching exposes copy leaks: English mode should not show accidental non-English toast or state copy.
- If the user closes an overlay, drawer, or settings page during review, the state can auto-restore or reset in the current card.
- The iframe matrix has no horizontal overflow on desktop or narrow screens and has no console error/warn.
- The real product and design system use the same visual language and layout logic.
- If shadcn is used, the preset, CSS variables, or theme screenshot is captured and mapped to the app's semantic tokens.
- Critical component styles come from explicit shared selectors or checked parity rules, not accidental design-system wrapper overrides.
- The verification command includes any available parity check when known drift-prone surfaces exist.
- A future agent can find the design decision in the design system before editing production.
