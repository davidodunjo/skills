# Skills

My agent skills and [global instructions](core/AGENTS.md).

## Groups

- **[thinking](skills/thinking):** work out what I want and whether it's the right problem.
- **[quality](skills/quality):** hold the work to an expert's standard.
- **[communicating](skills/communicating):** write, explain, draw and lay out documents.
- **[code](skills/code):** write code and publish it.
- **[interfaces](skills/interfaces):** design and build what people use.
- **[games](skills/games):** design and model game characters.
- **[skills](skills/skills):** write and improve these skills.

## Install skills

Run this command to install or refresh all skills globally for Codex and Claude Code.

```sh
bunx skills add davidodunjo/skills -g -a codex claude-code --skill '*' -y
```

## AGENTS.md setup

Clone this repo and keep it in place. Link `~/.codex/AGENTS.md` and `~/.claude/CLAUDE.md` to [core/AGENTS.md](core/AGENTS.md) using symbolic links. Respect `CODEX_HOME` and `CLAUDE_CONFIG_DIR` if set. Back up any files you replace and verify both links.
