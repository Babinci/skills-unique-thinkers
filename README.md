# skills

My custom skills for AI coding agents.

Written in the `SKILL.md` format, which works natively with [Claude Code](https://claude.com/claude-code), [OpenAI Codex](https://developers.openai.com/codex/skills), and [OpenCode](https://opencode.ai).

## Skills

- **[rick-rubin](./skills/rick-rubin/SKILL.md)** — Less, but better. Cut what doesn't earn its place.

## Install

Clone the repo, then symlink the skills you want.

```bash
git clone https://github.com/Babinci/skills.git ~/repos/skills

# Claude Code
ln -s ~/repos/skills/skills/rick-rubin ~/.claude/skills/rick-rubin

# Codex
ln -s ~/repos/skills/skills/rick-rubin ~/.agents/skills/rick-rubin

# OpenCode reads ~/.claude/skills/ automatically — no extra step.
```

## License

MIT
