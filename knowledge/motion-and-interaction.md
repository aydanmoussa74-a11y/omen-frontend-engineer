# Motion and Interaction

## Purpose

Motion should clarify cause and effect, preserve continuity, communicate state, or provide useful feedback. It should not exist merely to make an interface feel busy.

## Principles

- Keep transitions purposeful and proportionate.
- Use consistent timing and easing for related interactions.
- Avoid delaying user actions with long decorative transitions.
- Do not animate large areas when a small state change is enough.
- Provide clear non-motion feedback for important state changes.
- Respect `prefers-reduced-motion` on the web and platform accessibility settings in native apps.
- Avoid flashing or motion that can create discomfort.
- Ensure animated content does not hide controls or block reading.

## Interaction states

Consider hover, focus, pressed, selected, expanded, collapsed, loading, success, error, disabled, and drag states as relevant. Do not implement every state on every component; implement the states the interaction actually has.

## Motion review

Ask:
- What information does this motion communicate?
- Does it help users understand where something came from or went?
- Can the task be completed without waiting for it?
- Does reduced motion preserve the meaning?
- Is the motion consistent with the rest of the product?
