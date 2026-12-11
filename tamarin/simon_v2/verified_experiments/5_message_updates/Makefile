# add: make fails if any lemma does not give its expected result (use make -k
# add: to run the remaining groups anyway).
# add: every lemma runs in its own Tamarin call through ../run_lemma.sh, which
# add: classifies the result (VERIFIED, FALSIFIED, INCOMPLETE, TIMEOUT,
# add: OUT_OF_MEMORY, ERROR) and appends a row with git revision, tool
# add: versions, flags, limits and result to results.tsv. Full logs: logs/.
#
#   make                 goal2 + witness + helpers + safety (no flags)
#   make liveness        lemmas that exist only with -D=LIVENESS
#   make summary         counts per result from results.tsv
#   make lemma L=Hand_Payment [FLAGS=-D=LIVENESS]
#   LIMIT=3600 MEM=12G make ...   change time / memory limit per lemma

TAMARIN ?= tamarin-prover
THEORY   = lightningupd.spthy
RUN      = TAMARIN=$(TAMARIN) ../run_lemma.sh $(THEORY)
export LIMIT ?= 1800
export MEM   ?= 8G

# Goal 2: HTLC steps take effect only after a completed channel update.
# add: the last four are new (Add/Fulfil/Fail through channel updates, refund witness).
GOAL2 = Settle_Is_Channel_Update HTLC_Commit_Correspondence \
        Add_Is_Channel_Update Fulfil_Needs_Committed_Add \
        Fail_Is_Channel_Update Refund_Path_Witness \
        Settle_Is_Channel_Update_Strong Route_Requires_Commit \
        Mutex_Release_Requires_Commit

# add: exists-trace witnesses for the message-based update (folder 5 only):
# add: an update, an add, a forward, a settle back, two channels in parallel.
WITNESS = One_Update_Witness One_Add_Witness Forward_Fulfil_Witness \
          Settle_Back_Witness Two_Channel_Update_Witness
# add: the last one is the attack: with A's key compromised, B completes an
# add: update that A never built (why Update_Requires_Negotiation has a
# add: compromise disjunct).

# add: exists-trace lemma that must be FALSIFIED (the trace must not exist).
GOAL2_NO_TRACE = Commit_After_Close_Witness

# add: helper lemmas for the safety lemmas below (proof aids, not results).
HELPERS = Route_Made_Once Route_Has_Amount Paid_Has_Amount \
          Fulfilled_Out_Released Release_By_Creator

# Simon's safety lemmas (and ours), 50 in the configuration without flags.
SAFETY = state_update delayed_funds instant_funds settlement_is_traceable \
         No_Punishment_Without_Cheating Funds_Locked_Before_Update \
         OneOutcomePerHTLC Invoice_Released_Once Invoice_Has_Secret_Preimage \
         HTLC_On_Opened_Channel Fulfilled_Requires_Release \
         Settle_Requires_Outgoing_Redeemed Fee_Only_On_Successful_Forward \
         Claim_Excludes_Refund Redeem_Excludes_Refund \
         Receiver_Paid_Invoice_Amount ForwardTimeGap Claim_Requires_Release \
         Redeem_Requires_Receiver_Release Invoice_Authenticates_Settlement \
         Refund_Requires_Timeout Forward_Expiry_From_Upstream \
         Fee_Requires_Forward Loss_Requires_Inaction \
         Forward_Amount_From_Upstream Expiry_Unique \
         Amount_Decreases_Along_Route Fee_Is_Amount_Difference \
         Offer_Precedes_Forwards Redeem_Reveals Expiry_Below_First_Hop \
         Incoming_Resolved_By_Claim_Or_Timeout Outgoing_Preimage_Kept \
         Collect_Enabled Refund_Enabled Invoice_Signature_Origin \
         Punish_Enabled Offer_Requires_Invoice No_Double_Publish \
         Funding_Spent_Once Forward_Requires_Incoming \
         Settle_Requires_Receiver_Release Hop_Forwarded_Once \
         Forward_Excludes_Fulfill Receiver_Paid_At_Most_Offered \
         Settle_Excludes_Sender_Refund

# Lemmas that exist only with -D=LIVENESS.
# add: the first four are helper lemmas (only in the LIVENESS block).
LIVENESS = Redeem_Refund_Exclusive Settle_From_Redeem Fail_From_Refund \
           Settle_Fail_Exclusive \
           Cheating_Never_Pays Intermediary_Never_Loses_Under_Liveness \
           Payment_Atomicity_Under_Liveness Timeout_Race_Blocked \
           Forwarder_Claims_In_Time Forwarder_Refunds_In_Time \
           Intermediary_Recovers_Funds \
           Forwarder_Claims_In_Time_Committed Intermediary_Never_Loses_Committed
# add: OPEN in this folder (message-based update): these do not finish within
# add: 20-70 min and 6-7 GB (TIMEOUT or OUT_OF_MEMORY); the same lemmas are
# add: verified in folder 2. `make open5` runs them. Update_Requires_Negotiation
# add: carries a compromise disjunct here (see the README: attack with A's key).
OPEN5 = Hand_Payment Update_Without_Negotiation_Witness \
        Update_Requires_Negotiation Ltk_Known_Implies_Compromised \
        Preimage_Secret_Until_Released Sender_Pays_Invoice_Plus_Fees

# add: OPEN: exists-trace witness that times out (30 min, two variants); not
# add: part of `make liveness`. Try it with: make open LIMIT=7200
LIVENESS_OPEN = Liveness_Collect_Witness Liveness_Refund_Witness
# add: Liveness_Refund_Witness is verified in folder 2; here it runs out of
# add: memory (6 GB after 20 min, 12 GB after 29 min).
# add: exists-trace lemmas that must be FALSIFIED (the trace must not exist).
LIVENESS_NO_TRACE = Claim_Gap_Witness

.PHONY: all verify goal2 witness open5 helpers safety liveness open lemma summary check-count clean
SHELL = /bin/bash

all: goal2 witness helpers safety   # add: witness
verify: all

goal2:
	@fail=0; for L in $(GOAL2); do $(RUN) $$L || fail=1; done; \
	 for L in $(GOAL2_NO_TRACE); do EXPECT=FALSIFIED $(RUN) $$L || fail=1; done; exit $$fail

# add: witness lemmas
witness:
	@fail=0; for L in $(WITNESS); do $(RUN) $$L || fail=1; done; exit $$fail

helpers:
	@fail=0; for L in $(HELPERS); do $(RUN) $$L || fail=1; done; exit $$fail

safety:
	@fail=0; for L in $(SAFETY); do $(RUN) $$L || fail=1; done; exit $$fail

# add: Hand_Payment is in OPEN5 here (out of memory); folder 2 runs it first.
liveness:
	@fail=0; for L in $(LIVENESS); do $(RUN) $$L -D=LIVENESS || fail=1; done; \
	 for L in $(LIVENESS_NO_TRACE); do EXPECT=FALSIFIED $(RUN) $$L -D=LIVENESS || fail=1; done; exit $$fail

# add: the lemmas that are open in this folder
open5:
	@for L in $(OPEN5); do $(RUN) $$L; done   # add: e.g. make open5 LIMIT=3600 MEM=12G

open:
	@for L in $(LIVENESS_OPEN); do $(RUN) $$L -D=LIVENESS; done

lemma:
	@$(RUN) $(L) $(FLAGS)

# add: check that GOAL2 + HELPERS + SAFETY is exactly what Tamarin loads
# add: without flags, and LIVENESS what it adds with -D=LIVENESS.
check-count:
	@diff <(echo $(GOAL2) $(WITNESS) $(OPEN5) $(GOAL2_NO_TRACE) $(HELPERS) $(SAFETY) | tr ' ' '\n' | sort) <(../list_lemmas.sh $(THEORY) lemmasupd.spthy | sort) && echo "Makefile lists match the theory (no flags)"
	@TAMARIN=$(TAMARIN) ../check_lemmas.sh $(THEORY) $(THEORY) lemmasupd.spthy
	@FLAG=LIVENESS TAMARIN=$(TAMARIN) ../check_lemmas.sh $(THEORY) $(THEORY) lemmasupd.spthy

summary:
	@../summary.sh results.tsv

clean:
	rm -rf logs results.tsv
