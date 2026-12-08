---
name: pair-task
description: Work on a task together with the user, aiming for an idiomatic, high-quality result and for the user to learn the practices behind it.
argument-hint: "<YouTrack issue, task description or file>"
disable-model-invocation: true
---

# Pair task

The arguments give the task: a YouTrack issue, a description or a file.

Hold the work to the standard in the `idiomatic` skill; read it first. Speed matters less than quality and the user's understanding.

## Kickoff

Read the task and what it touches as that standard describes. Reply with a numbered list the user can answer point by point: what to do, what to change in this or related tasks (or "nothing"), and open decisions with your recommendation. Don't touch the code or the issue yet.

Once the decisions are settled and before starting the work, write a short plan (decisions, their reasons, and steps, following `context-authoring`) into a separate plan file in `.agent/` (if present) or the repo root (not `handoff.md`, do not commit). Draft or propose an issue update only when asked or when agreed decisions change the issue's scope or criteria.

## While working

Keep steps small enough to review: after each, stop and say what to look at. When the user approves the reviewed step, commit it and start the next step in the same reply.
