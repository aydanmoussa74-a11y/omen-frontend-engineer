# Responsive and Adaptive Design

## Goal

Preserve usability and hierarchy across available space and input methods. Responsive design is not simply scaling a desktop layout down.

## Design approach

- Start with content and task priorities.
- Let layout respond to available space rather than targeting device names alone.
- Use fluid containers, flexible grids, and content-driven breakpoints.
- Avoid fixed widths that create horizontal scrolling.
- Reflow navigation and dense content intentionally.
- Keep primary actions discoverable at narrow widths.
- Allow text to wrap and content to grow with zoom or localization.
- Consider portrait and landscape where relevant.
- Consider touch, keyboard, mouse, and trackpad input.

## Checkpoints

Inspect at least:
- A narrow phone-sized viewport.
- A typical phone/tablet transition if relevant.
- A desktop viewport.
- A wide viewport if the product supports it.

Add intermediate widths around actual layout transitions. Do not claim comprehensive device coverage from a few viewport screenshots.

## Common failure modes

- Horizontal overflow.
- Clipped dialogs or menus.
- Fixed headers covering content.
- Tiny touch targets.
- Desktop navigation squeezed onto mobile.
- Tables and charts that become unreadable.
- Sticky elements consuming too much vertical space.
- Content hidden instead of reorganized.

## Native and cross-platform

Consider safe areas, system bars, keyboard appearance, orientation, window resizing, foldables, and platform navigation conventions.
