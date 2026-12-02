---
name: physics-paper-workflow
description: >-
  Master canon and stage map for writing a physics paper from initial claims to
  submission. Organizes the paper-writing recipe across claims, figures,
  abstract, outline, drafting, revision, and cover letter, and routes each stage
  to its focused canon or editing skill. Use when planning a paper, deciding
  what to work on next, checking overall manuscript readiness, or coordinating
  multiple stages of paper writing.
---

# Physics paper workflow

*"Congratulations, and welcome to paper torture!" — Bill Phillips, ca. 2001*

This skill is the **master canon and stage map** for writing a physics paper—theoretical, analytical, computational, or experimental. It states why each stage comes in its order, the core questions that govern the whole manuscript, and which sibling skill holds the detailed canon or editing harness for each step.

## Why the order matters

Writing the paper is the time to analyze, digest, reflect, and think about next steps—when the authors know something new and important that no one else does yet.

Three principles govern the entire process:

1. **"So, what do your results *really* mean?"** You never want to be unable to answer that question. If the meaning of a result is still fuzzy, no amount of sentence polishing will fix the paper.
2. **"Is there any way I could still be wrong? How would I know?"** Ask this before and during writing. Identify every regime boundary, neglected process, competing explanation, or unverified assumption before a referee has to.
3. **Decide what to say before writing prose.** The more time spent discussing and locking down what the paper claims, what the figures show, and how the outline leads the reader through the argument, the faster the manuscript gets finished—and the less likely a drafted section ever has to be scrapped.

## The recipe and skill map

Work from the core outward. Do not draft running prose before the claims, the figure sequence, and the outline are settled.

| Stage | Deliverable | Done when | Canon / skill to read |
|---|---|---|---|
| **0. Project setup & vocabulary** | Self-contained manuscript folder (`Manuscript/`) and optional reproducibility folder (`Code-and-Data/`), shared `macros.tex`, and locked terminology in `project-vocabulary.json` | One macro per symbol in `macros.tex`, one approved name per concept in `project-vocabulary.json`, and clean `.latex-out/` compilation | **[`latex-project-init`](../latex-project-init/SKILL.md)**, **[`physics-vocabulary`](../physics-vocabulary/SKILL.md)** |
| **1. Claims & target venue** | The short list of single-breath claims (publication manuscript: `WRITING_GUIDE.md` or `manuscript-plan.md`, outside `Manuscript/`; notes workspace: `Sections/claims.tex`) and a tentative target journal | Reading *"Here's a preprint of my latest work, where we showed…"* with the claims gives a clear, compelling pitch; you have answered *"Got claims? Good, you are 90% finished already!"* | **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)** |
| **2. Figures & tables** | The sequence of figures and tables (or detailed placeholders with their content, purpose, and main-text symbols fixed) examined critically in concert with the claims | The figures and captions, read alone in order, tell the story; you can give the elevator pitch solely by pointing at the figures; every figure backs a claim and no main claim that needs visual or quantitative proof lacks one | **[`physics-paper-figures`](../physics-paper-figures/SKILL.md)** (`SKILL.md`, **[`caption.md`](../physics-paper-figures/caption.md)**) |
| **3. Abstract** | The abstract (or Nature-style opening summary paragraph) written from the top claims and figures of merit | States why the work was done, the top ~3 claims in modest technical language, and key figures of merit within the journal's exact word/character limit | **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** |
| **4. Detailed outline & main/appendix split** | A 1–2 page, 2–3 level idea-by-idea outline in the publication claims file (`WRITING_GUIDE.md` or `manuscript-plan.md`, outside `Manuscript/`): the 4-paragraph Introduction blueprint, section questions and page shares, and the allocation between main text and appendices/supplement | The order of presentation leads the reader through the argument without gaps; what is needed to *believe* the claims is in the main text, and what is needed to *replicate or referee* the work is in the appendices/supplement | **[`physics-paper-outline`](../physics-paper-outline/SKILL.md)** |
| **5. First draft** | The outline turned into section text (optionally via an intermediate one-claim-per-bullet pass where each bullet carries its source pointer before conversion to prose) | Each paragraph states its question/point, why it *has* to be this way, and its conclusion; every sentence obeys the language and math canons; the author still believes the claims after looking back at them every ~15 minutes | **[`physics-paper-outline`](../physics-paper-outline/SKILL.md)**, **[`physics-language-principles`](../physics-language-principles/SKILL.md)** |
| **6. Authorship & acknowledgments** | Agreed author list, contributions, and funding/colleague acknowledgments | Finalized among the lead authors, PI, and co-authors *before* sending the manuscript out for broader comments | **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** |
| **7. Revise, align & finalize appendices** | Polished main text and appendices/supplement circulated to co-authors; rewritten Introduction and Conclusion/Discussion | Every passage passes the language, terminology, and formal-validity canons; if the Conclusion states the claims more clearly than the Introduction, the Introduction and Abstract are revised to match | **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** (bookend sync), **[`physics-paper-editing`](../physics-paper-editing/SKILL.md)** ($\le 12$ sentences), **[`physics-paper-editing-section`](../physics-paper-editing-section/SKILL.md)** (sections), **[`physics-paper-author-read`](../physics-paper-author-read/SKILL.md)** (author diffs) |
| **8. Cover letter & submission** | Plain-language cover letter built from the claims list, plus verified funding, conflict-of-interest, and data/code availability statements | Ready to submit | **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** |

## Canon skills vs. harness skills

This suite separates **canon skills** (what the paper and its language should be, with `Detect` diagnostics and anti-patterns) from **harness skills** (operational workflows, scripts, and multi-agent review gates):

| Layer | Skills | When to cite |
|---|---|---|
| **Stage canons** | **`physics-paper-workflow`**, **`physics-paper-claims`**, **`physics-paper-figures`** (`SKILL.md`, `caption.md`), **`physics-paper-outline`**, **`physics-paper-framing`** | When planning, drafting, or critiquing a stage of the paper (claims, figures and captions, abstract, outline, intro/conclusion alignment, cover letter) |
| **Detailed language & math canon** | **`physics-language-principles`** (`sentence.md`, `physical-lead.md`, `names-and-symbols.md`, `math.md`, `narrative.md`) | Whenever explaining, deriving, naming, writing, or reviewing physics or mathematics prose |
| **Operational harnesses** | **`physics-paper-editing`**, **`physics-paper-editing-section`**, **`physics-paper-author-read`**, **`physics-vocabulary`**, **`latex-project-init`** | When running a structured editing round, reviewing an author's commit/comments with a pattern sweep, checking/renaming registered vocabulary, or scaffolding a LaTeX repository |

## Whole-paper invariants

Across every stage of the recipe:

- **Names carry over; sentences do not.** Reuse the locked terminology (`project-vocabulary.json`) and symbols (`macros.tex`) established in the research notes, but never copy-paste note sentences into the manuscript without rethinking what the sentence must do for the paper's reader at that spot.
- **Progressive specificity, not copy-paste repetition.** The paper states its core message in the Title, Abstract, Introduction ("In this work, we show…"), Figure takeaways, Section openings, and Conclusion. Each pass increases in technical specificity as the reader acquires the paper's objects and notation.
- **Traceable provenance.** Every quantitative claim, figure, and table in the manuscript traces to a named derivation, appendix statement, or script and data key; keep internal editorial rulings in project-level guide files (`WRITING_GUIDE.md`, `RULINGS.md`, `PROGRESS.md`) rather than cluttering co-author-facing `.tex` comments.
