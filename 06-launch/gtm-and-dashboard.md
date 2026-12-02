# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | _(not filled in)_ |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, One-Click Compliance Checklist, Largest single time gap (14.6 vs. 3.0 min), but it's off the primary metric, and bad pre-fills could hit the compliance guardrail.
- **Target audience:** Fleet coordinators (dispatchers) at the 3 pilot 3PL accounts who:

are on a supported app version, so they're eligible for the feature flag
have completed or started at least one compliance check in the last 2 weeks
are assigned to the variant arm of the experiment

## Launch Tier
- **M, Targeted**, Revenue impact: indirect but significant. B1 doesn't generate new revenue in the pilot. It addresses the complexity that 4 of 5 churned accounts cited, and it backs the speed commitment in the Velocity initiative, which exists to hold on to your largest enterprise account. If that account is one of the 3 pilot accounts, how this lands affects a renewal, which is one more reason to manage it rather than just switch it on.

## Channels
1. **Owned: What it is: a one-time prompt on the new "Compliance checks" entry point ("Checks now fit on one screen. Pre-filled fields are marked and editable"), plus an inline "Pre-filled" tooltip the first time it appears. Why it reaches the audience: coordinators are already in the app at exactly the moment they need to do a check. That's the highest-intent place to change a habit, and a message there only reaches users in the variant arm, so it doesn't contaminate the experiment.**
2. **Owned: CS-led account briefing  What it is: a 20-minute session that your CS lead runs with each pilot account's operations manager, followed by an email recap. The coordinators' quick guide goes out through the manager. Why it reaches the audience: managers are the buyers and approve how compliance work is done. Coordinators are more likely to adopt a new compliance flow their manager has approved, and this is also where you head off the "who pre-filled this?" trust problem before it starts.**
3. **Earned: a coordinator champion at each account  What it is: choose one variant-arm coordinator per account who's open to the change. Give them early access a few days ahead, and ask them to help colleagues and share feedback. Why it reaches the audience: coordinators trust each other more than they trust vendor messaging, and they already coordinate peer to peer. Champions also give you the quotes and proof points you'll need for GA. Watch out: word spreads through shared WhatsApp groups to coordinators in the control arm. They can't access the feature, so their behaviour won't be affected, but they may get frustrated. Have CS ready with a line like "we're rolling it out in stages."**

## Enablement & Assets
Shared messaging, so everyone uses the same words

One-line positioning: "Compliance checks on one screen, with trusted fields pre-filled and every change visible."
Three proof points: every required field is still there; only fields from a reliable source are pre-filled, and each is marked; any edit is one tap and is recorded.
Claims to avoid: "automatic compliance," "no need to review," and time savings that aren't proven yet. Until the readout, say "designed to be faster," not "saves 10 minutes."Assets to build

Coordinator quick guide (one page): the three screens, what "Pre-filled" and "Edited" mean, and how to fix a field that's flagged.
Manager briefing (5 slides): what's changing, how pre-fill decides what to fill, how records are audited, the guardrails, and how to opt out.
60-second demo video or GIF: start → review → submit. Embed it in the guide and use it in CS calls.
Pre-fill field reference (internal): every pre-filled field with its source system. CS and Support need this to answer accuracy questions with confidence.
Support FAQ and response templates.
Champion kit: a short feedback form and a "tips to share" note for each account's champion.
For GA: a pilot results one-pager and a customer quote, built from the experiment readout and champion feedback.

## Ownership, Budget & Timeline
- **Ownership & budget:** Activity	Owner	Backup
Experiment design, hypothesis, ship/kill decision, readout	[PM: you]	—
Shared messaging and claims to avoid	[PM: you]	Designer
Feature flag, eligibility check before randomisation, randomisation	[Engineer 1]	Engineer 2
Instrumentation (time on task, edits to pre-fill, entry point, submit latency) and readout data	[Engineer 2]	Engineer 1
In-app prompt and tooltip copy and design	[Designer]	PM
Coordinator quick guide, demo GIF, champion kit	[Designer]	PM
Pre-fill field reference (field → source system)	[Engineer 1]	PM
Manager briefings at the 3 accounts	[CS Lead]	PM
Weekly audit of record accuracy	[CS Lead], see gap below	PM
Support FAQ, response templates, triage	[CS Lead], see gap below	PM
Recruiting and running the champions	[CS Lead]	Designer
Sales holding statement	[PM: you], to the sales leader	—
Calling a stop-early pause	[PM: you], with Engineer 1 to turn off the flag	CS Lead
- **Timeline:** Phase 1: Beta (week 0 prep → pilot weeks 1–4)

Week 0:
Compliance sign-off on pre-fill (PM).
Flag, eligibility check and instrumentation tested (Engineers 1 and 2).
Pre-fill field reference finished (Engineer 1).
Assets ready: guide, GIF, in-app prompt (Designer).
FAQ and templates, champions recruited (CS Lead).
Sales holding statement sent (PM).
Week 1:
Manager briefings at all 3 accounts before the flag turns on (CS Lead).
Champions get access 2–3 days early (CS Lead).
Flag on for the variant arm (Engineer 1).
Week 1 counts as burn-in.
Weeks 2–4:
Weekly audit (CS Lead).
Weekly guardrail check, with authority to stop early (PM).
Champion feedback collected (CS Lead).
No other releases in this period.

Phase 2: Launch moment (end of week 4 → start of week 5)

Readout against the ship/kill rule (PM, with Engineer 2 and the analyst).
Decision of ship, ship without some pre-fills, iterate, or kill, communicated to the 3 managers (CS Lead) and internally (PM).
If it ships:
Flag on for everyone at the pilot accounts (Engineer 1).
Results one-pager and quote produced (PM + Designer).
Sales briefed with proven claims only (PM).
Manager Compliance CSAT survey sent (CS Lead).

Phase 3: Post-launch (weeks 5–8)

Weekly adoption and time-on-task monitoring (Engineer 2 → PM).
Audits drop to every two weeks (CS Lead or the borrowed auditor).
Champions' stories turned into a case study (PM).
Decide whether GA beyond the pilot accounts is L tier (PM).
Watch: B6 Driver Alerts is scheduled to ship in weeks 5–8. Stagger B6 by at least a week after B1 goes wide, so any change in B1's numbers can still be attributed to B1.

## Success Metrics
- **Metrics:** Repeat adoption. The share of eligible coordinators in the variant arm who complete at least 3 checks a week in the new flow, by week 4.
Target: ≥ 70%. This is the main engagement measure.
Median time per compliance check.
14.6 → ≤ 7.3 min. Engagement only counts if it comes with real value, and this is the experiment's primary metric.
Compliance check completion rate. Coordinators who complete their daily compliance step.
48% → ≥ 60%, and never below 48%. This shows whether a faster flow actually changes the habit.
- **Bad signal to watch for:** Pattern	What it probably means	What to do next Lots of "Start check" taps, low repeat use	The first experience lets people down, most likely because they don't trust pre-fill or something is confusing	Look at where people drop out and the per-field edit rates, and interview 3 coordinators who dropped off Adoption is high at one account and flat at the other two	Usage depends on the champion, not on the product	Check what's different about that account's setup or manager; don't credit the feature yet Time per check falls, but the edit rate on pre-fill is above 15%	Pre-fill is wrong often enough that coordinators are fixing it	Turn off pre-fill for the fields with the most edits and fix their sources Time per check falls sharply, the edit rate is near zero, and audit errors go up	Coordinators are submitting pre-filled values without reading them. This is the worst outcome.	Trigger the stop-early rule, and add a review step for regulated fields Time per check falls, but the completion rate doesn't move	The form wasn't what held completion back; coordinators skip the step or do it outside the app	Investigate the step before compliance in the workflow (route assignment at 71% → compliance at 48%); B1 alone won't close that gap Usage spikes in week 1, then falls in weeks 2–3	Novelty effect	Use weeks 2–4 for the decision; if the drop continues, iterate on the entry point and reminders
- **Likely post-launch decision:** Iterate. The most likely outcome is a large drop in time per check, with one or two pre-fill fields that coordinators don't trust. That means shipping the single-screen flow while switching off or fixing pre-fill for specific fields, rather than shipping everything as it is.  What triggers each decision:  Double down (GA beyond the pilot, L tier): all 3 metrics hit target, every guardrail passes, and the result holds at all 3 accounts. Iterate (fix fields or the entry point, run another 2-week cycle): time improves by ≥ 30% but repeat adoption is 40–70%, or any field's edit rate is above 15%. Pivot (the flow isn't the problem): time per check falls but completion stays around 48%. The bottleneck is upstream, so redirect effort to why coordinators drop out between assigning routes and logging compliance. Deprioritise (hold B1, move capacity to B6): time improves by less than 10%, or any guardrail on record accuracy fails, or adoption stays below 40% after an iteration cycle.
