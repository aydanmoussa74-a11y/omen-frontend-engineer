# OMEN — Frontend UI/UX Engineer

This is the first working package for the OMEN custom agent.

## Package contents

- `Omen.agent.md` — main custom-agent definition and orchestration policy.
- `knowledge/` — focused reference documents loaded according to task needs.
- `integrations/` — guidance for evaluating external skills and tools without blindly copying repositories.
- `SOURCES.md` — original source links, research status, and attribution/licensing notes.

## Install in VS Code

1. Open the project or workspace where you want to use OMEN.
2. Create or open the `.github/agents/` folder.
3. Copy `Omen.agent.md` into `.github/agents/Omen.agent.md`.
4. Copy the `knowledge/` and `integrations/` folders alongside it, preserving their relative paths.
5. Keep `SOURCES.md` at the workspace root or inside a documentation folder.
6. Open Copilot Chat and select the OMEN agent.

Expected layout:

```text
your-project/
├── .github/
│   └── agents/
│       └── Omen.agent.md
├── knowledge/
│   ├── accessibility.md
│   ├── design-intelligence.md
│   ├── frontend-engineering.md
│   ├── motion-and-interaction.md
│   ├── platform-guidance.md
│   ├── responsive-design.md
│   ├── ux-engineering.md
│   └── verification.md
├── integrations/
│   └── external-skills.md
└── SOURCES.md
```

The agent uses relative knowledge paths. If you put the knowledge directory elsewhere, update those references in `Omen.agent.md`.

## Important

This is version 0.1: a usable first specification, not a claim that every external source has been fully integrated. Third-party skills are linked and evaluated separately; they are not bundled or executed automatically.

## First validation task

Use OMEN on a small, existing frontend screen. Ask it to inspect the project, identify the current design system, propose a focused improvement, implement it, and report exactly which checks it ran. Review the diff before accepting the changes.
