# Example / A newsletter form

Fictional working notes. There is no client, no participant data, no deployed feature and no measured result here.

A pretend studio sends a monthly reading list. Its signup form validates the email field only after submission. The question is whether earlier, calm error feedback would help people finish without interrupting them as they type.

## 1. Decide

| Option | Trade-off |
|---|---|
| Current: validate on submit | Few interruptions; people may discover errors too late. |
| Validate each keystroke | Immediate feedback; likely to show errors while an address is incomplete. |
| Validate when leaving the field, then on submit | A chance to correct earlier without reacting to each character; requires deliberate focus and error behavior. |

**Candidate:** validate when leaving the field and again at submit. Preserve input if submission fails. Do not declare success until the server accepts it. No assumption is made that this candidate will win.

**Decision to revisit:** if people repeatedly miss the error or find it distracting, compare alternative timing and clearer wording.

## 2. Verify before a release

| Case | Expected result | Status |
|---|---|---|
| Type an incomplete address | No disruptive error on every keystroke | Not checked |
| Leave the field with an invalid address | Clear error associated with the field; keyboard focus stays predictable | Not checked |
| Correct the address | Error clears when validation passes; other input remains | Not checked |
| Submit during a lost connection | Do not claim success; preserve input and offer a safe retry | Not checked |
| Submit twice during an outstanding request | Prevent duplicate subscription while keeping status understandable | Not checked |
| Use keyboard and a screen reader | Field, error and result can be understood and acted on without a pointer | Not checked |

No test result yet. Use the [release checklist](../templates/experience-release-checklist.md) to record build and evidence.

## 3. Learn

Measure the change only once instrumentation is verified. The experiment is not a promise of increased conversion.

| Item | Plan |
|---|---|
| Primary | Eligible signup sessions with one accepted subscription / eligible signup sessions |
| Guardrails | Invalid-email errors and retries per eligible session; duplicate subscriptions; access or completion blockers |
| Assignment | Randomized comparison if traffic is sufficient; otherwise a qualitative test focused on noticing and recovering from errors |
| Stopping rule | Agree sample/window before exposure. Pause the experiment for an essential task or privacy failure. |
| Decision | Inconclusive / no exposure or results yet |

Example internal event definitions: `signup_form_view` (eligible form shown), `signup_attempt` (user submits), `signup_rejected` (server rejects), `signup_confirmed` (server accepts once). These are example names, not a GA4 recommendation. Allowed properties could include experiment variant and fixed error category, never an email address or raw error message.

[Decision record](../templates/design-decision-record.md) / [Experiment brief](../templates/experiment-measurement-brief.md) / [Fieldkit](../README.md)

