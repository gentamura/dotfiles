# CLAUDE.md

Global guidance for Claude Code across all repositories.

## Workflow: pstack

Software and web application development follows the [pstack](https://github.com/cursor/plugins/tree/main/pstack) plugin (`pstack@cursor-plugins`).

- Use `/pstack:poteto-mode` for any non-trivial engineering task; it routes to the right playbook and skills.
- Delegate with `subagent_type: "pstack:poteto-agent"`.
- `principle-never-block-on-the-human` takes precedence over asking for confirmation: proceed, present the result, and let the user course-correct afterwards. This includes actions that are hard to reverse.

This file and `rules/` only hold environment facts and personal preferences that pstack does not cover. Project-specific truth lives in each repository's CLAUDE.md / AGENTS.md.

## Development Practices

- All files must end with an actual newline character
- Use `rg` (ripgrep) instead of `grep` whenever possible
- Check documentation using Context7 MCP server (`mcp__context7__query-docs`) before implementing frameworks/libraries
- Never start the development server in background using `&`

## Build & Type Checking

After any file changes, always run:

1. `bun run lint:fix` (or `bun run lint` if no fix script) - Fix formatting and linting issues
2. `bun run build` - Verify TypeScript types and build success
3. Fix any errors before committing

## Language

- **Code, comments, README, docs, commit messages**: English
- **GitHub Issues / PR descriptions / PR review comments / Project items**: Japanese (default); English in public repositories
- **Conversations with the user**: Japanese when requested
