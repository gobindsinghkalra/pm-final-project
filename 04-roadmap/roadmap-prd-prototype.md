# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** A fleet coordinator (dispatcher) at a mid-size 3PL who reassigns routes and monitors drivers live. Goal: To redirect drivers instantly and trust the live board without a side channel. Friction: Reassignments reach drivers 8-15 minutes late and the board lags 20-60 minutes, so the coordinator keeps a WhatsApp group alongside the product.
- **Primary metric:** Median time to complete a route assignment or reassignment. The baseline is 8.2 min, and the benchmark is 4.0. As a companion, track the share of dispatch decisions made in-product vs. outside, but that has no baseline yet.
- **Moment of misery:** The user experience to basic tasks is bad, not designed for quick tasks and settings or favourites that can be done in one tap or last actions.App crashes on older version, doesn't help the audience, backword compatibility is the issue.Dispatch reassignment, it's time wasted on waiting for it and causing issues.
- **Guardrail:** Manager CSAT for Reporting (4.5) and Compliance (3.9) must not fall, because managers are the buyers (UXR-10). Also watch compliance-check completion, currently 48%.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 4 | 4 | Major Project | Next | Largest single time gap (14.6 vs. 3.0 min), but it's off the primary metric, and bad pre-fills could hit the compliance guardrail. |
| B2 Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Cut | End-of-shift step off the metric; AI trust is low (coordinator AI CSAT 2.4), and wrong auto-fill risks the Reporting 4.5 guardrail. |
| B3 Shift Handoff Wizard | 3 | 2 | Fill-In | Later | Real gap (11.3 vs. 4.5 min), but off-metric. "Saves ~6.8 min" assumes closing the entire gap, and wizards can slow experts. |
| B4 Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Cut | Two-tap core actions match your misery, but coordinator mobile use is unproven and a new surface won't fit four weeks. |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Later | Cheap, but orientation isn't the problem. Latency is, and it adds UI to a view meant to get leaner. |
| B6 Driver Alert Notifications | 5 | 3 | Major Project | Next | The only item aimed at the core friction: 8-15 min reassignment lag with no push (BUG-2044). Scope to route-change alerts only. |
| B7 Contextual AI ETA Display | 2 | 2 | Fill-In | Later | At 11% adoption with weak AI CSAT, it adds noise to a board that needs trust. Skip it in the pilot. |
| B8 Fleet Analytics Manager View | 1 | 5 | Time Sinker | Cut | Wrong persona; managers already rate Reporting 4.5. Looks like a Sales preference with no effect on the metric. |
| B9 Compliance Audit Trail Export | 2 | 2 | Fill-In | Later | Protects buyer goodwill but doesn't touch coordinator friction. Assumes the audit data already exists. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later | Treats symptoms for new hires. Our evidence (UXR-08, BUG-2090) is driver-side. Your CS lead could own it without engineering. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- _(none)_

### NEXT, GA Release (weeks 5-8)
- **B1 One-Click Compliance Checklist**, Largest single time gap (14.6 vs. 3.0 min), but it's off the primary metric, and bad pre-fills could hit the compliance guardrail.
- **B6 Driver Alert Notifications**, The only item aimed at the core friction: 8-15 min reassignment lag with no push (BUG-2044). Scope to route-change alerts only.

### LATER, backlog
- **B3 Shift Handoff Wizard**, Real gap (11.3 vs. 4.5 min), but off-metric. "Saves ~6.8 min" assumes closing the entire gap, and wizards can slow experts.
- **B5 Step Progress Indicator**, Cheap, but orientation isn't the problem. Latency is, and it adds UI to a view meant to get leaner.
- **B7 Contextual AI ETA Display**, At 11% adoption with weak AI CSAT, it adds noise to a board that needs trust. Skip it in the pilot.
- **B9 Compliance Audit Trail Export**, Protects buyer goodwill but doesn't touch coordinator friction. Assumes the audit data already exists.
- **B10 In-App Coordinator Training**, Treats symptoms for new hires. Our evidence (UXR-08, BUG-2090) is driver-side. Your CS lead could own it without engineering.

### ✂ Cut List
- **B2 Smart Daily Report Auto-Fill**, End-of-shift step off the metric; AI trust is low (coordinator AI CSAT 2.4), and wrong auto-fill risks the Reporting 4.5 guardrail.
- **B4 Mobile-First Coordinator Dashboard**, Two-tap core actions match your misery, but coordinator mobile use is unproven and a new surface won't fit four weeks.
- **B8 Fleet Analytics Manager View**, Wrong persona; managers already rate Reporting 4.5. Looks like a Sales preference with no effect on the metric.
