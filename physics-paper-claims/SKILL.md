---
name: physics-paper-claims
description: >-
  Canon for the core claims of a physics paper. Defines what makes a set of
  claims a clear, compelling elevator pitch ("Here's a preprint of my latest
  work, where we showed..."), what every claim must satisfy (single breath,
  conversational-technical language, figure of merit or exact condition, paired
  evidence, devil's-advocate check), and what is not a claim. Use when drafting,
  reviewing, or sharpening paper claims or claims.tex.
---

# Physics paper claims

*"So Robert, could you just stop crying and explain to me what the book you read is about?" — Jane Schoelkopf, ca. 1972*

This skill is the **canon for the claims of a physics paper**—theoretical, analytical, computational, or experimental. It is Stage 1 of **[`physics-paper-workflow`](../physics-paper-workflow/SKILL.md)**. Once you have your claims, you are 90% finished with the hardest intellectual work of the paper.

The claims list is `WRITING_GUIDE.md` or `manuscript-plan.md` in a publication manuscript (outside `Manuscript/`) and `Sections/claims.tex` in a notes workspace ([`latex-project-init`](../latex-project-init/SKILL.md)).

Detailed sentence, object, and math prose rules live in **[`physics-language-principles`](../physics-language-principles/SKILL.md)**; project terminology lives in **[`physics-vocabulary`](../physics-vocabulary/SKILL.md)**.

## What the claims of a paper are

The claims are an elevator pitch for a knowledgeable scientist who is unfamiliar with the work:

> *"Here's a preprint of my latest work, where we showed that [list of claims here]."*

Together, the claims answer six questions:

- **What did *you* learn?** What is the physical or mathematical insight you did not have before doing the work?
- **So, what do your results *really* mean?** You never want to be unable to answer that question.
- **Why should a reader spend their precious time looking at this?** What will they learn if they read it?
- **How does this extend the boundaries of knowledge?** Define the concrete way in which this work is a "first," a sharper bound, a unified explanation, or a new capability.
- **What does this now enable, suggest, or lead to as a next step?**
- **Is there any way I could still be wrong, and how would I know?** Every claim should survive a devil's-advocate check on its assumptions, neglected effects, or regime of validity.

## Kinds of valid claims

Not all claims are experimental or numerical measurements:

| Claim kind | What it states | Specificity anchor |
|---|---|---|
| **Result or mechanism** | A derived, simulated, or measured physical effect, law, or performance | A figure of merit, dimensionless number, scaling exponent, or quantitative comparison |
| **Concept, term, or framework** | A new term, variable choice, decomposition, or analytical framework for understanding | What the framework separates, computes, or makes transparent that prior treatments obscured |
| **Boundary, regime, or limit** | The boundaries or limits of what has been explored, a regime of validity, or a no-go trade-off | Which conditions cannot hold simultaneously, where an approximation breaks down, or what relaxing a condition enables |

**Fewer is better.** More claims are not better; clearer, more compelling, more interesting claims are better (typically 3–5 for a paper). Do not force an order of importance or precedence while first writing the claims down—their hierarchy and logical order become clear once the set is finished.

Alongside the claims, tentatively decide which journal the paper targets; that choice sets the figure dimensions (**[`physics-paper-figures`](../physics-paper-figures/SKILL.md)**), abstract format and length (**[`physics-paper-framing`](../physics-paper-framing/SKILL.md)**), and page budget (**[`physics-paper-outline`](../physics-paper-outline/SKILL.md)**).

## What every claim should be

- **Short, single sentence:** Written in conversational but technical language.
  Detect: a multi-sentence bullet or a sentence overloaded with nested clauses ([sentence.md](../physics-language-principles/sentence.md), principle 16).
- **Spoken in a single breath:** Easily read out loud in one breath without extra explanation, background, or undefined internal shorthand.
  Detect: read *"Here's a preprint of my latest work, where we showed that [claim]"* aloud; fail if a knowledgeable physicist outside the project needs a preliminary paragraph to parse it.
- **Grammatically a proposition, not a topic label:** A complete clause with a finite verb stating what holds or what a construction achieves, never a noun phrase or section heading.
  Detect: if the bullet only names a subject (*"Galvanically coupled fluxonium via shared inductances"*), it is a topic, not a claim.
- **Specific:** Contains a figure of merit, dimensionless number, scaling relation, or exact structural condition whenever possible, at the level of precision the claim's role requires ([narrative.md](../physics-language-principles/narrative.md), level of precision).
  Detect: vague adjectives (*"good agreement"*, *"strong suppression"*, *"convenient analysis"*) where a ratio, order of magnitude, or exact condition exists.
- **Evidently true from a piece of evidence:** Paired with a clear, understandable piece of data, figure, table, theorem, or worked demonstration that makes the claim visibly true (**[`physics-paper-figures`](../physics-paper-figures/SKILL.md)**).
  Detect: a headline claim with no figure, table, or formal statement that directly shows it.
- **Voice-giving:** Specific and honest enough to make the author proud of the work and able to construct a logically reasoned argument for why the paper reaches its conclusions.

## What isn't a claim (anti-patterns)

| Non-claim | Why it fails | What to state instead |
|---|---|---|
| **"It worked!"** (*"Delta House has a long tradition of existence..."*) | Mere existence, completion, or operation is a project milestone, not a scientific insight. | State what physical behavior, regime, or figure of merit was achieved and why it matters. |
| **"Physics still works!"** (*"duh!"*) | Confirming textbook expectations in a known regime teaches the reader nothing new. | State the new regime tested, the competing mechanism ruled out, or the boundary where the standard picture fails—or drop it. |
| **Conventional wisdom** (*"The following is of course the conventional wisdom in our field..."*) | Shared background belongs in the introduction's setup, not in the paper's claims. | State only what *this* work adds, sharpens, or overturns. |
| **Why it was hard** | Effort diaries (long algebra, heavy numerics, difficult fabrication) do not state a truth about nature. | Drop the difficulty—unless you are **disproving a reason** that people thought it was impossible or hard; then claim that disproof. |
| **It agreed with my (or my advisor's!) theory / expectation / goal / stopping point** | Nature does not care what the authors hoped to see before stopping. | State the objective physical law, bound, or quantitative relation that holds. |
| **"The apparatus was rectangular, with rounded corners."** (Setup or formalism detail without *"So what?"*) | Describes a design choice, circuit decomposition, or mathematical setup without its consequence. | Ask *"So what? Is that important for some reason? Then say THAT!"* Make the physical or analytical payoff the predicate of the claim. |
| **"Many other people have also worked on this!"** | Literature activity is not a result (*"Uh, what did YOU do that was unique?"*). | State what is unique about your formulation, mechanism, or result. |
| **"This field is awesome, so please like my thing too!"** | Borrows importance from the field instead of earning it from the paper's findings. | State the concrete problem within the field that your result resolves or opens. |

## Related skills

| Skill | Use |
|---|---|
| **[`physics-paper-workflow`](../physics-paper-workflow/SKILL.md)** | Master recipe and stage map across the whole paper |
| **[`physics-paper-figures`](../physics-paper-figures/SKILL.md)** | Designing and critiquing the figures that make each claim evidently true |
| **[`physics-paper-outline`](../physics-paper-outline/SKILL.md)** | Turning the claims into a 1–2 page idea-by-idea outline and section argument |
| **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** | Turning the claims into the abstract, introduction, conclusion, and cover letter |
| **[`physics-language-principles`](../physics-language-principles/SKILL.md)** | Detailed sentence, object-choice, math, and passage-level language canon |
| **[`physics-vocabulary`](../physics-vocabulary/SKILL.md)** | Keeping project terminology consistent with `project-vocabulary.json` |
| **[`latex-project-init`](../latex-project-init/SKILL.md)** | Where the claims list is stored |
