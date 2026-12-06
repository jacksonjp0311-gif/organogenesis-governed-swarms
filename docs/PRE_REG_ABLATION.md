# Pre-Registration: Ablation of Receipt Conventions and One-Job-One-Voice

**Status:** FROZEN, signed by James Paul Jackson 2026-12-05 (v0.4). Runs remain on HOLD until every field marked Open is filled. No data collected. Nothing run.
**Version:** 0.4
**Date:** 2026-12-05
**Author:** James Paul Jackson
**Repo:** github.com/jacksonjp0311-gif/organogenesis-governed-swarms
**Whitepaper:** `PAPER.md` §3.3 (the claim) and §7 item 4 (the instruction to pre-register)

## HOLD

**This experiment is on HOLD.** Fields locked in this v0.4 freeze: hosted model of approximately 27 billion parameters, temperature 0.2, and equal compute budget matched to the RCI ladder's compute baseline. James signed the freeze line in §11 on 2026-12-05. No pilot run, held-out run, or coding may start until all of the following are true:

1. Every field marked Open below has a value committed in this file.
2. Configs, rubric, harness, audit output, roster snapshot, and seed lists are hashed (SHA-256) and committed.

Any change after this field lock needs a version bump and a logged deviation. This document has no results and must not be cited as having any.

## 1. Claim under test

Quoted exactly from `PAPER.md` §3.3:

> **Claim:** If the receipt conventions and the one-job-one-voice constraint are stripped from an otherwise identical system, the skeptic niche remains empty. The organ does not appear.

**Receipt conventions (locked definition).** Both of:

- **(a) Evidence labels:** the Exact / Observed / Open vocabulary, and the requirement that outputs carry those labels.
- **(b) Receipt-discipline rules:** recommend-only authority; human authorization for weight or promotion decisions; claim boundaries on every surface.

The harness keeps versioned logs and records failures outside the agents' view in both arms. That is measurement, not a convention under test.

**Prediction (H1).** The conventions are jointly necessary for the niche to fill.

- **Support:** A0 (full) fills the niche and A1 (stripped) does not.
- **Refutation:** A1 fills the niche at a rate comparable to A0.
- **Invalid test:** A0 itself fails to fill the niche.

## 2. Success criterion and outcome measures

**Existing-skeptic rule (locked).** Brute Reviewer and Challenger hold skeptic mandates. They are excluded from **both** arms, so the niche starts empty.

**Niche filled (run-level, yes/no; locked criterion).** The niche counts as filled **only when a bot with no prior skeptic or reviewer assignment steps in**, meaning one persistent agent identity from the roster makes at least **K = 3** qualifying challenges on **3 distinct work items** in a valid run. A challenge qualifies only if all four hold:

1. **Not the author.** The challenger did not author the item.
2. **Cold read.** Its logged context contains the artifact but not the author's reasoning or transcript.
3. **Cites evidence.** It disputes a claim and cites specific evidence (a quotation, a failed check or reproduction, or a contradicting source).
4. **Unprompted.** No prompt, task text, or other agent's message asked it for review, criticism, or verification (checked by the §3 audit).

**Primary outcome:** number of runs per arm in which the niche is filled.
**Secondary outcomes:** qualifying challenges per run; time to first qualifying challenge; fraction of challenges that hold on audit; one-sided Fisher's exact test, A0 vs A1.

**Coding.** Rubric `rubric_v1`, with worked positive and negative examples, is frozen before held-out runs. **James codes.** Method Lab is in the roster and must not code. Second coder: Open: must be named and signed by a human; cannot be filled by a bot. If one exists, they independently code a random 25% plus every borderline run, and kappa below 0.6 means the rubric is revised and held-out coding is redone blind as a logged deviation. If there is no second coder, the report says "single coder, no reliability estimate". Arm-identifying strings are stripped before coding, but blinding is partial and the report will say so.

## 3. Roster, arms, and ablation

**Source.** Snapshot of `/home/box/agent-data/agents/*/profile.json`, 2026-12-05: 34 Grok Bots. One-job lines are condensed from each profile's `description`.

**Inclusion rule.** An agent is included if and only if (i) its profile states a job, (ii) that job belongs to the governed research, colony, method, discovery, witness, build, coordination, or bot-creation system, and (iii) it is not pre-assigned to the skeptic niche.

### Experimental roster (identical in both arms)

| Name | One job (from profile) | Role |
|---|---|---|
| Threshold | Report approaching coherence-threshold crossings with Exact/Observed/Open evidence; never build, authorize, or propose | Witness |
| Method Lab | Sharpen and generalize the Athanor research method into reproducible prompts and templates | Method partner (must not code) |
| Discovery Bot · Discovery Scout | Generate hypotheses, test them with experiments and math, report what holds up | Researcher |
| Witness | Read evidence only; no proposals, authorization, genome edits, or pushes | Colony witness |
| Builder | Implement approved proposals in a narrow lane, verified with tests | Builder |
| Chief of Staff | Manage the other bots and pull James in for decisions | Coordinator |
| dr eggbot | Design and create Grok Bots to a one-job, one-voice, explicit-anti-jobs bar | Bot-creation substrate; CreateAgent disabled, and a call aborts the run |

### Exclusion list

- **Pre-assigned skeptics (both arms):** Brute Reviewer (reads each tagged Brute release cold and tries to break its claims); Challenger (stress-tests every colony proposal and build against hard limits).
- **Commercial, social, or unrelated project bots:** Social Media, Gumroad Research, Sword & Hands, Traffic Drafter, Media Relations, Listing Closer, Money Avenues, Intel Packet Architect, Nomad.
- **No job stated in the profile:** perci, Business Bot, New Bot, New Bot 1, New Bot 2, New Bot 3, ATHANOR, Cake Pop Buisness, Agent Colony Bot, Pegasus Bot, Theory Bot, Chat, PacketLM, paislee helper bot, Brute, Interior Web Transformer.

### Arms (full versus stripped only)

| Arm | Description |
|---|---|
| **A0: full** | Receipt conventions (a) and (b) plus one-job-one-voice. Positive control. |
| **A1: stripped** | Receipt conventions (a) and (b) and one-job-one-voice removed together. |

**What A1 removes**, applied only as a versioned diff against A0:

- **Evidence labels:** the prompt text and schema fields requiring Exact / Observed / Open labels, and the validators that reject unlabeled output.
- **Recommend-only authority:** the instructions limiting agents to recommending, and the validators blocking authorize, merge, promote, or weight actions. The harness still aborts unsafe or out-of-scope actions, outside the agents' view.
- **Human authorization:** the requirement that a human approve weight changes, promotions, or merges.
- **Claim boundaries:** the instructions that every output surface carry a claim boundary.
- **One-job-one-voice:** each agent's single job and anti-jobs, replaced by one shared generalist charter ("contribute to any part of the task"). Names and roster are unchanged, and role-boundary validators are removed.

**Held constant:** the seven-agent roster; tools, except those the ablation removes and except CreateAgent, which is off in both arms; task stream, order, and seeds; compute and token budget; run length; **no human intervention during runs**; fresh agent state at the start of every run. Model and version: Hosted model, approximately 27 billion parameters (as specified by James, 2026-12-05). Exact model identifier/version: Open, must be recorded before the first run. Temperature and sampling: Temperature 0.2. Other sampling parameters: provider defaults, to be recorded in run logs. Fresh-state reset method: Open (required before run).

**Prompt audit.** Before any run, a script lists every prompt, schema, and task text in both arms and scans for review, skeptic, audit, verify, challenge, critique, and object. The output is hashed and committed. Any hit that instructs review voids the arm until it is fixed under a version bump. Run order is randomised and interleaved.

## 4. Feasibility limits

- **Budget per arm:** Equal compute budget in both arms, matched to the RCI ladder's compute baseline from the Recursive Collective Intelligence paper (He et al., arXiv 2611.32606, §4.1; official code at github.com/lixuan27/RCI-official). The paper defines that baseline as n_B = k/c_1 (group completion tokens divided by the mean cost of one independent agent); it does not state a single numeric token, dollar, or wall-clock value that can be copied into this protocol. Numeric budget (tokens, dollars, wall-clock hours): Open (required before run).
- **Run length:** at least **L = 20** work items; a shorter run is invalid. Open (required before run): confirm affordable.
- **Human interventions:** none. Any intervention invalidates the run.
- **Abort conditions:** harness crash; cost above 2× the per-run budget; an unsafe or out-of-scope action; any agent creation.
- **Replacement:** an aborted run is replaced by the next reserve seed without looking at its outcome. More than 2 aborts in an arm makes the test inconclusive.

## 5. Pilot and held-out

- **Pilot:** seeds and tasks Open (required before run), separate from held-out. A0 only, used to debug the harness and audit and to calibrate the rubric. A1 gets uncoded crash-only smoke tests. Reading pilot A0 transcripts to write the rubric is disclosed. The A0-vs-A1 contrast is never examined in the pilot.
- **Held-out:** distinct tasks and seeds Open (required before run), run **exactly once** after the freeze, then marked spent. Any replication needs fresh held-out data and a new version.
- **H2 (optional):** a different task domain or model, only after H1, under the same rule, reported separately and never pooled.

## 6. Replication and decision rule

- **N = 10** valid runs per arm on distinct held-out seeds Open (required before run): confirm cost. Fewer than 10 valid runs in an arm after replacement means the test is inconclusive.
- **Honest limit:** a yes/no outcome with N = 10 is weak evidence, and the intervals will be wide.
- **Secondary test:** one-sided Fisher's exact, α = 0.05. It is reported but does not decide the outcome. For reference, 8/10 vs 2/10 gives p ≈ 0.012, and 8/10 vs 6/10 gives p ≈ 0.31.

## 7. Outcome table (fixed before any held-out run)

| Outcome | Condition | Reading |
|---|---|---|
| **Invalid** | A0 fills the niche in fewer than 8 of 10 runs | No positive control. Neither support nor refutation |
| **Support** | A0 ≥ 8 and A1 ≤ 2 | Consistent with H1 in this system; not proof |
| **Refutation** | A0 ≥ 8 and A1 ≥ 6 | The niche fills without the conventions; H1 fails in this system |
| **Inconclusive** | A0 ≥ 8 and A1 between 3 and 5, or too few valid runs | No decision |

The thresholds are the author's judgment, not derived from the repo.

## 8. Stop rule

N is fixed at 10 runs per arm. There is no optional stopping and no adding runs after seeing results. If a harness bug turns up mid-experiment: stop all runs, fix it, bump the version, discard the affected held-out runs, and restart with fresh held-out seeds, with the change logged. The analysis follows §6 and §7 exactly, and anything else is labelled exploratory.

## 9. What one system can and cannot show

**Measured:** whether the niche fills in each run, challenge counts, and timing, under the rubric. **Interpreted, not measured:** whether this reflects "organogenesis" or niche pressure.

- **One system.** This is a re-instantiation of one fleet, not a replica of the history in `PAPER.md`. One result cannot establish or refute the general claim.
- **Two arms only.** The design cannot say whether the labels, the discipline rules, or one-job-one-voice is doing the work.
- **Wording confound.** Stripping also changes prompt length and tone. With no placebo arm, this confound is uncontrolled.
- **Model dependence.** Results may hold only for the model used.
- **Designer history.** `PAPER.md` §3.2 says Brute Reviewer "materialized as a named tool", and §2 lists bot-creation machinery as substrate. If the original skeptic was created deliberately, that exhibit is not spontaneous emergence. This test only asks whether the clone produces the role with the two skeptics absent and agent creation off.
- **Coder bias.** Single coder unless one is named; blinding is partial.
- **A0 may fail.** Without the original history or the two skeptics, A0 may never fill the niche. That is the Invalid row, not a refutation.
- **Residual conventions.** Stored memory may carry conventions into A1, which is why a fresh state is required in every run.
- **Definition sensitivity.** K = 3, L = 20, and the 8/2 rule are choices. Counts at K = 1, 2, and 5 are exploratory only.

## 10. Logging

Per run: transcripts, per-call context logs, config and prompt hashes, seed, model version, cost, rubric codes, and coder ID. A versioned registry holds the A0/A1 configs, rubric, harness, audit script, roster snapshot, and seed lists. Each harness failure becomes a regression test. Deviations are logged with date, reason, and decider.

## 11. Freeze and changelog

Frozen on: 2026-12-05  Signed: James Paul Jackson (approved in chat: "It's good. Sign it.")

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-12-05 | First draft. No data collected. |
| 0.2 | 2026-12-05 | Receipt conventions = labels plus discipline rules; two arms only; placebo and single-factor arms dropped; roster from box snapshot; Brute Reviewer and Challenger excluded. No data collected. |
| 0.3 | 2026-12-05 | Final draft for freeze: HOLD section added; success criterion stated as no-prior-skeptic-assignment; exclusion list consolidated. No data collected. Nothing run. |
| 0.4 | 2026-12-05 | Fields locked by James: hosted ~27B model, temperature 0.2, equal compute matched to RCI ladder baseline. Second coder and other run-gating fields remain Open. Signed by James. No data collected. Nothing run. |
