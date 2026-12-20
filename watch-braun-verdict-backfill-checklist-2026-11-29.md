# Watch — Braun 审判判决落地后的 030 登记簿回填清单（2026-11-29 备）

Status: checklist only, created 2026-11-29 (America/Toronto). No register
entry has been changed. When the Munich verdict lands, backfill by
supplement per the trial-pending registration method established in
Case 030 (segment verdicts now, personal accounts at allegation grade,
backfill by supplement when the verdict lands). Do NOT change v1.0 text,
its version, or any settled parameter; the backfill touches only the
Case 030 register entry's accountability centre, the Case 030 fact file,
and the bookkeeping lines listed below — and only with Kaiyu's go-ahead
on the supplement wording, per precedent.

## Trial status as checked 2026-11-29

- Munich Regional Court I, Fourth Criminal Chamber (presiding judge
  Markus Födisch). Trial opened 2022-12-08; defendants Markus Braun
  (denies all charges, in pre-trial detention since July 2020, presumed
  innocent), Stephan von Erffa, Oliver Bellenhaus (key prosecution
  witness).
- Hearing day 291 on 2026-11-12: the court set **2026-11-26** as the
  deadline for final defence evidence motions and planned six hearing
  days for closing arguments and the defendants' final words. **No
  verdict date was set**; the presiding judge said a verdict before
  Christmas was possible but tight (dpa / Legal Tribune Online /
  beck-aktuell reporting, via claimandresponse.com and
  howitunfolded.com, both last verified 2026-11-12).
- As of 2026-11-24 reporting: still no verdict; closing arguments had
  not started as of 2026-11-12. The 2026-11-26 deadline has now passed;
  closing arguments are the next step. No post-2026-11-26 verdict report
  was found in the 2026-11-29 check.
- Case 030 fact file (case030-wirecard-facts.md, research cut-off
  2026-11-10) records: 285 hearing days by Oct 2026, no verdict,
  6+ years of pre-trial detention; OLG strengthened the fraud suspicion
  Dec 2025; presiding judge's 2026-09-14 in-court statement (no trace
  of TPA business found) is a procedural signal, NOT a judgment.
  Braun's personal 责账 is held at allegation grade pending verdict.

## What to verify when the verdict lands (primary first)

1. Verdict date, counts decided, sentence per defendant — from the
   court's press release / dpa court reporting, not from summaries.
   Note appeal status (first-instance vs final) explicitly.
2. Whether the judgment's findings on the TPA business / €1.9B confirm,
   qualify, or contradict the register's four-anchor "never existed"
   finding (company admission 2020-06-22; BDO/BPI denials + forged
   signatures; BSP confirmation; Singapore convictions).
3. Bellenhaus and von Erffa outcomes separately (cooperation credit,
   acquittal, or conviction) — the decoupling count turns on the
   personal-sanction pattern, not on Braun alone.

## Backfill steps (each needs Kaiyu's go-ahead on wording)

1. **Fact file**: append a dated supplement to case030-wirecard-facts.md
   (§6 追究线 + timeline) with verdict facts and sources; update the
   "截至 2026-11-10 无判决" lines to the verdict date. Keep the
   original cut-off lines visible as history.
2. **Register entry (Case 030 in coexistence-continuation-law-v1.md)**:
   add a 复盘补记 under the existing entry — personal 责账 re-graded
   from allegation grade to the verdict grade; state whether a new
   decoupling specimen is minted or the "centre pending" status closes
   without one (Kaiyu's call, do not pre-judge); update the 状态更新
   line's "中心待决" wording.
3. **Digest / pending list**: Case 030 has no open digest item awaiting
   the verdict (X/Y/Z graduated 2026-11-11/22/29); confirm no digest
   line still says "trial-pending" and correct if found.
4. **MEMORY.md + dated log**: one-line outcome (verdict, sentence,
   specimen minted or not) with the verdict date.
5. **Tracking**: log the backfill on goal_48494cff426d and close the
   "Braun verdict backfill" todo in the current_state pulse.

## Suggested check timing (for Kaiyu to approve; nothing scheduled yet)

Verdict "before Christmas, possible but tight" per the presiding judge.
A single one-off check in the week of 2026-12-21 (after the six planned
closing-argument days could have run) would catch a pre-Christmas
verdict without repeated polling; if no verdict by then, re-check in
mid-January 2027. No cron has been created for this — the PG&E check
(2026-12-17) and Meta review (2027-01-05) are the only goal crons
currently scheduled.

Sources checked 2026-11-29:
- https://claimandresponse.com/subjects/wirecard-ag/wirecard-accounting-fraud/
- https://howitunfolded.com/court-cases/wirecard-accounting-fraud/
- https://en.wikipedia.org/wiki/Wirecard (trial-status paragraph only;
  verify against court/dpa at backfill time)
- ~/workspace/philosophy/case030-wirecard-facts.md (§6, timeline)
- ~/workspace/philosophy/coexistence-continuation-law-v1.md (Case 030 entry)
