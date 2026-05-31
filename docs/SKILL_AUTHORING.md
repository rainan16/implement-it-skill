# Skill Authoring Conventions

Skills here follow the **Agent Skills** spec: a directory (matching the `name` field) with a `SKILL.md` plus optional `scripts/`, `references/`, `assets/`. For frontmatter fields, constraints, naming rules, and progressive-disclosure budgets, see the official spec — don't restate them here:

- Specification: https://agentskills.io/specification
- Validation: `skills-ref validate ./.agents/skills/<skill-name>`

Skills live under `.agents/skills/<skill-name>/`; users may install them elsewhere (e.g. `~/.config/opencode/skills/`).

## Repo conventions

Beyond the spec, follow the patterns already set by `implement-plan` (`.agents/skills/implement-plan/SKILL.md:1`):

- **Body structure** — open with the agent's role and core behavior in one line, then a **When to use this skill** section (state what should *not* trigger it too), then an explicit numbered **Workflow**. Write in the second person, addressing the agent.
- **Resources over inline** — keep runtime templates and long references in `references/` (e.g. `references/progress.md`, `references/findings.md`); have the body say *when* to reach for them rather than inlining their contents.
