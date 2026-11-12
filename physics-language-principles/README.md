# physics-language-principles

Portable Agent Skill containing graduate-level physics and mathematics
language and communication principles: sentence clarity, terminology discipline,
passage flow, mathematical logic, caption prose, and physics-led selection of
story-bearing objects. It applies to chat, notes, documentation, and papers. It is
reference canon, not an editing pipeline.

In ordinary conversation the principles are applied silently. Content determines
which canon files apply; every principle in them is considered, and one that
would harm the text is set aside with a reason. Explicit drafting and editing can use the full private diagnostics
through the editing skills.

## Install

Clone the physics paper-writing skill suite and symlink or copy the skill folders into `~/.agents/skills/`:

```bash
git clone https://github.com/Harrinive/physics-paper-skills.git
ln -s "$PWD/physics-paper-skills"/physics-* "$PWD/physics-paper-skills/latex-project-init" ~/.agents/skills/
```

The skill needs only linked-file reading and works as a standalone communication,
writing, or review reference. For figure and table captions, it pairs with
[../physics-paper-figures/caption.md](../physics-paper-figures/caption.md); for a draft-first
physics editing loop, use its sibling [../physics-paper-editing](../physics-paper-editing/SKILL.md)
or [../physics-paper-editing-section](../physics-paper-editing-section/SKILL.md).

## Supported hosts

The skill follows the [Agent Skills specification](https://agentskills.io/specification)
and is designed for Cursor, OpenAI Codex, and Claude Code. No host-specific
adapter is needed because this package contains no delegation or lifecycle
instructions.

## Entry point

Read [SKILL.md](SKILL.md), then load only the relevant layer:

- [sentence.md](sentence.md) for any user-facing physics or mathematics prose;
- [physical-lead.md](physical-lead.md) for a new, renamed, normalized, or
  materially changed story-bearing object;
- [names-and-symbols.md](names-and-symbols.md) for choosing or introducing a
  name or symbol;
- [math.md](math.md) for equations, definitions, approximations, and logical
  claims;
- [narrative.md](narrative.md) for multi-paragraph explanations and manuscript
  passages;
- [../physics-paper-figures/caption.md](../physics-paper-figures/caption.md) for figure and table captions, read with the figure.

## License

MIT — see [LICENSE](LICENSE).
