# Implement Plan Skill

> "Trust, but verify."
> — Ronald Reagan

## The Problem

You hand an agent a plan.

It runs off and builds everything at once.

And all of a sudden, it's drifted from what you agreed on — but it's too late to course-correct cheaply.

This isn't an AI problem, it's a process one. Big plans executed in one shot accumulate small misalignments that compound. Without checkpoints, you only discover the drift at the end, when unwinding it is expensive.

How to fix this? Don't let the agent sprint through the whole plan. Make it stop after every phase and wait for you.

## The Solution: HITL checkpoints

This skill executes a phase-based plan one phase at a time, with a Human-In-The-Loop checkpoint after each phase. You review, you approve, and only then does it move on.

**Use it whenever you have a multi-phased plan — typically the structured output of a `plan-it` session — and want it implemented step by step.**

## How It Works

The `implement-plan` skill follows a structured, checkpointed execution:

1. **Plan Review** — Reads the full plan, surfaces blocking open questions, and resolves them with you before writing any code
2. **One Phase at a Time** — Implements a single phase, then stops; never sprints through the whole plan
3. **Validate Before Review** — Tests each phase (via the `verify` skill or manual tests) against its acceptance criteria
4. **Human-In-The-Loop Approval** — Presents a summary and diff, then waits for your explicit "proceed" before continuing
5. **Persistent Tracking** — Logs discoveries in `findings.md` and phase status in `progress.md`, then closes with an executive summary

## Installation

Place the `.agents/skills/implement-plan/` directory in your project root, or when using e.g. Opencode in `~/.config/opencode/skills/`.

## Usage

Hand the agent a multi-phased plan — pasted into the conversation, or as a file reference ("I ran plan-it, implement the output `<path>`") — and ask it to implement it. The skill will activate automatically.
