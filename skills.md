# Claude Code Skills

Skills (also called custom slash commands) extend Claude Code's capabilities by providing specialized instructions and workflows. They follow the [Agent Skills](https://agentskills.io) open standard. Unlike built-in commands like `/help` or `/compact`, skills are prompt-based — Claude follows a detailed playbook and orchestrates work using its tools.

## Built-in Skills

| Skill | Purpose |
|-------|---------|
| `/batch <instruction>` | Large-scale parallel changes across a codebase; decomposes into 5–30 units, spawns worktree agents, opens PRs |
| `/claude-api` | Load Claude API/SDK reference; auto-triggers when code imports `anthropic`, `@anthropic-ai/sdk`, or `claude_agent_sdk` |
| `/debug [description]` | Troubleshoot current session by reading debug logs |
| `/loop [interval] <prompt>` | Run a prompt repeatedly on an interval (e.g., `/loop 5m check deployment status`) |
| `/simplify [focus]` | Review changed files for reuse/quality issues; spawns 3 parallel review agents |

## Creating Custom Skills

### Directory structure

```
.claude/skills/my-skill/
├── SKILL.md          # Required: frontmatter + instructions
├── reference.md      # Optional: detailed docs
├── examples.md       # Optional: usage examples
└── scripts/
    └── helper.py     # Optional: utility scripts
```

Skills can live in two places:

| Location | Path | Scope |
|----------|------|-------|
| **Personal** | `~/.claude/skills/<skill-name>/SKILL.md` | All your projects |
| **Project** | `.claude/skills/<skill-name>/SKILL.md` | Current project only |

### Minimal example

Create `.claude/skills/explain-code/SKILL.md`:

```yaml
---
name: explain-code
description: Explains code with visual diagrams and analogies
---

When explaining code:
1. Start with an analogy comparing to everyday life
2. Draw ASCII diagrams showing flow or structure
3. Walk through step-by-step execution
4. Highlight common gotchas
```

Invoke with `/explain-code`.

## SKILL.md Format

A `SKILL.md` file has two parts: YAML frontmatter and markdown instructions.

### Frontmatter options

| Field | Default | Purpose |
|-------|---------|---------|
| `name` | Directory name | Skill identifier (lowercase, numbers, hyphens; max 64 chars) |
| `description` | First paragraph | Tells Claude when to use the skill |
| `argument-hint` | — | Hint shown in autocomplete (e.g., `[issue-number]`) |
| `disable-model-invocation` | `false` | Set `true` to prevent Claude from auto-invoking |
| `user-invocable` | `true` | Set `false` to hide from `/` menu (Claude-only) |
| `allowed-tools` | — | Tools Claude can use without permission (e.g., `Read, Grep, Bash`) |
| `model` | — | Model override when skill is active |
| `context` | — | Set to `fork` to run in isolated subagent |
| `agent` | `general-purpose` | Subagent type: `Explore`, `Plan`, or `general-purpose` |

## Arguments and Substitutions

Skills can accept arguments when invoked:

```yaml
---
name: migrate-component
argument-hint: "<component> <from> <to>"
---

Migrate the $0 component from $1 to $2.
```

Usage: `/migrate-component SearchBar React Vue`

Available substitutions:

| Variable | Value |
|----------|-------|
| `$ARGUMENTS` | Full argument string |
| `$0`, `$1`, `$2`... | Positional arguments |
| `${CLAUDE_SESSION_ID}` | Current session ID |
| `${CLAUDE_SKILL_DIR}` | Directory containing the skill |

## Dynamic Context Injection

Execute shell commands at invocation time with the `!` prefix inside backticks:

```markdown
PR diff: !`gh pr diff`
PR comments: !`gh pr view --comments`
```

The command output replaces the placeholder before Claude processes the prompt.

## Controlling Invocation

**Manual only** — prevent Claude from auto-invoking (useful for side effects like deploy):

```yaml
disable-model-invocation: true
```

**Claude only** — hide from the `/` menu (background knowledge):

```yaml
user-invocable: false
```

**Restrict tools** — limit what a skill can do:

```yaml
allowed-tools: Read, Grep, Glob
```

## Subagent Execution

Run a skill in an isolated context:

```yaml
---
name: deep-research
description: Research a topic thoroughly
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly and summarize findings with specific file references.
```

## Examples

### Deploy skill (manual trigger)

```yaml
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
---

Deploy $ARGUMENTS to production:

1. Run the test suite
2. Build the application
3. Push to the deployment target
4. Verify the deployment succeeded
```

### API conventions skill (reference knowledge)

```yaml
---
name: api-conventions
description: API design patterns for this codebase
user-invocable: false
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

### Recurring monitoring

```
/loop 5m /check-deploy
```

Runs the `check-deploy` skill every 5 minutes.

## Nested Discovery

Claude Code discovers skills in nested `.claude/skills/` directories. In a monorepo, if you're editing `packages/frontend/src/App.tsx`, Claude also looks in `packages/frontend/.claude/skills/`. This lets each package define its own skills.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Skill not triggering | Make the description keywords match user language; invoke directly with `/skill-name` |
| Triggers too often | Make the description more specific; add `disable-model-invocation: true` |
| Claude doesn't see all skills | Skill descriptions share a character budget (~2% of context window); set `SLASH_COMMAND_TOOL_CHAR_BUDGET` env var to override |
