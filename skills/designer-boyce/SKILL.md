---
name: designer-boyce
description: >-
  Boyce's personal design operating system for vibe coding. Use when the user explicitly mentions "Designer Boyce", "$designer-boyce", "design method", "harvest experience", "review design method", or the Chinese aliases "设计方法" and "沉淀经验"; when the user asks to apply, review, harvest, summarize, or reuse Boyce's cross-project design/vibe-coding method; or when a real website/app/UI/animation/component case is being studied and should be turned into a reusable Effect Library entry. Supports design-system-first product iteration, visual QA, real-product sync, real-case intake, and turning repeated UI fixes into reusable design contracts.
---

# Designer Boyce

Designer Boyce is Boyce's reusable design operating system for turning vibe-coded product work into portable design judgment.

## Start Here

Choose one mode from the user's request:

- **Apply**: Use Boyce's method to start, plan, or implement a new product or prototype.
- **Review**: Review an existing UI, screenshot, design-system state, or real product surface.
- **Harvest**: Turn a completed project, repeated issue, or design fix into a reusable contract.
- **Case Intake**: Study a real UI, motion, interaction, or web effect and add the reusable result to Effect Library.

Always ground in the current project before giving advice. Search for design-system pages, preview routes, real product surfaces, state sources, verification commands, and project instructions.
When a project has a design-system or preview page, treat it as the first visual QA surface before polishing production UI.

### Reference-site route

When work begins with a live reference website and asks to explain why it feels premium, transfer its narrative or motion into another brand, create a new website exploration, or adapt those mechanisms into an existing codebase, use [$reference-site-to-prototype](../reference-site-to-prototype/SKILL.md) when that companion skill is installed.

- Let `$reference-site-to-prototype` own source capture, `Analyze` / `Explore` / `Adapt` routing, mechanism confidence, brand translation, implementation choices, Tweaks, fidelity tracking, and browser acceptance.
- Let Designer Boyce continue to own project grounding, reusable design contracts, Effect Library Case Intake, and Harvest.
- Do not duplicate the reference-site workflow here. Return to Case Intake or Harvest after the prototype loop only when the user wants to promote a proven effect or design judgment into the broader operating system.

If the companion skill is unavailable, do not block the task. State that the extended workflow is optional, then continue with this compact fallback:

1. Capture the reference's desktop, mobile, scroll, and interaction evidence before proposing a solution.
2. Separate observed visual results from confirmed or inferred implementation mechanisms.
3. Map each portable mechanism to the target brand's product meaning, content, and assets.
4. Implement the smallest signature behavior first, using CSS, SVG, Canvas, or WebGL only when the experience requires it.
5. Verify the rendered result in the user's review browser, including real controls, responsive states, reduced motion, and fallbacks.

When useful, offer the full companion with this install command:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" --repo chibincode/boyce-design-skills --path skills/reference-site-to-prototype
```

## Mode Workflow

### Apply

1. Read [core-principles.md](references/core-principles.md).
2. Read [workflow-vibe-to-product.md](references/workflow-vibe-to-product.md).
3. For web apps where shadcn/ui can provide the component and token foundation, read [workflow-shadcn-theme-first-webapp.md](references/workflow-shadcn-theme-first-webapp.md).
4. If the project has a design system, treat it as the first decision surface.
5. Before adding accent colors, decide what job each color performs.
6. For default or empty states, decide whether the first surface should expose system structure or start from the user's intent.
7. Define which real product surfaces must stay in sync.
8. For real iOS app or iPhone design review, read [workflow-ios-real-device-design-review.md](references/workflow-ios-real-device-design-review.md).
9. Produce a small complete implementation slice with visual verification steps.

### Review

1. Read [core-principles.md](references/core-principles.md).
2. Load only the relevant contracts:
   - Rounded surfaces, scrolling, sticky surfaces, cards, media slots, border hygiene, and alignment QA: [contracts-surface-geometry.md](references/contracts-surface-geometry.md)
   - Loading and false-state flashes: [contracts-async-loading.md](references/contracts-async-loading.md)
   - Visibility, density, and hierarchy: [contracts-visibility-density.md](references/contracts-visibility-density.md)
   - Color purpose, accent restraint, and enterprise/tool palette discipline: [contracts-color-intent-restraint.md](references/contracts-color-intent-restraint.md)
   - Motion, feedback, and transitions: [contracts-motion-feedback.md](references/contracts-motion-feedback.md)
   - Design-system and real-product sync: [contracts-design-system-sync.md](references/contracts-design-system-sync.md)
   - Default states, command palettes, onboarding entry surfaces, and search launchers: [contracts-intent-first-default-states.md](references/contracts-intent-first-default-states.md)
3. Tie findings to visible behavior and real files.
4. Prefer design-system-first fixes, then sync the real product surfaces.

### Harvest

1. Read [project-learning-template.md](references/project-learning-template.md).
2. Extract the design judgment behind repeated fixes, not just the final CSS or code diff.
3. Promote cross-project lessons into contract files.
4. Put project-specific lessons in `project-learning-*.md`.
5. Keep `SKILL.md` light; long-lived knowledge belongs in references.

### Case Intake

1. Read [workflow-effect-library-case-intake.md](references/workflow-effect-library-case-intake.md).
2. Verify the real source, runtime, or shipped bundle before explaining the case.
3. If the case has reusable interaction value, implement or update the corresponding Effect Library entry.
4. Preserve source attribution, implementation notes, verification steps, and demo URLs.

## Seeded Project Knowledge

Learning with Image is the first seeded project learning: read [project-learning-learning-with-image.md](references/project-learning-learning-with-image.md).

Fontsy Real Component Matrix records how a design-system page moved from a static lookalike into a real-runtime review surface: read [project-learning-fontsy-real-component-matrix.md](references/project-learning-fontsy-real-component-matrix.md).

Skate Event Media records how redundant card borders, underfilled image/video media, and carousel/timeline/modal alignment problems became surface-geometry visual QA rules: read [project-learning-skate-event-media.md](references/project-learning-skate-event-media.md).

DesignFast iOS Device Review records how a designer can run a real iOS app on iPhone for UI review without becoming an iOS engineer: read [workflow-ios-real-device-design-review.md](references/workflow-ios-real-device-design-review.md).

Shadcn Theme-First Web App records the vibe-coding workflow where the designer tunes the theme foundation in shadcn/create, then the agent integrates semantic tokens and only the needed components: read [workflow-shadcn-theme-first-webapp.md](references/workflow-shadcn-theme-first-webapp.md).

Effect Library Case Intake records the rule that real UI and motion cases should become runnable, documented library entries instead of remaining only as chat notes: read [workflow-effect-library-case-intake.md](references/workflow-effect-library-case-intake.md).
