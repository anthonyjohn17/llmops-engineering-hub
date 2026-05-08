# Skills

Project-level slash commands for Claude Code. Each skill activates a focused mode of interaction with the LLMOps Engineering Hub tailored to a specific working context.

## Usage

```
/project:engineer <question or task>
/project:pm <question or task>
/project:recruiter <question or task>
```

## Skills

| Command | Mode | Use When |
|---|---|---|
| `/project:engineer` | AI Engineer | Navigating the LLMOps stack, finding patterns, writing implementations, cross-referencing tools |
| `/project:pm` | AI PM | Product decisions, LLM feature specs, tradeoff analysis, stakeholder communication |
| `/project:recruiter` | Portfolio / Recruiter | Interview prep, portfolio summaries, explaining depth to hiring managers |

## File Locations

Skill definitions live in `skills/` (documentation) and are mirrored in `.claude/commands/` (active Claude Code invocation).

| Skill file | Command file |
|---|---|
| `skills/engineer.md` | `.claude/commands/engineer.md` |
| `skills/pm.md` | `.claude/commands/pm.md` |
| `skills/recruiter.md` | `.claude/commands/recruiter.md` |
