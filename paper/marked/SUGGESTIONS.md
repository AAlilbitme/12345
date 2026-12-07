# Suggested changes to the draft (Tarmin_LN.pdf) for the folder-2 model

Folder 2 = `tamarin/simon_v2/verified_experiments/2_htlcs_through_channel_updates`
(completion-aware model: every HTLC add/settle/fail goes through a complete
channel update before it takes effect). New text is taken from `paper/goal2/main.tex`.
`main.pdf` shows all of this in place: black = keep, blue = add, red struck out = remove.

## Everywhere
- **Remove** all margin notes and boxes (Simon, Sana, the orange boxes), `[TODO]`, `[NOTE]`, `V1/V2` variants. They are notes between co-authors.
- **Replace** every listing that differs from the model with the model's own rule or lemma (verbatim). This applies to Update_State, Revoke_Old_Secret, Publish_Current_A, Forward_HTLC, Publish_Revoked_A, Lock_Funds_And_Open and 12 lemma statements. Fact names changed: `Free(ptr)` -> `Mutex(ptr)`, `Fulfill` -> `Fulfilled`, `ForwardHTLC` -> `HTLCForwarded`, `Refunded(ptr,y)` -> `Refunded(Up,ptr,y)`, `InvoiceCreated` has no amount (now in `InvoiceAmount`), `TimedOut` replaced by the block clock, and the new `FundingUnspent`.

## Abstract
- Add: the draft only has "TODO". Use the abstract of the completion-aware paper.

## I. Introduction
- Keep: a) Payment Channel Networks, b) Protocol Verification, and the paragraph on the tools.
- Add: "The gap between the layers" and "This paper". These motivate why HTLC steps must wait for the channel update.
- Remove: "We provide a novel modelisation ... featuring" and its two bullets. Replace them with the five completion-aware contributions (correspondence, channel structure + mutant, 50 safety lemmas preserved + liveness under fairness, proof engineering).

## II. Protocol Overview and Threat Model
- Keep: all protocol background (II-A transactions, the five phases a-e, II-B routing, Example 1, Remarks 1-2) and Figs. 1-3.
- Remove: "The model has a channel layer and a routing layer. The wormhole attack ... remain intact." It uses the old two-layer framing, and the wormhole lemmas are not in folder 2.
- Remove: "The model represents only the in-flight outputs and revocation path on Output 4". Folder 2 does not model outputs. Add one sentence saying that an HTLC is tied to a commitment only through its channel update.
- Remove: "We do so with restriction T3 ... Removing it falsifies Intermediary_Never_Loses_Under_Liveness". T3 does not exist, and the removal experiment was not re-run. Replace with `PunishmentLiveness` and the `LIVENESS` flag.
- Remove: in the Fig. 3a caption, "Circled numbers index the lemma groups of Table II" (Table II is removed).
- Add: short sentences saying that an HTLC step is a state update and binds only after the update completes (II-A, Update, Locking). Add the paragraph "Why completion matters" at the end of II-B.
- Add: a sentence in the Fig. 1 caption on `Update_State_HTLC`, `!UpdateDone` and `FundingUnspent`.

## III. Symbolic Model and Notation
- Keep: the whole section (typos fixed: referred, receiving, enabling).

## IV. Formal Modeling Methodology
- Keep: the two-part sentence, the threat model, the liveness motivation, and "Restriction Eq".
- Remove: "The latter assuming the security of the former and abstracting it away." Routing no longer abstracts the channel away.
- Remove: Restrictions T1 (RedeemBeforeTimeout), T2a (ForwardTimeGap), T2b and T3 (IntermediaryMustClaim), with the V1/V2 summaries. None of them is a restriction in `modelupd.spthy`. ForwardTimeGap is now a lemma.
- Remove: "which constrain the routing layer ... punishment's liveness is not encoded". In folder 2, punishment liveness is a restriction.
- Add: the real restriction set (`OneResolutionPerHTLC`, `OneHTLCPerHashPerChannel`, `OneChannelPerPtr`, `HonestForwardBeforeExpiry`, `CheatMaturityInFuture`, clock restrictions). Also add the listing and explanation of `CommitOnlyWhileOpen` (`Commit_After_Close_Witness` is falsified) and the three fairness assumptions `PunishmentLiveness`, `ForwarderCollectsInTime` (with listing) and `ForwarderRefundsInTime`, stated on committed steps.
- IV-B Structural Limitations: keep the first sentence. Remove the five-theory split paragraphs: folder 2 is one theory with all built-ins and the clock. Replace them with the four folder-2 limitations: one HTLC per channel at a time, balances not tied to HTLC amounts, liveness assumes cooperative updates, symbolic abstraction.

## V. Verification of the Model
- V-A1 Payment Channels: keep the prose. Replace the listings with the model's rules (`UpdateFrom` label, `!UpdateDone`, `FundingUnspent`). Change "the one-shot slot Free(ptr)" to "Mutex(ptr) and FundingUnspent(ptr)". Fix "then Punish_B" to "Punish_A". Add the FundingUnspent / Claim_Revoked paragraph.
- V-A2 Routing: keep the structure, with fact names updated (Route with amount and expiry, Fulfilled, Mutex). Replace the Forward_HTLC listing; in the model it produces `UpdateFor(ptrOut,<'add',y>)`, not `Route`. Remove "the constraint Eq(%vIn, %vOut %+ %fee) ... wormhole exploits", "concrete counterpart of ... Listing 1", "PaymentComplete", "the gap between FeeCharged and FeeEarned ... wormhole", "Open_Timeout", and "RedeemBeforeTimeout and IntermediaryMustClaim".
- **Add (new V-A3) "HTLC Steps as Channel Updates"**: Sender_Offer_HTLC excerpt, Update_State_HTLC, Commit_HTLC_Update, Add/Settle/Fail_Committed (verbatim), plus the TikZ life-cycle figure (new Fig. 4). This is the core of the new model. It replaces the old claim that HTLCs are not part of channel states, with OneResolutionPerHTLC as "the bridge".
- V-A4 Interactions with the Blockchain (empty in the draft): add the FundingUnspent single-spend paragraph (`No_Double_Publish`).
- V-B Verified Lemma(s): remove Table I (five theories, 87 lemmas) and the 87-lemma paragraph. Add a single-theory sentence and the summary table (new Table III). Keep the fee paragraph, but remove the wormhole sentences. Add `Fee_Is_Amount_Difference` and `Fee_Only_On_Successful_Forward`. Remove the duplicate Publish_Current_A/Claim_Funds_A listings, Fig. 4 (wormhole) and Table II (lemma groups of multihop.spthy).
- V-B a) Linear Single-Spend Discipline: keep the prose. Remove the "WRONG" listing (it is not in the model; describe it in prose) and the third copy of Revoke_Old_Secret. Replace Publish_Revoked_A and Lock_Funds_And_Open with the model's rules. Remove "all 43 lemmas still verify".
- V-C Protocol Properties: keep Lemmas 1-2 (text), with statements replaced by the folder-2 ones (proved with `-D=LIVENESS`). For Lemma 3, replace Forward1_Requires_Offer and the 2/3-hop variants with `Forward_Requires_Incoming`. Remove Lemma 4 (Value Conservation, Fee_Conservation_*, EndToEnd_*) and add Lemma "Amounts and fees" (`Sender_Pays_Invoice_Plus_Fees`). For non-vacuity, remove Multihop_Payment_Possible, Distinct_Parties_Configuration and Fees_Charged_On_Path_Possible, and point to Hand_Payment, Refund_Path_Witness and Second_HTLC_Same_Channel.
- **Add V-D "HTLC Steps and Channel Updates"**: Settle_Is_Channel_Update_Strong, HTLC_Commit_Correspondence, Add/Fulfil/Fail/Route/Mutex lemmas, three witnesses, and Table IV.
- **Add V-E "Structure of the Channel Layer"**: Updates_Do_Not_Fork, Update_From_Completed_State, Revoke_Once, the FundingUnspent mutant, and Table V.
- V-F (was "Timing and T3", now "Safety and Liveness"): remove all of the T1-T3 / Cltv / Clock / timeout.spthy text and the T3 removal experiment. Add: 50 safety lemmas preserved, liveness under fairness, Claim_Gap_Witness as a consequence of the assumptions, and Liveness_Collect_Witness as open.
- V-G Griefing and Wormhole: keep "We show this trace as a reachable griefing DoS ..." and "The wormhole attack [6] is an instance ... not claim it as new". Remove Honest_Intermediary_Refunds and the Wormhole_Fee_Theft/Steals_Exactly_The_Fees text. Add Refund_Path_Witness, and note that AttackerSkip is why Settle_Is_Channel_Update_Strong has a compromise exception.
- **Add V-H "Proof Engineering"**: cost (7.8 GB), tactics, placement of reused lemmas, pinned witnesses, reproducibility (66 lemmas on two Tamarin versions).

## VI. Scaling to N Hops
- Remove the whole section. Folder 2 has one generic Forward_HTLC for any path length, with amounts and expiries in Route and the attacker not abstracted away. Its useful content is now in V-A2.

## VII. Related Work
- Keep: the two draft sentences ("lighting" fixed to "Lightning").
- Add: the related-work paragraph of the completion-aware paper (UC, multi-hop locks, adaptor signatures, Pisa, agent skipping, Backes et al. for fairness).

## New: VIII. Conclusion and Artifact Availability
- Add both. The draft has neither.

## Appendix A (Lemma Catalogue)
- Keep: the descriptions of lemmas that exist in folder 2. Their statements are replaced where they changed: Invoice_Authenticates_Settlement, Settle_Requires_Receiver_Release, Settle_Excludes_Sender_Refund, Receiver_Paid_Invoice_Amount, Refund_Requires_Timeout, Loss_Requires_Inaction, Timeout_Race_Blocked (now LIVENESS, no T2b), Payment_Atomicity, and Intermediary_Never_Loses. Preimage_Secret_Until_Released, Invoice_Released_Once, HTLC_On_Opened_Channel and Claim_Requires_Release are unchanged.
- Remove: Forged_Invoice_Requires_Key_Compromise (+ Remark 3), Forward1/Forward2/Fulfill_Requires_*, Multihop_Payment_Possible, Fee_Conservation_*, Fee_Strictly_Positive_*, EndToEnd_Value_Conservation, Fees_Charged_On_Path_Possible, Honest_Intermediary_Refunds, Wormhole_*, and the multihop_modified.spthy file-name paragraph.

## Not classified with confidence (for the authors)
- Simon asks whether the two II-A paragraphs ("Concretely, ..." and "Channels can be closed ...") duplicate II-A2. They are kept; consider merging.
- The CLTV/CSV wording in "Channels can be closed ... (CLTV ...)": Simon thinks it should be CLTV, but a unilateral close's to_local delay is a relative CSV lock. It is kept unchanged; please check.
- Title: kept. The goal-2 paper uses "HTLCs That Wait for the Channel: Verifying Completion-Aware Lightning Payments in Tamarin". Decide whether the paper's focus changes.
- Figs. 3a/3b still show circled lemma-group numbers, but Table II is removed. Re-key them to the new tables or drop the circles in the figure source.
- The single-spend narrative (V-B a) is kept as prose about an earlier flawed rule. The flawed listing is removed because it is not in the model.
- The draft's claim "Removing T3/ForwarderResolvesInTime falsifies Intermediary_Never_Loses" has no folder-2 counterpart (no necessity run). Either re-run a necessity check for ForwarderCollectsInTime or leave it out.
