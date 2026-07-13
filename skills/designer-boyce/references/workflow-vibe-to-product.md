# Workflow: Vibe To Product

Use this workflow when turning a vibe-coded idea into a durable, maintainable product surface that can produce reusable design learning.

## 1. Ground In Project Facts

- Read project instructions and the current UI architecture.
- Find preview pages, design-system pages, real product entrypoints, and verification commands.
- Locate where state, styling, and rendering logic actually live.

## 2. Prototype In Context

- Make the first screen a usable experience, not a landing page, unless the product truly needs one.
- Keep prototype controls and states close to the real user workflow.
- Use the target surface's real width, height, and constraints.

## 3. Establish A Design-System Surface

- Create or extend a design-system page that covers tokens, components, and representative states.
- Product states should be previewable: default, selected, loading, error, empty, result, settings, history, and overlays.
- Keep examples structurally close to production UI.

## 4. Polish Through Visual QA

- Use screenshots and browser evidence to locate issues.
- Fix hierarchy, geometry, transitions, loading truth, and state authenticity before expanding scope.
- Turn recurring problems into contracts.

## 5. Sync Real Product Surfaces

- Sync approved design-system decisions into real product surfaces.
- Check every matching entrypoint: inline drawer, side panel, preview, settings, overlay, mobile, and desktop variants.
- Do not hand-write a simplified mock that drifts further from production.

## 6. Harvest

- Summarize the design judgment, not just the code diff.
- Put project-specific learning in a project-learning reference.
- Put cross-project invariants in contract references.
