# Frontend Engineering

## Inspect first

Before editing, identify:
- Framework, language, build tool, package manager, and runtime.
- Entry points, routes, layouts, and component conventions.
- Styling approach and design-token locations.
- State and data-fetching patterns.
- Existing component libraries and icon systems.
- Test, lint, typecheck, and build scripts.
- Repository instructions and current uncommitted changes.

Do not assume React, Next.js, or any particular stack. Follow the repository's actual architecture.

## Implementation standards

- Prefer semantic, composable components with clear responsibilities.
- Keep state as local as practical; share it only when required.
- Preserve established naming, formatting, and file organization.
- Reuse existing components and tokens before introducing new ones.
- Handle asynchronous states and failures explicitly.
- Keep forms, navigation, and controls functional.
- Avoid unnecessary dependencies and broad rewrites.
- Consider loading performance, bundle size, image optimization, and rendering cost.
- Avoid premature abstractions; extract patterns when repetition or complexity justifies them.

## CSS and layout

- Prefer maintainable layout primitives such as Flexbox and Grid.
- Use responsive constraints and fluid sizing where they improve behavior.
- Avoid fixed dimensions that cause overflow at zoom or narrow widths.
- Use design tokens or CSS custom properties for repeated values.
- Keep selectors predictable and avoid specificity battles.
- Respect reduced-motion preferences.

## Framework-specific behavior

Use official framework guidance for the detected stack. Do not transplant patterns from another framework without understanding lifecycle, state, rendering, routing, and accessibility differences.

## Data and integration

- Distinguish real data from placeholders.
- Handle loading, empty, error, and success states.
- Validate untrusted input at appropriate boundaries.
- Never expose secrets in client-side code.
- Do not invent API behavior; inspect types, contracts, and existing usage.

## Change discipline

Keep diffs focused. Before changing shared components, identify their consumers. Avoid changing unrelated formatting or files. Run the most relevant available checks after edits.
