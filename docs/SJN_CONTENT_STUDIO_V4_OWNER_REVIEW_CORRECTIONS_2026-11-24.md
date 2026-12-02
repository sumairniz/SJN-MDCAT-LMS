# Content Studio V4 — Owner Review Corrections (24 November 2026)

**Status:** WRITTEN SPECIFICATION REVIEWED WITH CORRECTIONS; FINAL VISUAL DESIGN NOT APPROVED; IMPLEMENTATION NOT AUTHORIZED BY THIS REVIEW.  
**Branch:** `sjn-secure-content-publishing`  
**Scope:** Management Panel / Question Content Studio only.

## 1. Review context

The owner clarified that the three review points reproduced in the 24 November 2026 message were written by **Claude AI**, not authored or independently decided by the owner. The owner asked ChatGPT to assess whether Claude's comments were correct. Therefore, the points below are recorded as **Claude AI recommendations and ChatGPT's assessment**, not as owner instructions or owner-approved decisions. The owner has not approved the proposal as a final visual design. Do not describe the visual design as approved or complete.

The owner confirmed the following elements as good:
- Content/Workflow switch appears only inside the Question Content Studio header, beside Auto / Dark / Light.
- Content mode has the destination tree and four workspace tabs: Browse & Edit, Create, Bulk Upload and My Drafts. Destination remains visible.
- Academic Review has one home in Workflow mode, subject to the navigation decision in Section 2.
- Editor includes formatting toolbar, published vs edited copy, What changed?, student preview, shared-question dialog and fifth-option compatibility warning.
- Empty, error and no-permission states are represented; Release Centre includes a disabled-permission state.
- Technical unknowns are labelled verification pending rather than represented as existing capabilities.

## 2. Claude AI recommendation 1 — preserve the real Management Panel sidebar and make navigation change explicit

The previous written mockup used inaccurate sidebar labels and omitted existing modules. The real existing sidebar names supplied by the owner are:
- Team & Permissions
- Reports & Activity
- Student Management
- Feature & Enrollment Access
- My Profile

Claude's observation is valid: the written mockup used inaccurate sidebar labels and omitted existing modules. The corrected design should use the actual existing Management Panel navigation and must not invent replacement names such as "Staff & Permissions", "Reports & Analytics" or "Audit & Activity". Preserve every other existing sidebar item from the actual live panel; do not infer the complete sidebar from this list alone.

**Academic Reviews navigation change — PENDING OWNER DECISION.**

The previous proposal placed Academic Review only inside Workflow mode, which would remove the existing **Academic Reviews** entry from the global Management Panel sidebar. This is a real navigation change, not merely a visual rearrangement. It must be stated plainly in the next visual proposal and must not be implemented until the owner confirms whether:
1. the global Academic Reviews sidebar entry should be removed and the workspace accessed only through Question Content Studio → Workflow → Academic Review; or
2. the existing global sidebar entry should remain as a shortcut to the same single Academic Review workspace (not a duplicate review system).

Do not silently remove or relocate the existing navigation item. No choice has been made by this review.

## 3. Claude AI recommendation 2 — My Drafts destination scope switch

The previous proposal was inconsistent: My Drafts was presented inside a selected destination workspace, while its contents were described as drafts from all destinations.

Claude recommends a clear scope switch in My Drafts. This is a sound UX recommendation and is consistent with the earlier project direction to keep My Drafts distinct from Browse & Edit, but the exact two-scope labels/default behavior were not verified as a previously owner-finalized decision in the retrieved conversation records:
- **This destination**
- **All my destinations**

Default selection: **This destination**.

Behavior:
- When My Drafts is opened from a selected destination, default to "This destination" and show only drafts owned by that destination.
- The user can deliberately switch to "All my destinations" to see their drafts across destinations.
- The selected scope must remain visibly clear.
- The scope switch is a view filter only; it must never move, reassign, duplicate or change a draft's actual destination.
- When My Drafts is opened without a selected destination (e.g. from Studio overview or another global Studio entry), the design must avoid falsely implying a destination context. The exact initial scope in this entry path should be shown explicitly in the next visual design for owner review; do not silently invent a default.
- Destination ownership and permissions remain enforced by the existing backend.

This correction supersedes the inconsistent wording in the earlier written proposal that described one all-destinations view without a scope switch.

## 4. Claude AI recommendation 3 — image and formula controls must not expose unsupported student-facing content

Claude identified a genuine safety concern: planned authoring controls could allow staff to create image/formula questions that the current Student LMS cannot render. The existing project boundary keeps Student LMS changes out of current work.

The corrected specification must state:
- Image and formula support remains a desired end-to-end product requirement.
- Student-side rendering, storage/access, review/history display and any required Student LMS frontend/backend/schema work require a **separate later approval and separate implementation scope**.
- Until student-side rendering is implemented and verified under that separate approval, the Management Content Studio must not let teachers insert image/formula content that students cannot see.
- Therefore Image and Formula toolbar controls must be **hidden or disabled** in the current usable editor until the student-side capability is separately approved, implemented and verified. The next visual design must choose and clearly depict a safe unavailable state; it must not show active, usable controls.
- Do not make Student LMS changes as part of current Management-only work.
- Do not describe the planned end-to-end capability as already implemented.

The safe default in the visual proposal should be disabled controls with a short explanation that student rendering is not yet supported, unless a more suitable inaccessible/hidden state is justified and explicitly reviewed. No student-side implementation is authorized by this record.

## 5. Recommended changes to the next owner-facing design

The next complete visual design must:
1. Use the actual Management Panel shell/sidebar, including the owner's real labels and existing modules. Inspect the exact current screenshot/live interface before claiming pixel-level fidelity.
2. Show Academic Reviews navigation explicitly and explain the consequence of moving it into Studio Workflow. Keep the decision pending until the owner chooses.
3. Add the My Drafts scope switch "This destination | All my destinations", defaulting to This destination when opened from a destination.
4. Show the safe unavailable state for Image and Formula controls until student-side rendering is separately approved, implemented and verified.
5. Continue to show the previously accepted Content/Workflow header placement, destination tree, four tabs, editor/version comparison, shared-question safety, import/recovery, workflow and responsive states.
6. Preserve the distinction between a written specification and final visual design approval.
7. Present the complete corrected visual design for owner review before any implementation.

## 6. Attribution, assessment and approval boundaries

- **Claude AI review points:** REVIEWED BY CHATGPT; generally sound recommendations, not owner instructions.
- **Written specification:** The owner previously said it was acceptable as a written specification subject to corrections; this does not approve the visual design.
- **Final visual design:** NOT APPROVED; a corrected visual design must be presented and reviewed.
- **Academic Reviews sidebar relocation/removal:** PENDING OWNER DECISION. Claude correctly flagged that moving it would alter existing navigation; no owner decision has been made.
- **My Drafts scope switch:** CLAUDE AI RECOMMENDATION; ChatGPT assesses it as a sound UX improvement. Exact labels/default should be shown in the next design for owner review.
- **Image/Formula controls:** CLAUDE AI SAFETY RECOMMENDATION; ChatGPT assesses the concern as valid. Keep controls hidden/disabled until student-side rendering is separately approved, implemented and verified; this is a proposed safe design, not an owner-issued instruction.
- **Management implementation:** NOT AUTHORIZED by this review; wait for final visual design approval and applicable implementation authorization.
- **Student LMS:** OUT OF SCOPE. No frontend, backend, database/schema, Edge Function, authentication, test-taking, results, review, analytics, history or other student-facing changes.
- **Production merge/release:** Not authorized.

## 7. Documentation and continuity

This addendum preserves the owner's actual review rather than silently overwriting earlier decisions. The previous reconciliation document remains as the prior proposal and source traceability record; this addendum records the subsequent corrections and their approval status. Future sessions must read both documents and the Master Product Architecture Decision Record before presenting or implementing further Studio design work.


## 8. 24 November attribution clarification from owner

The owner explicitly clarified after the initial recording that the three numbered comments came from Claude AI and were pasted for independent evaluation. They were not the owner's own instructions. ChatGPT's assessment:
- Sidebar mismatch and the need to disclose the Academic Reviews navigation consequence: valid observation. Whether to retain the global sidebar entry or make it Workflow-only remains undecided.
- My Drafts scope switch: sound and useful UX recommendation. It resolves the mismatch between a destination-context tab and an all-destinations list. Earlier records establish My Drafts as a dedicated draft workspace distinct from Browse & Edit, but the exact two labels/default were not verified as a previously owner-finalized requirement.
- Image/formula controls: valid safety concern. Do not let teachers create content that the current student experience cannot display. The safest interim visual state is hidden/disabled controls until student-side rendering is separately approved, implemented and verified. This recommendation does not authorize Student LMS work.

**Attribution correction:** Any wording in this record that previously described these three items as "owner-requested corrections" is superseded by this section. They are Claude AI recommendations assessed by ChatGPT. Only an explicit subsequent owner decision can promote any of them to FINALIZED / OWNER-DECIDED.


## 9. Owner approval of Claude AI recommendations — 24 November 2026

The owner subsequently clarified: where ChatGPT independently agrees that a Claude AI point is correct or a strong recommendation, the owner approves proceeding with that recommendation ("if you also agree, approve it and do it"). This approval promotes the following recommendations into the accepted design specification. It does **not** mean Claude authored the decisions; their origin remains attributed to Claude, and the owner's approval is recorded separately.

### 9.1 Sidebar accuracy and Academic Reviews navigation disclosure — APPROVED REQUIREMENT; ROUTING CHOICE STILL PENDING

Approved:
- Use the actual Management Panel navigation labels and preserve existing modules; do not use invented sidebar labels.
- Explicitly disclose that making Academic Review accessible only inside Studio → Workflow would remove/change the existing global **Academic Reviews** navigation entry.
- Do not silently remove or relocate it.

Still not decided:
- Whether the existing global Academic Reviews entry is removed in favor of Workflow-only navigation, or retained as a shortcut to the same single workspace.
- Until the owner chooses, the next design must show both alternatives or preserve the current global entry as the non-destructive baseline and clearly mark the alternative. No implementation or navigation removal is authorized.

### 9.2 My Drafts scope switch — APPROVED

Incorporate the two-scope switch:
- **This destination**
- **All my destinations**

When opened from a selected destination, default to **This destination**. Switching scopes filters the view only and must never change a draft's actual destination, ownership, identity or permissions. When opened without a selected destination, show the entry behavior clearly in the next visual design rather than implying a destination context.

### 9.3 Image and Formula controls — APPROVED SAFETY REQUIREMENT

Until student-side rendering is separately approved, implemented and verified:
- Hide or disable Image and Formula authoring controls in the Management Content Studio.
- Do not permit teachers to create student-facing content that the current Student LMS cannot render.
- If disabled controls are shown, include a concise explanation that student-side rendering is not yet supported.
- Image/formula end-to-end support remains a future product requirement requiring a separate Student LMS scope and explicit approval.
- This approval does not authorize any Student LMS code, database, Edge Function, authentication or deployment changes.

### 9.4 Approval boundary remains

- These recommendations are now **OWNER-APPROVED DESIGN REQUIREMENTS**.
- The complete corrected visual design is still **PENDING OWNER REVIEW**.
- Application implementation remains **NOT AUTHORIZED until the owner reviews and approves the complete visual design and the relevant implementation scope**.
- No application code, schema, backend, Vercel or production changes are authorized by this documentation approval.


## 10. Academic Reviews scope verification and navigation decision — 24 November 2026

### 10.1 Source inspection — VERIFIED AGAINST CURRENT MANAGEMENT PANEL SOURCE

The current branch's Management Panel source was inspected for the existing Academic Reviews page and navigation wiring:

- `apps/management/index.html` (source SHA `603a453aff2b6320d3460857fe103665b86d91d5`) contains the existing global sidebar item labelled **Academic Reviews**, the Academic Review page section, the new-question batch status area, and the existing-MCQ correction queue and policy controls.
- `apps/management/academic-review.js` (source SHA `008e45fec0713c9f8068941f7a92c3867198e1e8`) handles the MCQ correction review API, correction drafts, review queue, reviewer decisions, withdrawal, and the correction approval policy. The page's existing correction flow explicitly states that approval does not publish to students.
- `apps/management/app.js` (source SHA `7f1f6365fb95292281b2f9f32f9ff6ded3eab478`) maps the global `reviews` navigation key to the Academic Reviews module and describes it as managing unpublished MCQ correction submissions, independent review decisions and Chief-configured approval policy.
- The HTML page also contains a separate **New MCQ Batches — My Review Status** area. Its own explanatory text distinguishes new-question batch review/preparation from existing-MCQ correction review.

The inspected page and navigation wiring support the conclusion that Academic Reviews is an **MCQ-only review destination with two distinct MCQ paths**:
1. Corrections to existing/live MCQs.
2. New MCQ submissions/batches.

No course/session configuration, full-length paper configuration, syllabus taxonomy management, student-record management, staff permissions or other non-MCQ approval workflow was found to depend on this page in the inspected files. Syllabus taxonomy and bulk topic spelling correction tools are separate Management Panel areas/processes.

**Verification boundary:** This is a source-level inspection of the current branch's relevant page and navigation files. It does not claim an exhaustive runtime dependency scan of every module or backend endpoint. Before implementation, perform a repository-wide reference search for the `reviews` module key, page IDs, event names and any deep links, then test every affected navigation/permission path. The current inspection is sufficient to support the proposed MCQ-only information architecture, but not to skip implementation-time regression checks.

### 10.2 Owner decision — FINALIZED / OWNER-DECIDED

The owner explicitly approved the proposed navigation change:

- Remove the existing standalone global **Academic Reviews** item from the Management Panel sidebar.
- Make **Question Content Studio → Workflow → Academic Review** the single navigation home.
- This is an intentional change to the existing sidebar, not merely an additional shortcut.
- Do not create a second Academic Review page or duplicate review engine.

This supersedes the earlier pending alternatives in Sections 2, 6 and 9.1. The prior uncertainty is retained as historical traceability; the current owner decision is definitive.

### 10.3 Accepted design requirements for the consolidated home

1. **Question Content Studio sidebar badge:** Show a waiting-count badge on the Question Content Studio sidebar item. Count only review items genuinely awaiting action; exclude drafts, withdrawn items and completed/approved items. The count must respect the signed-in member's effective permissions and eligibility. Do not expose inaccessible queue totals.
2. **Role/permission-based landing:** Staff with review permission land in Workflow → Academic Review. Authors without review permission land in Content mode. Members with both permissions retain access to both modes; use a sensible default/last Studio mode without treating display titles as authorization. Chief Administrator access remains governed by verified permissions.
3. **Two filters on Academic Review:**
   - **Corrections to live questions**
   - **New questions**
   
   These are view filters over the two existing MCQ review paths. Keep their underlying data models, state transitions, policy rules and audit trails separate unless a later, separately approved technical design explicitly unifies them.
4. **Approval is not publication:** Preserve the existing separation between review approval/preparation and student publication. This navigation decision does not authorize Student LMS changes or publication behavior.
5. **Other modules remain independent:** Courses & Sessions, Full-Length Past Papers, Syllabus & Taxonomy, Student Management, Team & Permissions and other Management Panel modules do not become part of Academic Review merely because the navigation moves.

### 10.4 Implementation status and authorization boundary

- **Navigation/product decision:** FINALIZED / OWNER-DECIDED.
- **Academic Reviews MCQ-only scope:** VERIFIED at the inspected source level, with the verification boundary stated above.
- **Badge, role-based landing and two filters:** OWNER-APPROVED DESIGN REQUIREMENTS; technical implementation details and permission/query behavior require implementation-time verification.
- **Complete visual design:** Still requires presentation and owner review unless separately approved in a later decision.
- **Application implementation:** NOT AUTHORIZED merely by this navigation decision. Do not change code until the complete design and relevant implementation scope are approved.
- **Student LMS:** OUT OF SCOPE; no student-facing code, database/schema, Edge Functions, authentication, attempts, Test History, Results, Review, Retake, Analytics or Mistake Diary changes.
- **Production merge/release:** NOT AUTHORIZED.


## 11. Additional owner decisions — 28 November 2026

The owner explicitly settled the three remaining design choices below. These are owner decisions, not AI recommendations.

### 11.1 Studio opening behavior — FINALIZED / OWNER-DECIDED

Question Content Studio opens to the lightweight **Overview** by default, not directly to Content mode. The Overview retains destination cards for Question Banks, Courses & Sessions and Full-Length Past Papers, plus the compact My Work Board summary. Do not add duplicate Quick Actions.

This settles the previously pending default-entry choice in the source reconciliation document. Keep the distinction between the general Studio opening state and the already approved permission/role-specific landing behavior for review-authorized staff. Authors without review permission use Content mode after entering the relevant workspace. Effective permissions remain authoritative.

### 11.2 My Drafts without destination context — FINALIZED / OWNER-DECIDED

When My Drafts is opened without a selected destination, default to **This destination**, not **All my destinations**. The interface must first establish a destination context. If no destination is inherited, show a clear destination-selection/empty state and require selection before showing a destination-scoped list.

Preserve the approved scope switch **This destination | All my destinations** where permitted. It filters the view only; it never changes the actual destination, ownership, identity or permissions of a draft. Opening a draft restores its true destination. This settles the previously open entry behavior described in Sections 3 and 9.2.

### 11.3 Image and Formula controls — disabled, not hidden — FINALIZED / OWNER-DECIDED

Show Image and Formula controls in the editor as visibly **disabled/unavailable**, with concise explanatory text that student-side rendering is not yet supported. Do not make these controls active and do not hide them in the primary corrected visual design.

Keep them disabled until student-side rendering is separately approved, implemented and verified. This selects the disabled option from the already approved safe alternatives in Sections 4 and 9.3. It does not authorize any Student LMS change.

### 11.4 Consistency and approval boundary

All three decisions are consistent with the previously approved V4 architecture:
- Overview was already a required lightweight landing screen; the default opening behavior was the unresolved part.
- Destination-scoped My Drafts and the two-scope filter were already approved; this decision resolves the previously unspecified no-destination entry.
- Disabled Image/Formula controls were already an approved safe option; the owner has now selected disabled rather than hidden.

These decisions update the written design specification only. **The complete corrected visual design remains pending owner review, and implementation is not authorized by this addendum.** No code, database, backend, Vercel, deployment, merge, production or Student LMS changes are authorized.

