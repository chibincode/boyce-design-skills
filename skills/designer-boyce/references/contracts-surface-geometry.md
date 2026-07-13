# Contract: Surface Geometry

Use this contract for cards, drawers, overlays, scroll containers, sticky headers, media slots, rounded corners, borders, and nested surfaces.

## Invariant

The element that paints a surface must own that surface's geometry: padding, clipping, border radius, background, border, media crop, and scroll behavior must agree.

## Common Failures

- A scroll container has top padding, so a sticky header still leaves a gap when it sticks.
- A sticky header reaches the top edge but has square top corners.
- An outer shell is rounded, but an inner background covers the radius.
- Nested elements use the same radius instead of concentric radii.
- A card declares `border`, then cancels it with `border-color: transparent`, leaving a meaningless border layer.
- A card, media frame, and inner panel all draw borders, creating double borders or dirty edges.
- An image or video is not owned by a stable media slot, so the thumbnail does not fill the card or the crop does not share the same rounded layer.
- Carousel controls, timeline rails/dots, modal content, or fixed/sticky regions are positioned against the wrong container and drift, overlap, or block content.

## Rules

- In a rounded scroll surface with a sticky header, the header owns top padding; the scroll container should not.
- Sticky headers should span to the surface edge, using negative margins or equivalent layout when needed.
- Header top radii should match the parent container, usually the parent radius minus border width.
- Round and clip the layer that truly paints the background, not only the decorative shell.
- Use fewer dividers by default; prefer surface contrast and elevation for hierarchy.
- **Border Hygiene**: do not keep `border` plus `border-color: transparent` when the border has no visual purpose. If reserved space is needed, prefer stable sizing, outline, shadow, or an explicit state token.
- One surface should usually have one border owner. If an outer card, media frame, and inner panel all draw borders, each layer must express a distinct hierarchy; otherwise remove the redundant borders.
- **Media Slot Ownership**: images and videos must sit inside a stable container. The container defines size, `aspect-ratio`, radius, and `overflow`; the media fills the slot but does not define layout.
- Card thumbnails default to `display: block; width: 100%; height: 100%; object-fit: cover;`. Use `contain` only for lightboxes, original-image inspection, or cases where full content visibility matters more than card fill.
- **Alignment Integrity**: carousel buttons, count badges, timeline rails/dots, modal actions, and fixed/sticky elements must anchor to an explicit container and axis. Avoid accidental margins or magic offsets.
- Every absolutely positioned element should answer: which containing block owns it, whether it still aligns on narrow screens, and whether it can cover text or media.

## Acceptance Checks

- At scroll top, the header touches the surface's top edge.
- During scroll, rounded corners do not reveal square background layers.
- The first row's visual position is stable with no layout jump.
- Scrollbars, shadows, borders, and radii read as one object.
- CSS has no transparent borders kept only to make something "invisible"; borders, shadows, and dividers all have a clear hierarchy purpose.
- Cards and media containers have no double borders, dirty edges, or radius conflicts.
- Image/video thumbnails fill their slots with clean rounded clipping; lightboxes or inspection views show the full content.
- Carousel controls, timeline rails/dots, modal content, and fixed/sticky elements do not drift, overlap, or block content on desktop or narrow screens.
