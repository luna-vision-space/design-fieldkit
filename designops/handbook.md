# DesignOps Handbook

Good handoff is not a folder of final screens. It is an agreement about what the interface must do, which version to build and how the team will know it is ready.

The seven modules below are tool-agnostic. Adapt the workflow to the team's size and release cadence rather than imposing a particular project-management setup.

## 01 Figma handoff

A developer should be able to open one link and find the implementation target without searching through exploration frames.

- Keep a designated handoff area for agreed screens. Distinguish it from working versions, references and archives.
- Set a clear readiness state per screen or flow. Attach the exact frame link and identify the intended version; a visual approval alone does not settle technical behavior.
- Annotate the behavior that is not evident from a screenshot: triggers, animation, input validation, states, loading, errors, permissions, responsive behavior and assets.
- When a requirement is unclear, record the question against the specific frame before implementing. A decision should survive the conversation.

**Exit condition:** scope and current links are known; unresolved questions are visible and have an owner.

Use the [handoff checklist](templates/handoff-contract.md).

## 02 Design and frontend

Use a separate record for each meaningful design change, even when several changes ship together.

| Status | Meaning | Typical owner |
|---|---|---|
| Proposed / needs review | The change is being considered. | Design / product |
| Ready for development | The design and intended behavior are agreed. | Design |
| In implementation | The change is being built. | Development |
| Implemented | The developer has applied the change. | Development |
| Design QA passed | The reviewed build matches the agreed intent. | Design with development |
| Released | The change is available in its intended environment. | Release owner |
| Blocked or deferred | A named issue or decision prevents progress. | Relevant owner |

Treat implementation, QA and release as distinct events. Document exact version/build, differences from handoff, affected viewports and states. If a team accepts a constraint, state the decision and impact instead of silently changing the design.

**Exit condition:** implementation is reviewed, deviations are agreed or routed to a follow-up, release is confirmed separately.

Use the [design update record](templates/design-update-record.md) and [release checklist](../templates/experience-release-checklist.md).

## 03 Design and backend

Agree on the state model before polishing an interface.

1. Name the business rule and the allowed transitions.
2. Map each role's available actions and permissions.
3. Define user-facing labels separately from machine values.
4. Include errors, pending states, partial completion, cancellation and recovery as appropriate.
5. Declare which existing flows must stay unchanged.

For example, in a fictional document-sharing service, a successful upload does not necessarily mean a file is ready to share. Processing, permission checks and sharing are different states. The UI should express the actual status and the next permitted action, and the API should enforce it. Never rely on a hidden button alone for authorization.

If an issue sits outside the change's scope, give it a follow-up record, owner and review point. Do not quietly expand the release.

Use the [state and role contract](templates/state-role-contract.md).

## 04 Design system governance

A system moves from foundations to semantic tokens, components and product experiences. Changing one level can affect the others.

Use names that describe roles and intent; document state coverage (default, focus, active, disabled, loading, error). Bind repeated UI to the correct component and token. Shared foundations are not a reason to force distinct product flows into the same information architecture.

Before changing a published token or component:
- Audit consumers and detect duplicates or detached copies.
- Separate renaming or consolidation from a change in behavior or value.
- Identify product-specific exceptions and decide how to retain them.
- Migrate deliberately; check affected screens, modes, components and variants.
- Keep a rollback path until the replacement has been reviewed.

Use the [system migration plan](templates/system-migration-plan.md).

## 05 Product and UX decisions

A design request is not necessarily the problem statement.

Record the user friction, evidence, alternatives, chosen approach, trade-offs and unresolved questions. Keep a before/after comparison where it clarifies the decision; label comparisons as proposals until reviewed. Treat destructive actions distinctly from routine editing, including clear consequences and an appropriate recovery path where possible.

Do not present a design exploration, approved handoff and implemented outcome as the same thing.

Use the [decision record](../templates/design-decision-record.md).

## 06 Organizational practice

Before starting, clarify the objective, scope, entry points, output, device or locale, decision owner and deadline. Make affected screens and open questions explicit.

For a complex multi-role product, a low-fidelity logic review often prevents expensive changes later. Check transitions and operational scenarios first, then proceed to high-fidelity details. When urgent requests overlap, surface capacity and ask the decision owner to prioritize rather than promising incompatible dates.

Use the team's communication tools consistently: feedback belongs next to the artifact; durable scope, decisions and status belong in an agreed record. Document the resolution, not every chat message.

## 07 Measurement and feedback

Decide what evidence is needed before release. Compare similar periods or cohorts and keep the metric definition and denominator consistent. Identify other changes that could affect the result, such as traffic source, pricing, seasonality or backend behavior.

Use task completion and meaningful outcome metrics alongside guardrails such as errors, complaints, recovery attempts and operational effort. When production data is unavailable, document that limitation. Usability observations and system coverage are useful proxies; they are not proof of business impact.

Use the [experiment brief](../templates/experiment-measurement-brief.md).

## The loop

**Clarify → agree on behavior → hand off → implement → verify → release → learn.**

Return to the decision record if evidence changes the direction. Keep the process light, but keep the facts traceable.

[Back to the guide](README.md) · [한국어 가이드](README.ko.md)
