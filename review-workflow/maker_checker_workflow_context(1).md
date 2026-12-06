# Maker–Checker Workflow: Detailed Functional Specification and Product Questions

**Project:** Investment Structuring Platform  
**Version:** Working discussion draft — 6 December 2026  
**Purpose:** Agent-ready context, backend/frontend planning, and source for a shorter Product decision memo.  
**Authority:** NOT a signed-off product specification. Distinguish photographed source requirements, conversational agreements, temporary recommendations, and unanswered questions.

## 1. Executive overview

The platform models an ordered series of investment projects and steps within an investment structure. Users prepare plans, submit them for independent review, receive approval or rejection, correct and resubmit as necessary, and may eventually record that an approved step has been executed.

The core governance principle is **sequential integrity across the entire investment structure**: the ordered steps form a single approval chain, even across projects. Approval and execution are distinct concepts. A checker approving a plan does not establish that the transaction occurred.

### 1.1 Evidence and decision labels

- **[SOURCE]** Explicit in the photographed slides, normalized into `04-approval-workflow.md`, `05-step-management.md`, `06-collaboration.md`, and the Phase 1 scope.
- **[DISCUSSION]** Accepted as a working design in the 6 December walkthrough; not independently signed off by Product.
- **[PROVISIONAL]** Assistant recommendation accepted for exploration or offered as a temporary implementation assumption.
- **[OPEN]** Product decision needed.
- **[CONFLICT]** Working discussion differs from, or adds restrictions to, original source material.
- **[DEFERRED]** Source indicates later phase, not Phase 1.

**Important:** Do not implement [OPEN], [PROVISIONAL], or [CONFLICT] items as immutable business rules without stakeholder confirmation.

## 2. Scope and vocabulary

**Organization:** Separate installation per organization (single tenancy) [SOURCE].  
**Workspace → Investment Structure → Project → Step:** The source hierarchy is Workspace → Structure → Project, with projects containing ordered steps. Multiple projects per structure [SOURCE]. The exact placement/cardinality of assets is not defined by the slides.  
**Maker:** A user acting to create, edit, submit, recall, or amend a step; a contextual responsibility, not necessarily a permanent role [DISCUSSION].  
**Checker:** A user authorized to review and decide on submitted steps [DISCUSSION].  
**Shared approval queue:** Submitted steps are available to eligible checkers without a named checker assignment [DISCUSSION].  
**Review cycle:** One submission and the resulting review decisions; historical cycles remain visible [DISCUSSION].  
**Execution:** A separate confirmation that a step's real-world action occurred. It is not equivalent to approval [DISCUSSION].  
**Execution boundary:** The latest executed step and its preceding ordered steps, protected from ordinary rollback [DISCUSSION].  
**Continuous block:** Adjacent steps in the structure's canonical order; may cross project boundaries [SOURCE for sequential blocks; DISCUSSION for UI shortcuts].  
**Opening Position:** Special initial step protected from deletion [SOURCE].

### 2.1 Phase 1 boundary

The source promises maker–checker review, comments, audit trail, notifications, and changes triggering reapproval [SOURCE]. However, **trade/legal document execution and closing support is listed as later-phase functionality** in `07-later-phases.md` [DEFERRED]. Our discussion of a manual “Mark as Executed” action is therefore a **proposed scope addition**, not an established Phase 1 commitment [CONFLICT/OPEN].

Likewise, source slides describe last-write-wins collaboration and email notifications; our discussion favored version checks and in-app-first notifications. These are **not source-approved replacements**.

## 3. Status model

### 3.1 Approval state [SOURCE]

| State | Meaning | Normal editing | Deletion in proposed workflow |
|---|---|---|---|
| `DRAFT` | In preparation; not submitted | Allowed for authorized maker | Allowed, subject to special-step/dependency rules |
| `FOR_APPROVAL` | Submitted; awaits checker | Read-only business fields [DISCUSSION] | Not directly; recall to Draft first |
| `APPROVED` | Checker accepted proposal | Not directly; formal amendment required | Not directly |

Source explicitly describes these three states **for steps and projects**. The project-state aggregation rule is unspecified [OPEN].

### 3.2 Execution state [DISCUSSION / OPEN]

Do **not** silently replace `APPROVED` with `EXECUTED` as the sole status. Model approval and execution independently, for example:

- `approvalStatus: DRAFT | FOR_APPROVAL | APPROVED`
- `executionStatus: NOT_EXECUTED | EXECUTED` (minimal proposed model; more states may be required by Product)
- `executedBy`, `executedAt`, `executionEvidence` (evidence optional/required unresolved)

A step may be `APPROVED + NOT_EXECUTED` or `APPROVED + EXECUTED`. Whether historical imported executions can exist without prior approval is unresolved. Execution is a record of occurrence, not merely a UI label.

### 3.3 Proposed transition table

| Action | Actor | Preconditions | Result | Authority |
|---|---|---|---|---|
| Create | Authorized maker | Valid project/position | New Draft | DISCUSSION |
| Submit | Authorized maker | Draft, valid, contiguous eligible range | For Approval | SOURCE + DISCUSSION |
| Approve | Authorized checker | For Approval; no sequence gaps; valid | Approved | SOURCE |
| Recall | Authorized maker | For Approval; reverse-order suffix recall | Draft | SOURCE transition + DISCUSSION sequencing |
| Reject pending | Authorized checker | For Approval | Rejected step and downstream pending steps → Draft | SOURCE transition + DISCUSSION cascade |
| Amend approved | Authorized maker | Approved; no executed boundary crossed; warning confirmed | Changed step and downstream non-executed approvals → Draft | SOURCE invalidation + DISCUSSION safeguard |
| Delete | Authorized maker | Draft only; not protected Opening Position | Permanent removal, with downstream validation/invalidation | SOURCE hard delete + DISCUSSION restriction |
| Mark Executed | Authorized execution actor | Approved; all prior steps executed; confirmation | Execution record created; boundary advances | DISCUSSION; Phase 1 scope OPEN |

The source also permits a checker to reject a previously approved step directly (`APPROVED → DRAFT`). The discussion favors a controlled amendment/invalidation path and execution locks. **Do not remove the source transition without Product reconciliation** [CONFLICT].

## 4. Canonical ordering and invariants

Example global order: `A1 → A2 → A3 → A4 → A5 → B1 → B2 → B3 → B4 → B5`, where A and B are different projects in the same structure.

1. Approval follows a contiguous prefix: later steps cannot be Approved while an earlier required step is unapproved [SOURCE].
2. Makers may submit a continuous block; checkers may approve a left-starting subset or an entire eligible block [SOURCE].
3. A step, consecutive range, or whole project are UI selection modes over the **same ordered sequence** [DISCUSSION].
4. No arbitrary noncontiguous selection, such as A1 + A3 while skipping A2 [DISCUSSION].
5. Project submission preserves already Approved and For Approval statuses, and submits eligible Draft steps only [DISCUSSION].
6. Batch operations should validate **all** selected steps and fail atomically with actionable errors; do not silently partially submit/approve [PROVISIONAL accepted].
7. Recalling a submitted step requires recalling the pending suffix after it, possibly across project boundaries [DISCUSSION].
8. Rejecting a step returns it and later pending steps to Draft; previous approved steps remain approved unless impacted by a separate invalidation rule [DISCUSSION].
9. Changing an approved step invalidates approvals from that point onward, including later projects [SOURCE].
10. An executed step and all preceding steps are protected from ordinary amendment/deletion/approval rollback [DISCUSSION].
11. Execution follows global step order: to execute step N, it must be approved and steps 1…N−1 must already be confirmed executed [DISCUSSION].
12. The system must **not infer or silently mark** earlier steps executed solely because someone attempts to execute a later step [PROVISIONAL safety recommendation].
13. All status changes and decisions are server-authorized and audited [SOURCE audit + engineering recommendation].

**Nuance:** Rejection of a pending Step 3 while later Steps 4–5 are pending is straightforward. Rejection or amendment involving already-approved or executed downstream steps needs explicit policy and may require a separate workflow [OPEN].

## 5. Happy path: full walkthrough

### Scenario HP-01 — Prepare and submit

**Context:** Alice is a maker on Project A. Steps A1–A5 are Draft.

1. Alice creates steps, fills descriptions, entities, financial details, and attaches supporting documents.
2. Alice chooses one of: **Submit Step**, **Submit Selected Sequence**, **Submit Project**.
3. For project submission, the system inspects all steps in project order, preserves existing Approved / For Approval steps, and submits only eligible Draft steps.
4. Backend validates permissions, required data, ordering, and the complete selected range.
5. If any selected step fails validation, the **entire submission is blocked** with specific errors [PROVISIONAL].
6. If valid, eligible steps become For Approval in one atomic operation.
7. A review cycle/submission event is recorded. Steps appear in the shared queue. No checker is automatically assigned.
8. Steps' business content is read-only while awaiting approval; maker must recall to Draft to edit [DISCUSSION].

**Expected UI:** Action toolbar; contiguous selection; project-level submit action; validation summary; submission confirmation; queue visibility; statuses on every step.

### Scenario HP-02 — Checker reviews

1. Bob opens **Shared Approval Queue**.
2. Bob chooses the submitted project or step sequence.
3. Bob sees ordered steps, status, description, entities, documents, financial calculations, previous comments and review history.
4. Bob opens steps and inspects details; he may comment during review.
5. Bob may approve one step, a continuous subset, or all eligible steps in a project.
6. Backend enforces canonical ordering and validates each step even for batch approval.
7. Successful decisions are recorded **per step**, including reviewer and time.
8. Steps become Approved; approval does not mean executed.

**Expected UI:** Queue; ordered project/step list; details panel; step comments; history; approve single/range/project; clear disabled-action reasons.

### Scenario HP-03 — Full approval

1. A1–A5 are For Approval.
2. Bob reviews all five.
3. Bob chooses **Approve Project**.
4. Backend verifies all five are valid and eligible and that no earlier structure-level step blocks approval.
5. The approval succeeds atomically; each step gets its own approval event and identity/timestamp.
6. All five show Approved; execution remains Not Executed.

### Scenario HP-04 — Partial approval and rejection

1. A1–A5 are For Approval.
2. Bob accepts A1 and A2.
3. Bob finds missing evidence in A3.
4. Bob selects a suggested rejection reason (e.g. Missing documentation) and enters a meaningful free-text explanation.
5. Bob rejects A3. A3, A4, and A5 return to Draft; A1 and A2 remain Approved.
6. The rejection reason is attached to A3; A4/A5 carry a **dependency-cascade explanation**, not a fabricated substantive rejection reason.
7. Alice and other directly affected contributors receive in-app notifications under the provisional recipient rule.
8. Alice fixes A3, reviews dependent steps A4/A5, and resubmits A3–A5 together once valid.
9. Bob or another eligible checker reviews the new cycle, seeing the previous rejection and corrections.
10. A3–A5 become Approved in order.

**Comments:** Rejection explanation mandatory; approval comments optional [DISCUSSION]. Suggested reasons plus manual explanation [DISCUSSION]. Suggested reason taxonomy is illustrative, not approved.

### Scenario HP-05 — Manual execution

1. A1–A5 are Approved; none executed.
2. Authorized user opens A1 and clicks **Mark as Executed**.
3. Backend confirms approval, permission, and execution sequence.
4. UI warns that this will lock the step and all preceding steps against ordinary changes.
5. On explicit confirmation, system records actor, timestamp, and execution status, without removing approval.
6. User repeats for A2, A3, etc.; cannot skip ahead.
7. After A3 executes, A1–A3 are protected; A4/A5 remain Approved but unexecuted.
8. Execution evidence and whether an approver may also confirm execution remain Product confirmation points.

**Important:** The user agreed that the same person *may provisionally* approve and execute if they possess separate permissions. This is not a final segregation-of-duties rule.

## 6. Additional functional scenarios

### SC-01 — Submit single step
A1 Draft → Submit A1 → A1 For Approval. Cannot submit a later isolated step if doing so creates a gap in the required submitted sequence [DISCUSSION].

### SC-02 — Submit continuous block across projects
Submit A3–B2, assuming earlier steps already approved or otherwise eligible. Preserve statuses for any steps already submitted or approved. Confirm project-boundary selection UX [SOURCE continuous ordering; DISCUSSION selection modes].

### SC-03 — Submit mixed-status project
Before: A1 Approved, A2 Approved, A3 For Approval, A4 Draft, A5 Draft.  
After Submit Project: A1/A2 remain Approved; A3 remains For Approval; A4/A5 become For Approval. No duplicate approval events. Atomic validation [DISCUSSION].

### SC-04 — Failed batch submission
A4 lacks required data. Submit Project does not change A1–A5; show A4 validation error. Do not silently submit valid subset [PROVISIONAL].

### SC-05 — Recall pending suffix
A1–A5 For Approval. To recall A3, maker must recall A5, A4, A3, or use one **Recall A3–A5** action. A1/A2 remain For Approval [DISCUSSION]. Sequence is global, so suffix may include another project.

### SC-06 — Delete pending step
A3 For Approval cannot be directly deleted. Recall affected pending suffix to Draft; then delete A3. A4/A5 may remain Draft and require dependency validation; they need not automatically be deleted [DISCUSSION]. Deletion is permanent in source, and initial Opening Position cannot be deleted [SOURCE].

### SC-07 — Amend approved, not executed
A1–A5 Approved, none executed. Alice clicks Amend A2. Warning lists A2–A5 and any later-project approvals affected. On confirmation, A1 remains Approved; A2 onward returns to Draft (working rule), audit preserved. Alice corrects and resubmits. Source permits amendment and downstream invalidation; exact reset policy is a discussion choice.

### SC-08 — Attempt amendment across executed boundary
A1–A3 Executed; A4–A5 Approved, not executed. Amend A2 is blocked by working execution-lock rule. Amend A4 may proceed with warning and invalidate A4–A5. A correction/reversal process for executed transactions is **not designed** [OPEN].

### SC-09 — Insert step
Source allows insertion after a selected step, renumbering and downstream invalidation. Inserting before an executed boundary should be blocked under proposed lock or escalated to Product; this interaction is unresolved [SOURCE + OPEN].

### SC-10 — Delete Draft step with financial objects
Source says hard deletion also removes unused trades/events/contracts; shared contracts and closing-only links have special handling. This must not erase executed history. Confirm referential semantics and audit preservation before implementation [SOURCE + OPEN].

### SC-11 — Opening Position
Initial Opening Position cannot be deleted; UI offers **Remove all events** instead [SOURCE]. Its approval/execution constraints and how removal affects downstream steps need Product review [OPEN].

### SC-12 — Checker batch fails validation
One selected step fails review prerequisites. Block entire batch approval with precise reason; allow checker to approve a valid earlier prefix in a separate action [PROVISIONAL]. Checker may then reject the faulty step [DISCUSSION].

### SC-13 — New review cycle
Reject A3, correct it, resubmit. Old decisions/comments and relevant changes remain visible. New cycle has new submission, reviewer decisions, timestamps and status transitions [DISCUSSION].

### SC-14 — Multiple people editing or reviewing
Out of happy-path scope. Source says manual changes live immediately and last writer wins; conversation explicitly left draft-edit concurrency and competing checker decisions **open**. Do not silently implement version checks or first-wins as agreed requirements [SOURCE + OPEN].

## 7. Backend architecture recommendations (not prescribed by source)

### 7.1 Domain boundaries

- **Structure ordering service:** canonical step order across projects; stable IDs and logical display numbers.
- **Approval workflow service:** submit, recall, approve, reject, amend; checks global invariants.
- **Execution service:** separate manual execution confirmation and immutable occurrence record.
- **Authorization service:** permission + scope checks, flexible role assignment.
- **Audit/history service:** append-only decision and mutation history, review cycles.
- **Notification service:** events to recipients, in-app delivery; email policy pending.
- **Step/document/financial domain:** content validation and deterministic financial checks.

Do not use LLM output to authorize approvals, calculate authoritative balances, or assert execution.

### 7.2 Suggested entities / records

`InvestmentStructure`, `Project`, `Step`, `StepOrder`, `SubmissionBatch`, `ReviewCycle`, `ApprovalDecision`, `StepComment`, `ExecutionConfirmation`, `AuditEvent`, `PermissionGrant`, `Notification`.

Suggested `Step`: stable `id`, `projectId`, `sequenceKey`, `approvalStatus`, `executionStatus`, `contentRevision`, `lastMaterialEditor`, `createdBy`, `updatedAt`.

Suggested `ApprovalDecision`: `stepId`, `reviewCycleId`, `decision`, `reasonCode?`, `explanation?`, `actorId`, `occurredAt`, `contentRevisionReviewed`.

Suggested `ExecutionConfirmation`: `stepId`, `confirmedBy`, `confirmedAt`, `evidenceRefs?`, `contentRevision`.

**Avoid conflating** project status with step status, approval with execution, logical numbering with immutable identity, or review comments with substantive step edits.

### 7.3 Command/API outline (illustrative, not final)

- `POST /structures/{id}/submissions` with `startStepId`, `endStepId`, optional selection mode.
- `POST /structures/{id}/approvals` with contiguous range and optional comments.
- `POST /steps/{id}/reject` with `reasonCode` and `explanation`.
- `POST /structures/{id}/recalls` with suffix range.
- `POST /steps/{id}/amend` with explicit invalidation confirmation.
- `DELETE /steps/{id}` only when Draft and otherwise permitted.
- `POST /steps/{id}/execution-confirmations` with confirmation/evidence.
- `GET /approval-queue`, `GET /steps/{id}/review-history`, `GET /steps/{id}/comments`.

Server must compute affected downstream steps; never trust a client-supplied list of approvals to invalidate. Use transaction boundaries, precondition checks, idempotency where appropriate, and structured validation errors. Version/concurrency policy remains open.

### 7.4 Batch semantics

Treat a batch as one command with all-or-nothing validation/commit, but create auditable per-step transitions. Preserve already Approved/For Approval statuses during project submission. Return a result with `changed`, `unchanged`, `blocked`, and affected downstream steps. Distinguish batch **approval** from a combined “approve prefix + reject next” sequence; those are logically separate decisions even if a future UX combines them.

### 7.5 Invariants and acceptance tests

- Approving A4 without A1–A3 approved fails.
- Submitting A1, A3 without A2 fails.
- Submitting mixed-status project updates only eligible Draft steps.
- Batch with invalid A4 changes nothing.
- Recalling A3 while A4/A5 pending must include suffix.
- Rejecting A3 returns A3–A5 pending steps to Draft; A1/A2 unaffected.
- Rejection requires a reason/explanation; downstream cascade is not mislabeled as direct rejection.
- Editing For Approval business content is rejected by backend.
- Deleting For Approval or Approved directly fails.
- Deleting Opening Position fails.
- Amending approved A2 invalidates downstream approvals across projects (subject to execution boundary).
- Executing A4 before A1–A3 executed fails.
- Execution never silently rewrites historical transaction records.
- Prior review cycles remain retrievable after resubmission.
- Unauthorized actor cannot submit/approve/execute.
- Audit events identify actor, action, step, timestamp and resulting state.

## 8. Frontend component and UX specification

### 8.1 Main surfaces

**Structure / project step list:** Ordered steps, approval and execution badges separately, selection mode, dependency/lock indicators, submit/recall/amend/delete controls as applicable.

**Shared approval queue:** Group by structure/project; pending steps ordered by canonical sequence; clear ready/blocked indicators; review actions and access to history.

**Step detail / review panel:** Step content, documents, entity and financial information, comments, review history, material changes, checker action area.

**Batch confirmation dialog:** Show selected range, steps already in desired state, steps changing, validation errors, cross-project effects, downstream invalidations.

**Rejection dialog:** Required reason dropdown + meaningful explanation, affected-step preview. Suggested reasons: missing documentation, incorrect financial information, incomplete details, sequencing issue, legal/compliance concern, other. Exact taxonomy unresolved.

**Execution confirmation dialog:** Explicit action, permission and sequence checks, permanent-history warning, optional evidence field pending Product.

**Audit/history timeline:** Distinguish submission, approval, rejection, recall, amendment, cascade, and execution confirmation; show previous cycles.

**Notifications:** Initial provisional in-app notifications to submitter and directly affected users. Email notification is in source Phase 1 scope and must not be silently excluded.

### 8.2 Interaction rules

- Actions appear only when eligible but backend remains authoritative.
- Selection enforces contiguous sequence; whole-project shortcut is convenience, not separate business logic.
- Approved and For Approval steps preserve existing statuses during project submission.
- Comments can be added during review without changing the business revision.
- Read-only For Approval step can still display comments and review actions.
- Warnings must show *which* later steps and projects will be affected.
- Error states should identify missing requirements and exact steps; never claim an operation succeeded until backend confirms.
- Visualize approval state and execution state independently.

## 9. Product Clarification Register

**Priority:** P0 = blocks safe workflow design; P1 = needed for detailed UX/Phase 1; P2 = can be deferred. All answers should include owner, decision date, and scope.

| ID | Priority | Question / decision required | Working assumption / context |
|---|---|---|---|
| PQ-001 | P0 | Is execution tracking included in Phase 1, despite source deferring execution/closing support? | Manual Mark as Executed proposed; scope conflict |
| PQ-002 | P0 | Does executing a step lock it and all earlier steps across the structure? What exceptions/corrections are allowed? | Lock ordinary changes; preserve history |
| PQ-003 | P1 | Who receives notifications, for which events, and through which channels? | Submitter + affected users; in-app first; source mentions email |
| PQ-004 | P0 | Can an Approved step be amended/rejected directly? Who authorizes reopening, and what happens if executed? | Controlled amendment, warning, downstream reset; executed boundary |
| PQ-005 | P0 | How is execution confirmed, by whom, and with what evidence? Can approver also execute? | Manual confirmation, separate permission; same person provisionally allowed |
| PQ-006 | P0 | What is permission scope (workspace, structure, project, step), how are roles assigned, and is maker/checker self-approval forbidden? | Flexible scoped grants; independent review favored |
| PQ-007 | P1 | What is the precise project-level status calculation when steps have mixed states? | Not defined |
| PQ-008 | P0 | When earlier approved steps are amended or rejected, exactly which downstream Approved and For Approval steps reset, and to what states? | Cascade to Draft; executed steps protected |
| PQ-009 | P1 | Can submission/approval blocks span projects in the UI, and what constitutes a canonical global sequence? | Global contiguous sequence |
| PQ-010 | P1 | Is free-text explanation always mandatory on rejection, even if a suggested reason is selected? Which reason codes? | Mandatory meaningful explanation; dropdown |
| PQ-011 | P1 | Can reviewers add comments while reviewing; can makers reply while For Approval without reopening? | Comments allowed; business content locked |
| PQ-012 | P1 | How do simultaneous Draft edits resolve? Source says last-write-wins; should we use conflict/version checks instead? | Explicitly deferred for Product |
| PQ-013 | P1 | How do simultaneous checker decisions resolve? Is claiming/assignment ever supported? | Shared queue; concurrency open |
| PQ-014 | P0 | How does hard deletion coexist with audit history, trades/events/contracts, shared references and executed records? | Draft-only deletion proposed; source hard-delete rules remain |
| PQ-015 | P1 | What does “Update” mean for approval invalidation? Do comments, metadata, or documents count? | Material business edits should invalidate; exact boundary open |
| PQ-016 | P1 | What validation rules block submission and approval? Who owns economic/financial checks? | Atomic batch, precise errors; validations unspecified |
| PQ-017 | P1 | Can a checker approve a prefix then reject the next step in one UI workflow, and are these separate backend commands? | Supported conceptually; separate decisions |
| PQ-018 | P1 | What permissions govern recall, deletion, amendment and execution? Can maker/checker be different by step? | Flexible roles; policy open |
| PQ-019 | P1 | How are previous review cycles, reviewer identities, decisions, comments and diffs displayed and retained? | Preserve history; retention unspecified |
| PQ-020 | P1 | Is in-app-only notification acceptable for Phase 1 given source explicitly includes email when work is ready? | Temporary in-app-first proposal conflicts with source |
| PQ-021 | P0 | Can a step be marked Executed if earlier steps are only Approved? Can historical executed transactions be imported without prior approval? | Sequential manual confirmation; historical imports open |
| PQ-022 | P1 | What is the precise status/lock behavior for inserted steps, opening-position event removal, renumbering and cross-project dependencies? | Source special rules; execution interaction open |
| PQ-023 | P1 | Is execution confirmation reversible, correctable, or superseded through a formal compensating event? | Ordinary reversal prohibited; exception process undefined |
| PQ-024 | P2 | How should AI-generated private drafts enter review, and do AI edits trigger identical invalidation? | Human acceptance; same business invariants |
| PQ-025 | P1 | Who owns queue visibility, reviewer eligibility and notification assignment if there is no designated checker? | Shared queue, permission filtered |
| PQ-026 | P1 | What does “project approval” mean: batch action over steps, distinct project decision, or both? | UI shortcut over step approvals; source says projects have statuses |

### 9.1 Questions most urgent for Product

1. **Phase 1 execution scope:** Is manual execution confirmation actually part of this release?
2. **Execution locks and corrections:** What is immutable after execution, and how are mistakes handled?
3. **Approved-step amendment/rejection:** Who can reopen, and how do downstream approvals cascade?
4. **Permission policy:** Scope, self-approval prohibition, and execution authorization.
5. **Project status vs step status:** Is there an independent project approval state?
6. **Hard deletion and audit:** What data may disappear, and what history must remain?
7. **Source contradictions:** Email notification scope and concurrent editing behavior.

## 10. Decision ledger from the conversation

| Topic | Working outcome | Confidence |
|---|---|---|
| Maker/checker | Contextual responsibilities with flexible permissions | Discussed; Product scope open |
| Queue | Shared queue; no assigned checker required | Accepted |
| Submission modes | Single step, continuous range, entire project | Accepted |
| Mixed-status project | Preserve statuses; submit eligible Draft steps | Accepted |
| Invalid batch | All-or-nothing, show errors | Accepted recommendation |
| Approval modes | Single step, range, project | Accepted |
| Partial acceptance | Approve valid prefix, reject failing step | Accepted |
| Rejection | Failed step and downstream pending steps return to Draft | Accepted |
| Recall | Reverse-order pending suffix, batch option | Accepted |
| Delete | Draft only; pending recalled first; Approved not directly deleted | Accepted working restriction |
| Rejection comments | Required; suggested reasons + manual explanation | Accepted |
| Approval comments | Optional | Accepted |
| Review cycles | Preserve previous decisions/comments and changes | Accepted |
| Notifications | Submitter and directly affected users; in-app first | Temporary; Product question |
| Pending editing | Business content read-only while For Approval | Accepted |
| Approved amendment | Warning, invalidate downstream non-executed approvals | Accepted as proposal |
| Execution | Manual Mark as Executed, separate from approval | Accepted as proposal; Phase 1 open |
| Execution order | Strictly sequential across structure | Accepted |
| Execution boundary | Executed step and earlier steps protected | Accepted as proposal |
| Execution permission | Separate grant; approver may also confirm if authorized | Temporary; Product question |
| Draft/checker concurrency | Not decided; explicitly out of current happy path | Open |

## 11. Source reconciliation and implementation guardrails

1. **Source vs discussion:** Original source allows direct checker rejection of Approved and maker amendment of Approved, plus downstream invalidation. Discussion adds Draft-only deletion, execution locks, reverse-order recall and specific cascades. These need explicit Product reconciliation.
2. **Execution scope:** Original later-phase list defers execution and closing support; do not present manual execution as confirmed MVP.
3. **Concurrency:** Original agenda says manual edits immediately live, last writer wins; do not treat optimistic version locking as a confirmed decision.
4. **Notifications:** Source mentions email when work ready; in-app-only was explicitly a temporary suggestion.
5. **Hard deletion:** Source says permanent deletion with special trade/contract rules; the discussion restricts deletion by status. Both must be considered.
6. **Project state:** Source specifies statuses for projects as well as steps. The discussion treats project-level actions as batch shortcuts; the two are not necessarily equivalent.
7. **AI:** Source says private AI drafts accepted in a block with human confirmation. AI must never silently approve or execute.
8. **Implementation unknown:** No repository or current API implementation was inspected. This document describes intended behavior, not verified existing code.

## 12. Suggested agent implementation sequence (planning only)

**Stage A — Product confirmation:** Resolve P0 questions, especially execution scope and project statuses. Produce a signed transition matrix.

**Stage B — Domain design:** Canonical ordering, statuses, review cycles, authorization, audit schema, deterministic validation, cascade preview.

**Stage C — Backend workflows:** Submit/recall/approve/reject/amend/delete; atomic batch operations and cross-project invariants; tests. Implement execution only if scoped.

**Stage D — Frontend:** Step list and status indicators, shared queue, detail/review panel, batch actions, rejection dialog, history and warnings, in-app notifications if approved.

**Stage E — Validation:** Integration tests for cross-project sequences, batch atomicity, permissions, audit and data retention; UX walkthrough with maker and checker.

**Stage F — Product handoff:** Extract the Product Clarification Register into a short decision memo with proposed defaults, alternatives, consequences and owners.

---

## 13. Source references

- `00-index.md` — original photo-to-context map and source limitations.
- `01-phase-one-scope(1).md` — Phase 1 governance, comments, audit, notifications and product scope.
- `02-user-journeys.md` — tax advisor / asset manager journey vision.
- `03-platform-requirements.md` — security, data location, testing and AI controls.
- `04-approval-workflow.md` — source state machine and sequential approvals.
- `05-step-management.md` — hard delete, insertion, opening position and invalidation.
- `06-collaboration.md` — editing, AI draft, comments, notifications and audit.
- `07-later-phases.md` — execution/closing and advanced collaboration deferrals.
- `08-open-questions.md` — original unresolved source questions.

**Final instruction for implementation agents:** Always cite which requirements are source-backed, conversation-agreed, provisional, or open. Do not invent Product decisions or claim existing implementation behavior. Treat executed legal/financial events as immutable historical facts unless a separately authorized correction workflow is specified.
