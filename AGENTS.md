# AGENTS.md

Entry guide for AI coding agents working in this repository.

## Quick Start

- Read `.claude/CLAUDE.md` first for repository-wide operating guidance.
- Treat `.claude/` and `skills/` as the source of truth for detailed procedures and constraints.
- Keep this file lightweight. Use it as an index and routing layer.

## Where To Look

- Rules: `.claude/rules/`
- Skills (shared): `skills/`
- Commands: `.claude/commands/`

## Skill Usage

- If a user explicitly names a skill, use that skill for the task.
- If a request clearly matches a skill description, use that skill even without explicit naming.
- When multiple skills match, choose the minimum set and apply them in explicit order.

## Skill Index

- `agent-browser`: Browser automation for testing, screenshots, and data extraction
- `done`: Summarize session outcomes

Engineering workflows (review, PR creation, release, planning) come from the pstack plugin for Claude Code and are not provided to Codex through `skills/`.

## Documentation Strategy

- `AGENTS.md`: entry point, skill index, and pointers
- `.claude/CLAUDE.md`: canonical operational guidance
- `skills/`: shared skills consumed by both Codex and Claude via symlink
- `.claude/*`: detailed tool-specific workflows and assets (excluding shared skills)
