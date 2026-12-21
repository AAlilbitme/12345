# HTLCs That Wait for the Channel: paper on the goal-2 model

Paper draft on the completion-aware model in
`tamarin/simon_v2/verified_experiments/2_htlcs_through_channel_updates/`
(the version sent to Simon, plus the checks from his review).

Build: `pdflatex main.tex` twice (IEEEtran). Output: `main.pdf`.
`preamble.tex` is copied from `../clean/`, `refs.tex` is a subset of `../clean/refs.tex`.

Sources of the numbers:
- No flags, 66 lemmas: MacBook Air, Tamarin 1.12.0 / Maude 3.5.1, and server, Tamarin 1.10.
- Review lemmas (Update_From_Completed_State, Revoke_Once, Updates_Do_Not_Fork,
  Second_HTLC_Same_Channel) and the no-FundingUnspent mutant: server, Tamarin 1.10.
- Liveness (-D=LIVENESS): last full server run (README of verified_experiments);
  not rerun after the review changes (they cannot affect it: label only, Revoke_Once is last).
