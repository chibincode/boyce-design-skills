# Reference Site to Prototype Workflow

Use this workflow to turn evidence from a reference website into a target-brand experience without copying the source website's code, brand assets, or product claims. Preserve transferable mechanisms and replace their meaning, content, imagery, and visual identity.

## Contents

1. [Inputs and mode routing](#1-inputs-and-mode-routing)
2. [Phase 0: Ground the assignment](#2-phase-0-ground-the-assignment)
3. [Phase 1: Capture the reference experience](#3-phase-1-capture-the-reference-experience)
4. [Phase 2: Reconstruct the experience model](#4-phase-2-reconstruct-the-experience-model)
5. [Phase 3: Determine the implementation mechanisms](#5-phase-3-determine-the-implementation-mechanisms)
6. [Phase 4: Translate mechanisms into the target brand](#6-phase-4-translate-mechanisms-into-the-target-brand)
7. [Phase 5: Plan the prototype around signature behaviors](#7-phase-5-plan-the-prototype-around-signature-behaviors)
8. [Phase 6: Implement in experience-value order](#8-phase-6-implement-in-experience-value-order)
9. [Phase 7: Add designer-facing Tweaks](#9-phase-7-add-designer-facing-tweaks)
10. [Phase 8: Process browser comments as evidence](#10-phase-8-process-browser-comments-as-evidence)
11. [Phase 9: Validate the complete experience](#11-phase-9-validate-the-complete-experience)
12. [Phase 10: Hand off and write back](#12-phase-10-hand-off-and-write-back)
13. [Anti-patterns](#13-anti-patterns)

## 1. Inputs and mode routing

Accept three primary inputs:

- A reference URL, screenshots, video, or captured browser state.
- A target brand, target content, and product meaning.
- An optional existing codebase and its runtime constraints.

Accept supporting inputs when available:

- Target audiences and desired conversion action.
- Existing copy, media, design tokens, fonts, and product UI.
- Required breakpoints, accessibility level, performance budget, and launch constraints.
- Explicitly protected elements that must remain unchanged.

Route the request into exactly one working mode before acting:

| Mode | Use when | Mutation boundary | Required result |
| --- | --- | --- | --- |
| `Analyze` | The user asks why a site feels premium, how an effect works, or what can be learned | Remain read-only; do not scaffold, install, or edit | Evidence-backed teardown, mechanism confidence, and transferable principles |
| `Explore` | The target site does not exist and the user asks to create or try a new direction | Create an isolated exploration only after the user authorizes building | Runnable prototype, fidelity ledger, and browser validation |
| `Adapt` | A target project exists and the user asks to change or implement it | Inspect the real repository first; edit only the authorized seam | Integrated implementation, fidelity ledger, and regression-aware validation |

Infer the mode from the request when it is unambiguous. Ask only when the difference would materially change scope or cause unauthorized writes. If a conversation progresses from analysis into implementation, preserve the existing teardown and change modes explicitly rather than starting over.

Treat a reference website as a source of principles and mechanisms, not as a license to copy. Before automated capture or runtime inspection, respect the site's terms, robots/access restrictions, privacy, and intellectual-property boundaries. Do not bypass authentication or other controls, inspect private areas without explicit authorization, automate prohibited extraction, or decompile proprietary bundles. If the user requests an exact clone and provides documented authorization, route to the dedicated URL-to-code workflow instead.

## 2. Phase 0: Ground the assignment

### 2.1 Establish the target truth

For `Explore`:

- Confirm that no target site or required implementation surface exists.
- Create an isolated prototype location that does not overwrite unrelated work.
- Inventory any supplied target-brand assets, content, and constraints.

For `Adapt`:

- Inspect the repository, app entry point, package scripts, design system, routing, asset conventions, and current runtime.
- Identify user changes in the worktree and preserve them.
- Locate the narrowest implementation seam that can support the requested behavior.
- Record the current target experience before changing it.

For every mode:

- State the reference, target brand, target audience, intended outcome, and mode.
- Separate confirmed target content from temporary prototype copy.
- Record missing information as an assumption instead of inventing product facts.
- Identify any source assets, trademarks, or claims that must not be reused.

### 2.2 Start the fidelity ledger

Copy the structure from `references/fidelity-ledger-template.md` for `Explore` and `Adapt`. Use it as the source of truth throughout the task, not as a retrospective artifact.

Record:

- Reference observations and their evidence.
- Portable design principles.
- Target-brand mappings.
- Intended implementation mechanisms.
- Confidence, status, and intentional deviations.

## 3. Phase 1: Capture the reference experience

Capture behavior before interpreting appearance. Do not reduce a motion-led site to a set of screenshots.

### 3.1 Use the active browser context

- Prefer the current in-app browser when the user already has the reference or local prototype open there.
- Reuse the open tab and preserve the user's scroll position when practical.
- Refresh browser state before every interaction that depends on element identity.
- Do not silently open Chrome, Playwright, or another browser for visual validation when the in-app browser is already the active review surface.
- If the available tools cannot inspect the current in-app browser, state the limitation and ask the user to refresh or confirm the result there.

### 3.2 Capture the complete source sequence

Inspect the reference at desktop and mobile widths when available. Move through the page in small scroll increments and record:

- Initial load, entrance choreography, and first meaningful paint.
- Each section's entry, stable state, and exit.
- Sticky or pinned intervals and their scroll duration.
- Shared elements that persist, shrink, relocate, crop, recolor, or become part of the next section.
- Text reveals, media swaps, parallax layers, camera changes, and background transitions.
- Tabs, menus, carousels, buttons, hover states, focus states, and pointer-driven effects.
- Footer or closing-scene behavior.
- Mobile rearrangement, simplification, or alternate motion.
- Loading, reduced-motion, or non-WebGL fallbacks when observable.

Capture the state before and after every meaningful interaction. Treat hover-only or autoplay behavior as incomplete evidence until its state change is observed.

### 3.3 Delegate visual-system extraction

Use `design-dna` when available to extract the reference's style language, tokens, typography, composition, and named visual effects. Do not recreate its schema inside this workflow.

Add the information that a static design-system extraction cannot provide:

- Narrative order and emotional pacing.
- Cross-section object continuity.
- Scroll-to-state relationships.
- Interaction state changes.
- Likely runtime mechanisms and performance implications.

Use `references/analysis-axes.md` to keep these observations consistent.

## 4. Phase 2: Reconstruct the experience model

Turn the capture into a model of how the page behaves over time.

### 4.1 Build the narrative axis

For each chapter, record:

- The user question it answers.
- The product claim it advances.
- Its emotional role: orient, intrigue, explain, prove, reassure, or invite.
- Its density, pace, and contrast relative to the chapters around it.
- What must remain in the user's memory as the next chapter begins.

Summarize the page as a one-sentence narrative spine. If the sections can be freely reordered without weakening the experience, the reference probably relies on isolated styling rather than a strong narrative system.

### 4.2 Build the section-state map

Create a state table with one row per meaningful scroll state:

| Chapter and state | Viewport trigger | Sticky stage | Visible objects | Object transformations | Text state | Exit handoff |
| --- | --- | --- | --- | --- | --- | --- |

Use separate rows for entry, held, transition, and exit states when a section changes substantially while pinned.

### 4.3 Build the cross-section continuity map

Track every object that persists across a section boundary:

| Persistent object | Source role | Boundary transformation | Destination role | Continuity purpose | Mobile behavior |
| --- | --- | --- | --- | --- | --- |

Include media frames, product devices, vehicles, maps, route lines, typography, navigation, backgrounds, and camera spaces. Distinguish true shared-element continuity from two unrelated objects that merely look similar.

### 4.4 Identify the signature behaviors

Rank behaviors by how much identity would be lost if they were removed:

1. Behaviors that create spatial or narrative continuity.
2. Behaviors that reveal the product model.
3. Behaviors that make controls feel responsive and real.
4. Decorative motion and surface polish.

Select the smallest set that reproduces the reference's experiential logic. Do not treat every animation as equally important.

## 5. Phase 3: Determine the implementation mechanisms

Separate what the page looks like from how it is produced.

### 5.1 Use an evidence ladder

Label every mechanism claim:

- `Confirmed`: Runtime, DOM, style, network, source map, canvas, or interaction evidence directly supports it.
- `Strong inference`: Multiple observed behaviors are consistent with one mechanism, but direct runtime proof is unavailable.
- `Unknown`: A screenshot or short capture is insufficient to choose among plausible mechanisms.

State uncertainty plainly. Never present an inferred library, shader, or rendering technique as confirmed.

### 5.2 Inspect runtime evidence proportionally

When the mechanism matters to implementation, inspect:

- Publicly rendered DOM layering, sticky containers, transforms, masks, clipping, and computed styles.
- Scroll observers, timeline behavior, animation classes, and state attributes.
- SVG paths, filters, gradients, masks, and stroke animation.
- Canvas or WebGL contexts and their resize behavior.
- Video assets, frame sequences, and image sprites.
- Publicly exposed library/runtime clues only when needed to disambiguate the mechanism; do not download, decompile, or reconstruct proprietary bundles or source maps without explicit authorization and compatible site terms.
- Pointer, resize, visibility, and intersection-driven behavior.

Do not inspect or copy the source site's proprietary implementation code. Determine a mechanism class from permitted evidence and recreate the behavior independently.

### 5.3 Classify the rendering layer

Use the least complex technology that preserves the defining behavior:

| Technology | Choose it for | Do not choose it for |
| --- | --- | --- |
| CSS | Layout continuity, transforms, clipping, masks, gradients, sticky stages, modest parallax, simple glow | Dense geometry, free camera movement, or large particle fields |
| SVG | Crisp paths, maps, diagrams, line drawing, scalable labels, accessible vector states | High-volume particles or deep 3D perspective |
| Canvas 2D | Many lightweight marks, procedural texture, custom 2D trails, or frequently redrawn fields | Semantic controls or complex spatial lighting |
| WebGL / Three.js | Real-time camera, volumetric depth, geometry, lighting, fog, instancing, or continuous spatial worlds | A static scene that only needs a transform or crossfade |
| Video or frame sequence | Art-directed, deterministic cinematic motion with no meaningful real-time interaction | Effects that must respond to layout, content, pointer, or live state |
| ImageGen | Missing target-brand photography, illustration, texture, or fallback plates | Pretending a baked image is an interactive 3D scene |

Allow hybrid implementations, such as semantic HTML and CSS over a WebGL scene or SVG labels over a canvas map. Keep navigation, controls, and readable content in the DOM whenever possible.

## 6. Phase 4: Translate mechanisms into the target brand

Preserve the design method while replacing the source meaning.

### 6.1 Create the migration matrix

For every signature behavior, map:

| Reference mechanism | Reference purpose | Portable principle | Target product meaning | Target content or asset | Proposed implementation | Intentional difference |
| --- | --- | --- | --- | --- | --- | --- |

Reject mappings that preserve motion but lose product meaning. A moving object should carry the target story forward, not merely imitate the source silhouette.

### 6.2 Rewrite the narrative spine

- Preserve the reference's pacing logic only when it supports the target audience's decision process.
- Replace source claims with verified target claims.
- Change chapter order when the target product requires a different proof sequence.
- Give every repeated object a semantic role in both its origin and destination section.
- Use quiet chapters to create contrast around dense or cinematic moments.

### 6.3 Plan target-brand assets

- Reuse approved target assets when their framing and visual role are credible.
- Crop, grade, mask, or simplify assets only when the result still represents the target accurately.
- Generate new imagery when the existing media cannot support the intended composition or state sequence.
- Give ImageGen a target-brand scene brief, aspect ratio, subject placement, lighting, and transition role.
- Record provenance and generation status in the fidelity ledger.
- Never reuse source logos, protected photography, branded UI, or unverified product claims. Do not commit source screenshots or downloaded media without permission or a suitable license.

## 7. Phase 5: Plan the prototype around signature behaviors

Plan the build in experience-value order:

1. Establish the narrative spine and global scroll rhythm.
2. Prove the most important shared-element or spatial transition.
3. Prove the primary interactive product explanation.
4. Prove the closing scene or footer if it carries the page's final emotional beat.
5. Fill in supporting chapters.
6. Add surface polish and decorative motion.

Create a thin vertical slice before polishing the whole page. The slice should include the transition into a signature behavior, its held state, its interaction, and its exit into the next chapter.

For every signature behavior, define:

- Start and end states.
- Trigger and scroll interval.
- Ownership of layout versus animation.
- Shared element identity.
- Mobile and reduced-motion behavior.
- Failure and fallback state.
- Acceptance evidence.

Avoid a collection of individually impressive sections that do not share a spatial or narrative system.

## 8. Phase 6: Implement in experience-value order

### 8.1 Preserve semantic structure

- Keep headings, body copy, controls, navigation, and links in semantic HTML.
- Use canvas or WebGL as a visual layer, not as a replacement for essential content or interaction.
- Make every control that appears selectable, expandable, draggable, or switchable update real state.
- Support keyboard focus and clear state indication for interactive controls.

### 8.2 Build cross-section continuity explicitly

- Give a persistent element one visual identity across its states.
- Drive its scale, crop, position, depth, and context from a shared progress model.
- Keep surrounding geometry and lighting consistent enough that the transition feels spatially motivated.
- Use deliberate handoff points rather than unrelated fade-outs and fade-ins.
- Define a simpler but coherent mobile transition instead of merely disabling everything.

### 8.3 Engineer live visual scenes honestly

For WebGL or canvas scenes:

- Base highlights and glows on visible geometry, emitters, paths, signals, or environmental structure.
- Use fog, depth falloff, and bloom to reinforce form, not hide unclear composition.
- Keep particles sparse, hierarchical, and responsive to depth; avoid evenly distributed star fields unless the concept is space.
- Cap device pixel ratio and pause or reduce offscreen work.
- Resize with the container and clean up render loops, listeners, materials, and GPU resources.
- Provide a stable fallback when WebGL is unavailable or the context is lost.
- Respect `prefers-reduced-motion` with a legible static or low-motion state.

For maps and route systems:

- Preserve geographic or network legibility before adding atmosphere.
- Separate the base surface, structural boundaries, route glow, labels, and moving signal into distinct visual layers.
- Use a restrained number of motion cues so the primary route remains readable.

### 8.4 Keep iteration safe

- Work around unrelated user changes.
- Validate after each signature behavior before expanding the page.
- Prefer incremental, reversible changes.
- Keep temporary exploration code isolated from production paths until the direction is accepted.
- Report meaningful progress at least once per minute during long implementation work.

## 9. Phase 7: Add designer-facing Tweaks

Expose a small set of high-impact variables when comparison will improve judgment. Prefer controls that change a perceptual decision rather than implementation minutiae.

Useful Tweaks include:

- Display-type scale and line-height.
- Section dwell time or scroll length.
- Scene or footer variant.
- Camera depth, fog, glow, bloom, and light intensity.
- Particle or route density.
- Media crop, object scale, and shared-element timing.
- Motion intensity and reduced-motion preview.

Requirements:

- Give every control a clear label, safe range, and reset value.
- Keep defaults aligned with the currently recommended direction.
- Make variant switching deterministic and visually comparable.
- Avoid exposing dozens of low-level values that obscure the design decision.
- Remove or hide experimental controls before production unless they remain useful as product configuration.

## 10. Phase 8: Process browser comments as evidence

Treat every browser annotation as an observation to diagnose, not as a line-edit command.

Record each item in this format:

| Field | Content |
| --- | --- |
| Experience symptom | What feels ordinary, unclear, noisy, fake, broken, or off-brand |
| Evidence | Screenshot, selected region, viewport, state, interaction, or reproduction step |
| Cause hypothesis | The likely hierarchy, composition, mechanism, content, or implementation cause |
| Modification decision | The smallest change or experiment that tests the hypothesis |
| Verification status | Pending, improved, rejected, accepted, or needs another viewport |

Then:

1. Reproduce the exact viewport and state.
2. Distinguish the visual symptom from its likely mechanism.
3. Change one dominant cause at a time when practical.
4. Refresh the affected state and compare it against the comment evidence.
5. Update the fidelity ledger and mark the comment status.
6. Preserve accepted decisions across subsequent sections and variants.

When feedback says a section feels “ordinary,” inspect continuity, product meaning, interaction truth, spatial hierarchy, and chapter rhythm before adding more decoration.

## 11. Phase 9: Validate the complete experience

Do not treat a successful build, local HTTP response, or isolated component render as visual acceptance.

### 11.1 Validate in the review browser

- Use the user's current in-app browser for final visual verification when it is open.
- Perform a full page reload before final inspection, especially after WebGL, lazy-loading, HMR, shader, or scene-lifecycle changes.
- Re-enter each signature state from a clean load.
- Inspect both desktop and mobile viewports.
- Verify every visible control, including tabs, menus, variant switches, and Tweaks.
- Check the browser console for runtime, asset, hydration, and WebGL errors.
- Confirm deep links or section anchors when the page exposes them.

### 11.2 Validate motion and continuity

- Scroll slowly through entry, held, and exit states.
- Confirm shared elements remain visually continuous across section boundaries.
- Check that scroll progress cannot leave objects in impossible intermediate states.
- Test fast scrolling, reverse scrolling, resize, and tab visibility changes.
- Confirm animation hierarchy remains calm enough for content to be understood.
- Verify that motion communicates product meaning rather than competing with it.

### 11.3 Validate responsive behavior

- Check type wrapping, safe areas, media crops, navigation, and control reachability.
- Confirm sticky heights and scroll distances make sense on short screens.
- Verify that cinematic scenes simplify coherently on smaller or lower-power devices.
- Ensure touch interaction does not depend on hover.

### 11.4 Validate performance, accessibility, and fallback

- Test reduced motion and ensure essential content remains complete.
- Navigate interactive controls with a keyboard and inspect focus visibility.
- Confirm readable contrast and content order outside the visual layer.
- Pause or reduce offscreen canvas and WebGL work.
- Confirm a capped DPR and stable resize behavior for live scenes.
- Simulate or inspect WebGL failure and context-loss fallback when the scene is central to the experience.
- Verify that generated or decorative media has appropriate text alternatives or is hidden from assistive technology.

### 11.5 Close the fidelity ledger

For every planned behavior, record one of:

- `Verified`: Observed in the target browser and viewport.
- `Intentional deviation`: Changed to fit the target brand, content, accessibility, or performance.
- `Deferred`: Not completed, with a concrete reason and impact.
- `Rejected`: Tested and found not to improve the target experience.

Attach concise evidence for signature behaviors and unresolved risks.

## 12. Phase 10: Hand off and write back

For `Analyze`, deliver:

- The narrative, spatial, motion, visual, interaction, technical, and performance teardown.
- Confirmed mechanisms, strong inferences, and unknowns.
- Transferable principles and target-brand implications.
- The highest-value signature behaviors to explore next.

For `Explore` and `Adapt`, deliver:

- A runnable prototype or integrated implementation.
- The local URL or exact run command when applicable.
- The completed fidelity ledger.
- Browser validation results by viewport and interaction.
- Intentional deviations, fallback behavior, and remaining risks.
- A concise change summary with exact files for an existing repository.

Write durable decisions to the correct layer:

- Add only project-specific constraints and accepted implementation decisions to the target project's rules or `AGENTS.md`.
- Keep general methodology out of project rules.
- Add reusable lessons to this Skill's references only when the user explicitly asks to maintain or improve the Skill.
- Preserve the case study as an example, not as a mandatory aesthetic for future brands.

## 13. Anti-patterns

Avoid these failure modes:

- Scaffolding a prototype before observing the accessible reference experience.
- Guessing a technical mechanism from a screenshot without confidence labels.
- Copying source code, logos, brand assets, proprietary copy, or product claims.
- Reproducing the source composition while merely swapping the logo and text.
- Building ordinary full-bleed image sections after identifying continuity as the reference's defining quality.
- Prioritizing generic sections before proving the shared-element, product-interaction, or closing-scene signature.
- Using a static image plus small transforms while describing the result as live 3D.
- Choosing WebGL for status rather than because the behavior requires real-time depth, geometry, or camera movement.
- Adding detached glow blobs, evenly scattered stars, or high-density particles without a structural source and visual hierarchy.
- Making tabs, accordions, toggles, or cards look interactive without real state changes.
- Letting a generated image replace target product meaning or credible source material.
- Hiding unclear composition beneath bloom, fog, overlays, or darkness.
- Exposing too many Tweaks for the designer to compare meaningfully.
- Treating browser comments as subjective noise instead of traceable evidence.
- Relying on HMR state for final WebGL validation.
- Declaring completion after build success without inspecting the rendered experience in the review browser.
- Updating project rules with generic methodology or silently changing the global Skill during ordinary project work.
