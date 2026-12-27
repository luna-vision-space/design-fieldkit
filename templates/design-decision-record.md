# Design decision record

**Use:** one record per important decision, ideally before final design. It turns a case study into an evidence trail rather than a gallery of polished screens. Keep internal links private; use anonymised summaries or synthetic examples in any public version.

| Field | Your notes |
|---|---|
| Decision / ID | |
| Date and owner | |
| User job and current friction | |
| Product objective and constraints | |
| What we observed (source, date, sample) | |
| What we infer (and confidence) | |
| What remains unknown | |
| Success and failure criteria | |

## Compare alternatives

| Option | User value | Implementation / operational cost | Risks and unknowns | Evidence | Verdict |
|---|---|---|---|---|---|
| Keep current approach | | | | | |
| Option A | | | | | |
| Option B | | | | | |

**Decision:** ___  
**Trade-off accepted and why:** ___  
**What would change our mind:** ___

## Verify and close the loop

- [ ] Link the baseline flow / discovery artifact.
- [ ] Link exploration and the chosen version; show at least one meaningful alternative.
- [ ] Define the smallest test and what would count as failure.
- [ ] Record the actual observation and its limitations; separate qualitative findings from measured outcomes.
- [ ] Confirm design status: draft / tested / handed off / released / measured. Do not equate handoff with launch.
- [ ] Record follow-up owner and date.

## Example (hypothetical; not client evidence)

A fictional newsletter signup page has several optional fields and users may mistype an email address. Option A checks every field only after submission; option B identifies an invalid address when the user leaves that field, preserves the other entries, and keeps final validation at submission. Option B may reduce repeated corrections, but premature errors can distract people who are still typing. Next step: test whether users notice the error, correct it, and finish the form using both keyboard and touch. No result is claimed before the test.

## Further reading

- [GOV.UK user research](https://www.gov.uk/service-manual/user-research)
- [Moderated usability testing](https://www.gov.uk/service-manual/user-research/using-moderated-usability-testing)
