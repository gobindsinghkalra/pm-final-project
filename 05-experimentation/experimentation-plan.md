# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One-Click Compliance Checklist, Largest single time gap (14.6 vs. 3.0 min), but it's off the primary metric, and bad pre-fills could hit the compliance guardrail. |
| Persona | A fleet coordinator (dispatcher) at a mid-size 3PL who reassigns routes and monitors drivers live |
| Expected outcome | Dispatch decisions move back into the product and out of WhatsApp. |
| Primary success metric | Median time to complete a route assignment or reassignment |
| Baseline rate | The baseline is 8.2 min, and the benchmark is 4.0. As a companion, track the share of dispatch decisions made in-product vs. outside, but that has no baseline yet. |
| Guardrail metric | Manager CSAT for Reporting (4.5) and Compliance (3.9) must not fall, because managers are the buyers (UXR-10). |
| Guardrail boundary | Also watch compliance-check completion, currently 48%. |
| Second guardrail | · |
| Minimum Detectable Effect | 20 |
| Sample size per arm | 100 |
| Traffic split | 50/50 |
| Test duration | 4 weeks |
| Significance threshold | 0.05 |

## Control vs. Variant
- **Control (A):** The user experience to basic tasks is bad, not designed for quick tasks and settings or favourites that can be done in one tap or last actions.App crashes on older version, doesn't help the audience, backword compatibility is the issue.Dispatch reassignment, it's time wasted on waiting for it and causing issues.
- **Variant (B):** Entry point: a "Compliance checks" list showing today's checks with status, and a single "Start check" action.
Feature core: the single-screen checklist, with pre-filled fields marked, empty fields flagged, and a "Submit check" button.
Success/confirmation: a "Check submitted" screen showing the record summary, time on task, and number of edited fields.
Functional requirements
he checklist shows 100% of the existing required fields on one screen, with none removed or reworded.
Only fields with a deterministic source are pre-filled, and each carries a visible "Pre-filled" marker.
Any pre-filled value can be edited in one action, and the marker changes to "Edited."
Submit stays disabled until every required field is valid, and the message names the first missing field.
Submit writes one record with timestamp and user, and shows success or failure within 2 seconds.
Time on task, completion, and count of edited pre-filled fields are recorded on every check.
When the feature flag is off or the app version is unsupported, the user is routed to the existing checklist.
- **Held constant (isolation check):** reporting score hasn't changed.

## Hypothesis
> I believe that One-Click Compliance Checklist, Largest single time gap (14.6 vs. 3.0 min), but it's off the primary metric, and bad pre-fills could hit the compliance guardrail. for A fleet coordinator (dispatcher) at a mid-size 3PL who reassigns routes and monitors drivers live will result in Dispatch decisions move back into the product and out of WhatsApp., as measured by a 20 change in Median time to complete a route assignment or reassignment within 4 weeks. We will protect Manager CSAT for Reporting (4.5) and Compliance (3.9) must not fall, because managers are the buyers (UXR-10). throughout the test.

## Shipping criteria
> We will **ship** if Median time to complete a route assignment or reassignment improves by ≥ 20 at 0.05 and Manager CSAT for Reporting (4.5) and Compliance (3.9) must not fall, because managers are the buyers (UXR-10). does not reach Also watch compliance-check completion, currently 48%. after 4 weeks.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 4 weeks, no results reviewed before this date.
> 
