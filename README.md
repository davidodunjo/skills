# Skills

My agent skills and [global instructions](core/AGENTS.md).

## Install skills

Run this command to install or refresh all skills globally for Codex and Claude Code.

```sh
bunx skills add davidodunjo/skills -g -a codex claude-code --skill '*' -y
```

## AGENTS.md setup

Clone this repo and keep it in place. Link `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md` to [core/AGENTS.md](core/AGENTS.md) using symbolic links. Respect `CODEX_HOME` and `CLAUDE_CONFIG_DIR` if set. Back up any files you replace and verify both links.
