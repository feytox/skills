# Skills for coding agents

Use these skills to work through a change with an agent, pick it up in a fresh session, or improve the instructions the agent follows.

## Installation

From your project directory, run the installer and choose the skills you want.

```fish
pnpm dlx skills add feytox/skills
```

To install a specific skill for Codex, pass the skill and agent names.

```fish
pnpm dlx skills add feytox/skills -s context-audit -a codex
```

## Working on a task

- [pair-task](skills/pair-task/SKILL.md) works through a change with you step by step and explains the design choices along the way.
- [solo-task](skills/solo-task/SKILL.md) agrees on acceptance criteria, costly decisions and a stopping point with you, then carries the task through to that point.
- [idiomatic](skills/idiomatic/SKILL.md) reviews a design or implementation against established practice and explains the tradeoffs.
- [dictated](skills/dictated/SKILL.md) helps the agent interpret speech-to-text errors when you dictate and keeps its replies in written prose.

## Continuing across sessions

- [handoff](skills/handoff/SKILL.md) writes the context a fresh session needs to continue unfinished work. Start the next session with [handoff-resume](skills/handoff-resume/SKILL.md) to check the handoff against the repository and see where to pick up.
- [agent-state](skills/agent-state/SKILL.md) keeps project goals, feature acceptance criteria and decisions in `.agent/`. To load it across sessions, add this line to your agent instructions: "If the project root contains `.agent/`, load the `agent-state` skill."

## Maintaining agent instructions

- [context-authoring](skills/context-authoring/SKILL.md) guides the agent when writing prompts, skills and instruction files. It helps decide which rules to keep and where they belong.
- [context-audit](skills/context-audit/SKILL.md) reviews existing instructions against current Anthropic guidance and proposes edits you can accept individually. Ask for it explicitly, for example "Use context-audit to review AGENTS.md".
- [reflect](skills/reflect/SKILL.md) looks back over a session for corrections and preferences worth carrying forward and suggests where to record them.
