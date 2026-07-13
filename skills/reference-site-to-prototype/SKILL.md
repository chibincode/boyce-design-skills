---
name: reference-site-to-prototype
description: Analyze a live reference website, explain the narrative and technical mechanisms behind its experience, translate those mechanisms into another brand's content and product meaning, and—when authorized—build and iteratively verify a runnable prototype. Use when a user shares a URL or screenshots and asks why the site feels premium, wants to learn or borrow its design methods, redesign a different brand in that spirit, explore a new website without an existing codebase, adapt the patterns into an existing repository, or iterate from browser comments. Trigger on requests such as “参考这个网站”, “分析为什么高级”, “模仿这个风格”, “把这个动效应用到我们官网”, “study this website”, “reference-site redesign”, or “turn this reference into a branded prototype”.
---

# Reference Site to Prototype

Turn a strong reference into a target-brand experience by preserving transferable design mechanisms—not source code, brand assets, or superficial screenshots. Carry the work from evidence-backed teardown through narrative translation, implementation, designer feedback, and browser verification.

## Route the Request

Choose one mode from the user's current authorization:

- **Analyze** — Explain why the reference works and how it is likely built. Remain read-only. Do not scaffold, edit, generate production assets, or modify a repository.
- **Explore** — The target site does not exist, or the user asks for a new visual exploration. Create an isolated, runnable prototype only when they ask to build or change something.
- **Adapt** — A target project already exists. Inspect its real structure, preserve its content and product semantics, implement at the narrowest appropriate seam, and verify the result.

Do not infer implementation permission from an analysis request. If a conversation moves from Analyze to Explore or Adapt, reuse the existing teardown instead of restarting it.

## Load the Right References

Always read [workflow.md](references/workflow.md) and [analysis-axes.md](references/analysis-axes.md) before executing a teardown.

For Explore and Adapt, also read [fidelity-ledger-template.md](references/fidelity-ledger-template.md) before implementation. Use the ledger to keep mechanism fidelity, target-brand meaning, intentional deviations, and verification status explicit.

Read [waabi-trucker-path-case-study.md](references/waabi-trucker-path-case-study.md) when the work involves editorial scroll storytelling, a shared element crossing sections, an immersive footer, Canvas/WebGL/3D, browser-comment iteration, or when the user asks to understand or reuse this overall method. Treat it as precedent, not as a mandatory visual style.

## Establish Boundaries

- Reuse design principles, choreography, spatial logic, and interaction patterns.
- Replace the reference's brand, product claims, copy, imagery, logos, and proprietary assets with target-brand material.
- Do not copy source code or imply an affiliation with the reference site.
- Before automated capture or runtime inspection, respect the source site's terms, access controls, privacy, and intellectual-property boundaries. Do not inspect authenticated or private areas without explicit authorization, bypass controls, run prohibited scraping, or decompile proprietary bundles.
- Do not commit source-site screenshots, downloaded media, or brand assets without permission or a suitable license.
- If the user explicitly requests an exact clone and provides documented authorization, route to the available URL-to-code or cloning workflow and follow its permission and provenance requirements. This skill is for interpretation and adaptation.
- Keep project-specific decisions in the target project's rules. Keep cross-project method in this skill's references only when the user explicitly asks to maintain the skill.

## Execute the Core Loop

### 1. Capture Evidence

Use the current in-app browser when the user already has the local or reference page open. Capture the reference across desktop and mobile, progressing through scroll states in small increments. Record sticky stages, section boundaries, shared elements, interactive states, timing, and layout changes—not only hero screenshots.

If a reference URL is accessible, inspect it before proposing implementation. If it is unavailable, state which conclusions come from supplied screenshots or memory.

### 2. Separate Appearance from Mechanism

Classify every important observation as confirmed, strongly inferred, or unknown. Inspect runtime evidence when needed to distinguish CSS transforms, sticky positioning, SVG, Canvas, video, WebGL, or a scroll-timeline library. Never claim a mechanism solely from a still image.

Use `design-dna` when available for structured visual-system and effects extraction. Do not recreate its token schema here. Add the narrative axis, cross-section state, product meaning, implementation choice, and verification loop that `design-dna` does not own.

### 3. Translate the Experience

Build a migration matrix:

`reference observation → portable principle → target product meaning → target content/asset → implementation mechanism → intentional deviation`

Preserve the reason the behavior works while changing what it communicates. Define a target narrative spine and a cross-section state map before building. Mark media, text, navigation, camera, or spatial objects that continue into later sections.

### 4. Build Signature Behaviors First

In Explore and Adapt, implement the few behaviors that determine the experience before polishing ordinary sections. Prioritize, as relevant:

1. Shared-element or spatial continuity across section boundaries.
2. Scroll rhythm, sticky-stage timing, and camera/object choreography.
3. Controls that expose real state changes.
4. The closing scene or footer that resolves the narrative.
5. Supporting sections, decoration, and micro-polish.

Choose the simplest mechanism that honestly produces the intended result:

- Use CSS for layout, transforms, opacity, masks, and modest perspective.
- Use SVG for crisp paths, maps, diagrams, and controlled vector animation.
- Use Canvas for dense 2D particles or raster effects.
- Use WebGL/Three.js for a genuinely navigable or continuously rendered 3D scene.
- Use ImageGen only to create target-brand imagery or textures when existing assets are unsuitable. Do not use a generated image plus minor transforms to represent a live 3D interaction.

Expose high-impact design variables through a compact **Tweaks** surface when the user is comparing directions—for example type scale, scroll distance, scene choice, bloom, light intensity, particle density, camera depth, or footer variant. Keep safe defaults and avoid turning every token into a control.

### 5. Iterate from Evidence

Convert each browser comment into a small decision record:

- **Experience symptom** — What feels wrong to the user.
- **Evidence** — Screenshot, selected element, behavior, or console/runtime observation.
- **Cause hypothesis** — The most plausible visual, interaction, content, or technical cause.
- **Modification decision** — The smallest coherent change that tests the hypothesis.
- **Verification status** — Unverified, improved, accepted, or intentionally deferred.

Treat comments as design evidence, not merely edit instructions. Preserve accepted parts while changing the criticized seam.

### 6. Verify the Rendered Experience

Do not hand off on build success or HTTP status alone. Use the current in-app browser for visual acceptance when available, taking a fresh snapshot before interaction. Verify:

- desktop and mobile composition;
- each control that appears interactive;
- key scroll and cross-section transitions;
- console errors and layout failures;
- reduced-motion behavior and a usable fallback;
- WebGL resize, visibility pause, context failure, cleanup, and sensible DPR limits when applicable;
- a full page reload before final WebGL screenshots, because hot reload can retain stale scene state.

Record outcomes and intentional differences in the fidelity ledger. If browser access is unavailable, say exactly what remains for the user to refresh and inspect.

## Completion Contract

For **Analyze**, return:

- the page's narrative and cross-section state;
- an axis-by-axis teardown;
- confirmed mechanisms versus inference;
- transferable principles and implications for the target brand;
- risks, unknowns, and the next useful experiment.

For **Explore** or **Adapt**, return:

- a working prototype or implemented change;
- the main source paths and a usable local preview link when one exists;
- a fidelity-ledger summary;
- browser verification results, including viewports and interactions checked;
- intentional deviations, fallbacks, and remaining risks.

## Non-Negotiables

- Do not scaffold before studying an accessible reference.
- Do not reduce a continuous story to disconnected “large image + large headline” sections.
- Do not label an image-based illusion as real-time 3D.
- Make tabs, accordions, toggles, and carousels real if they look controllable.
- Give light, particles, and decorative motion a spatial or informational source; remove effects that weaken hierarchy.
- Keep the target brand's product meaning more important than surface similarity.
- During long implementation or testing, update the user at least once per minute.
