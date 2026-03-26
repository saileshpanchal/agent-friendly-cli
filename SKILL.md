---
name: agent-friendly-cli
description: Guide for building CLI tools that AI agents can use effectively. Use this skill whenever creating a new CLI tool, adding commands or subcommands to existing CLIs, reviewing CLI design or UX, refactoring CLI argument parsing, or when the user mentions making a CLI "agent-friendly", "machine-readable", "automation-ready", or "scriptable". Also trigger when building developer tools, platform CLIs, deployment tools, or any command-line interface that agents or scripts will consume — even if the user doesn't explicitly say "agent-friendly". If someone is writing argparse, click, cobra, clap, or any CLI framework code, this skill applies.
---

# Building Agent-Friendly CLIs

AI agents interact with CLIs differently than humans. They can't press arrow keys, can't read spinners, and will retry failed commands. But they're excellent at parsing structured output, chaining commands, and self-correcting from clear error messages.

This skill helps you design CLIs that work well for both humans and agents. The principles are organized from most critical (agents literally can't function without these) to nice-to-have (makes agents more efficient).

---

## Core Principles

### 1. Non-Interactive by Default

If your CLI drops into a prompt mid-execution, an agent is stuck. It can't navigate menus or type "y" at the right moment. Every input must be passable as a flag.

Keep interactive mode as a fallback when flags are missing and a human is at the terminal — not the primary path.

```bash
# blocks an agent — no way to answer
$ mycli deploy
? Which environment? (use arrow keys)
  staging
  production

# works — all inputs as flags
$ mycli deploy --env staging
```

**Implementation pattern:** Check if stdin is a TTY. If flags are missing and stdin is a TTY, prompt interactively. If stdin is not a TTY (piped/scripted), error immediately with the missing flag name.

```python
if not args.env:
    if sys.stdin.isatty():
        args.env = prompt_user("Which environment?", choices=["staging", "production"])
    else:
        die("Error: --env is required\n  mycli deploy --env <staging|production>")
```

### 2. Structured Output

This is the single most important pattern. Agents parse JSON reliably; they struggle with human-formatted tables.

Every command should support `--output` (or `-o`) with at least `json` and `table` formats. Default to `table` for humans, but make `json` available for agents.

```bash
# human-friendly default
$ mycli service list
NAME        STATUS    REPLICAS
web         running   3
api         running   2
worker      stopped   0

# agent-friendly
$ mycli service list --output json
[
  {"name": "web", "status": "running", "replicas": 3},
  {"name": "api", "status": "running", "replicas": 2},
  {"name": "worker", "status": "stopped", "replicas": 0}
]
```

**Return data on success too.** Don't just print "done" — return the ID, URL, or whatever the next command in the chain needs.

```bash
$ mycli deploy --env staging --output json
{
  "deploy_id": "dep_abc123",
  "url": "https://staging.myapp.com",
  "status": "deployed",
  "tag": "v1.2.3",
  "duration_seconds": 34
}
```

### 3. Stderr vs Stdout Separation

Data goes to stdout. Diagnostics, progress, and logs go to stderr. This lets agents pipe stdout to the next command without noise.

```bash
# stdout: just the deploy ID
# stderr: progress info
$ mycli deploy --env staging 2>/dev/null
dep_abc123

# agents can chain cleanly
$ mycli deploy --env staging | mycli status --deploy-id -
```

When `--output json` is set, be especially strict about this — no log lines or status messages should leak into stdout.

### 4. Progressive Help Discovery

Don't dump all documentation upfront. An agent runs `mycli`, sees subcommands, picks one, runs `mycli deploy --help`, and gets what it needs. No wasted context on commands it won't use.

Every subcommand gets a `--help`, and every `--help` includes examples. Examples do most of the work — agents pattern-match off concrete invocations faster than they parse descriptions.

```bash
$ mycli deploy --help
Deploy a service to the target environment.

Options:
  --env      Target environment (staging, production)  [required]
  --tag      Image tag (default: latest)
  --force    Skip confirmation prompt
  --dry-run  Preview changes without applying

Examples:
  mycli deploy --env staging
  mycli deploy --env production --tag v1.2.3
  mycli deploy --env staging --force
  mycli deploy --env production --dry-run
```

### 5. Actionable Errors with Exit Codes

If a required flag is missing, don't hang. Error immediately and show the correct invocation. Agents self-correct well when you give them something to work with.

Use distinct exit codes so agents can branch without parsing stderr:

| Code | Meaning | Agent action |
|------|---------|-------------|
| 0 | Success | Continue |
| 1 | General error | Read stderr, retry or escalate |
| 2 | Usage error (bad flags) | Fix invocation and retry |
| 3 | Auth error | Re-authenticate, then retry |
| 4 | Not found | Resource doesn't exist |
| 5 | Conflict | Resource already exists / state conflict |

```bash
# bad — hangs waiting for input
$ mycli deploy
(cursor blinks forever)

# good — fails fast with fix instructions
$ mycli deploy
Error: --env is required (exit 2)
  mycli deploy --env <staging|production>
  Available environments: mycli env list
```

### 6. Stdin and Pipelines

Agents think in pipelines. They want to chain commands and pipe output between tools. Support `--stdin` for reading from pipes, and make flags composable.

```bash
# pipe config in
$ cat config.json | mycli config import --stdin

# chain commands
$ mycli deploy --env staging --tag $(mycli build --output tag-only)

# use output of one command as input to another
$ mycli service list --output json | jq '.[].name' | xargs -I{} mycli service restart {}
```

Don't require positional args in weird orders. Prefer explicit flags over position-dependent arguments.

```bash
# hard for agents to get right
$ mycli copy source.txt dest.txt --recursive

# easier — explicit about what's what
$ mycli copy --src source.txt --dest dest.txt --recursive
```

---

## Safety Patterns

### 7. Idempotent Commands

Agents retry constantly. Network timeouts, context getting lost mid-task. Running the same command twice should produce the same result, not create duplicates or fail.

```bash
# first run
$ mycli deploy --env staging --tag v1.2.3
deployed v1.2.3 to staging (deploy_id: dep_abc123)

# second run — same command, no side effects
$ mycli deploy --env staging --tag v1.2.3
v1.2.3 already deployed to staging, no changes (deploy_id: dep_abc123)
```

Return the same output shape regardless of whether the action was performed or was a no-op. The agent shouldn't need to parse the message to know it succeeded.

### 8. --dry-run for Destructive Actions

Agents should be able to preview what a deploy, deletion, or migration would do before committing. The dry-run output should be structured enough to validate.

```bash
$ mycli deploy --env production --tag v1.2.3 --dry-run
Would deploy v1.2.3 to production:
  - Stop 3 running instances
  - Pull image registry.io/app:v1.2.3
  - Start 3 new instances
No changes made.

$ mycli deploy --env production --tag v1.2.3 --dry-run --output json
{
  "dry_run": true,
  "actions": [
    {"action": "stop", "target": "instances", "count": 3},
    {"action": "pull", "image": "registry.io/app:v1.2.3"},
    {"action": "start", "target": "instances", "count": 3}
  ]
}
```

### 9. --yes / --force to Skip Confirmations

Humans get "are you sure?" prompts. Agents pass `--yes` to bypass them. Make the safe path the default, but allow explicit bypassing.

```bash
# human flow — confirmation prompt
$ mycli service delete --name web
Delete service "web"? This cannot be undone. [y/N]

# agent flow — explicit opt-in to skip
$ mycli service delete --name web --yes
Deleted service "web"
```

---

## Consistency Patterns

### 10. Predictable Command Structure

Pick a pattern and use it everywhere. If an agent learns `mycli service list`, it should be able to guess `mycli deploy list` and `mycli config list`.

The `resource verb` pattern works well:

```bash
mycli service list
mycli service create --name web --image nginx
mycli service delete --name web
mycli service describe --name web

mycli deploy list
mycli deploy create --env staging --tag v1.2.3
mycli deploy describe --id dep_abc123
mycli deploy rollback --id dep_abc123
```

Consistent flag names matter too. If `--env` means environment in one command, don't use `--environment` or `--target` elsewhere.

### 11. Auth Without Interaction

Never require interactive login flows. Agents can't open browsers for OAuth or type passwords at prompts. Support multiple auth methods in priority order:

```bash
# 1. Flag (highest priority)
$ mycli --token sk-abc123 service list

# 2. Environment variable
$ MYCLI_TOKEN=sk-abc123 mycli service list

# 3. Config file
$ mycli auth configure --token sk-abc123  # writes to ~/.mycli/config
$ mycli service list  # reads from config

# clear error when no auth is found
$ mycli service list
Error: No authentication configured (exit 3)
  Set MYCLI_TOKEN or run: mycli auth configure --token <token>
```

---

## Efficiency Patterns

### 12. Pagination

Don't dump 10,000 results into an agent's context window. Support `--limit`, `--offset`, and ideally cursor-based pagination.

```bash
$ mycli logs list --limit 20
$ mycli logs list --limit 20 --cursor "eyJpZCI6MTAwfQ=="

# JSON output includes pagination metadata
$ mycli logs list --limit 20 --output json
{
  "items": [...],
  "pagination": {
    "total": 1847,
    "limit": 20,
    "next_cursor": "eyJpZCI6MTIwfQ=="
  }
}
```

### 13. Verbosity Control

Let agents control signal-to-noise. Default output should be concise. `--quiet` for just the essential value, `--verbose` for debugging.

```bash
# default — useful summary
$ mycli deploy --env staging
deployed v1.2.3 to staging (dep_abc123)

# quiet — just the value an agent needs
$ mycli deploy --env staging --quiet
dep_abc123

# verbose — full debug output (to stderr)
$ mycli deploy --env staging --verbose
[DEBUG] Resolving environment "staging"...
[DEBUG] Found cluster: us-east-1-staging
[DEBUG] Pulling image registry.io/app:latest...
deployed v1.2.3 to staging (dep_abc123)
```

### 14. Machine-Readable Progress

For long operations, emit structured progress to stderr instead of spinner animations. Agents can parse JSON progress; they can't read \r-overwritten lines.

```bash
# bad — spinner that overwrites itself
$ mycli deploy --env production
⠋ Deploying...

# good — structured progress on stderr
$ mycli deploy --env production 2>&1 >/dev/null
{"step": "pulling_image", "progress": 0.45, "message": "Pulling registry.io/app:v1.2.3"}
{"step": "stopping_old", "progress": 0.60, "message": "Stopping 3 instances"}
{"step": "starting_new", "progress": 0.90, "message": "Starting 3 instances"}
{"step": "complete", "progress": 1.0, "message": "Deployed successfully"}
```

### 15. Programmatic Discovery

Let agents discover available commands and flags programmatically, not by parsing `--help` text.

```bash
$ mycli commands --output json
{
  "commands": [
    {
      "name": "service",
      "subcommands": ["list", "create", "delete", "describe"],
      "description": "Manage services"
    },
    {
      "name": "deploy",
      "subcommands": ["create", "list", "describe", "rollback"],
      "description": "Manage deployments"
    }
  ]
}

$ mycli service create --describe-flags --output json
{
  "flags": [
    {"name": "--name", "type": "string", "required": true, "description": "Service name"},
    {"name": "--image", "type": "string", "required": true, "description": "Container image"},
    {"name": "--replicas", "type": "int", "default": 1, "description": "Number of replicas"}
  ]
}
```

### 16. Versioned Output Schemas

When `--output json` changes shape, agents break. Include a schema version so agents can detect and adapt to changes.

```bash
$ mycli service list --output json
{
  "api_version": "v2",
  "items": [...]
}

# or support explicit version requests
$ mycli service list --output json --api-version v1
```

---

## Quick Reference Checklist

Use this when building or reviewing a CLI. Each item is independent — you don't need all of them, but more is better.

### Must-Have (agents can't function without these)
- [ ] All inputs accepted as flags (no mandatory interactive prompts)
- [ ] `--output json` on every command that returns data
- [ ] Stdout for data, stderr for diagnostics
- [ ] `--help` on every subcommand with examples
- [ ] Fail fast with actionable error messages
- [ ] Distinct exit codes (0 success, 2 usage, 3 auth, 4 not found)
- [ ] Auth via env vars / config files / `--token` flag

### Should-Have (agents work much better with these)
- [ ] `--dry-run` for destructive actions
- [ ] `--yes` / `--force` to skip confirmations
- [ ] Idempotent commands (safe to retry)
- [ ] Consistent `resource verb` command structure
- [ ] Return structured data on success (IDs, URLs)
- [ ] `--quiet` mode for minimal output
- [ ] Pagination (`--limit`, `--cursor`)

### Nice-to-Have (makes agents more efficient)
- [ ] `--stdin` flag for pipe-friendly input
- [ ] Machine-readable progress on stderr
- [ ] Programmatic command/flag discovery (`--describe-flags`)
- [ ] Versioned output schemas
- [ ] `--verbose` / `-v` for debug output
- [ ] TTY detection for automatic interactive/non-interactive mode
