# One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** fleet coordinator (dispatcher) at a mid-size 3PL who reassigns routes and monitors drivers live. Goal: To redirect drivers instantly and trust the live board without a side channel. Friction: Reassignments reach drivers 8-15 minutes late and the board lags 20-60 minutes, so the coordinator keeps a WhatsApp group alongside the product.

## 1. The Big Picture
- **Vision:** Coordinators complete the compliance check in one review-and-confirm step, so end-of-shift time goes back to dispatching.
- **Press release:** RouteLogic Velocity makes the compliance check a review, not a chore.
Until now, the compliance check was among the slowest steps in a coordinator's day: nearly 15 minutes of form-filling against a 3-minute industry benchmark, and fewer than half of coordinators finished it. Velocity's One-Click Compliance Checklist puts every required field on one screen, pre-fills what RouteLogic already knows about the route, driver and vehicle, and flags each pre-filled value so nothing is accepted blindly.

A coordinator now scans the list, corrects anything that's off, and confirms with one click. The check lands in the same compliance record managers already rely on, so reporting and audits work as before. Early pilot accounts are targeting a 50% cut in time per check.
- **Success metric:** Median time to complete a compliance check. Baseline 14.6 min, pilot target 7 min or less, benchmark 3.0. B1 won't move the initiative's route-assignment metric, so track that separately.
- **Guardrail:** Manager CSAT for Compliance stays at 3.9 or higher. Watch two companions: compliance-check completion must stay at or above 48%, and no required field may be dropped.

## 2. The Details
### User stories
- Must Have
- As a fleet coordinator, I want every required compliance field on one screen, so that I can finish the check without stepping through multiple screens.
- As a fleet coordinator, I want route, driver, vehicle, and date pre-filled, so that I review the check instead of retyping what RouteLogic already knows.
- As a fleet coordinator, I want pre-filled values clearly marked and editable in one action, so that I can catch and correct anything wrong before it's recorded.
- As a fleet coordinator, I want Submit blocked until all required fields are valid, so that I never submit an incomplete check by accident.
- As a fleet coordinator, I want to submit with one click and see an explicit success or failure message, so that I know the check was recorded and don't redo it.
- As a fleet manager, I want one-click checks saved to the same compliance record, so that my reporting and audits keep working unchanged.
- As a product manager, I want time on task, completion, and edit rate captured on every check, so that I can make a go/no-go decision at the end of the pilot.
- As a CS lead, I want to turn the feature on or off per account and per app version, so that I can roll back quickly and protect users on older versions.
- Should Have
- As a fleet coordinator, I want to carry forward my last check's answers in one tap, so that repeat checks take seconds.
- As a fleet coordinator, I want passing items collapsed and exceptions expanded, so that I spend my time only on what needs attention.
- As a fleet coordinator, I want my draft saved automatically, so that a crash or reload doesn't wipe my work.
- As a fleet coordinator, I want to amend a submitted check through an audit-logged edit, so that one mistaken click isn't permanent.
### Screens to build
- Entry point: a "Compliance checks" list showing today's checks with status, and a single "Start check" action.
- Feature core: the single-screen checklist, with pre-filled fields marked, empty fields flagged, and a "Submit check" button.
- Success/confirmation: a "Check submitted" screen showing the record summary, time on task, and number of edited fields.
### Functional requirements
- he checklist shows 100% of the existing required fields on one screen, with none removed or reworded.
- Only fields with a deterministic source are pre-filled, and each carries a visible "Pre-filled" marker.
- Any pre-filled value can be edited in one action, and the marker changes to "Edited."
- Submit stays disabled until every required field is valid, and the message names the first missing field.
- Submit writes one record with timestamp and user, and shows success or failure within 2 seconds.
- Time on task, completion, and count of edited pre-filled fields are recorded on every check.
- When the feature flag is off or the app version is unsupported, the user is routed to the existing checklist.
### Smart behaviors (Situation → Outcome)
- Field has a deterministic source → pre-fill it and mark "Pre-filled."
- Field has no deterministic source → leave it blank and mark it required.
- Coordinator edits a pre-filled value → mark "Edited" and log the edit.
- Any required field is empty or invalid → disable Submit and highlight the first problem.
- Submit succeeds → show confirmation with time on task.
- Submit fails → keep all entries, show the error, and offer Retry.
- Flag off or version unsupported → open the existing checklist.
### Technical constraints
- No APIs, database, backend, or authentication. Use hardcoded sample data.
- State lives in useState only, in a single file, with no localStorage.
- No AI or ML logic. Pre-fill rules are plain lookups.
- No autosave, carry-forward, or mobile layout.
- Use placeholder sample fields, since the real field list is unconfirmed.

## 3. The Logistics
### Features out
- I-predicted answers
- Auto-submit
- Changes to required regulatory fields or wording
- Audit trail PDF export (B9)
- Mobile-first redesign (B4)
- Manager reporting or analytics changes (B8)
- Driver-side compliance flows or alerts
- Fixes to board lag or reassignment propagation
### Edge cases & safety guard
- Unhappy paths
- Required field empty at submit → blocked with a specific message.
- Pre-fill source missing or stale → field left blank, never guessed.
- Submit fails or the connection drops → entries preserved, retry offered.
- Double-click on Submit → one record only.
- Page reload mid-check → entries may be lost, since autosave is a Should-Have. This is an accepted V1 risk.
- Must NEVER
- Submit without an explicit click.
- Hide or drop a required field.
- Fill a field with a guessed value.
- Mark a check complete after a failed validation or failed submit.
- Clear the coordinator's entries on error.
- Change a submitted record silently.
### Decision log
- Rule-based pre-fill only, no AI. AI trust is low (coordinator AI CSAT 2.4), and B2 was cut on the same reasoning. The cost is lower pre-fill coverage in V1.
- Write to the existing compliance record and leave its fields alone. This protects manager Compliance CSAT and the reporting they use, and it fits two engineers and four weeks. The cost is that V1 can't change what is captured.
### Evals
- Accuracy: At least 98% of pre-filled values match source data in a 50-check audit sample. 100% of submitted checks include all required fields.
- Time-on-task: Median compliance check of 7 min or less in the pilot, against a 14.6 min baseline. Stretch toward the 3.0 benchmark.
- Safety: Zero submissions with missing required fields, zero auto-submits, and zero silent record changes. Compliance CSAT stays at 3.9 or higher and completion stays at or above 48%.

## MoSCoW scope
- **Must:** Single-screen checklist with every required field kept. Without it there is no "one click." Removing or rewording a required field would put the guardrail at risk.; Rule-based pre-fill, only for fields with a deterministic source (such as route, driver, vehicle, date). Pre-filled values are visibly marked and editable. This delivers the time saving and keeps a human check on accuracy.; Required-field validation before submit. Without it, one-click becomes rubber-stamping.; One-click submit writing to the existing compliance record, with timestamp and user, and an explicit success or failure message. Writing to the existing record keeps manager reporting and the audit trail intact. The confirmation avoids the silent-failure pattern from BUG-2061.; Per-account flag with kill switch, gated by app version. Your Moment of Misery includes crashes on older versions. The flag lets the pilot run on three accounts, roll back fast, and avoid shipping to versions that can't support it.; Instrumentation: time to complete the check (baseline 14.6 min), completion rate (baseline 48%), and edit rate on pre-filled fields as an accuracy proxy. Without these you can't make a go/no-go call.
- **Should:** Carry forward the last check's answers in one tap. It matches your "last actions" misery and is the cheapest form of pre-fill.; Exception-first review: collapse passing items and expand only those needing attention.; Draft autosave, so entries survive a crash or reload.; Amend a submitted check with an audit-logged edit, so a mistaken one-click isn't permanent.
- **Could:** Reminders for overdue checks. Completion is 48%, but that's a separate lever from speed.; Keyboard-first entry for fast completion at a desk.; Per-account editable defaults and templates.; Additional pre-fill sources, once edit rates show the first ones are accurate.
- **Won't (now):** I-predicted answers. AI trust is low (coordinator AI CSAT 2.4), and B2 was cut on the same reasoning.; Auto-submit without human review. A person confirms every check.; Changes to required regulatory fields or their wording. That's a compliance-owner decision, not a speed tweak.; Audit trail PDF export (B9), which is a separate backlog item.; A mobile-first redesign (B4, cut).; Manager reporting or analytics changes (B8, cut). The Reporting 4.5 score is a guardrail, so don't touch it.; Driver-side compliance flows or alerts. B6 is scoped to route-change alerts only.; Fixes to board lag or reassignment propagation. That's the persona's actual friction, but it lives outside this feature.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
