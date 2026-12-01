# Skills

Ways of thinking and working, written as skills for AI coding agents. Each one is a small `SKILL.md` that works in
[Claude Code](https://claude.com/claude-code), [OpenAI Codex](https://developers.openai.com/codex/skills) and
[OpenCode](https://opencode.ai).

## Skills

**Thinking**

- **[rick-rubin](./skills/rick-rubin/SKILL.md)**: less, but better. Cut what doesn't earn its place.
- **[ferriss](./skills/ferriss/SKILL.md)**: compress a stuck decision into one cheap, testable bet with the downside priced. *(Renamed from `tim-ferris`; re-link it if you installed the old name.)*
- **[odysseus](./skills/odysseus/SKILL.md)**: find one ethical, non-obvious leverage move instead of more force.
- **[explain-simply](./skills/explain-simply/SKILL.md)**: transfer a working mental model, then check it with one question.

**Operating**

- **[scout](./skills/scout/SKILL.md)**: read-only investigation with a fixed evidence contract: cited, capped, no mutations.
- **[preflight](./skills/preflight/SKILL.md)**: go/no-go gate before anything costly or hard to undo.
- **[retrospective](./skills/retrospective/SKILL.md)**: find the first decision where things went wrong, and the smallest fix.

**Audio**

- **[reaper](./skills/reaper/SKILL.md)**: work safely with the REAPER DAW: .rpp files, ReaScript, ReaPack, command-line renders.

## Install

Clone the repo, then symlink the skills you want.

```bash
git clone https://github.com/Babinci/skills-unique-thinkers.git ~/repos/skills

# Claude Code
ln -s ~/repos/skills/skills/rick-rubin ~/.claude/skills/rick-rubin

# Codex
ln -s ~/repos/skills/skills/rick-rubin ~/.agents/skills/rick-rubin

# OpenCode reads ~/.claude/skills/ automatically, no extra step.
```

## Open source, contributions welcome

MIT. Use them, change them, send back what you learned. A new skill needs three things: when to use it, what it
refuses to do, and one worked example.

## License

MIT
