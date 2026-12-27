# Experiment and measurement brief

Write the plan before collecting results. Use it to distinguish what is known from what a design or marketing change is expected to improve.

Owner / decision date:  
Audience / journey / source:  
Problem and baseline evidence:  
Proposed change:  
Expected behavior and why:  

## 1. Define the readout

| Metric | Definition, denominator and unit | Data source | Decision criterion |
|---|---|---|---|
| Primary outcome | | | |
| User-experience guardrail | | | |
| Business / operational guardrail | | | |

Assignment (randomized test, qualitative study, comparison or other):  
Eligibility and exclusions:  
Measurement window / pre-set stopping rule:  
Required sample or qualitative recruitment plan:  
Risks / confounders:  

## 2. Agree on event semantics

| Event | Exactly when it fires | Allowed properties | QA plan |
|---|---|---|---|
| | | | |

A submitted form, an accepted server response and a confirmed task completion are different states. Map each event to the relevant product behavior rather than treating a click as success. Use supported platform event definitions when they match the behavior. Do not put personal information in events, properties or campaign URLs.

For an acquisition campaign, document the source / medium / campaign / creative naming convention separately. For example:  
`https://example.com/?utm_source=newsletter&utm_medium=email&utm_campaign=studio_open_day&utm_content=hero_a`

## 3. Report what happened

| Measure | Baseline | Candidate | Difference and uncertainty |
|---|---|---|---|
| Primary | Not measured | Not measured | |
| Guardrail | Not measured | Not measured | |

Decision: ship / iterate / stop / inconclusive  
What we learned:  
Limitations / remaining question:  
Next experiment:  

Keep an inconclusive result if the evidence isn't sufficient. A small qualitative test can expose confusion but is not proof of statistical conversion lift.

See [Measurement references](../REFERENCES.md#web-experience-and-marketing) and the [worked example](../examples/newsletter-signup.md).

