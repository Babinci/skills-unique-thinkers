# Skills

Mental frameworks from exceptional thinkers — distilled into AI skills.

Each skill translates a unique way of seeing the world into something an AI agent can apply: Rick Rubin's ruthless curation, Tim Ferriss's decision compression. Not productivity hacks. Not templates. Actual thinking models, made usable.

Works natively with [Claude Code](https://claude.com/claude-code), [OpenAI Codex](https://developers.openai.com/codex/skills), and [OpenCode](https://opencode.ai) via the `SKILL.md` format.

## Skills

- **[rick-rubin](./skills/rick-rubin/SKILL.md)** — Less, but better. Listen for what doesn't belong. Cut what doesn't earn its place.
- **[tim-ferris](./skills/tim-ferris/SKILL.md)** — Decision compression. Subtract options until one bet remains, test it small, price the downside first.

## Install

```bash
git clone https://github.com/Babinci/skills.git ~/repos/skills

# Claude Code
ln -s ~/repos/skills/skills/rick-rubin ~/.claude/skills/rick-rubin
ln -s ~/repos/skills/skills/tim-ferris ~/.claude/skills/tim-ferris

# Codex
ln -s ~/repos/skills/skills/rick-rubin ~/.agents/skills/rick-rubin
ln -s ~/repos/skills/skills/tim-ferris ~/.agents/skills/tim-ferris

# OpenCode reads ~/.claude/skills/ automatically — no extra step.
```

## License

MIT
