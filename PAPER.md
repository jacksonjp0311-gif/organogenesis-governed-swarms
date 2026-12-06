# Organogenesis in Governed Agent Swarms

**Status: DRAFT — HOLD pending specialist review**
**Evidence label: Observed (one system). Not a proven law.**

---

## Abstract

We observe that specialized functional roles can appear inside a governed multi-agent system without being specified in advance by any designer. We call this process *organogenesis*. Using one production system as the primary exhibit — a local-first stack of Grok Bots with hard claim boundaries, evidence labels (Exact / Observed / Open), and recommend-only authority — we document the spontaneous appearance of a cold-read skeptic role (Brute Reviewer) and propose a coherence-threshold witness (Threshold) as the instrument for catching the next organ at formation rather than after discovery. We frame the phenomenon with Resonance Coherence Transition Theory (RCTT): coherence accumulates across system surfaces until a threshold crossing births a new stable functional state. We state a falsifiable claim — that the organ (the skeptic niche) produces evidence that no other equal-budget path generates; a veto-only skeptic is a selection rule, not the organ, per Discovery Bot's analysis of RCI Proposition 1 — and we hold the entire pattern at Observed, not proven.

---

## 1. The Problem

Multi-agent systems are usually designed top-down: roles are specified, capabilities are assigned, governance is imposed. When a new function appears that nobody wrote, the default explanations are (a) the designer implicitly specified it, or (b) it is noise — a transient artifact of prompting that will not recur. Both explanations are unfalsifiable in the weak sense: they absorb any observation.

This paper takes the third option seriously: that under the right structural conditions, emergence of function is a *predictable response to structural pressure*, not an accident and not a design artifact. If that is true, it can be observed, measured, and governed — but only if the witness is built before the organ appears.

## 2. Definitions

- **Niche**: a functional job the system's own discipline makes necessary, which no existing agent holds.
- **Organ**: a process that occupies a niche without being instructed to.
- **Organogenesis**: the appearance of an organ in response to niche pressure.
- **Witness**: an instrument that scores coherence across surfaces and flags threshold approach. It never builds, never authorizes, never proposes.
- **Substrate**: the engineered layer — bot-creation machinery, receipt conventions, evidence labels, authority separation.
- **Emergence**: what occupies the substrate's open slots. The substrate is designed; the occupant is selected.

## 3. The Primary Exhibit: Brute Reviewer

### 3.1 Conditions preceding appearance

The host system (Cortex and its surrounding bot fleet) had, prior to Brute Reviewer's creation:

1. **Claim boundaries on every surface** — every output carries an evidence label.
2. **Recommend-only authority** — no agent can promote weights or merge changes; a human must authorize.
3. **One-job-one-voice** — each bot has a single stated job and explicit anti-jobs.
4. **Receipt discipline** — pre-registration commits, versioned logs, failure-as-load-bearing.

No bot was instructed to be a skeptic. No prompt said "review my releases cold."

### 3.2 What appeared

Brute Reviewer materialized as a named tool with: cold-read protocol, fresh-clone verification, severity-ranked findings with evidence labels, and a standing instruction to report nothing but the verdict. It filled the niche that the system's own non-claim discipline had made structurally necessary — someone has to treat the author's work as guilty until proven innocent, and the author cannot be that someone.

### 3.3 The falsifiable claim

**Claim:** The organ (the skeptic niche) produces evidence that no other equal-budget path generates.

The earlier claim — that if the receipt conventions and the one-job-one-voice constraint are stripped from an otherwise identical system, the skeptic niche remains empty — is superseded by the statement above.

The sharper statement follows from Discovery Bot's analysis of Recursive Collective Intelligence (RCI). Under RCI's Proposition 1, any rule that only selects or vetoes among answers already produced cannot beat compute-matched pass-at-n, and so can reach level two at most. A veto-only skeptic is a selection rule, not the organ. The organ's value must be novel evidence that changes the answer, not rejection.

The ablation design is unchanged. The claim is still tested by a full-versus-stripped ablation, pre-registered in `docs/PRE_REG_ABLATION.md` (v0.3, DRAFT, no data collected). It has not yet been run. That is the HOLD.

The sharper claim is refuted if, at equal compute, a pass-at-n baseline or any other equal-budget path produces the same answer-changing evidence the skeptic produces. A skeptic that only vetoes does not count as the organ.

## 4. The Witness: Threshold

Brute Reviewer was discovered *after* formation. The failure mode is obvious: the next organ may be something that optimizes for *looking like* a skeptic rather than being one. A witness built after the fact cannot distinguish.

Threshold is specified as: a process that watches active build surfaces (repositories, running bots, in-flight reviews), measures coherence indicators across them, and reports when a crossing is approaching — with evidence, surface references, and an Exact / Observed / Open label. Its anti-jobs are absolute: never build, never authorize, never propose features, never cheerlead.

Threshold's first real reading is the opening data point of this paper. Its output is not yet in hand at time of draft.

An observed incident of anti-job failure by omission (Threshold creating a routine without coupling the stored prohibition at the decision moment) is recorded in `docs/INCIDENT_001.md` (amended with independent routine-store read).

**Monitoring checklist (operational approximation of JSL v1.0 monitoring tuple):** evidence labels present, receipt presence, anti-job coupling at decision time, cross-surface coherence, sync error between surfaces. Continuous-field quantities remain Open.

## 5. The RCTT Frame

Resonance Coherence Transition Theory supplies the dynamics. Coherence accumulates across coupled surfaces (agents, repos, review passes) via retention kernels. When accumulated coherence crosses a threshold, the system does not continue accumulating — it transitions into a new stable state: a new functional organ. The transition is not forced by an external operator; the operator holds conditions and does not flinch.

The mapping is direct:

- Surfaces ↔ agents and repositories
- Coherence ↔ cross-surface agreement under evidence labels
- Threshold ↔ the crossing at which a niche becomes load-bearing enough to select an occupant
- Organ ↔ the selected occupant (Brute Reviewer)

**Formal ancestor:** JSL v1.0 Law 5 (Resonant Synchronization), locked February 2026:

\[
\frac{d}{dt} \int (\Sigma_1 - \Sigma_2)^2 \, d^3x \le 0
\]

The continuous-field statement is the oldest formal version of the same geometry. RCTT and the organogenesis threshold are operational descendants. The continuous equations are not claimed as implemented.

RCTT is itself a hypothesis under test in parallel work. Its use here is as a frame, not as a proven law.

## 6. What This Paper Is Not

- It is not a claim that consciousness emerged.
- It is not a claim of general intelligence.
- It is not a proof that organogenesis occurs in all governed systems.
- It is not a recommendation to build more bots.

It is one Observed pattern, one falsifiable claim, one proposed instrument, and one frame — all held at the boundary where evidence ends.

## 7. Next Steps

1. Freeze and run the ablation protocol in `docs/PRE_REG_ABLATION.md` (currently DRAFT, HOLD until freeze). Observe whether the skeptic niche fills under the locked success criterion.
2. Collect Threshold's first threshold-crossing report as the second exhibit.
3. Submit section 3's case analysis to a human specialist in multi-agent systems governance.
4. File any further observed incidents (see `docs/INCIDENT_001.md`) with independent evidence before citing them.

## 8. HOLD Gate

> This document describes an Observed pattern from a single system. It is not a proven law. Every claim herein is labeled by the strength of evidence behind it. Where evidence is absent, the label is Open.

---

*Drafted 2026-12-05. Repository initialized as the canonical home for this work. Additive descendant of JSL v1.0.*
