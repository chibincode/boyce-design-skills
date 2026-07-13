# Effect Library Case Intake

Use this workflow when a real website, app, animation, component, interaction, or visual case is studied and the learning should become reusable.

## Target Library

- Product name: Effect Library / Effect Atlas.
- Resolve the current Effect Library repository from the user's project context; do not assume a user-specific absolute path.
- Do not call the library `21st` unless the user explicitly asks for that brand context.

## Principle

Do not leave a real case only as chat notes. After the mechanism is understood, turn the reusable part into a runnable Effect Library entry when it has product, motion, interaction, layout, shader, navigation, or component value.

## Intake Workflow

1. Verify from the real artifact first.
   - Inspect the live page, exported bundle, source files, DOM, CSS, canvas, network, or runtime behavior.
   - Use visual observation as evidence, but do not infer the implementation from visuals alone when source/runtime inspection is possible.
   - Record the source URL or file path and any uncertainty.
2. Extract the reusable mechanism.
   - Capture the visual behavior, interaction rules, motion timing, input handling, layout constraints, rendering stack, and fallback behavior.
   - Separate source-specific assets/branding from reusable component logic.
3. Decide the library shape.
   - Prefer a runnable demo when the effect teaches interaction or motion.
   - Prefer a documentation-only entry only when implementation is blocked or the case is not reusable enough.
   - Use generated or local placeholder assets when the original assets are copyrighted, hotlinked, unavailable, or not essential.
4. Implement inside Effect Library.
   - Add demo code under `src/components/demos/`.
   - Register metadata in `src/data/effects.ts`, including source attribution and implementation notes.
   - Wire the demo route in `src/components/demo-stage.tsx`.
   - Add styles in `src/app/globals.css` only when local component styles are not a better fit.
   - Add static preview assets under `public/` when the library grid should avoid running a heavy live preview.
5. Validate as product UI.
   - Run `npm run build` and `npm run typecheck`.
   - Start or reuse the local dev server and provide the homepage, detail page, and live demo URL.
   - Visually check desktop and mobile. For canvas/WebGL effects, verify the canvas is nonblank, framed correctly, and still interactive.
   - Check for text overlap, horizontal overflow, broken controls, and misleading empty states.
6. Report the harvest.
   - Summarize what was learned from the real case.
   - List the files changed and the verification commands.
   - Mention any source gaps, asset substitutions, or behavior that is inspired-by rather than directly reproduced.

## Entry Quality Bar

- The first screen should show the effect itself, not a marketing explanation.
- Interaction controls must be real, not decorative.
- Motion should degrade safely for reduced motion or constrained devices when practical.
- The entry should be reusable by a designer or engineer without re-reading the original chat.
- The implementation should respect the current Effect Library naming, layout, and component patterns.
