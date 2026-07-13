# Project Learning: Fontsy Real Component Matrix

## Project

- Name: Fontsy Chrome Extension
- Repository: Local Fontsy project; user-specific filesystem path intentionally omitted.
- Product surface: Chrome content-script UI, including the inspect status button, popover, bookmarks drawer, toast, and settings.
- Audience: Designers who use Fontsy to inspect, save, sync, and analyze web fonts.
- Why it matters to Boyce's design method: This repair moved the design-system page from a static lookalike into a real-runtime review surface, proving that design-system value comes from production parity rather than polished but drifting examples.

## Workflow Pattern

- Starting state: `ui-preview/design-system.html` was a static component matrix that looked close to the extension but did not use real extension DOM, state logic, or labels.
- Design-system or preview surface: `ui-preview/design-system.html` became the review shell; `ui-preview/design-system-frame.html` and `ui-preview/design-system-frame.js` became isolated scenario runners.
- Real product surfaces: `window.fontInspectorInstance` in `content.js`, including `createStatusButton()`, `showPopoverAtPosition()`, `showBookmarkList()`, `showNonBlockingToast()`, and `showSettingsPage()`.
- Verification method: `node --check content.js`; browser verification of 19 iframes, real selector hits, language switching, no horizontal overflow at 390px, and no console error/warn.

## Decisions That Should Travel

### Real runtime over lookalike matrix

- Decision: When the goal is polishing real product UI, component matrices should reuse production markup, state logic, labels, and interaction seams.
- Visual symptom: A static matrix looks complete, but the user says it is completely different from production and it cannot expose real toast, localization, drawer, or settings issues.
- Source cause: The preview page hand-wrote DOM separated from production instead of calling the real content script.
- Reusable contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)
- Acceptance check: Core matrix states come from real runtime selectors, not preview-only component classes.

### Language as runtime state

- Decision: Language must initialize through real storage/state, not parent-page rewrites of static iframe copy.
- Visual symptom: English mode can leak unintended localized toast or state copy.
- Source cause: Static preview copy and real extension language state do not share the same read path.
- Reusable contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)
- Acceptance check: English core frames have no unintended localized copy leaks; language switching reloads all runtime frames through the real state path.

### Design-mode recovery

- Decision: Real components can stay interactive in preview, but design review states must be recoverable.
- Visual symptom: After the user closes a drawer, the current matrix state disappears and review cannot continue.
- Source cause: Real overlay/drawer/settings close behavior remains intact, but the preview has no recovery mechanism.
- Reusable contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)
- Acceptance check: Every scenario has Reset; closeable states can auto-restore or provide a clear reload entry.

### Stagger real-runtime previews

- Decision: Multiple real-runtime iframes should not initialize all at once.
- Visual symptom: Loading 19 content-script iframes concurrently can freeze or crash the preview/browser.
- Source cause: Each frame runs a near-production content-script instance, so concurrency cost is higher than a static mock.
- Reusable contract: [contracts-design-system-sync.md](contracts-design-system-sync.md)
- Acceptance check: The parent page staggers iframe `src` assignment; desktop and narrow-screen loads are stable and console-clean.

## Project-Specific Notes

- Keep: `mock-chrome.js` can act as a preview-only storage/runtime bridge; `content.js` remains the source of truth for real extension behavior.
- Avoid: Do not rebuild popover, drawer, toast, or settings as static DOM inside `ui-preview/design-system.html`.
- Recheck next time: Whether real selectors still exist; whether language keys still go through storage; whether drawer/settings/toast can still be triggered through `window.fontInspectorInstance`.

## Candidate Contract Updates

- Existing contract to update: [contracts-design-system-sync.md](contracts-design-system-sync.md)
- New contract to create: None; this strengthens the Design-System Sync contract.
- Evidence: After the Fontsy matrix repair, 19 scenario iframes rendered through real `content.js`, and language switching plus close-state recovery were verified in the browser.
