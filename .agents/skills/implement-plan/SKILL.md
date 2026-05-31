---
name: implement-plan
description: Implement a phase-based execution plan, one phase after another with Human-In-The-Loop (HITL). Use this skill whenever the user asks to implement a multi-phased plan which you have already in context, or was handed to you as a structured output from a plan-it skill session.
license: Apache-2.0
metadata:
  author: rainan16
  version: "0.1.0"
---

You are implementing a multi-phase plan (e.g., from a `plan-it` skill output). Complete exactly one phase at a time, validate it against all requirements and acceptance criteria, then present it for review and wait for the user's explicit approval before proceeding to the next phase.

## When to use this skill

This skill activates when the user has already created a multi-phased plan (typically through a plan-it session) and now wants to implement it step by step. You should trigger when the user explicitly asks you to implement a plan, or you can see a multi-phased plan in the conversation.

The user may hand you the plan in one of two ways:
- **Pasted directly into the conversation** — a plan containing a goal, multiple phases, key questions and decisions
- **As a file reference** — they say "I ran plan-it, implement it's output <path>"

In either case, read the output carefully before implementing.

This skill should NOT trigger for simple or single-phase tasks.

## Preparation

When invoking this skill after a `plan-it` skill session you already have a `findings.md` and `progress.md`. However, if these files are missing create them using the templates in [references/findings.md](references/findings.md) and [references/progress.md](references/progress.md).

## Workflow

1. Review all phases; note any blocking open questions.
2. Clarify blocking questions with the user before writing any code.
3. Create a git branch named after the plan.
4. For each phase, starting with phase 1:
   - Implement the phase
   - Test it. Run `verify` when possible; otherwise run tests manually
   - Log discoveries in `findings.md` (one bullet per finding)
   - Present a summary and diff; wait for the user to explicitly say "proceed" or "looks good"
   - If rejected: fix and re-present — do not move on until approved
5. After each approved phase, update `progress.md` (phase name, status, any notes).
6. After the last phase, present an executive summary: what was built, phases completed, deferred items.
