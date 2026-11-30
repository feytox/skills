# Skills

Skills for coding agents that keep their instruction files short and carry context between sessions.

- `context-authoring`: criteria and common mistakes for writing AGENTS.md/CLAUDE.md, skills, handoff files and prompts. The agent loads it before editing any of them.
- `reflect`: reviews the current session for user corrections and preferences and proposes changes to the instruction files.
- `handoff`: writes `handoff.md` with what the next session needs after the context is reset.
- `handoff-resume`: reads `handoff.md`, checks it against the repo and reports where the work stopped.
- `idiomatic`: holds a review, discussion or task to the standard experienced developers would apply and explains the practices behind it. `pair-task` and `solo-task` use it as their quality bar.
- `pair-task`: works on a task together with the user step by step.
- `solo-task`: agrees on acceptance criteria and the costly design decisions with the user, then does the task alone up to the agreed finish (commits, draft PR), checks every criterion and lists open questions in the final message.
- `agent-state`: keeps the state of a project the agent develops largely on its own in `.agent/`: goals and quality bar, features with acceptance criteria, decisions. The folder stays out of git, so the agent doesn't see it on its own: add a line to your global instructions, such as "If the project root has `.agent/`, load the `agent-state` skill".
- `dictated`: tells the agent that from now on the user may dictate messages by voice, so it restores misrecognized terms and replies in normal written style instead of the transcript's conversational one.

## Install

```sh
pnpm dlx skills add feytox/skills
```

Add `-s <name>` to install only some of them and `-a <agent>` to pick the agent. `reflect`, `handoff-resume`, `idiomatic`, `pair-task`, `solo-task` and `dictated` are meant to be called by hand as slash commands, for example `/pair-task fix the login test`. The agent also writes a handoff when you ask for one in words, for example "write a handoff at the end".
