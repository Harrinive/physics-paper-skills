# Physics Paper-Writing Skills

Portable [Agent Skills](https://agentskills.io/specification) for planning, structuring, drafting, illustrating, and editing physics papers (theoretical, analytical, computational, and experimental). Designed for Cursor, Claude Code, OpenAI Codex, and Antigravity.

## Architecture

The suite separates **stage canons** (what each stage of the paper should achieve), the **detailed language & math canon** (sentence, object-choice, notation, formal validity, and narrative principles), and **operational harnesses** (multi-agent editing loops, author-diff sweeps, vocabulary checking, and LaTeX scaffolding):

| Skill folder | Layer | Purpose |
|---|---|---|
| [`physics-paper-workflow/`](physics-paper-workflow/SKILL.md) | Master stage canon | 9-stage recipe (Stages 0–8) from initial claims to cover letter |
| [`physics-paper-claims/`](physics-paper-claims/SKILL.md) | Stage 1 canon | Single-breath elevator-pitch claims, figures of merit, and non-claim anti-patterns |
| [`physics-paper-figures/`](physics-paper-figures/SKILL.md) | Stage 2 canon | Planning figures in concert with claims, Figure 1 design, journal typography, and [`caption.md`](physics-paper-figures/caption.md) |
| [`physics-paper-outline/`](physics-paper-outline/SKILL.md) | Stages 4–5 canon | 1–2 page idea-by-idea outline, 4-paragraph Introduction formula, main-text vs. appendix boundary, 3-move paragraph anatomy |
| [`physics-paper-framing/`](physics-paper-framing/SKILL.md) | Stages 3, 6–8 canon | Standard abstracts, Nature summary paragraphs, Conclusion → Introduction back-propagation, authorship, and cover letters |
| [`physics-language-principles/`](physics-language-principles/SKILL.md) | Language & math canon | Physics-first communication principles: `sentence.md`, `physical-lead.md`, `names-and-symbols.md`, `math.md`, `narrative.md` |
| [`physics-paper-editing/`](physics-paper-editing/SKILL.md) | Editing harness | Direct or reviewed editing for non-section passages ($\le 12$ sentences) |
| [`physics-paper-editing-section/`](physics-paper-editing-section/SKILL.md) | Editing harness | Section-scale physics-first editing for whole sections of any length or passages $>12$ sentences |
| [`physics-paper-author-read/`](physics-paper-author-read/SKILL.md) | Editing harness | Responds to an author's own edits and margin comments, with a full-paper pattern sweep |
| [`physics-vocabulary/`](physics-vocabulary/SKILL.md) | Vocabulary harness | JSON terminology registry (`project-vocabulary.json`), Markdown/LaTeX checker, and project-wide rename workflow |
| [`latex-project-init/`](latex-project-init/SKILL.md) | Scaffolding harness | Initializes Overleaf-mirrorable REVTeX `Manuscript/` + `Code-and-Data/` or `article` research-note workspaces |

## Install

Clone this repository and symlink (or copy) the skill folders into `~/.agents/skills/` (or your host's skill directory such as `~/.claude/skills/` or `~/.cursor/skills/`):

```bash
git clone https://github.com/Harrinive/physics-paper-skills.git
mkdir -p ~/.agents/skills
ln -sfn "$PWD/physics-paper-skills"/physics-* "$PWD/physics-paper-skills/latex-project-init" ~/.agents/skills/
```

## License

MIT — see [LICENSE](LICENSE).
