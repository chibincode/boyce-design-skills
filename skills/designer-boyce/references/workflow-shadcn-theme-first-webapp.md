# Workflow: Shadcn Theme-First Web App

Use this workflow when building or refining a web app where shadcn/ui can provide the component and token foundation.

## Core Judgment

For vibe-coded web apps, a fast and durable path is:

1. Ground the intended product and visual language.
2. Use shadcn/create or an equivalent theme builder to shape the base theme.
3. Export the preset, CSS variables, or theme screenshot.
4. Let the agent integrate the theme and only the needed components.
5. Verify the result through the real app and a design-system or preview surface.

This is useful because the designer keeps control of the visual substrate, while the agent handles dependency setup, token mapping, component installation, migration, and responsive QA.

## Relationship To Design-System Extraction

Design-system extraction and shadcn theme-first are not competing workflows.

- **Design-system extraction is upstream evidence.** It reads an existing product, Figma file, Framer file, Storybook, screenshot set, or token source to understand the real brand language, typography, spacing, component states, and interaction patterns.
- **Shadcn theme-first is downstream implementation synthesis.** It maps that language into semantic web-app tokens such as `background`, `foreground`, `primary`, `border`, `radius`, `card`, `muted`, and component variants.
- If an existing product or brand system exists, extract first, then use the extracted language to tune shadcn/create.
- If the project is greenfield, use shadcn/create to establish the first coherent visual baseline, then create a design-system or preview surface so later decisions have a review home.
- If a mature existing design system already provides production components and tokens, do not force shadcn. Use shadcn only where it complements the system.

## Required Inputs

Accept any of these as the design source:

- A shadcn/create preset code or exported config.
- CSS variables for shadcn theme tokens.
- A screenshot of the tuned shadcn theme.
- Extracted product tokens, screenshots, Figma/Framer/Storybook references, or an agent-readable design-system spec.
- A short note describing what the theme should feel like and what it must avoid.

## Workflow

1. **Ground the project.** Read project instructions, current UI architecture, styling entrypoints, Tailwind version, route structure, and existing design-system or preview pages.
2. **Choose source order.**
   - Existing brand/product: extract design system first, then tune shadcn.
   - Greenfield prototype: tune shadcn first, then establish the preview/design-system surface.
3. **Capture the theme handoff.** Preserve the preset code, CSS variables, screenshot, and a short token intent note. The intent note should state what each accent color does.
4. **Initialize carefully.** Use the project's package runner and shadcn CLI. Do not overwrite local theme CSS or existing component files without inspecting the diff.
5. **Install the minimum component set.** Start with only the components that directly replace current interface needs: `button`, `input`, `select`, `badge`, `card`, `tooltip`, `sheet`, `dialog`, `scroll-area`, or `separator`.
6. **Map tokens semantically.** Prefer `bg-background`, `text-foreground`, `border-border`, `bg-card`, `text-muted-foreground`, `bg-primary`, and `text-primary-foreground` over raw color utilities.
7. **Keep product-specific layout custom.** Shadcn supplies primitives and token discipline; the product still owns information architecture, density, preview frames, media treatment, and interaction behavior.
8. **Create or update the review surface.** A design-system, component matrix, or preview page should show the theme, common controls, cards, empty states, details, mobile layout, and any real iframe/demo surfaces.
9. **Sync real surfaces.** Apply approved token and component decisions back to the real app routes, not only the review page.
10. **Verify visually.** Capture desktop and mobile states, test keyboard access for controls, inspect console errors, and use the current Codex in-app browser when the user already has the local page open.

## Next.js Local Verification Safety

When a user is reviewing a local Next.js app in the browser, treat the dev server and `.next` cache as part of the product review surface. Avoid mixing production builds and a live dev server in the same `.next` directory during visual QA.

- Before running `next build`, check whether a dev server is listening on the same port.
- If a production build is needed while the user has the local page open, stop the dev server first, run the build, then clear `.next` and restart `next dev`.
- Do not run `npm run typecheck` and `npm run build` in parallel when `tsconfig.json` includes `.next/types/**/*.ts`; the build can rewrite `.next/types` while TypeScript is reading it.
- After shadcn component or dependency changes, restart the dev server if the browser shows React Server Component manifest errors, missing vendor chunks, or stale module errors.
- A successful `next build` is not enough for UX signoff. Reopen or refresh the real local app after restarting `next dev`, then confirm the HTTP route returns `200` and the visible UI reflects the component migration.

## Guardrails

- Do not treat the shadcn theme as the product design by itself. It is the foundation, not the full experience.
- Do not install every shadcn component upfront.
- Do not erase bespoke visual effects, canvases, demos, or product-specific interaction logic while migrating controls.
- Do not let the app become a generic SaaS dashboard if the product's purpose requires a different density, tone, or flow.
- Do not use a theme builder screenshot as final proof. The integrated app must still pass visual QA.
- Do not claim shadcn has been meaningfully adopted just because `components.json` exists or a preset was applied. Confirm representative components are actually rendered in the app, for example through `data-slot="button"`, `data-slot="input"`, `data-slot="select-trigger"`, `data-slot="card"`, or `data-slot="badge"`.

## Acceptance Checks

- The app has a clear theme source: preset code, CSS variables, screenshot, or extracted design-system spec.
- The theme tokens are mapped into the actual CSS entrypoint and shadcn config.
- Only needed shadcn components are installed and used.
- Existing product-specific surfaces still work after migration.
- A preview or design-system surface exposes the theme and representative states.
- Desktop and mobile screenshots show no overflow, mismatched token use, or generic placeholder UI.
- The local dev server has been restarted after any production build or dependency rewrite, and the reviewed route returns `200` before asking the designer to refresh.
