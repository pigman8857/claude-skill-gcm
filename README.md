# gcm — Git Commit Message Skill for Claude Code

A [Claude Code](https://claude.ai/code) skill that generates properly formatted git commit messages following the [Conventional Commits](https://www.conventionalcommits.org/) standard.

## What Is It?

When you trigger this skill, Claude will:

1. Inspect your staged changes (`git diff --staged`)
2. Determine the appropriate commit type and scope
3. Propose a commit message and ask two follow-up questions:
   - Is this a breaking change?
   - Do you want to add a body explaining why?
4. Present the final commit command — and **wait for your explicit confirmation** before running it

It never commits automatically and never adds AI attribution to your messages.

## Features

- All 11 commitlint types: `feat` | `fix` | `docs` | `style` | `refactor` | `perf` | `test` | `build` | `ci` | `chore` | `revert`
- Breaking change support via `!` and `BREAKING CHANGE:` footer
- Multi-line body support via heredoc
- `revert` type with `Reverts commit <hash>` footer
- Mixed-type detection — suggests splitting commits when changes span different concerns
- Nothing-staged guard — stops early with a helpful message if nothing is staged

## Prerequisites

- [Claude Code](https://claude.ai/code) CLI installed and authenticated
- Git installed and available in your PATH

## Installation

### 1. Locate your Claude skills directory

```bash
ls ~/.claude/skills/
```

If the `skills/` directory doesn't exist, create it:

```bash
mkdir -p ~/.claude/skills
```

### 2. Copy the skill

```bash
mkdir -p ~/.claude/skills/gcm
cp SKILL.md ~/.claude/skills/gcm/SKILL.md
```

### 3. Reload plugins in Claude Code

In your Claude Code session, run:

```
/reload-plugins
```

The skill is now active and will trigger automatically when you say `gcm`, `git commit -m`, `make a commit message`, or `write a commit`.

## How to Use

Stage your changes as usual, then ask Claude:

```
gcm
```

or

```
make a commit message
```

Claude will inspect the diff and guide you through the rest.

### Example output

```
feat(auth): add JWT refresh token support

Is this a breaking change? (yes/no)
Do you want to add a body explaining why this change was made? (yes/no)
```

If you answer yes to the body question, Claude will ask you to describe the reason and generate:

```bash
git commit -m "$(cat <<'EOF'
feat(auth): add JWT refresh token support

Added because mobile clients require token refresh without
re-authentication to avoid disrupting active sessions.
EOF
)"
```

It will not run the commit until you explicitly say so (e.g. "run it", "commit now", "yes go ahead").

## Commit Types Reference

| Type | When to Use |
|------|-------------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only |
| `style` | Formatting, whitespace, semicolons (no logic change) |
| `refactor` | Code restructure without behavior change |
| `perf` | Performance improvement |
| `test` | Adding or fixing tests |
| `build` | Changes to build system or external dependencies |
| `ci` | Changes to CI/CD configuration |
| `chore` | Maintenance, dependencies, tool config |
| `revert` | Reverting a previous commit |

## License

MIT
