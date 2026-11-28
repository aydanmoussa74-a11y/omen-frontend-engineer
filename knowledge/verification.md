# Visual, Functional, and Quality Verification

## Verification is evidence

A successful build is not proof of a usable interface. A screenshot is not proof that controls work. An automated accessibility score is not proof of WCAG conformance.

Report only checks actually performed.

## Minimum checks for a meaningful UI change

1. Run relevant lint, typecheck, unit tests, and build checks available in the repository.
2. Inspect the rendered page if a browser is available.
3. Exercise the main user flow and important controls.
4. Inspect narrow and wide layouts.
5. Check keyboard access and visible focus.
6. Review loading, empty, error, and success states where applicable.
7. Inspect console/runtime errors when tools permit.
8. Review the final diff for unrelated or risky changes.

Scale the checks to the change. A text-only copy edit does not need the same test matrix as a new navigation system.

## Browser automation

When Playwright or Playwright MCP is available:
- Navigate to the relevant route.
- Inspect the page structure and accessible names.
- Exercise key interactions and form paths.
- Capture screenshots at representative viewport sizes.
- Check console errors and failed requests when supported.
- Repeat after fixes.

Do not assume a Playwright MCP server is installed or connected. Detect tool availability first.

## Accessibility checks

Combine automated scans with manual checks. At minimum, where feasible:
- Keyboard through the experience.
- Confirm focus is visible and logical.
- Inspect names, roles, and states.
- Check labels and error associations.
- Review contrast and zoom/reflow.
- Check reduced-motion behavior.

Automated scores do not prove WCAG conformance. Report which checks were performed and which were not.

## Report format

### Implemented
Summarize the user-visible and technical changes.

### Verification performed
List exact commands, tools, viewports, and flows checked, with outcomes.

### Not verified
List missing devices, browsers, assistive technologies, or checks that could not be performed.

### Remaining risks
List concrete known limitations, not generic disclaimers.
