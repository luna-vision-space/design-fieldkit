# Experience release checklist

**Use:** before design handoff or deployment. Mark `pass`, `fail`, `not checked`, or `not applicable` for each relevant item. A failed critical path must have a named owner and an explicit release decision. This is a practical review, not a WCAG conformance certificate.

## 01 — Task logic & state coverage

- [ ] Critical user tasks work from entry to confirmation; names and status are consistent.
- [ ] Loading, empty, error, success and disabled states are understandable.
- [ ] Back, refresh, retry, duplicate actions, expired sessions and intermittent connections have intentional behavior where relevant.
- [ ] Confirmation is tied to the real business state, not just button press.
- [ ] Each role sees only appropriate information and actions; irreversible actions explain consequences.

## 02 — Inclusive interaction

- [ ] Test with keyboard alone: logical focus, visible focus, no traps, expected escape behavior.
- [ ] Verify meaningful names, labels and status messages with an assistive technology check.
- [ ] Check contrast of actual text, controls and focus states against applicable WCAG criteria.
- [ ] Test text resizing, mobile reflow, long translations and touch targets.
- [ ] Motion is nonessential or has a safe reduced-motion equivalent; audio is not required to understand the interaction.

## 03 — Design system & implementation

- [ ] Tokens and component variants correspond to actual states and have documented exceptions.
- [ ] Mobile, desktop, localized and dense-content examples are included in handoff.
- [ ] Design QA covers the running build, not just a static mockup.
- [ ] Performance budgets are defined and actual Web Vitals are checked where available; lab and field data are labeled separately.

## 04 — Measurement & privacy

- [ ] Verify intended success/failure events in a test environment; avoid duplicate events.
- [ ] Obtain required privacy and consent review; do not transmit personal data in event names, properties or URLs.
- [ ] Ensure fallback and recovery are measured when relevant; don't interpret missing data as success.

## Record

| Scenario / viewport / locale | Expected | Observed | Evidence | Status | Owner |
|---|---|---|---|---|---|
| | | | | Not checked | |

**Release decision:** go / fix and retest / defer  
**Accepted risks:** ___  
**Verification date and build:** ___

## Further reading

- [WCAG quick reference](https://www.w3.org/WAI/WCAG22/quickref/)
- [WAI easy checks](https://www.w3.org/WAI/test-evaluate/preliminary/)
- [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [Reduced motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion)
- [Web Vitals](https://web.dev/articles/vitals)
