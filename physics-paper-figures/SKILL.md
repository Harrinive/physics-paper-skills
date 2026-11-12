---
name: physics-paper-figures
description: >-
  Canon for planning, designing, and critiquing the figures, tables, and
  captions of a physics paper in concert with its claims. Covers the point-only
  elevator pitch test, figure-first readability, upfront journal sizing and
  typography, semantic color and marker consistency, learning-focused figure
  titles, and caption principles (caption.md). Use when planning a figure set,
  reviewing figures against claims, or designing and editing publication plots,
  diagrams, and captions.
---

# Physics paper figures

This skill is the **canon for the figures, tables, and captions of a physics paper**—theoretical, analytical, computational, or experimental. It is Stage 2 of **[`physics-paper-workflow`](../physics-paper-workflow/SKILL.md)**, immediately after **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)**.

## File map

| File | Scope |
|---|---|
| **`SKILL.md`** (this file) | Planning figures and tables in concert with claims, Figure 1 design, and visual/typographic discipline |
| **[`caption.md`](caption.md)** | Detailed principles and `Detect` checks for figure and table captions (Groups A–E: job and takeaway, physics vs. drawn marks, labels and symbols, insight sentence, economy and consistency) |

For superconducting circuit diagrams in TikZ/circuitikz, pair with **`draw-circuit`** (when installed).

## Figures and claims together

Figures and tables are usually the evidence or proof of the paper's major claims. They must be planned and examined critically **in concert with the claims** before the body text is drafted.

- **Claim-to-figure coverage:** Every figure or table supports a specific claim of the paper, and no major claim that rests on visual, structural, or quantitative evidence lacks one.
  Detect: build the map between **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)** and the figure/table list; flag any unbacked claim or any figure whose removal leaves every claim intact.
- **The point-only elevator pitch test:** Figures should be as self-explanatory as possible—allowing you to present your entire elevator speech without waving your hands in the air, **only pointing at the figures in order**.
  Detect: read the figures and their captions alone in sequence, without the body text. If a step in the paper's main argument requires hand-waving because no panel or diagram shows it, the figure set is incomplete or misordered.
- **Figure 1 as the visual second abstract:** When the paper introduces a physical setup, a conceptual framework, a chain of approximations, or a protocol, Figure 1 should let a figure-first reader grasp the central idea and how its parts connect at a glance.
  Detect: inspect Figure 1 alone; if it shows only raw output or a secondary detail while leaving the paper's central setup, mechanism, or logical flow unillustrated, redesign Figure 1.
- **Fix main-text symbols with the figures:** Settle the symbols of the main text when the figures and tables are fixed, before writing out the prose, so that figure labels, captions, and equations share one notation (`macros.tex`).
  Detect: compare the symbols printed in the figures against `macros.tex` and the main-text equations; any mismatch or ad-hoc figure-only notation is a defect.

## Visual and typographic discipline

Make figures as early as possible in the **exact size, shape, and fonts** of the target journal (consult the journal's style guide before plotting):

- **Exact journal dimensions (no LaTeX scaling):** Draw every figure at the exact width it will occupy on the page (for example, in two-column REVTeX: single-column width $246\,\mathrm{pt} \approx 3.40\,\mathrm{in}$, full text width $510\,\mathrm{pt} \approx 7.06\,\mathrm{in}$) and choose from a small set of standard panel aspect ratios (such as `2:3` regular, `1:2` flat, or `1:3` thin) so panels look harmonious across the paper and are included at 100% scale.
  Detect: search `.tex` files for `\includegraphics[width=...]` or `scale=...` that rescales a figure PDF away from its native size, or check PDF bounding boxes against the target column width.
- **Matched glyphs and font sizes:** Set figure text and math in the same font family as the manuscript page (e.g., Computer Modern for REVTeX) with uniform on-page sizes—one size for axis labels, ticks, legends, and panel tags (e.g., $8\,\mathrm{pt}$), and at most one slightly smaller size (e.g., $7\,\mathrm{pt}$) for subscripts, superscripts, and numbers printed inside a plot.
  Detect: inspect rendered figures alongside body text; flag sans-serif or mismatched math glyphs, inconsistent font sizes across panels, or tiny unreadable tick/legend text caused by post-hoc shrinking.
- **Shared line weights across figures and tables:** Use a small, fixed set of line widths across all data plots, schematic diagrams, and `booktabs` table rules (for example, $0.8\,\mathrm{pt}$ for axis frames, marker edges, and `\heavyrulewidth`; $0.4\,\mathrm{pt}$ for grids, guides, and `\lightrulewidth` / `\cmidrulewidth`; $1.2\,\mathrm{pt}$ for data curves).
  Detect: check plotting styles, TikZ style files, and `macros.tex` table rule widths for ad-hoc line thicknesses.
- **One semantic palette and marker vocabulary:** The same physical object, regime, mechanism, or model keeps the **same name, color, and marker shape** in every panel and figure across the manuscript.
  - Distinguish categories cleanly: for example, use marker shape for the model (exact dynamics vs. approximate model vs. analytical formula) and color for the parameter set or physical mechanism.
  - Mark a reference baseline (such as prior experimental parameters or an unoptimized point) with an open black marker or dashed black line so it is never mistaken for an optimized minimum or a new curve.
  - When a paper combines scripted data plots and TikZ/schematic diagrams, export one shared color dictionary (`PALETTE`) to both plotting scripts and diagram macros (`palette.tex`) so data figures and schematic diagrams match identically.
  Detect: build a cross-figure table of `(object/model/regime → color, marker, line style, label)`; any object that changes visual encoding between figures, or any two distinct objects that share the same encoding without reason, is a defect.
- **Clean axes and curves:** Put one physical quantity per axis, omit redundant curves, and split any curve that mixes two distinct physical origins.
  Detect: an axis label that combines unrelated quantities, a curve that duplicates information already shown on the same axes, or a single curve whose segments represent different physical processes without visual distinction.

## Titles and captions

Many readers inspect the figures and captions before reading a single paragraph of the body. Read and apply **[`caption.md`](caption.md)** whenever drafting, reviewing, or editing a figure or table caption:

- **Group A — Job and takeaway:** Learning-focused opening title (never *"a plot of $y$ vs. $x$"*), explicit statement in physical words of what is plotted and compared, and figure-first readability without duplicating main-text proofs or discussion.
- **Group B — Physics in the sentences, drawn marks in the key:** Physical objects as grammatical subjects; percentages relative to named physical quantities (never drawn marks); drawn marks keyed at most once and only when not already keyed by the legend, axes, or canvas labels; direct structural names and one consistent relation verb (*represents*).
- **Group C — Labels and symbols:** Every printed label and caption symbol accounted for, overloaded signs separated, and multi-index relations stated.
- **Group D — The insight sentence and claim strength:** Explain visible features by the physics of the drawn objects, and keep overview simplifications true for every member (`narrative.md` level of precision).
- **Group E — Economy and consistency:** Respect the length cap on revisions, avoid caption syntactic traps, and keep element names identical between the caption and the citing main text.

## Anti-patterns

| Anti-pattern | Shape instead |
|---|---|
| Caption opens with *"Plot of $y$ as a function of $x$"* or *"Panel (a) shows…"* | Open with what the figure shows physically or what the reader learns from it (**[`caption.md`](caption.md)** Group A) |
| Hand-waving required during the elevator pitch because a key comparison or mechanism is text-only | Add or redesign a figure/panel so the pitch can be given by pointing at the figures alone |
| Figures drafted at arbitrary size and scaled with `[width=0.48\textwidth]` in LaTeX | Generate figures at exact journal column/text width with final $8\,\mathrm{pt}$/$7\,\mathrm{pt}$ fonts |
| Same physical mechanism or model changes color, marker, or name from Fig. 2 to Fig. 5 | Lock one semantic palette, marker map, and vocabulary across the whole paper |
| Reference baseline plotted in a bright categorical color that looks like a new optimum | Use open black markers or a dashed black reference line for the baseline |
| Caption repeats the legend or narrates drawn geometry (*"the red curve goes up and crosses the blue curve"*) | State the physical behavior and mechanism (**[`caption.md`](caption.md)** Group B & D) |

## Related skills

| Skill | Use |
|---|---|
| **[`caption.md`](caption.md)** | Detailed caption canon and `Detect` checks (Groups A–E) |
| **[`physics-paper-workflow`](../physics-paper-workflow/SKILL.md)** | Master recipe and stage map across the whole paper |
| **[`physics-paper-claims`](../physics-paper-claims/SKILL.md)** | The claims that the figure set must make evidently true |
| **[`physics-paper-outline`](../physics-paper-outline/SKILL.md)** | Placing figures along the logical arc of the outline |
| **[`physics-language-principles`](../physics-language-principles/SKILL.md)** | Sentence (`sentence.md`) and passage (`narrative.md`) language canon |
| **`draw-circuit`** | Drawing superconducting circuit diagrams in TikZ/circuitikz (when installed) |
| **[`latex-project-init`](../latex-project-init/SKILL.md)** | Setting up `figs/`, `plot_style.py`, and `CODE_AND_DATA_MAP.md` |
