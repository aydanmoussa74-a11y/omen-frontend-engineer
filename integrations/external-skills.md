# External Skill Integration Register

These are external sources to evaluate or connect. This folder does not vendor their code or skill text. Follow each repository's current licence and installation instructions before integrating anything.

## UI/UX Pro Max

- Repository: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Skill: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/.claude/skills/ui-ux-pro-max/SKILL.md
- License file: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/LICENSE
- Intended use: design-system and style intelligence, palettes, typography, UX rules, and stack-specific recommendations.
- Integration rule: install through its documented method only after reviewing current instructions. Treat generated recommendations as advisory.

## OpenAI Frontend App Builder

- Repository: https://github.com/openai/plugins
- Skill: https://github.com/openai/plugins/blob/main/plugins/build-web-apps/skills/frontend-app-builder/SKILL.md
- Intended use: design-to-implementation workflow and visual verification concepts.
- Integration rule: adapt principles; do not assume its specific tools or image-generation workflow are available or mandatory.

## OpenAI Frontend Skill

- Repository: https://github.com/openai/skills
- Discovery page: https://www.skills.sh/openai/skills/frontend-skill
- Intended use: visual thesis, content plan, interaction thesis, and art direction.
- Status: canonical source path and licence still require verification before copying or bundling source content.

## PracticalSwan Frontend Design

- Repository: https://github.com/PracticalSwan/agent-skills
- Skill: https://github.com/PracticalSwan/agent-skills/blob/main/frontend-design/SKILL.md
- Intended use: context-fit design modes, complete states, responsive behavior, and quality gates.
- Status: repository-level licence and attribution details require verification before copying source content.

## Vercel Web Design Guidelines

- Repository: https://github.com/vercel-labs/agent-skills
- Skill: https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md
- Intended use: focused review of implemented web interfaces against interface guidelines.
- Status: inspect bundled rule references and current upstream revision before integration.

## Addy Osmani Web Quality Skills

- Repository: https://github.com/addyosmani/web-quality-skills
- Skill: https://github.com/addyosmani/web-quality-skills/blob/main/skills/accessibility/SKILL.md
- Intended use: evidence-led accessibility audit workflow.
- Status: verify repository licence and supporting references before reuse.

## Microsoft Agent Academy

- Repository: https://github.com/microsoft/agent-academy
- Skill: https://github.com/microsoft/agent-academy/blob/main/.github/skills/frontend-design/SKILL.md
- Intended use: creative direction and context-specific visual identity.
- Status: inspect complete licence terms before reusing source content.

## Integration rules

1. Inspect the repository, exact skill file, dependencies, maintenance, and licence.
2. Prefer installing a skill through its documented mechanism over copying fragments manually.
3. Preserve licence and attribution notices when required.
4. Do not run install scripts or executable code without inspecting what they do.
5. Avoid loading multiple overlapping skills that give conflicting instructions.
6. Keep OMEN's core policy authoritative; specialist skills provide focused methods and references.
7. Record the version, source URL, licence, integration date, and local changes for every integrated dependency.
