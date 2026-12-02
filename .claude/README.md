# Claude Code Configuration

Global Claude Code configuration. Engineering workflow (playbooks, review, TDD, shipping, principles) comes from the [pstack](https://github.com/cursor/plugins/tree/main/pstack) plugin; this directory only keeps environment facts and personal preferences.

## Structure

```text
.claude/
├── CLAUDE.md           # Global instructions (pstack entry point, build checks, language)
├── rules/              # Always-on personal preferences
└── commands/           # Non-engineering slash commands
skills/                 # Non-engineering skills (symlinked to ~/.claude/skills)
```

| Path | Contents |
|------|----------|
| `rules/development.md` | Formatting, tooling, dev server handling |
| `rules/git.md` | Staging policy, pre-commit checks, commit messages |
| `rules/react.md` | useEffect policy |
| `commands/session/done.md` | Session summary to Obsidian |
| `skills/done` | Session summary to Obsidian |
| `skills/agent-browser` | Browser automation |

Stack-specific rules (Drizzle, Terraform, etc.) belong in the repository that uses them.

## Setup

1. Clone dotfiles and link:

```bash
git clone https://github.com/gentamura/dotfiles.git ~/dotfiles
cd ~/dotfiles
.bin/install.sh link
```

`install_link.sh` symlinks `CLAUDE.md`, `README.md`, `rules/`, `commands/` and `skills/` into `~/.claude/` (not the whole directory, to preserve runtime data).

2. Install pstack:

```bash
claude plugin marketplace add cursor/plugins
claude plugin install pstack@cursor-plugins
```

Then run `/pstack:setup-pstack` to choose models per role. Auto-update is off for third-party marketplaces; update with `claude plugin update pstack@cursor-plugins`.

## License

MIT
