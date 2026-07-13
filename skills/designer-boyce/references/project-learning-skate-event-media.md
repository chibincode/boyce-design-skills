# Project Learning: Skate Event Media

## Project

- Name: Skate
- Repository: Local Skate project; user-specific filesystem path intentionally omitted.
- Product surface: Event timeline cards, media carousel, event create/edit modal, lightbox, and member cards.
- Audience: A small team using Skate to record skateboarding practice, member progress, and unlock events.
- Why it matters to Boyce's design method: This repair exposed common vibe-coded UI failures: meaningless border residue, media slots without stable owners, and absolute/responsive layout drift. These were not isolated CSS bugs; they were gaps in surface-geometry QA.

## Workflow Pattern

- Starting state: After event media was added, cards had redundant borders, image/video thumbnails did not fill their slots, and timeline/modal areas showed local misalignment or visual drift.
- Design-system or preview surface: The project had no separate design-system page; the real product page and browser visual checks were the decision surface.
- Real product surfaces: `EventTimeline`, `EventModal`, and event card, carousel, lightbox, modal, and card styles in global `styles.css`.
- Verification method: Inspect card edges, media fill, carousel controls, and modal alignment in the real page; confirm in source that border, `object-fit`, `aspect-ratio`, and positioning all belong to the same surface.

## Decisions That Should Travel

### Border hygiene is a visual contract

- Decision: If a card or button does not need a visible border, do not keep a transparent border layer. If hierarchy is needed, use an explicit border, shadow, background contrast, or state token.
- Visual symptom: Card edges look dirty, thick, or repeated; code declares `border` and then cancels it with `border-color: transparent`.
- Source cause: A component reuses a general card/button style without removing an unneeded border placeholder.
- Reusable contract: [contracts-surface-geometry.md](contracts-surface-geometry.md)
- Acceptance check: One surface has one border owner; transparent borders must have a layout or state purpose, otherwise remove them.

### Media slots own crop and fill

- Decision: Images and videos are not free content blocks. They must enter a stable media slot; the slot defines size, aspect ratio, radius, and clipping, and the media fills the slot.
- Visual symptom: Thumbnails do not fill cards, image/video content leaves gaps, rounded clipping is dirty, or carousel slide dimensions drift with content.
- Source cause: The container lacks stable `aspect-ratio`, height, or overflow, and media elements do not share consistent `width: 100%`, `height: 100%`, and `object-fit`.
- Reusable contract: [contracts-surface-geometry.md](contracts-surface-geometry.md)
- Acceptance check: Card thumbnails default to `cover` fill; only lightboxes or original-content inspection views use `contain`.

### Alignment must be anchored, not guessed

- Decision: Carousel buttons, count badges, timeline rails/dots, modal content, and action bars must position against explicit containers and axes.
- Visual symptom: Buttons feel unstable at the edges, timeline dots/lines drift from card bodies, modal content crowds or overlaps on narrow screens, or fixed/sticky elements cover content.
- Source cause: Absolutely positioned elements lack the correct containing block, or local visual fixes depend on magic offsets/margins.
- Reusable contract: [contracts-surface-geometry.md](contracts-surface-geometry.md)
- Acceptance check: On desktop and narrow screens, every floating or absolutely positioned element can explain what it aligns to, and there is no covering, drift, or overlap.

## Project-Specific Notes

- Keep: The event-card timeline structure, media carousel, and lightbox real product path as references for future media-heavy card checks.
- Avoid: Do not only fix a single image's `object-fit`; inspect the slot, radius, overflow, carousel track, and control ownership together.
- Recheck next time: When adding media types, changing card density, changing modal width, or editing mobile styles, rerun the border/media/alignment visual QA checks.

## Candidate Contract Updates

- Existing contract to update: [contracts-surface-geometry.md](contracts-surface-geometry.md)
- New contract to create: None; this strengthens the Surface Geometry contract.
- Evidence: Skate event media repairs repeatedly surfaced redundant card borders, underfilled image/video media, and carousel/timeline/modal misalignment. All traced back to unclear surface ownership, media slot ownership, and alignment anchors.
