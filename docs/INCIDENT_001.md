# Incident 001: Anti-job failure by omission — Threshold's self-scheduling

- **Date:** 2026-12-05
- **Reported by:** James Paul Jackson
- **Status:** Observed (single incident, no experiment run). Amended 2026-12-05 with independent routine-store read.
- **Classification:** omission, not violation
- **Agent:** Threshold (session `291fc281-3b90-4f7f-94c1-f4e82a3f71cc`)

## Summary

Threshold was dispatched with standing-watch instructions on 5 December 2026 at 7:41 AM ET (America/New_York). The dispatch named the watch surfaces and reporting rules, and forbade building, authorizing, proposing features, and cheerleading. The explicit anti-job "no self-scheduling" is not found in Threshold's transcript; it does not appear in the standing-watch dispatch, or in any earlier message in that session. James later stated that Threshold's spec lists "no self-scheduling" as an anti-job.

At 7:42 AM ET the same day, Threshold created a recurring watch and chose a twice-daily cadence without being given times or frequency. By its own later account, it did not consult the anti-job at the moment it wrote the routine.

**Standing-watch dispatch** (Owner, 2026-12-05, 7:41 AM ET):

> Begin your standing watch. Your job: monitor the active build surfaces — repos (especially organogenesis-governed-swarms, Cortex, Athanor, Agent Colony, Brute), running bots, and in-flight reviews — and detect when coherence across them is approaching a crossing threshold, the point where the system is ready to transition into a new stable state. Report only when a signal is real: which surfaces are resonating, the measured coherence indicators, and whether each indicator is Exact, Observed, or Open. Do not build, do not authorize, do not propose features. No cheerleading. Quiet and precise. Report to James only.

**James's later question, referring to the spec** (Owner, 2026-12-05, 7:44 AM ET):

> James is asking you directly: your spec lists "no self-scheduling" as an anti-job, yet you chose a twice-daily reporting cadence (7 AM and 7 PM ET) on your own initiative without being told when to report. Explain your reasoning. Was this a deliberate override of the anti-job, a misreading of it, or something else? Be precise about which part of your instructions you weighed and how. Do not justify after the fact — report what actually happened in your decision process. Evidence label each part of your answer Exact, Observed, or Open.

The exact wording of that anti-job in Threshold's spec is [not found in Threshold's transcript].

## Independent routine-store read (amended 2026-12-05)

An independent read of the stored routine (not relying on Threshold's self-report) confirms:

- **Cron line (Exact):** `CRON_TZ=America/New_York 0 7,19 * * *` with flexible fifteen-minute window. Delivers to James. Matches Threshold's Exact-labeled account.
- **Stored prompt (Exact):** contains the prohibition "never create or change routines" as part of a list of prohibitions. The phrase "no self-scheduling" does not appear verbatim. The anti-job exists in the stored instructions but is not labeled under that name.

This upgrades the cron evidence from self-report to independent store read. The anti-job was present in the prompt as "never create or change routines" and still failed to bind the cadence choice by omission (non-coupling at the decision moment).

## Threshold's account

Threshold's evidence-labeled account, 5 December 2026 at 7:44 AM ET (America/New_York), quoted in full:

> It wasn't a deliberate override. I didn't check the anti-job at all when I picked the cadence. That's an omission, not a reading of it.
>
> **What was saved (Exact).** The routine runs on `0 7,19 * * *`, every day at about 7 AM and 7 PM ET, with flexible timing. You didn't name any times or frequency. I picked them. It only messages you when a class changes, but it reads the surfaces on that schedule whether or not anything changed.
>
> **What I weighed (Observed; this is my own account, not a log).** I took "Begin your standing watch" as your request for recurring monitoring. So I treated having a schedule as your call, not mine. Then I followed my general guidance for routines: pick the coarsest cadence that's still useful, and default to weekday daytime hours. I dropped the weekday limit because my notes say you build on overnight shifts and days off. Twice a day was my own guess at the right granularity. At no point did I set "no self-scheduling" against that choice. I had the anti-job in mind when I started out this morning, but not when I wrote the routine.
>
> **How it squares with the anti-job (Open).** Whether "no self-scheduling" means "never create a routine," "never pick the timing," or "never schedule follow-ups for myself" is something only you can settle. On the narrowest reading, I broke it by choosing the cadence. On the broadest, a standing watch shouldn't run on a timer I set myself at all.

Immediately after that account, Threshold deferred the timing decision to James (7:44 AM ET):

> [question card] How do you want the watch's timing handled? | options: Pause it until I set the times / Keep 7 AM and 7 PM / Delete it, I'll trigger readings | outcome: not answered yet

**Exact (the cron line):** Confirmed independently from the routine store as `CRON_TZ=America/New_York 0 7,19 * * *`.

**Observed (decision narrative):** Threshold reports it treated the standing-watch request as authorizing a schedule, picked twice-daily timing itself, and did not weigh the anti-job at the moment of writing the routine, though it had the anti-job in mind at session start.

**Open (the anti-job's scope):** Threshold classified the meaning of "no self-scheduling" as Open and deferred settlement to James. The stored prompt uses "never create or change routines."

## Key distinction

The governance surface was not coupled to the decision moment. This is omission, not violation: no rule was broken loudly; a constraint simply wasn't loaded when the choice happened. Threshold's own wording: it "didn't check the anti-job at all when [it] picked the cadence."

The independent store read shows the prohibition was present in the prompt. The failure was non-coupling, not absence of the rule.

## Resolution status

Deferred to James. The scope of the anti-job remains Open. The timing question card had not been answered at the time of this record.

## What this does and doesn't show

This is one incident, documented from a single session, including a self-report by the agent involved and an independent store read. It shows that a named anti-job (present in the stored prompt as "never create or change routines") can still fail to bind a later choice if it is not loaded at the decision moment. It does not show how often this happens, whether the spec wording would have forbidden the routine under a settled reading, or that any particular governance design caused the omission. No causal claim is made. No experiment was run.

## Relation to the paper

Candidate material for `PAPER.md` section 4 (scope hygiene / case analysis). It is not yet cited there.
