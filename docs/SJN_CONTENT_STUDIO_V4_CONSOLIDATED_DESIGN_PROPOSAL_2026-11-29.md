# SJN MedNest Academy — Question Content Studio V4
## Consolidated Design Proposal
**Date:** 29 November 2026  
**Branch:** `sjn-secure-content-publishing`  
**Status:** CONSOLIDATED DESIGN PROPOSAL — OWNER REVIEW REQUIRED  
**Approval:** NOT APPROVED FOR IMPLEMENTATION

> This document consolidates the V4 design discussion and the two source documents dated 24 November 2026, reconciled against the Master Product Architecture Decision Record. It is a proposal for owner review. It does not authorize implementation, database changes, deployment, merge, or Student LMS changes.

## 1. Purpose and design principles

Create one coherent Question Content Studio for authoring, importing, editing, reviewing, and preparing question content for controlled release. Keep authoring (Content) distinct from operational workflow (Workflow), while retaining one common question editor and import experience across destinations.

Principles:
- Preserve the existing Management Panel shell, global navigation, identity/profile controls, and established permissions.
- Keep the Management Auth project as the staff, permission, draft, taxonomy, and academic-review authority.
- Keep Student LMS Staging read-only for this design/audit scope; no Student LMS changes.
- Keep saves, academic approval, and student release as distinct actions.
- Prefer clear destination context, predictable navigation, safe recovery, responsive layouts, and fast interactions.
- Do not represent a proposed or visually illustrated design as implemented functionality.

## 2. Visual direction and application shell

Retain the existing Management Panel shell. Studio-specific controls belong inside the Question Content Studio header; do not add a second global navigation system.

Suggested SJN visual system:
- Primary red: `#D9485F`
- Deep red: `#A92F46`
- Soft red surface: `#FCECEF`
- Charcoal: `#202631`
- White and neutral grey surfaces for hierarchy and readability.

Support Light, Dark, and Auto appearance. Use restrained shadows, clear spacing, accessible contrast, readable typography, compact status chips, and subtle purposeful transitions. Avoid excessive gradients, oversized cards, or decorative animation that slows work. Desktop is the primary dense-workspace layout; tablet and mobile must remain usable with stacked panels, collapsible navigation, and touch-sized controls.

Any external moodboard or image reference is illustrative only. It is not a pixel-accurate screen mockup or evidence of an implemented interface.

## 3. Studio header and mode switch

Place the **Content | Workflow** switch in the Question Content Studio header, beside the existing Auto / Dark / Light appearance control. It is a local Studio mode switch, not a global application mode.

The general Studio entry defaults to the lightweight **Overview** landing. Role-specific landing may direct a reviewer to Workflow / Academic Review where effective permissions justify it; contributors without review permissions land in Content. Users with both capabilities can access both modes. Effective permissions remain authoritative.

## 4. Content mode — destination-first workspace

Use a destination tree with three destination families:

1. **Question Banks**
   - SJN Question Bank
   - Past Paper Question Bank

2. **Courses & Sessions**
   - Course → Session → Test

3. **Full-Length Past Papers**
   - Configured Region / Category → Paper Identity → Year

Show the selected destination as a persistent breadcrumb/context. Keep the primary Content tabs:
- **Browse & Edit**
- **Create**
- **Bulk Upload**
- **My Drafts**

Do not duplicate these actions in a separate Quick Actions panel. The destination tree and tabs should make the next action obvious.

## 5. Overview landing

Overview is the default Studio landing and should remain lightweight:
- A clear heading and short explanation.
- Three destination-family cards: Question Banks, Courses & Sessions, Full-Length Past Papers.
- A compact My Work Board summary with actionable counts and links into the relevant workflow.
- No redundant Quick Actions panel and no duplicate draft-management interface.

The Overview is an entry point, not a second full dashboard.

## 6. Browse & Edit — Live Library

Provide one Live Library home for permitted question records, with search and existing Chapter / Topic filters preserved. Results should make destination and publication state clear. Opening a question should enter the shared editor in a working-copy context; it must not silently mutate the student-facing published version.

## 7. Shared MCQ editor

Use one common editor for new questions, imported questions, and proposed corrections to existing questions.

### 7.1 Editor structure

- Destination breadcrumb and destination identity.
- Subject / chapter / topic classification.
- Formatting toolbar: bold, italic, underline, bullets, numbering, arrows, subscript, superscript.
- Question statement.
- Options A–D and correct-answer selection.
- Explanation.
- Mnemonic.
- Source / past-paper metadata where relevant.
- Published Version versus Your Edited Copy comparison.
- “What Changed” summary.
- Student-facing preview.
- Undo / Redo.
- Clear save status and explicit save actions.

### 7.2 Image and Formula

Image and Formula controls may be visible but must remain disabled, with explanatory text that student-side rendering is not yet supported. Do not activate them until rendering, storage, sanitization, accessibility, and student-side compatibility are separately designed, approved, implemented, and verified.

### 7.3 Save actions and semantics

- **Save Draft:** persist the current work as a draft in Management Auth.
- **Save Question:** for new content, persist a protected unpublished draft/batch; it is not publication or student release.
- **Save & Next:** proceed only after the save succeeds.
- For an existing live question, saving a correction creates or updates a correction draft; it does not change the published student version.
- Content Studio autosave is an intended admin-authoring capability, with visible saved/saving/error states. This does not alter the strict no-autosave rule for student exam attempts.
- Never imply a save has succeeded before the server confirms it.

## 8. Shared-question behavior

Where a question is reused in multiple destinations, show **Used in** and present explicit choices:
- **Fix everywhere**
- **Make a separate copy**

Do not default to Fix everywhere. Explain the impact before committing either choice. Exact shared-reference, versioning, and propagation semantics require technical verification before implementation.

## 9. My Drafts

Provide the scope control:
- **This destination** — default.
- **All my destinations** — explicit broader view.

If no destination context is inherited, show a destination-selection or clear empty state and require a destination selection before presenting a destination-filtered list. Do not silently default to All my destinations.

The scope control is a view filter only. It must not change ownership, destination, question identity, permissions, or workflow state. Drafts remain owned by their existing author and destination rules.

## 10. Bulk Upload

Bulk Upload must display the selected destination before file selection and keep that destination visible throughout the flow.

Preserve the existing CSV/XLSX import direction:
1. Select and confirm destination.
2. Select file.
3. Map / validate rows.
4. Show row-level errors and warnings.
5. Allow correction and revalidation.
6. Confirm import.
7. Show successful, failed, and skipped counts with row-level detail.

Provide safe failure recovery. Any batch revert must be a guarded operation, not blind deletion: preview the exact affected batch, check dependencies and later edits/reuse/release state, verify permissions, require explicit confirmation, and preserve an audit trail. Feasibility and exact reversal semantics are pending technical verification.

## 11. Workflow mode

Workflow mode contains three focused areas:

### 11.1 My Work Board
A status overview for drafts, assigned work, review activity, and release readiness. It is a summary and navigation surface, not a duplicate Draft manager.

### 11.2 Academic Review
Keep one Academic Review home inside Studio Workflow. Remove the separate duplicate Academic Reviews sidebar destination from the proposed navigation; the Studio sidebar badge should appear only when an actionable review item exists for the current user.

Provide two user-facing filters:
- **Corrections to live questions**
- **New questions**

The underlying correction and new-question records, policies, and audit trails remain distinct even though the reviewer sees one coherent home. Review is optional according to owner intent, but the existing correction-review policy (including the current One Reviewer behavior) must be reconciled before changing policy. Reviewer approval is not publication.

### 11.3 Release Centre
A separate final release-preparation and release-control area. Before any release, show:
- Exact destination and release scope.
- Question count and version/revision.
- Validation results and warnings.
- Academic-review eligibility/status where applicable.
- Permission and authorization state.
- Student-facing preview.
- Explicit final confirmation.

Enforce authorization server-side. Never treat a draft save or Academic Review approval as a release. The existence and completeness of the release engine must be verified before implementation is planned.

## 12. Edge cases and states

Design explicit states for:
- Empty destination and first-use guidance.
- No search results.
- Loading and skeleton states.
- Save in progress, save success, and save failure.
- Upload validation failure and partial success.
- Network interruption and retry.
- Permission denied / read-only access.
- Missing destination context.
- Unsaved changes, but only where work is genuinely not persisted.
- Conflicting edits or stale working copies.

Error messages should explain what happened, what was preserved, and the safe next action. Do not discard user work silently.

## 13. Existing functionality and protected boundaries

The following remain outside this V4 redesign/implementation scope:
- Student exam attempts, submission, results, review, retake, analytics, and Mistake Diary.
- Student-side no-autosave behavior.
- Student LMS schema, RLS, policies, entitlements, and data.
- Production deployment, DNS, Vercel settings, merges, and destructive cleanup.
- Existing student-facing question rendering.

Known separate release blockers/issues remain tracked and must not be silently modified as part of this design:
- Course entitlement FF-008.
- Student public MCQ SELECT policy condition `qual=true`.
These require separate, explicitly authorized technical work.

## 14. Technical verification gates before implementation

The following need technical inspection and a written implementation plan before code changes:
1. Shared-question identity, references, copy-versus-global-fix behavior.
2. Published version versus working-copy version model.
3. Save Question / Save Draft / Save & Next transaction semantics.
4. Autosave conflict handling and recovery.
5. Batch import idempotency, partial failures, and safe reversal.
6. Academic Review policy separation and optionality, including existing One Reviewer behavior.
7. Release Centre validation, authorization, and actual publishing capability.
8. Image / Formula future compatibility and student-side rendering.
9. Effective role permissions and role-specific landing.
10. Performance and responsive behavior with large libraries and batches.

No technical gate in this list is considered implemented or verified merely because it appears in this design.

## 15. Reconciled owner decisions

This proposal incorporates the latest documented decisions available in the Master Product Architecture Decision Record (including 28 November 2026 decisions):
- Overview is the lightweight default Studio landing.
- My Drafts defaults to This destination; no-context state requires destination selection.
- Image and Formula remain visible but disabled pending student-side rendering support.
- Academic Review is presented as one Studio Workflow home with two filters while preserving separate underlying record models and audit.
- Approval does not equal publication.
- The consolidated design still requires owner review.
- Implementation is not authorized by the source documents or this proposal.

## 16. Owner review checklist

The owner should review:
- Whether the visual direction and hierarchy feel right.
- Whether the Content / Workflow separation is intuitive.
- Whether all destination families and navigation paths are correct.
- Whether editor fields, toolbar, preview, and save actions are complete.
- Whether My Drafts scope behavior is correct.
- Whether import and recovery flows are safe and clear.
- Whether Academic Review and Release Centre are correctly separated.
- Whether any older decision has been carried forward incorrectly.
- Whether any missing feature, concern, or edge case must be added.

Record feedback as explicit corrections to this proposal. Do not implement until the owner explicitly approves the revised design.

## 17. Approval record

**Current status:** NOT APPROVED — OWNER REVIEW PENDING.  
**Next action:** Owner reviews the full proposal and returns corrections.  
**Implementation authorization:** None.  
**Production / Student LMS authorization:** None.
