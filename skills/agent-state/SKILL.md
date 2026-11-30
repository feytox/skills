---
name: agent-state
description: Read and keep up to date the project state in `.agent/` (goals and quality bar, features with acceptance criteria, decisions) for projects the agent develops largely on its own, or set it up in a new project. Use whenever the project root has `.agent/`, or when the user asks to set one up.
argument-hint: "[setup notes]"
---

# Agent state

`.agent/` holds what sessions need to continue a project the user doesn't follow at the code level. It is usually excluded from git, so its files are the only record of goals and decisions.

## Files

- `project.md`: what the project is for, who uses it and for how long, constraints, and the quality bar for code (structure, tests, what "done" means beyond "it runs"). Changes only with the user.
- `features.json`: an array of `{"id", "description", "acceptance": [...], "passes"}`, where each acceptance item is behavior a person can check. Set `passes` only after running the check; add, edit or remove entries only with the user's approval.
- `decisions.md`: decisions a later session could otherwise reverse by mistake, each with its date (yy-mm-dd), the reason and the rejected alternative. Drop entries the code no longer reflects.
- Plan files and `handoff.md` go here instead of the project root.

## In a session

- Before the task, read `project.md`, `decisions.md` and the features it touches. Take acceptance criteria from `features.json`; new ones you agree with the user go there.
- Hold the work to `project.md`'s quality bar; a conflict between it and the task is a question for the user.
- At the end, update `passes` for the features you checked and record new decisions.

## Setup

When the user asks and `.agent/` doesn't exist yet:

- Draft `project.md` from the repo and the conversation, then ask the user for what is missing, especially the quality bar.
- Fill `features.json` from what the user describes; in an existing codebase set `passes: true` only for features you verified.
- Create `decisions.md` empty unless the conversation already has decisions.
- In a git repo, add `/.agent/` to the file `git rev-parse --git-path info/exclude` prints, unless the user wants it committed.
