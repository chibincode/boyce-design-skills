# Reference-Site Analysis Axes

Use this worksheet to explain how a reference experience works before deciding what to transfer. Record observable evidence separately from interpretation. Do not infer implementation technology from a still image alone.

## Contents

- [Evidence and confidence](#evidence-and-confidence)
- [Seven analysis axes](#1-narrative-axis)
- [Section-state table](#section-state-table)
- [Cross-section-continuity table](#cross-section-continuity-table)
- [Transferable-mechanism matrix](#transferable-mechanism-matrix)
- [Target-adaptation matrix](#target-adaptation-matrix)
- [Critical diagnostic questions](#critical-diagnostic-questions)

## Evidence and confidence

Give every observation both fields:

- **Evidence:** the viewport, scroll range, interaction, DOM/runtime clue, asset, or measurement that supports the observation.
- **Mechanism confidence:** `Confirmed`, `Strong inference`, `Weak inference`, or `Unknown`.

Use `Confirmed` only when runtime or source evidence identifies the mechanism. State what would resolve an `Unknown` rather than filling the gap with a guess.

### Observation record

```md
Observation:
Axis:
Section / state:
Evidence:
Mechanism confidence:
Likely mechanism:
Experience effect:
Portable principle:
Brand-specific detail:
Open question / next check:
```

## 1. Narrative axis

Trace the page as a sequence of chapters, not a collection of sections.

- Identify the opening promise, proof, explanation, human consequence, conversion beat, and closing image.
- Mark the emotional curve: curiosity, tension, clarity, confidence, relief, or invitation.
- Note changes in information density, reading pace, silence, and calls to action.
- Record light/dark, open/dense, abstract/concrete, and product/human alternation.
- Explain what the user should understand or feel before advancing to the next chapter.
- Check whether copy, motion, and imagery reveal one idea at a time or compete for attention.

## 2. Spatial-continuity axis

Map how the page maintains a coherent world across section boundaries.

- Identify sticky stages, pinned canvases, camera moves, masks, portals, and persistent backgrounds.
- Track media, type, UI, and spatial objects that survive a section transition.
- Record each shared element's source state, transition path, destination state, and semantic role.
- Distinguish one continuous object from two visually similar objects swapped at a boundary.
- Note camera position, scale, depth, crop, z-order, and coordinate-system changes.
- Flag discontinuities that are intentional chapter cuts versus accidental visual resets.

## 3. Motion axis

Describe motion as choreography with hierarchy.

- Record the trigger: load, scroll progress, viewport entry, hover, click, drag, time, or data.
- Record whether progress is scrubbed, stepped, spring-based, or time-based.
- Estimate duration, delay, easing, stagger, velocity, direction, and interruption behavior.
- Separate primary narrative motion from secondary feedback and ambient motion.
- Identify what remains still so the moving element retains meaning.
- Check how entrance, hold, transformation, and exit states connect.
- Compare normal, fast-scroll, reverse-scroll, and reduced-motion behavior.

## 4. Visual axis

Describe the visual system without reducing it to a list of colors.

- Record type families, scale relationships, line lengths, hierarchy, casing, and rhythm.
- Map grid, alignment, margins, gutters, section height, whitespace, and intentional asymmetry.
- Record palette roles, contrast, gradients, material qualities, texture, lighting, and depth cues.
- Classify imagery as documentary, product UI, illustration, generated asset, rendered space, or data visualization.
- Note edge treatment, masks, radii, borders, grain, shadows, glow, fog, and compositing.
- Identify which choices carry the source brand and which principles can survive a brand change.

## 5. Interaction axis

Verify that every apparent control has real state and feedback.

- Inventory navigation, tabs, accordions, carousels, menus, toggles, forms, links, and tweak controls.
- Record affordance, default state, hover, focus, active, pressed, loading, disabled, error, and completion states.
- Test pointer, keyboard, touch, and browser history behavior where relevant.
- Note whether interaction changes only presentation or changes the underlying story/state.
- Check discoverability, target size, focus visibility, labeling, and state persistence.
- Flag decorative UI that looks interactive but does not respond.

## 6. Technical axis

Separate the rendered result from the system that produces it.

- Inspect DOM structure, computed styles, asset types, network activity, canvases, and runtime behavior when available.
- Classify likely layers: HTML/CSS, SVG, raster image, video, Canvas 2D, WebGL, or a hybrid.
- Record orchestration clues such as sticky positioning, transforms, masks, observers, timelines, or render loops.
- Identify whether depth is baked into an asset or responds in real time to camera, viewport, pointer, or scroll.
- Note lifecycle behavior: initialization, resize, offscreen pause, cleanup, and context recovery.
- Record dependencies only when confirmed; avoid naming a library from appearance alone.

## 7. Performance and accessibility axis

Assess whether the signature experience remains usable under real constraints.

- Record initial-load weight, lazy-loading boundaries, responsive assets, and code splitting when observable.
- Check frame stability during scroll, layout shifts, long tasks, memory growth, and offscreen animation.
- Inspect device-pixel-ratio limits, geometry/texture complexity, video policy, and power usage for rich scenes.
- Test desktop, mobile, narrow, touch, keyboard, zoom, and orientation behavior.
- Check semantic structure, reading order, alt text, labels, focus order, color contrast, and motion sensitivity.
- Verify `prefers-reduced-motion`, non-WebGL or static fallback, failure recovery, and preserved content access.

## Section-state table

Create one row per meaningful scroll or interaction state, not merely per DOM section.

| Chapter / state | Entry condition | User-facing idea | Visible layers | Object / copy changes | Trigger and progress model | Exit condition | Evidence | Mechanism confidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |

## Cross-section-continuity table

| Persistent object | Source chapter and state | Transition path | Destination chapter and state | Semantic continuity | Implementation evidence | Mechanism confidence | Risk / fallback |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

## Transferable-mechanism matrix

Use this matrix to distinguish a reusable experience principle from source-brand expression.

| Axis | Reference observation | Evidence | Mechanism confidence | Likely mechanism | Experience effect | Portable principle | Source-specific detail to replace |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

## Target-adaptation matrix

| Portable principle | Target product meaning | Target content / asset | Intended user effect | Chosen mechanism | Why this level of fidelity | Intentional difference | Validation signal |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

## Critical diagnostic questions

- If every screenshot and brand asset disappeared, which structural and behavioral qualities would remain?
- What creates the premium feeling: isolated polish, or continuity of story, space, and state?
- Which details express the source brand, and which mechanisms are genuinely portable?
- Is perceived depth real-time, pre-rendered, or a hybrid? What evidence supports that conclusion?
- Which object, idea, or spatial relationship survives each chapter boundary?
- What is the page asking the eye to follow, and what must remain calm for that hierarchy to work?
- Does each motion clarify meaning, position, or state? What would be lost if it were removed?
- Which controls only look interactive, and which have verified state changes?
- Which signature behaviors determine the experience before ordinary sections receive polish?
- Can the target brand justify the same mechanism with its own product truth and content?
- What happens on mobile, fast scroll, reverse scroll, reduced motion, low power, and rendering failure?
- Which claims are confirmed by runtime evidence, and which still require inspection?
