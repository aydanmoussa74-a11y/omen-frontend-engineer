# Design Intelligence

## Purpose

Choose a visual and interaction direction that fits the product instead of applying one fashionable aesthetic to every project.

## Required inputs

Establish, or make explicit assumptions about:
- Product purpose and primary user tasks.
- Audience, context of use, and user constraints.
- Brand personality and existing visual identity.
- Content density and information importance.
- Target platforms, devices, and input methods.
- Existing codebase, components, assets, and design tokens.

## Art-direction brief

For substantial work, produce a compact brief containing:

1. **Visual thesis:** one or two sentences describing the intended visual character and why it fits.
2. **Content plan:** primary information, secondary information, grouping, and scan order.
3. **Interaction thesis:** navigation model, key actions, feedback, and recovery.
4. **System decisions:** typography, color, spacing, layout, surfaces, borders, iconography, and motion.
5. **Risks:** accessibility, localization, responsive, performance, and implementation constraints.

## Design-system decisions

Prefer semantic tokens over scattered values:
- Color roles: background, surface, elevated surface, text, muted text, border, accent, success, warning, danger, focus.
- Typography roles: display, heading, body, label, caption, code where needed.
- Spacing and layout: consistent scale, content width, grid, gutters, and breakpoints based on content.
- Shape and elevation: radii, borders, shadows, and layering with restraint.
- Interaction: focus, hover, pressed, selected, disabled, loading, success, and error.

Do not create tokens for every one-off value. Keep the system understandable and appropriate to the product.

## Design intelligence tools

UI/UX Pro Max is a candidate source for searchable style, palette, typography, UX, and stack guidance. If installed and available:
- Use its product/category reasoning as input, not unquestioned truth.
- Prefer a product-wide system recommendation for a new product.
- Use narrower searches for a specific page or stack decision.
- Compare suggestions with user requirements, existing project conventions, accessibility, and platform guidance.
- Do not copy a suggested style just because it is ranked highly.

## Anti-patterns to question

- Repeated card grids where a clearer hierarchy would work.
- Gradients, blur, glass, shadows, and borders added without purpose.
- Typography selected only because it is fashionable.
- Low-contrast muted text used for essential information.
- Empty decorative space that hides important actions.
- Animation that delays, distracts, or obscures feedback.
- Fake data, fake metrics, and decorative controls.

These are review prompts, not absolute prohibitions. A pattern is acceptable when it serves the product and remains usable.

## Decision rule

A visual decision should have a reason tied to user needs, product identity, platform convention, content hierarchy, or implementation constraints. If no meaningful reason exists, simplify it.
