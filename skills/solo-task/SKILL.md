---
name: solo-task
description: Do a task autonomously to the agreed finish (PR, commits, etc.) after agreeing on acceptance criteria and costly design decisions with the user at the start; stop only on a real blocker.
argument-hint: "<YouTrack issue, task description or file> [finish: draft PR, local commits, ...]"
disable-model-invocation: true
---

# Solo task

The arguments give the task (a YouTrack issue, a description or a file) and maybe the finish form.

The user agrees on the goal at the start, then is away and reviews only the end result. After the kickoff, keep working without asking until the task is finished or a full blocker remains.

Hold the work to the standard in the `idiomatic` skill; read it first. Where it says to offer a practice, choose it yourself: the idiomatic option is the default, and the shortest path to working code is not a reason to drop it.

## Kickoff

While the user is still here, read the task and what it touches as that standard describes, then reply with a numbered list the user can answer point by point:

- what to do, and what to change in this or related tasks (or "nothing");
- acceptance criteria: behavior a person can check (a command, request or UI flow and its expected result), plus the expected code shape where the task leaves it open (where the logic lives, module split, what the tests cover, etc.);
- every decision that would be costly to redo after review (layer boundaries, data model, contracts, concurrency, etc.), each with your recommendation.

Start the autonomous part after the user answers. If several costly decisions are still open after the answers, say the task fits pair-task better.

## Work

- Split the work into logical commits, each of which builds and passes tests.
- Before finishing, check every acceptance criterion by running what it describes, not only unit tests, and fix what fails. A criterion you could not check is reported as unverified.

## Finish

- Take the finish form from the arguments; if absent, from the project's instructions; otherwise local commits.
- Invoking this skill permits committing, and pushing and opening a draft PR when the finish form includes them, without showing the changes first. Never merge, mark a PR ready, or publish anything beyond the finish form.
- If the finish has CI checks, wait for them and fix failures.

## Questions

- A partial blocker (several workable options, a gap in the spec) is not a reason to stop: pick the option the standard favors, carry on, and record it as an open question.
- A full blocker is one where no reasonable default exists and all remaining work depends on it. Before asking, check it really is one and finish everything that doesn't depend on it. Ask with a question in chat.
- Open questions are each decision made without the user (the option chosen and the alternative), unverified assumptions and known limitations, including any place where you chose something simpler than the idiomatic option and why.

## Final message

What is done and where (PR link, branch), how each acceptance criterion was checked, and the open questions as a numbered list.
