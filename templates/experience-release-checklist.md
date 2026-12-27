# Experience release checklist

Record the build, environment and date first. Mark checked items as complete only if verified on that build; use `N/A` for excluded scenarios, with a reason. A Figma review is not a review of the running release.

Build / environment:  
Reviewer / date:  
Critical task(s):  
Device, viewport, locale, assistive technology:  

## Task and recovery

- [ ] Entry, completion and confirmation work for the critical journey.
- [ ] Loading, empty, disabled, success, error and retry states explain what users can do next.
- [ ] Refresh, back, retry and re-submission don't lose intended input or repeat irreversible actions.
- [ ] A successful UI state reflects the confirmed business state, not just a click.
- [ ] Role-specific permissions and clear destructive-action confirmation work where applicable.

## UI and accessibility

- [ ] Keyboard can reach and operate relevant controls; focus is visible and returns to the right place.
- [ ] Labels, names, headings, field errors and status announcements work with assistive technology.
- [ ] Check text and controls against applicable contrast criteria, and verify actual target sizes.
- [ ] Test mobile reflow, text resize, long translated strings and reduced motion.
- [ ] Essential content remains available without animation, hover or audio.

## System and handoff

- [ ] Tokens, component states and exceptions agree with the design specification.
- [ ] Verify empty, dense and localized content on the target devices.
- [ ] Compare the running build against the approved design and behavior.
- [ ] Check the agreed performance budget; label lab data separately from field data.

## Events and privacy

- [ ] Trigger and confirm intended events in a test environment; retry or re-entry doesn't double-count.
- [ ] Consent and retention have appropriate review. No personal identifiers in event properties or URLs.
- [ ] Failures and recoveries can be detected where needed.

## Review log

| Scenario | Expected | Observed | Evidence / ticket | Severity | Owner |
|---|---|---|---|---|---|
| | | Not checked | | | |

Severity guide: **block** means an essential task, safety, security or privacy expectation fails; **fix** means a non-blocking issue with an identified owner; **note** means an observation for later.

Release decision: go / fix & recheck / defer  
Unverified items or accepted risks:  
Follow-up owner:  

This checklist is a first review, not an accessibility conformance report. See the [accessibility and web references](../REFERENCES.md#systems-and-accessibility), or the fictional [worked example](../examples/newsletter-signup.md).

