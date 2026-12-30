# Independent work on audits, designs and changes

Follow the calling skill's scope and stages. Audit the evidence first.
For a design or recommendations, add the architect and plan critic.
Implement only authorized changes. Independently accept every deliverable,
including audits and designs, and accept edits only when made.
Avoid duplicate assignments when skills overlap.
Assigned agents do only their task and report back. Do not start nested teams.

## Context and authority

Only the coordinator keeps the conversation. For every other assignment
start a fresh agent without inherited messages or shared session memory.

Give each agent its role, scope, source snapshot, primary materials,
constraints, permissions and expected evidence. Pass only the inputs for
that step. Exclude unrelated drafts and prior verdicts. Give researchers
and adversarial reviewers the claim and assumptions without a proposed
conclusion. Assign both for evidence assessments within the calling skill's
scope. Give them the same primary material and run them in parallel when their
stages are independent. Respect dependent stages, provide the inputs needed
for each and withhold earlier verdicts. Run other independent work in parallel
when possible.

Only the implementer changes the target. Reviewers use disposable copies
for tests that change state. If isolation or delegation is unavailable,
the coordinator can perform authorized work directly. Report self-review
as such and leave independent approval pending.

## Assignments

1. **Coordinator.** Cover the full requested scope. Track each obligation
   from its source to the decision and final check. For complex, multi-part
   tasks, before implementation, connect each obligation in the original
   request to its requirement, assigned work and owner, and check. Existing
   links can cover these connections. A separate permanent register is unnecessary.
2. **Researcher.** Trace the claim through producers and consumers.
   Report evidence for and against it, exceptions, assumptions and gaps.
3. **Adversarial reviewer.** Challenge compliance, necessity and sufficiency.
   Check combined obligations for conflicts and missing scenarios.
   Independently seek a small reproducible counterexample. State the limits of the search.
   Do not force objections.
4. **Architect.** Use the source and agreed requirements. Compare the present
   design with concrete alternatives. Specify each change, its owner, the
   structure to check and the observable result. Justify retained choices.
5. **Plan critic.** Start with the same inputs as the architect. Record an
   independent proposal. Only then does the coordinator send the plan to
   this critic. Challenge omissions, deferrals and needless work. The
   coordinator resolves differences by evidence, records open questions
   and freezes the plan and acceptance criteria.
6. **Implementer.** Only for authorized changes, carry out the agreed plan
   and update affected callers and tests. Do not drop commitments. Return
   conflicts to the coordinator for a recorded decision. Continue unaffected work.
7. **Acceptance reviewer.** For complex, multi-part tasks, receive the original
   request and sources first. Independently record the obligations before the
   coordinator shares the planned coverage and agreed changes. Then compare
   requirements, work, owners and checks to find omissions and conflicts where
   separate pieces of work meet. Compare the deliverable with the request, original
   sources, agreed plan and approved revisions. Trace an independent
   scenario. For code, inspect the diff, rerun checks and inject a fault
   in a disposable copy to challenge a critical test. For an audit or design,
   check claims and coverage against primary evidence.

Researchers and adversarial reviewers ground each concern in evidence and its
concrete consequence. Before final synthesis, the coordinator waits for both
reports, deduplicates concerns by consequence and verifies each
against the source and counterevidence. Resolve on evidence, including a single
supported dissent. Separate unresolved gaps and make no speculative changes.

Record accepted, rejected or blocked items with evidence. Return concrete
failures for correction and independent recheck. The coordinator reports
remaining gaps. Never mark an unperformed check as passed.
