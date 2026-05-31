# Project

This repository authors and distributes **Agent Skills** ([agentskills.io spec](https://agentskills.io/specification)) for AI coding agents — most notably `implement-plan`, which executes phase-based plans with a Human-In-The-Loop checkpoint after each phase.

There is no build, test, or package-manager tooling: skills are plain Markdown (`SKILL.md` plus bundled resources) loaded by the agent harness. Validate changes by reading them and against the spec with `skills-ref validate ./.agents/skills/<skill-name>`.

## Reference

- Skill authoring conventions: docs/SKILL_AUTHORING.md
