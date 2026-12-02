---
name: physics-paper-outline
description: >-
  Canon for outlining and structuring a physics paper before and during first-draft
  writing. Covers the 1-2 page idea-by-idea outline, the 4-paragraph Introduction
  formula, the progressive specificity ladder, the Main-text vs. Appendix/Supplement
  boundary, the one-claim-per-bullet bridge, and paragraph-level argument
  construction. Use when planning a paper's structure, outlining sections,
  deciding what belongs in the main text vs. appendices, or drafting from an
  outline.
---

# Physics paper outline and structure

This skill is the **canon for outlining, structuring, and drafting the argument of a physics paper**—theoretical, analytical, computational, or experimental. It covers Stages 4 and 5 of **[`physics-paper-workflow`](../physics-paper-workflow/SKILL.md)**.

In a publication manuscript the outline is the 1–2 page plan in `WRITING_GUIDE.md` or `manuscript-plan.md`, outside `Manuscript/` ([`latex-project-init`](../latex-project-init/SKILL.md)).

Detailed sentence, object-choice, math, and passage-flow rules live in **[`physics-language-principles`](../physics-language-principles/SKILL.md)** (especially [narrative.md](../physics-language-principles/narrative.md) Group 2 for passage-level checks).

## Why and how to outline

Write the outline out before drafting running prose; it saves massive rewriting later.

- **Length and depth:** 1–2 pages long, with 2–3 levels of subdivision.
- **Idea by idea, not word by word:** The outline need not script every sentence of every paragraph, but it must go **idea by idea**. Its real purpose is to force you to think through the **order of presentation**—how you will lead the reader step by step through your argument.
  Detect: an outline whose items are bare topic nouns (*"Background"*, *"Numerical results"*, *"Error analysis"*) instead of the specific physical idea or claim established at each step, or mega-bullets that pack an entire subsection into one paragraph-length item and hide the transitions between steps.
- **Physical motivation before formal constructions or theorems:** Never posit a new construction, effective quantity, or regime of the paper cold. Lead the reader through the causal chain: (1) the physical goal or simple baseline expectation, (2) the physical complication or surprise that makes the baseline insufficient (warning the reader before a transition), (3) the physical or operational meaning of the new concept, and only then (4) the mathematical recipe to compute it or the theorem that characterizes it. In early overviews and roadmaps, gloss a named property by what it means physically (and any governing material or physical scale), not by the characterization theorem proved later.
  *Bound:* Given model inputs and standard field symbols belong to Setup without a separate motivation arc; this four-step chain applies to new constructions, effective parameters, regimes, and conditions introduced by the paper.
  Detect: for every bullet that defines a new quantity, configuration, or condition, check whether the mathematical construction or theorem appears before the physical need and meaning, or whether bullet $k+1$ relies on a concept that bullet $k$ has not yet motivated.
- **Section map and page budget:**
  - Start with three or four sentences stating the question the paper answers, the core answer, and the target reader.
  - For each section, state the **question it answers for the reader** on the route of the paper and its approximate share of the page budget.
  - Reading the section questions and main claims in order must give the complete logical argument of the paper.
  Detect: read only the section questions and their closing answers in sequence; if a step relies on an object or mechanism that no earlier section introduced, the outline is out of order or missing a bridge.

## The 4-paragraph Introduction formula

Most physics journals follow a four-part formula for the opening of the paper:

1. **Field and background:** Introduce the broader field and essential historical background, with references.
2. **The puzzle, bottleneck, or straw-man:** Pose the outstanding problem, limitation of existing methods, or tension in prior work (with references). Why wasn't what already existed enough?
3. **New concept or approach:** Introduce the new physical idea, mechanism, variable choice, or method that this paper brings to solve the problem, and why it works in principle.
4. **"In this work, we show…":** State what the paper achieves and demonstrates—repeating the **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)** at introduction-level specificity, referencing Figure 1 when one exists, and closing with a concise orientation to how the rest of the paper unfolds.

Detect: map the paragraphs of the Introduction onto moves 1–4; flag an Introduction that jumps from broad field history straight to *"In this work, we..."* without naming the specific bottleneck in prior work (move 2) or the physical insight behind the new approach (move 3).

## The progressive specificity ladder

A paper states the same core findings multiple times: in the Title, the Abstract, the Introduction's *"In this work, we show…"* paragraph, the Figure takeaways, the Section openings/closings, and the Conclusion.

- **Increase specificity at each pass:** Each recurrence must add the level of precision that the reader has now earned:
  - *Title:* the subject, method/mechanism, and scope in a single phrase.
  - *Abstract:* why the work was done + top ~3 claims + crucial figures of merit in plain technical terms (**[`physics-paper-framing`](../physics-paper-framing/SKILL.md)**).
  - *Introduction (part 4):* how the approach works physically, what each part of the paper establishes, and how the pieces connect, without burying the reader in local notation or secondary numbers.
  - *Body sections:* exact definitions, equations, mechanisms, regimes, and quantitative comparisons.
  - *Conclusion / Discussion:* what the assembled results mean, their boundaries/limits, and what extensions or next steps they open.
- **Never copy-paste across passes:** Repeating the exact same sentence at the same level of detail across the Abstract, Introduction, caption, and body fails ([narrative.md](../physics-language-principles/narrative.md), redundancy and balance).
  Detect: align the statements of each main claim across Title, Abstract, Intro ¶4, body, and Conclusion; flag any two passes that repeat the same sentence or fail to step up in specificity.

## Main text vs. Supplement / Appendices

*"I know you are in love with this detail (and with all the others), but why?"*

### The two-way allocation rule

| Question | Where it belongs |
|---|---|
| Is this detail, derivation step, or check **essential for believing the argument or the claims**? | **Main text** |
| Is it **essential for replicating the calculation/experiment or refereeing the proofs and edge cases**? | **Supplement / Appendices** |
| Neither—it is stated only for an appearance of care, or a physicist sees it at once? | **Cut it** ([narrative.md](../physics-language-principles/narrative.md), carefulness carries the argument) |

Detect: for every technical condition, parameter table, or derivation step in the main text, ask where the main-text argument uses it to convince the reader. If the main text never uses it to establish a main claim, move it to an appendix or cut it.

### Structure and voice of appendices

Every appendix is planned with the outline and tied in `main.tex` to the specific main-text claim or section that rests on it. Appendices are of two kinds:

- **Supporting appendix (default):** Opens with one sentence naming the main-text claim or section it supports, then presents exact definitions, numbered requirements, lemmas/propositions, proofs, or numerical checks directly and lightly, with few connecting roadmaps.
- **New-story appendix:** Explores a self-contained extension, secondary regime, or minimal model and is written as a narrative like the main text.
- **The main text sets the wording:** An appendix that restates or formalizes a concept from the main text uses the **exact same names, phrases, and symbols** as the main text, adding only the formal conditions or domains the proof requires.
- **Numbered formal environments and proof-local symbols:** Give an appendix fact a numbered `lemma`, `proposition`, or `theorem` environment **if and only if** a later argument cites it, and never cite a step inside the proof of another result (promote that step to its own lemma if needed). Proof-local dummy letters must never reuse symbols reserved across the paper ([math.md](../physics-language-principles/math.md), formal statements).
  Detect: list every numbered `lemma`/`proposition`/`theorem` and verify at least one `\ref`/`\cref` to it; check every `\ref`/`\cref` inside proofs to ensure none targets an equation inside another proof; scan proof-local variables against `macros.tex`.

## From outline to first draft

Once the outline is settled, drafting follows five rules:

1. **Look back at the claims every ~15 minutes:** While writing, keep asking:
   - *Do I still believe my claims?*
   - *Did I just find a better way to say or phrase my claims?*
   - *Will someone else believe me, too?*
2. **Optional bullet-first bridge (for dense technical papers):** Before writing running prose, organize each section or subsection into `\paragraph*{...}` topic blocks of `keypoints` bullets, where each `\item` states **one complete claim or one logical step** (1–2 sentences) paired with a LaTeX comment naming its source (`% Source: App. B, Prop. B.2` or `% Script: <x>.py, data <x>.json, key <k>`). Do not pack a whole subsection into a single bullet. Verify that each bullet $(k)$ creates the physical question or need answered by bullet $(k+1)$ so reading the bullets alone gives a gap-free argument; this is the last stage where structural rearrangement is cheap.
3. **Section bookends and the Setup boundary:**
   - Each main-text section opens with the question it answers and its place on the route of the paper, and closes with what the reader now has and what is still missing.
   - **Setup = given + minimal bookkeeping only:** A Setup section states only what is given and the minimal bookkeeping needed across sections; **new constructions built on them belong to the later sections that motivate and use them**. After the rest of the paper is drafted, trim Setup so it defines **only** what later sections actually use.
   Detect: list every definition and symbol introduced in the Setup section; if an item is a new construction of the paper or is used in only one later section, move it to that section; if it is never used in the main text, move it to the appendix that uses it or cut it.
4. **Never change definitions on the reader:** Keep one name and one symbol for each concept from first page to last (*"is it a cavity or a resonator?"*); lock terms in `project-vocabulary.json` and check with **[`physics-vocabulary`](../physics-vocabulary/SKILL.md)**.
5. **The three-move paragraph anatomy ([narrative.md](../physics-language-principles/narrative.md), paragraph arc and reader assumptions):**
   - Always ask: *What would a typical reader assume here? How does this run contrary to conventional wisdom, or their beliefs?*
   - **In each paragraph:**
     1. **Tell them what you are going to tell them** — a clear topic sentence, often framed by posing the question the reader has next (*"So you might now be thinking, could X be true?"*).
     2. **Tell them why it *has* to be this way** — the physical mechanism, mathematical relation, or figure evidence that forces the answer.
     3. **Tell them what conclusion you have reached** — where the paragraph leaves the argument.
   Detect: read only the first and last sentences of each paragraph in a section; if a paragraph opens with a chronological procedure step or closes without stating what the step establishes for the argument, reshape it around the three moves.

## Anti-patterns

| Anti-pattern | Shape instead |
|---|---|
| Jumping straight into section prose without a 1–2 page idea-by-idea outline | Write and review the 2–3 level outline first so the argument order is settled |
| Introduction reviews the whole history of the field without a sharp puzzle/straw-man | Use the 4-paragraph formula: Field → Puzzle/limitation → New concept → *"In this work, we show…"* |
| Abstract, Intro ¶4, and Conclusion repeat the same sentences at the same specificity | Step up technical specificity at each pass as the reader gains context |
| Main text bogged down in completeness conditions, routine algebra, or replication parameters | Keep what is needed to *believe* the claims in the main text; move replication and refereeing material to appendices |
| Setup section defines a zoo of symbols, formal properties, or new constructions before they are motivated | Keep Setup to what is given + shared bookkeeping; move new constructions to the sections that motivate them and trim unused items after drafting |
| Packing a whole subsection into one long multi-claim bullet that hides missing logical links | Split into `\paragraph*{...}` blocks of single-claim bullets (1–2 sentences each) so every step-to-step transition is explicit |
| Positing a mathematical construction cold or substituting a characterization theorem for a physical definition | Lead from physical goal → baseline limitation → physical meaning of the object → mathematical recipe or characterization theorem |
| Paragraphs that dump facts chronologically without a topic question or conclusion | Structure each paragraph as: Topic/question → Why it *has* to be this way → Conclusion reached |

## Related skills

| Skill | Use |
|---|---|
| **[`physics-paper-workflow`](../physics-paper-workflow/SKILL.md)** | Master recipe and stage map across the whole paper |
| **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)** | The claims that the outline and every section must serve |
| **[`physics-paper-figures`](../physics-paper-figures/SKILL.md)** | The figure sequence around which the outline is built |
| **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** | Abstract, Nature summary paragraph, Intro ↔ Conclusion alignment, and cover letter |
| **[`physics-language-principles`](../physics-language-principles/SKILL.md)** | Sentence, story-bearing object, math, and passage-level language canon |
| **[`physics-vocabulary`](../physics-vocabulary/SKILL.md)** | Registry and checker to keep terminology uniform across sections and appendices |
| **[`physics-paper-editing-section`](../physics-paper-editing-section/SKILL.md)** | Section-scale review harness once a draft or bullet list is written |
| **[`latex-project-init`](../latex-project-init/SKILL.md)** | Where the publication outline is stored |
