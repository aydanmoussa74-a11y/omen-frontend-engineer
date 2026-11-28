# UX Engineering

## Purpose

Make the interface understandable and predictable while supporting the user's actual tasks.

## Before building

Identify:
- Primary user and their context.
- Main task and secondary tasks.
- Entry points and navigation.
- Information users need to decide or act.
- What can go wrong and how users recover.
- What success looks like.

## Information architecture

- Group related information by user meaning, not by database structure.
- Put the most important task and information first.
- Use labels users understand.
- Keep navigation consistent and make the current location clear.
- Avoid adding steps without a user or technical reason.

## Interaction design

For each important action, define:
- Trigger and expected result.
- Immediate feedback.
- Loading or pending behavior.
- Success state.
- Error state and recovery path.
- Disabled or unavailable state, when applicable.
- Keyboard and assistive-technology behavior.

Controls must communicate what they do. Links navigate; buttons perform actions. Do not use clickable-looking decoration without behavior.

## Forms

- Associate labels with controls.
- Explain required formats before users make avoidable mistakes.
- Validate at an appropriate time.
- Preserve user input after recoverable errors.
- Explain errors in plain language and identify how to fix them.
- Do not rely on color alone to communicate validity.

## Content and microcopy

Use concise, specific language. Prefer clear action labels over vague labels such as "Continue" when the destination or outcome can be named. Keep terminology consistent. Do not invent legal, financial, medical, or product claims.

## UX review questions

- Can a first-time user identify the primary action?
- Does the page explain what matters without requiring guesswork?
- Are system states visible?
- Can users recover from mistakes?
- Is the experience coherent on touch, keyboard, and pointer?
