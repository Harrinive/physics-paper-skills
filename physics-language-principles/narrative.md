# Passage-level principles

**For agents:** Start with [SKILL.md](SKILL.md). Open for a multi-paragraph
explanation or a manuscript passage. A short conversational answer does not
trigger this file merely because it contains two or more sentences.

**Scope the unit under review:** an answer means the whole answer; one paragraph
means that paragraph; a section means that section; a full paper means the
paper. Use title, abstract, introduction, conclusion, novelty, and CARS checks
only for manuscripts or research documents that have those functions.

Start with the physics claim or, for substantial prose, a compact physics spine
and object inventory. Check every group and bullet whose stated object or
document function is present in the unit under review. A check is not optional
because another problem dominates. In conversation, apply the checks silently.
Do not enumerate every bullet or emit `N/A` for inapplicable checks.

Sentence-scale wording is [sentence.md](sentence.md). These groups ask whether the *unit* holds together. Do not re-run the 16 sentence principles here except where a bullet explicitly points to one.

**Detect** is how to see a violation. Shared artifacts are intentional. In an
explicit editing workflow, **`physics-paper-editing`** may organize review by
artifact first and then apply every bullet associated with that artifact.

---

## Group 1 — Core message and framing

- **Physics spine** — state the physical situation, mechanism, relevant
  quantity, and conclusion before optimizing sentence order.
  Detect: if these cannot be stated in one to four short lines, the passage is
  likely organized around formulas or chronology rather than physical logic.
  Artifact: **Physics spine**.
- **Object inventory** — list every new or materially changed story-bearing
  object and run [physical-lead.md](physical-lead.md) before accepting the
  narrative decomposition.
  Detect: definitions, new symbols, changed normalization, moved prefactors,
  generating functions, and named bounds. Artifact: **Object ledger**.

- **Central message** — one clear takeaway per unit; flag missing or competing messages.
  Detect: if you cannot write the unit’s takeaway in **one sentence without hedging stacks**, the unit has competing messages. Artifact: **Takeaway**.
- **Framing alignment** — consistent with title, abstract, introduction, conclusion (for full paper: promise vs delivery; see **[`physics-paper-framing`](../physics-paper-framing/SKILL.md)** for bookend alignment and **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)** for the paper's claims).
  Detect: diff the takeaway against the title / abstract / intro promise. Artifact: **Takeaway** (promise vs delivery).
- **Result framing and novelty** — main results highlighted vs supporting material; novelty vs prior work clear (see **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)**).
  Detect: mark each sentence main-result / support / prior-work; two “main” sentences → competing highlight. Artifact: **Reverse outline** (role tags).

## Group 2 — Logical arc and motivation

- **Logical arc** — each part has a clear relation to what precedes; flag gaps,
  non-sequiturs, and unmotivated steps without forcing every transition to be
  causal.
  Detect: **Relation chain** — state the licensed relation from $S_{n-1}$ to
  $S_n$ (cause, implication, contrast, parallel case, definition, elaboration,
  or sequence). A relation that cannot be named is a gap; the absence of
  “because” alone is not. Artifact: **Relation chain**.
- **Motivation and stakes** — problem and gap before heavy technical content; thread sustained (for the 4-paragraph Introduction formula and whole-paper outline, see **[`physics-paper-outline`](../physics-paper-outline/SKILL.md)**).
  Detect: **CARS** — territory before niche, niche before occupy; name the gap type (knowledge / contradiction / method / extension). A gap with no territory before it, or no purpose after it, fails. Artifact: **Reverse outline** + **CARS tags**.
- **Paragraph arc and reader assumptions** — an argument paragraph states what it will establish (its topic sentence, often framed around the question the reader has next), explains why it *has* to be this way, and states the conclusion reached. Where a step or result runs contrary to conventional wisdom or what a typical reader would assume, say so explicitly instead of leaving the reader to stumble over the surprise.
  Detect: **Reverse outline** — check that the topic sentence names the paragraph's point or question, the body supplies the reason or mechanism, and any departure from standard expectation is flagged where it enters. Artifact: **Reverse outline**.
- **Model setup as scope** — when a unit introduces a new setting, declare what the work considers or defines (scope, domain, starting point) rather than scattering debatable “assumptions”. Wording follows sentence principle 7.
  Detect: same **speech-act** test as sentence 7 at unit scale. Artifact: **Speech-act**.
- **Prose vs math** — language carries motivation, connections, physical interpretation, and understanding; math carries definitions, relations, and formal claims. Flag passages that describe in words what should be stated as math. Conversely, once a formal representation, state space, operator, or index/graph construction is defined, state downstream explanations through source-supported physical mechanisms faithful to the model's physical category and active channels rather than substituting that formal bookkeeping, without inventing operational meaning ([physical-lead.md](physical-lead.md)). For posited statements, motivation before the formula; back-translation / round-trip / unfaithful prose are [math.md](math.md) Type 2.
  Detect: delete-the-paraphrase at passage scale; flag prose that substitutes already-defined formal bookkeeping for a supported physical mechanism or misstates the model's physical category or active channels. Artifact: **Reverse outline**.
- **Physics lead on story-bearing objects** — let the physically native
  quantity, its scope, and its factor content guide the name and definition
  ([physical-lead.md](physical-lead.md)). Formal helpers must earn their place;
  "bookkeeping" alone is not an exemption.
  Detect: **Object ledger** plus factor round-trip, inline-substitution, and
  payoff tests. Artifact: **Object ledger**.
- **Connecting sentences carry physics** — an opening, roadmap, transition, reminder, or wrap-up states a physical point, reason, or consequence, or a relation between claims of the text; flag abrupt jumps. A unit's opening gives the physical point that motivates it before its definitions. Cross-boundary reminders follow sentence principle 2: if the reminder is hard to phrase, the referenced item is too minor or too distant.
  Failure classes: a dependency of the method given as the reason ("the next step needs A and B, so we begin by …"); names the reader has not yet met; a count or contrast without its content ("several cases", "for a different reason"); a list of the parts; a repeat of a nearby roadmap; a pointer to detail the reader cannot yet use. Keep a short orientation that states how parts connect, even when headings name the parts: headings name objects, not their relations.
  Repair by deleting the sentence, by replacing it with a claim the text already makes, or by moving the motivating sentence forward; add a sentence only when a needed relation is missing, and leave a working sentence alone.
  Detect, for each connecting sentence: **delete test** (the sentence passes only if cutting it loses a physical point, a relation, or a destination); **question test** (it passes only if it can be restated as a question about the physical system, not about what the next construction needs); **names test** (it passes only if each technical noun is already understood at that point); each connective (`so`, `thus`, `because`, `however`, …) is licensed by the relation chain. Such sentences are skipped rather than stumbled over, so a read for stalls misses them. Artifact: **Connective inventory**.
- **Order of understanding** — tell the story forward. Say what something means before giving its formula. Describe a mechanism from cause to effect. Give the reason for a step before taking it. Open a paragraph with its main idea. When there are several cases, finish one before starting the next (for multi-regime explanations, see [sentence.md](sentence.md), principle 13). Sentence principle 13 is the same rule at sentence scale, with the same three tiers (deferred & flagged / resolved next sentence / never or much later); a unit that stacks several Tier-2/3 sentences has an ordering problem even if each sentence is locally grammatical.
  Detect: read only the first sentence of each paragraph, then each step in turn; a sentence that depends on something after it is a finding. Count Tier-2/3 stalls in the reverse outline; a stack is a passage-scale 13. Artifact: **Reverse outline** (pause list).
- **Main text and appendices** — for a document with appendices. What belongs in the main text (what is essential to believe the argument or the claims) versus an appendix or supplement (what is needed to replicate or referee the work), and whether an appendix is a supporting appendix or a new-story appendix, is decided when the paper is planned (**[`physics-paper-outline`](../physics-paper-outline/SKILL.md)**). At passage scale: the main text tells an involving story in which each section opens with the question it answers and closes with what the reader now has; a supporting appendix opens by saying which main-text claim it supports and then gets to the definitions, statements, and derivations with few connecting sentences; a new-story appendix is written like the main text. All of them use natural language, put the physical idea first, and follow the main text's wording, names, and symbols.
  Detect: an appendix with the roadmaps and wrap-ups of a main-text section; an appendix wording that differs from the main text for the same object. Artifact: **Reverse outline**.

## Group 3 — Consistency and economy

The economy checks serve the reader: a cut that saves words but loses orientation, motivation, or payoff is wrong.

- **Cross-part consistency** — notation, terminology, claims; promises paid off.
  Detect: list promises (`we will show`, `\ref`) vs payoffs in the unit. Artifact: **Promise / payoff**.
- **Given information** — a name, gloss, situation label, symbol definition,
  or scope qualifier that the current paragraph or the one before it has
  established is given: the reader has just read it. Later sentences use its
  short form (the symbol, the short name, or an anaphor such as "this rate")
  and restate it only when the referent or the scope changes, or as a
  cross-boundary reminder (sentence principle 2) after a real boundary. Once a
  symbol is established, do not attach its full gloss to it again. The full
  name returns where the short form would have two candidate referents
  (sentence principle 3): ambiguity licenses a repeat, the wish to make each
  sentence self-contained does not. The failure is invisible sentence by
  sentence: each sentence re-carries its context and is correct alone, but in
  sequence the reader re-reads that context every time and meets the new
  information last.
  Detect: **Given-new pass** — for each sentence after the first, strike the
  words that only restate what the current or preceding paragraph
  established; if the rest still says what the sentence means, the struck
  words are a restatement. Artifact: **Topic / stress** (passage scale).
- **Parallel-unit alignment** — when several bullets, paragraphs, math
  statements, derivations, or subsections are parallel and cover similar or
  related material in sequence, align their order, depth, and formal shape:
  once the reader has understood one, the rest should read faster, and the
  sequence should look clean. A readability and aesthetic preference, not a
  demand for identical wording; keep a difference that reflects a real
  difference in the underlying physics. Running prose also follows
  **Template runs**.
  Detect: **Reverse outline** — list the parallel units side by side and
  compare move order, formal apparatus, and length; an unexplained divergence
  between otherwise-alike units is a candidate for alignment. Artifact:
  **Reverse outline**.
- **Template runs** — the counterpart of alignment in running prose. Three or
  more consecutive sentences or paragraphs built on one template (one opening,
  one move order, one closing) read as a list with its bullets removed: the
  reader re-parses the shared frame each time and learns no relation between
  the items. Give the run a frame: one sentence states the shared pattern
  once, and each item then carries only what differs; or open the run with the
  physical principle that orders it. Aligned order and depth stay; the shared
  wording repeated in every item goes. Displayed statements, table-like
  material, and subsections remain under alignment alone. Connectives are
  part of the same texture: where the content holds a contrast, a concession,
  or a cause, sentences joined only by "so", "also", or nothing hide it; use
  the connective that the relation chain licenses.
  Detect: **Reverse outline** — three or more consecutive prose lines with the
  same opening or move order; in the **Relation chain**, a contrast or
  concession joined by "so", "also", or nothing. Artifact: **Reverse outline**.
- **Redundancy and balance** — no purposeless repetition, within the text, between the text and a caption, or across sections; length matches importance; right section vs appendix. Repetition is purposeless only when both copies play the same role. Similar wording can hide different roles: a need and the claim that the work meets it; a short caveat at a definition and the full treatment where it is used; a one-clause reason that makes a claim self-contained. Of two copies with the same role, keep the one that carries motivation or significance, else the one where the statement is used. Text that describes what a figure shows gives way to a pointer to the figure. A caption and the text that cites its figure divide the work: the text carries the results, insights, and conclusions; the caption highlights them with a short takeaway that summarizes or points to the text. A takeaway that states the text's finding in other words is this division of labor and stays. Word-for-word repetition between them (the same sentence, or the same number with the same definition) is redundancy, and so is a caption that carries a discussion or conclusion of its own; the text keeps the result and the caption keeps its takeaway.
  Detect: two reverse-outline lines that paraphrase each other → name the role of each; the same role → redundancy. Compare each caption with the text that cites its figure (a shared sentence, a shared number with its definition, a caption sentence that argues rather than highlights), and each claim with what earlier sections already state; the caption itself is checked by [../physics-paper-figures/caption.md](../physics-paper-figures/caption.md). Artifact: **Reverse outline**.
- **Carefulness carries the argument** — being true or insightful does not earn a clause its place; serving the story of its paragraph and its section does. A scope clause, caveat, stated property, justification, pointer, or number stays only if the reader needs it here: a later step uses it, it states the point of the passage, or leaving it out would cause immediate confusion, misreading, or surprise. A meaningful point the story does not need moves to where it serves the story, or goes. What the context already gives, what a physicist sees at once, and what a stated approximation already covers is not said again. This does not license a false claim: when a statement needs a qualifier to be true, restate it at a level that is true without one.
  The same test sets the support of a claim: give it only the support a reader needs to accept it. A claim that is plain, insightful, or follows from what the reader already accepts keeps its statement; lengthy or hard support moves to an appendix, an equation, or a figure, with a pointer if the reader needs one (sentence principle 2). A claim that holds across a family of cases (parameter points, regimes, systems) is supported by its general reason, not by numbers from one case; whether a number belongs in the text at all is **Level of precision** (group 4). The level of detail follows the role of the section: an introduction or abstract says what is done and why it matters, the body says how. A short example that follows a concept illustrates it and is not support; shorten a long one rather than cut it. Support that states a construction or relation in words is fixed by writing the equation (sentence principle 12), not by deletion.
  Detect: read the passage without the clause. If the story loses nothing, the clause is a cut candidate, whatever it adds on its own. **Claim–support map** — for each claim, ask whether a reader would accept it from the statement alone, and compare the scope of the claim with the scope of its support. Support that the reader does not need, or one-case evidence for a general claim, is a cut candidate. Artifact: **Reverse outline** (claim / support tags).
- **Statements true by construction** — a sentence or bullet that holds by definition or by construction (for example, a stationarity condition at a minimum that the passage itself located, a definition restated as a finding, or an arithmetic rewriting of the result just stated) adds no information; drop it or keep only its nontrivial part. The conclusion that a passage exists to deliver stays, even when it follows from the sentence before. Sentence principle 14 is the clause-level counterpart.
  Detect: ask whether the statement could have come out otherwise; if not, ask whether the passage would lose its point without it. If it would, it is the payoff; if not, it is not a result. Artifact: **Reverse outline** (role tags).
- **Object economy** — no helper quantity, normalization, or factor split that
  the argument immediately undoes or never uses independently.
  Detect: apply the diagnostics in [physical-lead.md](physical-lead.md).
  Artifact: **Object ledger**.
- **Merged-convention detours** — no symbol, term, or definition survives only
  to bridge two notations for the same object, the residue of splicing a
  derivation, a supplementary proof, or another source's convention into the
  passage.
  Detect: **Convention-merge check** in [physical-lead.md](physical-lead.md) —
  a use count that never exceeds "defined here, used once more" while the rest
  of the unit already names the same content differently. Artifact:
  **Convention audit**.

## Group 4 — Claims and audience

- **Limits** — a conclusion says no more and no less than the evidence shows (see **Level of precision**). Mention a limit only if the story needs it, and do not repeat it. Put it where it fits best, which may be a section of its own. When you state a limit, say what fails and where it is handled.
  Detect: **claim–reason–evidence** for the unit claim; list strength words (`all` / `every` / `iff` / `necessary` / `proves` vs `may` / `suggests`). Artifact: **CRE + strength words**.
- **Level of precision** — whether a claim is stated exactly (a number, an equation, an exact condition) or qualitatively through its mechanism follows from its role, and the role is set when the passage is planned, from the job of its paragraph (report a result, explain a mechanism, connect, caveat) and the section's list of results, not by an editor of one sentence. A number or exact statement belongs where it is a result, a comparison the reader checks, or a condition the argument uses. A claim that explains, motivates, or connects is stated through its mechanism (**Prose vs math**); its exact form stays where the object is defined or computed (an equation, a table, a figure, an appendix), and the claim points there if the reader needs to look (sentence principle 2). Coarse is not loose: a qualitative claim names its quantity and its direction and holds for every case its subject covers, or says that it describes the typical case. It hides detail by choosing a property that all those cases share, not by quoting one case, by extending one case's outcome to the whole class, or by stacking qualifiers. The rule does not remove a number that is a result, and it does not blur a claim until it can no longer be checked. Scope qualitative regime and trend-leveling descriptions to the established figure, table, or sweep window (ignoring unstated off-window model/fit behavior and smooth crossover bending), allowing subleading edge drift or gentle turnover that is small on both the display scale and relative change in the quantity of interest (such as a small residual metric) and is not the effect under discussion. Never excuse errors in explicit asymptotic limits or exact identities/biconditionals, any directional, sign, monotonicity, extremum, or substantial in-window turnover mismatch (including unqualified one-way trends across a substantial turnover), omitted model channels, physical-category errors (**Prose vs math**), or modifier misattachments.
  Detect: **role tags** — tag each number and exact clause as result, comparison, condition, reason, or illustration; a reason or illustration given as a number is restated through its mechanism. **Member test** — read each qualitative claim once with each case its subject covers (or across the established domain for a sweep or plotted trend) as the subject; it fails when the predicate is false for one case, or when one case is named and the others go unmentioned. "Mainly" or "most" only has to be true of the typical case. One exception does not make it wrong. Artifact: **Reverse outline** (claim / role tags).
- **Audience and entry points** — background introduced before use; flag prerequisites assumed too early.
  Detect: list symbols and terms used before introduced. In citation-sensitive work, cite an imported result at theorem or page level rather than pointing only to the whole work; ordinary conversation does not require citations for standard textbook facts. Artifact: **Entry-point list**.
