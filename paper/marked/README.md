# Marked-up LaTeX version of the draft "Formal Verification of the Lightning Network in Tamarin"

This follows the draft PDF (Tarmin_LN.pdf, 17 pages) section by section and marks what to keep, add and remove for the
completion-aware model of `tamarin/simon_v2/verified_experiments/2_htlcs_through_channel_updates`.

## Legend
- **Black**: text from the draft that stays (`\keep{...}`). Only obvious typos are fixed.
- **Blue**: suggested new text for the folder-2 model (`\new{...}`, and whole blocks in `\begin{newblock}...\end{newblock}`,
  marked with a blue bar and "NEW"). It is adapted from `paper/goal2/main.tex`.
- **Red, struck out**: draft text suggested for removal (`\del{...}`, and whole blocks in `\begin{delblock}...\end{delblock}`,
  marked with a red bar and "REMOVE"; block contents are red but not struck out).
- *Gray italics in brackets*: the reason (`\why{...}`).

Every listing in black or blue is verbatim from `modelupd.spthy`, `lightningupd.spthy` or `lemmasupd.spthy`
(trailing comments dropped; `...` marks elided lines). Red listings are the draft's own.

## Build
    pdflatex main.tex && pdflatex main.tex

The build uses TeX Live with IEEEtran, mdframed, listings and TikZ. ulem/soul are not needed: `\del` is a small
word-by-word strikeout macro defined in `preamble.tex`. Put math that contains spaces inside braces in `\del`.

Files: `main.tex`, `preamble.tex` (goal-2 preamble + markup macros), `refs.tex`, `figs/` (Figs. 1-3 of the draft),
`main.pdf`.

## Main suggestions per section
- **Abstract**: add (the draft has only TODO).
- **I Intro**: keep the motivation. Add "The gap between the layers" and "This paper". Replace the contribution bullets
  with the completion-aware contributions.
- **II Protocol**: keep all background and Figs. 1-3. Remove the wormhole and two-layer model claims and the T3 sentence.
  Add short notes that HTLC steps are channel updates, and the paragraph "Why completion matters".
- **III Symbolic model**: keep.
- **IV Methodology**: remove restrictions T1/T2a/T2b/T3 (not in the model). Add the actual restriction set,
  CommitOnlyWhileOpen and the three fairness assumptions. In IV-B, replace the five-theory text with the folder-2 limitations.
- **V Verification**: replace all listings with the model's rules. Add V-A3 "HTLC Steps as Channel Updates" (rules and
  life-cycle figure). Remove Tables I/II and Fig. 4. Keep Lemmas 1-2 with new statements, replace Lemmas 3-4, and add
  V-D (correspondence), V-E (channel structure), "Safety and Liveness" (in place of Timing and T3) and V-H (proof engineering).
- **VI Scaling to N hops**: remove.
- **VII Related work**: keep and extend. **VIII Conclusion** and **Artifact** are new.
- **Appendix**: keep the lemmas that exist in folder 2 (statements updated) and remove the rest.

See `SUGGESTIONS.md` for the full list with reasons and the open points.
