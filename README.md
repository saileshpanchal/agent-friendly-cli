# Agent-Friendly CLI Skill

A Claude Code skill that guides developers in building CLI tools that AI agents can use effectively.

## What It Does

When you're writing CLI code (argparse, Click, Cobra, Clap, or any CLI framework), this skill automatically activates and guides you to implement patterns that make your CLI work well for both humans and AI agents.

## The Problem

Most CLIs assume a human is at the keyboard. They drop into interactive prompts, print spinners, return unstructured "Done!" messages, and use positional arguments. AI agents can't navigate menus, can't read spinners, and will retry failed commands constantly.

## What the Skill Covers

16 principles organized by priority:

### Must-Have (agents can't function without these)
- All inputs accepted as flags (no mandatory interactive prompts)
- `--output json` on every command that returns data
- Stdout for data, stderr for diagnostics
- `--help` on every subcommand with examples
- Fail fast with actionable error messages
- Distinct exit codes (0 success, 2 usage, 3 auth, 4 not found)
- Auth via env vars / config files / `--token` flag

### Should-Have (agents work much better with these)
- `--dry-run` for destructive actions
- `--yes` / `--force` to skip confirmations
- Idempotent commands (safe to retry)
- Consistent `resource verb` command structure
- Return structured data on success (IDs, URLs)
- `--quiet` mode for minimal output
- Pagination (`--limit`, `--cursor`)

### Nice-to-Have (makes agents more efficient)
- `--stdin` flag for pipe-friendly input
- Machine-readable progress on stderr
- Programmatic command/flag discovery (`--describe-flags`)
- Versioned output schemas
- `--verbose` / `-v` for debug output
- TTY detection for automatic interactive/non-interactive mode

## Installation

### Claude Code

Copy the `SKILL.md` file to your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/agent-friendly-cli
cp SKILL.md ~/.claude/skills/agent-friendly-cli/
```

The skill will automatically trigger when you're writing CLI code.

## Benchmark Results

Tested against 3 eval scenarios (deploy CLI, code review, config import) comparing with-skill vs without-skill output:

| Eval | With Skill | Without Skill | Delta |
|------|-----------|--------------|-------|
| Deploy CLI structure | 100% | 33% | **+67%** |
| CLI code review | 100% | 83% | **+17%** |
| Config import command | 80% | 40% | **+40%** |

The biggest improvements are in code generation — the skill ensures `--output json`, stderr/stdout separation, distinct exit codes, `--dry-run`, and TTY detection are included by default.

## License

MIT
