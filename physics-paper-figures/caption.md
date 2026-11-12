# Caption principles

**For agents:** Start with [SKILL.md](SKILL.md) for planning the paper's figure sequence, the point-only elevator pitch test, and visual design conventions. Open this file for the job, structure, and prose of a figure or table caption, together with [sentence.md](../physics-language-principles/sentence.md) and, for a caption of several sentences, [narrative.md](../physics-language-principles/narrative.md). Read the caption together with its figure: a caption is checked against what is drawn, not against the text alone.

**The reader:** many readers look at the figures before they read the text. Judge
a caption as a reader who has seen only the abstract, the earlier figures and
their captions, and this figure. Everything else they would need is a lookup
([sentence.md](../physics-language-principles/sentence.md), principle 16).

Consider every bullet whose object is present ([physics-language-principles/SKILL.md](../physics-language-principles/SKILL.md), status of
the canon). **Detect** is how to see a violation.

---

## Group A — Job and takeaway

- **Title and takeaway** — decide what the figure is for and the one thing the
  reader should notice. A short opening title that names what the reader learns
  or what physical process the figure shows is recommended, not required; a
  title is never "a plot of $y$ vs. $x$". Put the takeaway early when the reader
  can understand it at once. Put it at the end when the reader must first go
  through the figure.
  Detect: a title that is "a plot of $y$ vs. $x$", is overly long, or gives a
  formal definition; a caption after which a figure-first reader cannot state
  the point of the figure; or a caption in which every sentence defines a symbol
  and none says what the figure shows, which reads as a glossary. A missing
  title is not a defect.
- **Say what is plotted** — for a figure of data, the caption names, once and
  in physical words, each plotted quantity and the models, parameters, or
  conditions that produce it, also when a legend lists the models: the legend
  keys each mark to its model, and the caption says what the figure computes
  and compares.
  Detect: from the caption alone, a figure-first reader cannot say which
  quantity is plotted, against what, and for which models or conditions.
- **Readable without the text, not a copy of it** — the figure and its
  caption work for the figure-first reader, so far as the caption length
  allows. The text carries the results, insights, and conclusions; the caption
  highlights them: it summarizes or points to the text and gives a short
  takeaway, and it leaves detail, proofs, multi-part explanations, discussion,
  and conclusions to the text. A takeaway that states the text's finding in
  other words is the caption's job; do not cut it because the text says the
  same ([narrative.md](../physics-language-principles/narrative.md), redundancy and balance).
  Detect: a sentence needs a definition that neither this caption nor an
  earlier one gives, and the figure does not show it; a caption sentence
  repeats a sentence of the citing text word for word, or repeats a number
  together with its definition; or the caption discusses or concludes beyond
  its takeaway.

## Group B — Physics in the sentences, drawn marks in the key

- **Name the physics, not the plot** — a sentence about what the figure shows
  has a physical object as its subject, and it names a plotted quantity by its
  physical meaning (what it measures, which models it compares), not by the
  arithmetic that computes the plotted number (a difference, a ratio, a
  normalization) and not by the mark that draws it. A percentage or relative
  comparison is stated relative to a named physical quantity, never to a drawn
  bar or curve, and a caption never names code scripts or data filenames. A
  feature is located by its physics (a resonance, a threshold, a step), not by a
  drawn element near it. Name a drawn mark (bar, line, band, marker, color) only
  to key it, once, and only when the figure does not key it already: a legend
  entry, an axis label, or a printed label keys its element, and a sentence that
  repeats it or says how to read it is cut.
  Detect: (1) a drawn mark is the subject or object of a physical verb or
  claim, or the place that a physical feature is said to be at, near, or on
  either side of; (2) a plotted quantity is introduced as an operation on other
  quantities or on other marks; (3) a sentence or clause only pairs marks
  with what they stand for, or says how to read them, and the legend, the
  axes, or the printed labels already give that pairing. The statement of
  what is plotted (Group A) is not such a clause.
- **Name drawn elements directly** — when the text or an earlier figure has
  established a structure (a tree, a circuit, a level diagram), name the drawn
  elements by that structure (node, arrow, level) rather than by vague
  containers such as "region" or "box".
  Detect: a drawn element is named by a shape word although the reader already
  knows the structure it belongs to.
- **Name what is literally drawn** — describe an element as it appears (an
  arrow, a shaded band, a dashed line). Do not call it by a structural word that
  the drawing does not show, such as "edge" for a diffuse shaded band. When the
  figure does not key an element, give a color or line-style key at first use,
  as in "(green)".
  Detect: a reader looking for the named element cannot find it in the figure.
- **One relation verb** — a drawn element *represents* a physical or
  mathematical object; it is not that object. Use one verb for this relation
  throughout the caption. Graph and drawing words name the drawn structure;
  physics words name the objects.
  Detect: "is" and "represents" alternate for the same relation, or a drawn
  arrow "is" a map.

## Group C — Labels and symbols

- **Every label is explained** — every label or symbol printed in the figure is
  explained in this caption or in an earlier one, unless it names, in words the
  reader already has, an object the reader already knows; every symbol in the
  caption either appears in the figure or is used in the text.
  Detect: list the printed labels and the caption symbols; any unmatched entry
  is a finding. A label explained by its own words needs no caption words.
- **Overloaded labels are told apart** — when one sign or label carries several
  meanings in the figure (an outcome, a record, a quantum number), the caption
  separates them. A drawn feature that looks like a contradiction (a label that
  seems to disagree with the content of its node) is explained.
  Detect: a figure-first reader asks "why does this node show that?".
- **Relations between labels are stated** — when the figure indexes elements by
  two labels, the caption says how they are related (which inner elements sit
  in which outer element, and why).
  Detect: two index sets appear in the caption, and the reader cannot tell
  which values go together.

## Group D — The insight sentence and claim strength

- **Explain a visible feature by the physics of the drawn objects** — the
  sentence that tells the reader what to notice gives the physical reason in
  terms of the objects drawn (a state has components in two subspaces), not a
  generic logical reason (an operation "produces no outcome") and not a
  narration of the picture (two arrows "end in one region").
  Detect: the sentence could be written without knowing the physics, or it
  restates what the eye already sees.
- **An overview may simplify but stays true** — merging several steps into one
  overview phrase is welcome; the phrase must not be false for any of them.
  Avoid counts that are not exact ("two components" when there are more),
  causation that holds only to leading order stated as exact ("produced by"
  when other processes also contribute) unless the text or an earlier caption
  has stated the approximation, and a sufficient condition stated as if it were
  necessary.
  Detect: the member test of [narrative.md](../physics-language-principles/narrative.md) (level of precision)
  on each claim. Repair a failure as that rule says, not by adding a qualifier.

## Group E — Economy and consistency

- **Length cap** — a revised caption is no longer than the caption it replaces
  unless the author allows it. Count rendered words, each mathematical
  expression as one word; a title added to a source that has none is not
  counted. A repair that adds words pays for them with a cut
  elsewhere, not by compressing the repaired sentence.
  Detect: the rendered count of the candidate exceeds that of the source.
- **Caption traps** — check for the patterns that captions invite:
  elliptical (gapped) clauses ("..., and the band, the map"); a title fragment
  joined to a sentence by a colon; one kind of object said to act on the same
  kind ("states store states"); "it" with several candidate antecedents (the
  element, the object, the space); time words ("until", "then") for a static
  drawing; a model or a drawing as the agent of an action.
  Detect: run each pattern as a search over the caption.
- **Same names in caption and text** — the text that points to the figure uses
  the caption's names for the drawn elements. When a caption renames them,
  rename the pointers in the text in the same edit.
  Detect: list every pointer to the figure in the text and compare its words
  with the caption.
