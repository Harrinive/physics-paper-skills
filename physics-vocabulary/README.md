# Physics vocabulary skill

Keeps the names of a physics project consistent. A JSON registry gives each term its
meaning, its approved names, and the wrong labels to avoid. `scripts/check_vocabulary.py`
finds those labels in Markdown and LaTeX, as the reader sees the text, and a read-only
agent finds unlisted shortenings. A rename changes the text and the registry together.
Start with [SKILL.md](SKILL.md).

## Install

Clone the physics paper-writing skill suite so the skill folders sit under `~/.agents/skills/` (or the matching folder of your host):

```bash
git clone https://github.com/Harrinive/physics-paper-skills.git
ln -s "$PWD/physics-paper-skills"/physics-* "$PWD/physics-paper-skills/latex-project-init" ~/.agents/skills/
```

It works alone and needs only `python3`. Installed next to
[../physics-paper-editing](../physics-paper-editing/SKILL.md) and
[../physics-paper-editing-section](../physics-paper-editing-section/SKILL.md),
it runs on every draft of a project that has a `project-vocabulary.json`.

## Supported hosts

The skill follows the [Agent Skills specification](https://agentskills.io/specification)
and is designed for Cursor, OpenAI Codex, and Claude Code. It contains no
host-specific instructions.
