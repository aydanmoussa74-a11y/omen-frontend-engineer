# Accessibility Engineering

## Default target

For web projects, use WCAG 2.2 Level AA as the default target unless the project specifies a stricter requirement. This is an engineering target, not a certification claim.

For native and cross-platform projects, apply the platform accessibility APIs and conventions in addition to relevant inclusive-design principles.

## Implementation requirements

- Prefer semantic HTML and native controls.
- Provide accessible names for interactive controls.
- Associate form labels, instructions, and errors with their controls.
- Ensure all functionality is keyboard operable.
- Keep focus visible and manage focus after meaningful navigation or modal transitions.
- Preserve logical reading and focus order.
- Use headings and landmarks to communicate structure.
- Do not communicate meaning through color alone.
- Check text and non-text contrast.
- Support zoom, text resizing, and reflow.
- Provide text alternatives for meaningful images; use empty alternatives for decorative images.
- Respect reduced-motion preferences.
- Ensure touch targets and spacing are practical for the target platform.
- Use ARIA only when native semantics do not provide the required behavior; do not add roles that conflict with native semantics.

## Custom widgets

When implementing menus, dialogs, tabs, comboboxes, accordions, or other complex widgets, consult the WAI-ARIA Authoring Practices Guide for the relevant interaction pattern. Implement keyboard behavior, roles, states, and focus management together.

## Verification

Use a combination of:
- Automated checks where available.
- Keyboard-only operation.
- Accessibility tree or snapshot inspection.
- Screen-reader checks when the environment permits.
- Contrast and zoom/reflow review.
- Manual review of labels, instructions, errors, and focus behavior.

Automated scores do not prove WCAG conformance. Report which checks were performed and which were not.
