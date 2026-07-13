# Project Learning: Learning With Image

## Project

- Name: Learning with Image
- Product surface: An in-page right drawer that turns selected text into a visual and explanation; side panel/settings act as fallback surfaces.
- Design-system surface: `public/design-system.html`
- Preview surface: `public/preview.html`
- Real product surfaces: Inline drawer in `entrypoints/content.ts`, `entrypoints/sidepanel`, and background/provider flow when needed.

## Workflow Pattern

Learning with Image established a reusable Boyce workflow:

1. Prototype the real product experience first: select text, receive a visual and explanation.
2. Establish a design-system page for tokens, components, and real product states.
3. Polish details with browser screenshots and comments.
4. Sync approved design into the inline drawer, side panel, and preview.
5. Add parity checks for drift-prone UI details when design-system and production styles can diverge.
6. Harvest repeated issues into reusable contracts.

## Decisions That Should Travel

### Design-system-first product sync

- Visual symptom: It is easy to confirm visual direction in the design system, while production can still drift.
- Decision: Design-system examples must stay structurally consistent with real product UI.
- Contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)

### Design-system page as review surface

- Visual symptom: `public/design-system.html` can show the approved direction while the live drawer still differs in size, color, or structure.
- Source cause: The design-system page is both a decision surface and a separate DOM/CSS environment; broad wrapper selectors can hide production drift.
- Decision: Treat `public/design-system.html` as Boyce's first review surface for tokens, component states, and product decisions, then verify the same decision in a real product surface.
- Contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)

### Automated parity for drift-prone settings UI

- Visual symptom: The Settings credit number matched the design system in size only because `.drawer-demo strong` overrode it; production still used the theme color and larger component rule.
- Source cause: Real sidepanel/drawer CSS and design-system CSS differed through selector specificity and inherited wrapper styles.
- Decision: Critical Settings and credits selectors should have explicit component rules and an automated parity check.
- Verification: `npm run verify` now includes `npm run verify:ui-parity`, which checks key selectors across `entrypoints/sidepanel/styles.css` and `public/design-system.html`.
- Contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)

### Sticky rounded scroll surfaces

- Visual symptom: The sticky header first leaves a top gap; removing the gap then reveals square corners.
- Source cause: Scroll container padding and header background geometry are owned by different layers.
- Decision: Remove top padding from the scroll container; let the sticky header own top padding, span to the edge, and match the top radii.
- Contract: [contracts-surface-geometry.md](contracts-surface-geometry.md)

### Skeletons before account/settings truth

- Visual symptom: Settings can briefly show `Guest`, the wrong skin, or not-configured credits.
- Decision: Unknown async regions render skeletons first, then real state after data resolves.
- Contract: [contracts-async-loading.md](contracts-async-loading.md)

### Meaningful helper metadata

- Visual symptom: An empty selection shows `0/2800` near a section label, creating noise.
- Decision: Hide counters in empty states; reveal them when content exists or an exception matters.
- Contract: [contracts-visibility-density.md](contracts-visibility-density.md)

### Motion with a job

- Visual symptom: Expand/collapse has no transition, or attention animation runs too long.
- Decision: Transitions must be reversible; decorative attention animation should play once unless it represents active work.
- Contract: [contracts-motion-feedback.md](contracts-motion-feedback.md)

## Recheck Next Time

- Does the project already have a design-system page? If not, should one be created first?
- Are preview states structurally close to production?
- Are critical UI decisions enforced by explicit component selectors rather than broad design-system wrapper selectors?
- Does `npm run verify` include parity checks for known drift-prone selectors or states?
- Is loading represented by truthful skeletons or by false defaults?
- Does the correct element own sticky/scroll surface geometry?
- Is this fix project-specific, or should it become a Designer Boyce contract?
