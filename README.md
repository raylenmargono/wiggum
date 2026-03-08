# ralph-wiggum

A Claude Code skill that sets up autonomous development loops using the [Ralph Wiggum technique](https://ghuntley.com/ralph/).

You describe what you want to build. The skill interviews you, generates a PRD, task list, and context prompt, then produces a `run.sh` that loops `claude -p` autonomously until the project is done — with full reasoning logs.

## Install

Copy the skill into your Claude Code skills directory:

```bash
# Global (all projects)
mkdir -p ~/.claude/skills
cp -r . ~/.claude/skills/ralph-wiggum/

# Or project-scoped
cp -r . your-project/.claude/skills/ralph-wiggum/
```

## Usage

In Claude Code, invoke the skill:

```
/ralph-wiggum
```

Or just describe what you want to build — the skill triggers on phrases like "set up an autonomous loop", "ralph wiggum", or "build this autonomously".

### What happens

1. **Interview** — Claude asks you questions about your project: tech stack, features, architecture, data model, edge cases. It keeps asking until it's confident an autonomous agent could build the whole thing without further input.

2. **Generate** — Once you confirm, it creates a `.ralph/` directory with:

| File | Purpose |
|------|---------|
| `prd.md` | Comprehensive product requirements document |
| `tasks.md` | Ordered, checkable task list with acceptance criteria |
| `context.md` | Self-contained prompt fed to `claude -p` each iteration |
| `run.sh` | Bash loop that drives the autonomous agent |

3. **Run** — Start the loop:

```bash
.ralph/run.sh
```

The agent reads the PRD and task list, checks git history for prior progress, implements the next task, verifies it, checks it off, commits, and loops. It stops automatically when all tasks are done.

## Logging

`run.sh` produces two log files in `.ralph/logs/`:

- **`ralph-YYYYMMDD-HHMMSS.log`** — Human-readable log with `[TOOL]` calls and text output
- **`ralph-YYYYMMDD-HHMMSS.jsonl`** — Raw stream-json with the full reasoning trail (every tool call, file operation, thinking step, and result)

Monitor in real time:

```bash
tail -f .ralph/logs/ralph-*.log
```

## How it works

The Ralph Wiggum technique is simple: a bash `while true` loop that repeatedly calls `claude -p` with the same prompt. The agent doesn't get conversation history between iterations — instead, it discovers its own progress by reading the filesystem and git history.

```
┌─────────────┐
│   run.sh    │
│  while true │──► claude -p context.md ──► reads tasks.md ──► implements next task
│             │                                                       │
│  checks for │◄── agent commits + checks off task ◄──────────────────┘
│  .ralph/DONE│
└─────────────┘
```

Key flags in `run.sh`:
- `--output-format stream-json` — captures full reasoning, not just final text
- `--verbose` — detailed tool call output
- `--dangerously-skip-permissions` — autonomous execution without prompts

## Outputs

```
your-project/
├── .ralph/
│   ├── prd.md          # What to build
│   ├── tasks.md        # Step-by-step plan (agent checks these off)
│   ├── context.md      # The prompt (fed to claude -p each iteration)
│   ├── run.sh          # The loop script
│   ├── DONE            # Created by agent when all tasks complete
│   ├── blockers.md     # Created by agent if it hits a blocker
│   └── logs/
│       ├── ralph-*.log   # Human-readable logs
│       └── ralph-*.jsonl # Raw JSON stream logs
└── ... (your project files, created by the agent)
```

## Requirements

- [Claude Code](https://claude.com/claude-code) CLI installed
- Python 3 (for the log parser in `run.sh`)

## License

MIT
