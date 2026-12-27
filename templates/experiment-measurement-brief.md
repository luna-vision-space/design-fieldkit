# Experiment & measurement brief

**Use:** align product, design and marketing before changing a journey, landing page or acquisition campaign. Decide how you will learn before you see the results.

| Field | Proposed plan |
|---|---|
| Audience / user need | |
| Journey stage and channel | |
| Current experience and baseline evidence | |
| Hypothesis (change → behavior → expected value) | |
| Primary metric and denominator | |
| Guardrails (e.g. errors, complaints, accessibility) | |
| Segments / exclusions | |
| Measurement window and stopping rule | |
| Decision owner | |

## Instrumentation plan

| Event | Trigger and data source | Allowed properties | Verify in test | Owner |
|---|---|---|---|---|
| | | | | |

Use the platform's recommended event names where their definitions match your behavior. A successful form submission is different from a clicked submit button. Record the unit of analysis (e.g. unique session, user or order), avoid personal information, and verify consent and applicable privacy requirements.

## Campaign tags

For campaign traffic, define source, medium, campaign and creative identifiers consistently. Example with a fictional campaign:

`https://example.com/?utm_source=newsletter&utm_medium=email&utm_campaign=studio_open_day&utm_content=hero_a`

Do not put a person's name, email, ID or research notes into tags.

## Interpretation example (hypothetical, not a measured result)

**Hypothesis:** making the service outcome more explicit near the main CTA helps qualified visitors decide whether to enquire.

**Primary metric:** sessions with at least one confirmed enquiry / eligible landing-page sessions.  
**Guardrails:** form error rate, unusable mobile layouts, accessibility issues, proportion of enquiries matching the service.  
**Design:** compare a baseline and candidate under comparable traffic conditions. If traffic is insufficient for a meaningful randomized test, use a qualitative usability study to guide iteration instead; do not present it as statistically proven lift.

## Readout

| Measure | Baseline | Candidate | Difference / uncertainty | Interpretation |
|---|---|---|---|---|
| Primary | | | | |
| Guardrail | | | | |

**Decision:** ship / iterate / stop / inconclusive.  
**What changed our understanding:** ___  
**Limitations and next experiment:** ___

## Further reading

- [GOV.UK Measuring success](https://www.gov.uk/service-manual/measuring-success)
- [GA4 recommended events](https://support.google.com/analytics/answer/9267735)
- [Campaign URL parameters](https://support.google.com/analytics/answer/10917952)
