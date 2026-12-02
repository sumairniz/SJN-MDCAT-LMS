# SJN MedNest Academy — Continuation Handoff
## Owner decisions, current audit and next steps — 3 December 2026

**Repository:** `sumairniz/SJN-MDCAT-LMS`  
**Branch:** `sjn-secure-content-publishing`  
**Workstream:** Question Content Studio V4 — owner review and audit follow-up  
**Authoritative system for current design/audit:** Current Staging Student LMS  
**Current scope:** Documentation and Question Content Studio design only  
**This handoff status:** Continuity record; it does not approve implementation.

---

## Where we stopped / next steps

1. **Read this handoff first**, then the V4 proposal and the linked source audit documents below. This file records the latest owner clarifications and current open decisions so the owner does not need to repeat them in a new chat.
2. **Do not update the V4 proposal yet.** The owner specifically deferred that update until the pending decisions below are resolved.
3. The owner is away for a day or two. On return, ask only for the outstanding decisions; do not re-open settled clarifications.
4. First pending decision: what to do about the anonymous public read access to the Staging `public.mcqs` table, and the deadline for deciding before real students or paid content are introduced. No urgent fix is required today because there are no real students yet.
5. Ask whether the owner wants the 34 Biology MCQs with blank topics corrected later through the Studio, or intentionally left blank.
6. Ask the owner to choose the final names for the three distinct save actions. No button names have been approved.
7. Confirm whether any Student-side change is separately approved. No Student-side changes are approved by this handoff.
8. After those decisions, update the V4 design proposal and relevant canonical decision/handover documentation. Keep documentation updates separate from any implementation approval.
9. If Student-side implementation is later requested, obtain explicit approval for each exact change and prepare a separate plan with regression, performance, reliability and rollback checks.
10. Do not touch the old original Production site or its database as part of this task. It is outdated and is not the reference system.

**Immediate work completed for this handoff:** documentation only. No code, database, student data, RLS/policies, deployment, DNS, or V4 proposal changes.

---

## 1. Status vocabulary and authority

Use these exact status distinctions throughout future project work:

- **Discussed** — raised in conversation; not necessarily accepted.
- **Proposed** — a recommendation has been made; not a decision.
- **Owner-decided / Finalized** — the owner explicitly settled the requirement or design behavior. This does not by itself authorize code.
- **Approved** — the owner explicitly authorized a defined implementation scope. Approval is limited to that scope.
- **Pending owner decision** — a genuine product choice remains open.
- **Needs Student LMS approval** — a Student-side change is required or contemplated but has not been authorized.
- **Not implemented** — a requirement or design is not currently implemented. Do not describe it as a working feature.
- **Verified** — only use when a specific inspection or test supports the statement; record the method and limits.

The owner's latest explicit instruction takes precedence over earlier assistant suggestions and older handovers. Preserve historical records, but clearly mark superseded suggestions.

## 2. Owner rules and project boundaries

### 2.1 Student LMS reliability and change control

**Owner-decided / Finalized**
- Student LMS reliability, speed, performance and maintainability have zero compromise.
- Any proposal that could affect any of those must say so plainly, including its likely risk and maintenance burden.
- “Do nothing for now” is always a valid option.
- No Student LMS change, however small, without the owner's explicit approval.
- The Management Panel must fit the Student LMS exactly as it currently exists. Do not change Student LMS merely to make Management easier.
- The current Staging Student LMS is the updated, current, main system and the authoritative reference for all current design and audit work.
- The old original Production deployment is outdated and is not the reference. Do not touch it.
- There are currently no real students. All student accounts are test accounts used only for testing.
- The public-read security finding is therefore not urgent today, but the owner must decide what to do **before real students join or paid content is added**.
- The owner has not requested a bulk download. Do not run one.

**Approved**
- Read-only repository and Staging database/policy inspections needed for this audit.
- Documentation-only GitHub handoff update, with no code or data changes.

**Needs Student LMS approval**
- Any code, schema, data, RLS, grant, policy, API, rendering, exam, analytics, report, or performance-affecting Student change.
- Any change to deployment, DNS, Vercel configuration, production routing, merge or branch promotion.

### 2.2 Permissions and team

**Owner-decided / Finalized**
- Permissions are per team member and granted by the owner.
- The owner may grant a narrow set or a broad set of permissions to an individual; do not assume fixed roles or rigid permission bundles.
- Adding and removing team members remains owner-only.
- Effective permissions must be checked server-side; UI visibility alone is not authorization.

### 2.3 Current scope

**Owner-decided / Finalized**
- Only the **Question Content Studio** is being worked on now.
- Courses & Sessions, Full-Length Past Papers, and Academy Resources are future Management modules, not implemented current modules.
- The Management Panel is designed to fit the current Student LMS; future Student features may later require Management to adapt, but do not pre-emptively modify Student LMS now.

### 2.4 Reply convention

**Owner-decided / Finalized**
- Every project reply must start with a short **Owner attention** box, maximum six lines, in plain language.
- It must state what was decided/changed, what needs owner decision, Student LMS impact (**NONE** or **NEEDS APPROVAL**) with a brief reason, and any important risk.
- Keep this convention even in a new chat and even for a short acknowledgement.

## 3. Current system context

### 3.1 Which system is real

**Owner-decided / Finalized**
- Current Staging is the updated main system and the source of truth for current design and audit.
- Old original Production is a legacy/outdated deployment, not the reference.
- No real students exist yet; all accounts are test accounts.
- Security decision timing: before real student onboarding or paid content, not an emergency today.
- Do not compare the legacy Production database with Staging as a prerequisite for current work; the owner has explicitly dropped that comparison.
- An optional read-only check of whether the old Production website is still publicly reachable may be done later if useful. Do not alter, retire, redirect, or otherwise touch it without explicit approval.

### 3.2 Architecture checkpoints

**Verified from prior project records; re-check live state before any operation**
- Repository: `sumairniz/SJN-MDCAT-LMS`.
- Working branch used for the current design work: `sjn-secure-content-publishing`.
- Management Auth Supabase project reference: `tdqbjhrmfluiinntmjfh`.
- Current Student LMS Staging Supabase project reference: `aozknkrwafowsrehdwlr`.
- Historical old Production project reference previously recorded: `yapvnevvjfewvafbjcgc`; it is not the current design reference and must not be touched.
- Management Auth stores staff accounts, permissions, Content Studio drafts, draft batches, taxonomy and academic-review records.
- Student LMS Staging is the current student-facing system and remains read-only for the current workstream.

## 4. V4 Question Content Studio design record

The consolidated proposal remains an owner-review design artifact. This handoff records the discussion and owner clarifications; it does not update or approve the V4 proposal itself.

### 4.1 One Studio, two modes

**Discussed / Proposed**
- One central Question Content Studio with a shared question editor and common import engine.
- Keep Content authoring separate from Workflow operations.

**Owner-decided / Finalized direction**
- A local **Content | Workflow** switch belongs in the Studio header beside Auto / Dark / Light appearance controls. It is not a new global application mode.
- Preserve the existing Management Panel shell and global navigation.
- General Studio entry uses a lightweight Overview. Any role-aware landing must follow the person's actual effective permissions, not assumed fixed roles.

**Not implemented**
- The V4 Studio redesign and its proposed navigation/workflows are not to be described as implemented merely because they are documented.

### 4.2 Destinations

**Discussed / Proposed**
- Question Banks:
  - SJN Question Bank
  - Past Paper Question Bank
- Courses & Sessions: Course → Session → Test.
- Full-Length Past Papers: fixed region/category → paper identity → year.

**Owner-decided / Finalized**
- One common Studio editor/import engine should serve the destinations.
- Question Banks are the first current content destination and the only immediate destination family in scope.
- Courses & Sessions and Full-Length Past Papers are later Management modules.
- Academy Resources is also future scope and not implemented.
- The six regions are fixed: **Sindh, Punjab, KPK, Balochistan, Federal, NUMS**. Management must not add, rename or remove them; staff may only select one of the six.

### 4.3 Overview

**Proposed**
- Lightweight Overview with a short introduction, destination-family cards and compact My Work Board summary.
- Do not create a duplicate Quick Actions panel or a second dashboard.

**Owner-decided / Finalized direction**
- Overview is an entry point, not a second full analytics dashboard.
- Any counts shown must be grounded in actual supported records; no fabricated counts or status metrics.

### 4.4 Content mode and editor

**Proposed**
- Content mode tabs: **Browse & Edit**, **Create**, **Bulk Upload**, **My Drafts**.
- Browse & Edit uses one permitted Live Library, retaining existing Chapter / Topic facets and search.
- One shared editor for new questions, imported questions and corrections.
- Editor fields include destination context, subject/chapter/topic, question statement, options, correct answer, explanation, mnemonic, source/paper metadata, published-versus-working-copy comparison, “What Changed”, Student preview, undo/redo and explicit save states.
- Image and Formula controls may be visible but disabled until the Student LMS fully supports rendering, storage, validation, accessibility and performance.

**Owner-decided / Finalized**
- A saved draft or approved review item must never be represented as published.
- Editing a live question must create a working/correction copy; it must not silently mutate the published Student version.
- Student preview must aim to match the actual current Student rendering.
- Existing Student exam no-autosave behavior remains untouched. Any Management authoring autosave is a separate staff-side feature and does not authorize Student autosave changes.

**Not implemented**
- Image/Formula end-to-end student rendering.
- Full V4 editor, version comparison and preview workflows.

### 4.5 My Drafts

**Proposed / Owner-decided direction**
- A detailed draft home, not duplicated in My Work Board.
- Scope choices:
  - **This destination** — default when a destination context exists.
  - **All my destinations** — explicit broader choice.
- If there is no inherited destination context, show destination selection or a clear empty state. Never silently show All destinations.
- Scope is a view filter, not an ownership or permission change.

### 4.6 Bulk Upload

**Proposed**
- CSV/XLSX workflow: confirm destination before file selection; map and validate rows; show row-level issues; permit correction/revalidation; confirm; show success/failure/skipped totals.
- Destination stays visible throughout.
- Safe recovery and any batch revert require dependency checks, permission checks, explicit confirmation and audit history. No blind deletion or rollback.

**Not implemented**
- Complete V4 Bulk Upload workflow and safe revert behavior are not established as implemented.

### 4.7 Workflow mode

**Owner-decided / Finalized direction**
- One Studio Workflow home containing:
  1. My Work Board — status summary and navigation, not another draft manager.
  2. Academic Review — one home, not a duplicate top-level sidebar destination.
  3. Release Centre — separate final release preparation and confirmation.
- Academic Review has two user-facing filters:
  - Corrections to live questions
  - New questions
- Correction and new-question records/audit trails remain distinct underneath.
- Academic review may be optional according to owner intent; existing review policy and One Reviewer behavior must be reconciled before changing it.
- Approval is not publication.
- A Studio sidebar badge appears only when the current user has an actionable review item.

**Proposed**
- Release Centre displays exact destination/scope, counts and versions, validation/warnings, review eligibility, permissions, Student preview and explicit final confirmation.
- Authorization must be enforced server-side.
- Do not assume a complete release engine exists.

**Not implemented**
- Complete V4 My Work Board, Academic Review consolidation and Release Centre are not verified as implemented.
- End-to-end publishing from Management Auth to Student LMS is not established as implemented.

### 4.8 Student Reports

**Discussed / Deferred**
- Student Reports / issue reporting and a Management-side reporting inbox are future considerations.
- The current Student Report an Issue control is a preview-only interface; submission is not active.
- Activation requires a separate design for persistence, ownership, moderation, privacy, triage, spam protection and Management handling.

**Needs Student LMS approval**
- Activating Report an Issue requires an explicit Student-side approval because it changes the student interface and adds a submission path.

## 5. Metadata, taxonomy and source rules

### 5.1 Destination-specific metadata

**Discussed / Proposed; exact field mapping to be confirmed in the V4 revision**
- Metadata should reflect the destination, not force irrelevant fields on every question.
- Question Banks use bank identity plus subject/chapter/topic as applicable.
- Course tests use the course/session/test association and academic classification needed by the current Student test.
- Full-Length Past Papers use one of the fixed six regions plus paper identity/year and question association.
- Preserve provenance and reuse/link existing question records where appropriate instead of creating unnecessary duplicate MCQs.

### 5.2 English and Logical Reasoning

**Owner-decided / Finalized**
- English and Logical Reasoning are single-level subjects: **chapter = topic**.
- Their selected chapter/category is included automatically; do not ask for a separate nested topic selection.
- Course-test analytics is by test, then subject; it does not require topic-level grouping.

### 5.3 Missing metadata display

**Owner-decided / Finalized**
- If chapter is not set, show nothing for chapter.
- If topic is not set, show nothing for topic.
- If a course-test question has only a chapter, show only the chapter.
- Never invent or display “General Topic” or “General Chapter” as a substitute for missing stored metadata.

**Needs Student LMS approval**
- The current Student UI contains fallback display and topic-selection logic. Removing it is a Student code change and requires explicit owner approval.
- A safe change must preserve question selection semantics and historical review.

### 5.4 Strict taxonomy, duplicates, rename/merge

**Discussed / Proposed**
- Use strict taxonomy with duplicate detection to prevent near-identical chapter/topic entries.
- Taxonomy selection should use canonical existing records rather than unrestricted free text where the destination requires controlled taxonomy.

**Owner-decided / Finalized**
- Topic renames and merges apply going forward only.
- Historical attempt revisions and saved labels retain their original chapter/topic values.
- Current taxonomy and future question classification use the new name or merged destination.
- Do not rewrite historical analytics or attempt snapshots during a rename/merge.

**Pending technical verification**
- Exact duplicate detection and safe merge implementation, including references and audit history.

### 5.5 Question deletion and dependencies

**Owner-decided / Finalized**
- Management must block deletion of any question that has student attempts.
- Management must also block deletion of a question listed in a course test or full-length paper.
- Team members edit the question instead of deleting it.
- Explain the dependency and do not silently remove the question from a test/paper to enable deletion.

**Discussed / Proposed**
- “Used in…” should show all relevant bank, course-test and paper associations.
- Where reuse is intentional, offer explicit behavior such as “Fix everywhere” or “Make a separate copy”; never default to global propagation.
- Dependency detection must inspect existing Student JSON manifests as well as any future normalized associations.

### 5.6 Source-tag rules

**Owner-decided / Finalized — clarification supersedes earlier assistant proposal**
- Source values are intentional and must not be rewritten or normalized to a newly invented format.
- Past Paper Question Bank uses a short exam/year name, e.g. **UHS 2025**, **UHS 2024**, **UHS 2023**. Use consistently throughout the bank.
- Full-Length Past Papers use the full paper identity, e.g. **UHS MDCAT 2025 — Code D**.
- Studio must support both naming styles in their appropriate contexts.
- The owner may want the same question linked when it appears in both a bank and a full-length paper. Prefer matching/reusing a question where possible, while preserving the bank source label and paper association.
- Do not overwrite source values as a side effect of linking a question to a paper.

**Superseded**
- The earlier assistant suggestion to standardize all sources as “EXAM / BOARD — YEAR — PAPER / SET / CODE” is withdrawn. It was not owner-approved and conflicts with the intentional two-style convention.

## 6. Courses, sessions, enrollment and Genome schedule

### 6.1 Current My Courses samples

**Owner-decided / Finalized**
- Current sessions shown in My Courses are temporary interface samples used only to test the UI.
- Enrollment is not implemented yet.
- These samples are not a live entitlement or access-control system and must not be treated as a current security defect.

### 6.2 Future Management-owned courses and enrollment

**Owner-decided / Finalized future requirement**
- Courses & Sessions will be built later through the Management Panel.
- Staff will assign a student to specific sessions.
- A student assigned to one session must not access another session.
- This must be enforced server-side when built; hiding cards in the browser is not sufficient.
- Course add/edit/remove controls are a future Management requirement.
- If a course already has student attempts, archive it rather than deleting it.

**Not implemented**
- Management Courses & Sessions module and session assignment/enrollment system.

### 6.3 Genome schedule

**Owner-decided / Finalized future direction**
- The hardcoded 97-row Genome schedule will later be replaced by a schedule managed through the Management Panel.

**Needs Student LMS approval**
- At that future phase, any Student-side schedule data contract, API, or rendering integration must be marked NEEDS APPROVAL and separately authorized.
- Do not modify the existing Student schedule now.

## 7. Option E — five-option questions

**Owner-decided / Finalized**
- Option E is a real content requirement for legacy past-paper questions that have five options.
- Save those questions as drafts.
- Mark them clearly: **“Cannot be released until the Student LMS supports five options.”**
- Do not truncate, silently discard, or map the fifth option into another field.
- Do not release a five-option question into the current four-option Student contract.

**Needs Student LMS approval**
- Five-option support requires an explicit future Student LMS design and implementation approval.
- It affects exam rendering, option selection, answer validation, scoring, results, historical review, saved attempts, retakes and data contracts. Reliability risk is high if implemented incompletely.

**Not implemented**
- Student five-option support and release compatibility.

## 8. Read-only Student LMS audit findings

**Audit scope:** current Staging Student LMS, source code and read-only database/policy inspection. No bulk download was performed. No code/data/policy was changed. These findings describe the inspected branch and Staging project at audit time; recheck before acting.

### 8.1 Coverage of the earlier feature audit

**Verified audit limitation**
- The earlier audit did **not** cover every Student feature one by one.
- It covered Create Test; My Courses sessions/tests/test details/syllabus/schedule/enrollment-lock UI; Past Papers regions/papers; Academy Resources; Analytics; Mistake Diary; Test History; exam screen; results/review; and AI Tutor.
- Dashboard was not covered feature-by-feature in that earlier audit; a separate read-only Dashboard audit was subsequently completed and is recorded below.
- “Covered” in the earlier table meant inspected at source/test/screenshot/schema level, not a complete fresh browser walkthrough or exhaustive regression test.
- My Courses enrollment security was not established, but the current sessions are temporary samples and enrollment is explicitly deferred; it is not a current audit defect.

### 8.2 Public MCQ read exposure

<badge>High severity technical exposure; not urgent today due to test-only users</badge>

**Verified on current Staging**
- `public.mcqs` grants `SELECT` to `anon` and `authenticated`.
- Its public-read RLS policy has an unrestricted true condition (`USING (true)`).
- The table contains question text, options, correct index, explanations, mnemonics and source metadata.
- The website contains the public/anon key and project URL. A person without a login can use those public credentials to query rows allowed by the policy.
- Therefore a person can, in principle, retrieve the entire accessible MCQ bank in one or several paginated API requests. The audit did not perform a bulk download or attempt to extract the bank.
- This finding is about direct table/API access, not merely reading answer values from browser code.
- The owner is not concerned about a person reading answers in page code during timed mocks; the material concern is bulk access to the underlying bank/content.
- No real students exist yet and all accounts are test accounts. This makes the issue non-urgent today, but a decision is required before real students join or paid content is added.

**Pending owner decision**
- Decide whether to do nothing for now, restrict direct anonymous reads, expose a reduced public view, or use a controlled authenticated/server endpoint.
- Owner must also choose the deadline/checkpoint for resolving the decision before onboarding or paid-content launch.
- No option has been selected and no mitigation has been applied.

**Risk notes for options**
- **Do nothing now:** zero immediate code, reliability, speed, performance or maintenance impact; exposure remains.
- **Read-only review/checklist before launch:** no Student change or runtime impact; small documentation/audit maintenance.
- **Restrict anonymous reads / controlled endpoint:** may protect bank content but can affect question loading and requires careful server/database design, performance testing, monitoring and maintenance; high regression risk if done poorly.
- **Reduced public view/column access:** potentially narrower than a new endpoint but still requires careful grants, RLS and client compatibility testing; moderate-to-high design risk.
- **Remove selected columns from anonymous access:** may break tutor mode, results or review if those fields are needed; requires precise field-usage audit and tests.
- Every mitigation requires separate explicit owner approval.

**Not done**
- No bulk extraction.
- No HTTP bulk-download reproduction.
- No RLS/grant/policy changes.
- No Production-vs-Staging comparison; owner explicitly dropped it.

### 8.3 Missing topic values and General Topic fallback

**Verified on current Staging database at audit time**
- 1,275 MCQ records inspected.
- 121 have a null/blank topic.
- 34 are Biology.
- 51 are English.
- 36 are Logical Reasoning.
- Chemistry: 0.
- Physics: 0.
- Total: 121.

**Verified code behavior**
- Create Test → Topic Drill builds science topic labels with a `General Topic` fallback for blank topics.
- Topic-selection/filter keys also use `General Topic` internally for blank science topics.
- Student exam question headers display science chapter and topic with a `General Topic` fallback.
- The alternate exam rendering path has the same science fallback.
- English and Logical Reasoning use a single-level path and do not show “General Topic”.
- If English/Logical Reasoning has neither chapter nor topic, current code may display “General Chapter”; this is also a fallback, and the owner's rule is to show nothing when metadata is absent.
- The database did not contain literal stored topic values equal to “General Topic”; this is a UI/code fallback.
- The 34 Biology questions have blank topic values; whether they should be classified or intentionally left blank is a pending owner choice.

**Owner-decided / Finalized**
- Missing chapter/topic should show nothing.
- Course test with chapter only should show only the chapter.
- Course-test analytics is test → subject and does not need topic.

**Needs Student LMS approval**
- Removing current Student fallback strings and related selection-key logic is a Student code change. It must be separately approved.
- Smallest proposed behavior: render only stored metadata; show chapter alone if only chapter exists; do not fabricate a topic. Blank-topic science questions should not become selectable under an artificial topic key. Preserve their availability through broader test scopes as intended.
- Risk: low-to-moderate reliability risk if selection/filter keys are changed incorrectly; expected runtime/performance impact is very small. Test all five subjects, all Create Test scopes, current exam display, and historical review.

**Pending owner decision**
- Whether the 34 Biology blank-topic MCQs should later be corrected through the Studio or remain blank. Do not invent chapter/topic values.

### 8.4 Source field and values observed

**Verified**
- `source` is nullable free-text metadata, not a database enum.
- The inspected Staging records contained these values and counts:

| Source | Count |
|---|---:|
| BUMHS MDCAT 2025 — Code BLUE | 180 |
| KMU MDCAT 2025 — Code D | 180 |
| SIBA MDCAT 2025 — Version B | 180 |
| SZABMU MDCAT 2025 — Code 2 | 180 |
| UHS MDCAT 2025 — Code D | 180 |
| NUMS MDCAT 2026 — third-party marked paper | 150 |
| TEST 02 | 45 |
| UHS 2025 | 32 |
| KPK 2025 | 29 |
| Sindh 2025 | 28 |
| BUMHS 2025 | 24 |
| SZABMU 2025 | 19 |
| TEST 03 | 18 |
| TEST 01 | 16 |
| NUMS 2025 | 14 |

- No null source values were returned in that grouping query.
- These values are intentional in their respective contexts. Do not normalize or rewrite them to a single style.
- The owner has clarified the two source naming styles in Section 5.6.

### 8.5 Report an Issue

**Verified code/UI inspection**
- The exam screen has a Report Issue control and a dialog titled Report an Issue.
- It contains 11 selectable issue reasons and optional additional details (up to 2,000 characters).
- The UI notice says it is an interface preview.
- A functional submit/persist path and Management inbox were not established; the current submit is inactive.

**Needs Student LMS approval**
- Activating the report flow requires explicit approval because it adds Student-side behavior and a data-submission path.
- Risk: moderate if it is coupled to exam interaction or blocks the exam; safer design would isolate reporting from answer submission and grading.

### 8.6 Analytics and historical taxonomy

**Verified**
- Student analytics joins attempt items to saved MCQ revisions and uses revision chapter/topic for historical attempt facts.
- Current catalogue and lifetime coverage also use current MCQ classification.
- After a topic rename/move, historical attempt labels can remain old while current coverage uses new labels.
- No automatic historical remapping was verified.
- This is consistent with the owner-decided going-forward-only rename/merge rule.

### 8.7 “Used in…” references and retirement

**Verified**
- Student past-paper and course-test manifests store question IDs in JSON arrays, not normalized relation tables.
- At audit time, 6 past-paper records contained 1,050 question references and 3 course-test records contained 79 references.
- The read-only join found all referenced IDs matched existing MCQ IDs; no dangling references in that snapshot.
- No verified retirement field or automatic manifest cleanup was found.
- A retired question could remain referenced by a test/paper manifest; Management must check dependencies and must not assume retirement removes references.
- Exact Student behavior for a retired status was not established.

### 8.8 Dashboard audit

**Verified source inspection**
- Dashboard contains academy welcome copy, an inspirational quotation panel, total answered, accuracy, current streak, current level, subject performance, Quick Start shortcuts and a Resume Test card.
- Subject performance covers Biology, Chemistry, Physics, English and Logical Reasoning.
- Summary loads through authenticated `/student-analytics?offset=0`; server calls the read-only `sjn_student_analytics` function and validates the summary structure.
- Dashboard caches the summary for up to 90 seconds, reuses it when valid, checks the returned user ID and resets state when the account changes.
- On failed/incomplete analytics response it shows unavailable values and a retry action rather than inventing metrics.
- The daily quote list is curated in dashboard code; selection varies by student/date/time slot without a separate timer/request.
- Current streak and current level are populated from existing profile state. The level criteria copy says they are to be finalized.
- Quick Start links to Create Practice Test, My Courses and Past Papers.
- Resume Test appears when an in-progress saved test is available.
- Dashboard is a summary/navigation surface, not the detailed Analytics module.

**Assessment / Proposed**
- Leave the Dashboard unchanged for now. It is relatively lightweight and uses authenticated, cached analytics.
- Any future change to its metric logic must test the separate profile-update and dashboard-summary synchronization paths.
- No Student dashboard changes are approved.

### 8.9 My Courses samples, Genome schedule and developer banners

**Verified**
- My Courses source describes Genome as an authenticated pilot; Early Mock and Final Sprint sessions are illustrative.
- Session sample definitions and several labels/counts are hardcoded for interface preview.
- The Genome schedule is loaded from a 97-row client-side schedule source; code explicitly checks for 97 rows and builds the schedule display around that count.
- A staging-preview notice says Genome tests are real in the testing environment and other sessions are illustrative; it also says Production is unchanged.
- The current sample enrollment flags/UI are not a real enrollment system.

**Owner-decided / Finalized**
- Sessions are temporary UI samples only; enrollment is deferred.
- Future Management enrollment assigns students to specific sessions and must be enforced server-side.
- The 97-row Genome schedule will later be managed in Management.
- Fixed region list remains as stated in Section 4.2.

**Needs Student LMS approval**
- At the later Genome schedule phase, any Student API/data/rendering integration needs separate approval.
- Any developer/staging banner change also needs approval if it touches Student code. Purely visual change is lower risk; environment routing/detection changes have higher risk.
- No current enrollment defect is being reported.

## 9. Pending owner decisions — do not infer

1. **Security response and deadline:** What should be done about anonymous public access to the Staging `mcqs` table? When must the chosen approach be completed? The deadline must be before real students join or paid content is added. “Do nothing now” remains an available choice.
2. **Biology topic metadata:** Should the 34 Biology MCQs with blank topics be classified later through the Studio, or remain blank? Do not create values without owner direction.
3. **Save-button names:** The owner has not chosen final wording for the three save actions. The actions must remain distinct:
   - Save the current working draft.
   - Validate/save a question into the protected unpublished draft batch.
   - Save into the draft batch and proceed to the next question only after success.
   Names are pending owner decision.
4. **Student-side approval register:** No Student-side changes are currently approved. The following remain individually subject to explicit approval:
   - Public MCQ access protection (before launch/paid content if owner chooses).
   - Missing chapter/topic fallback removal.
   - Five-option Student support for Option E.
   - Report an Issue activation.
   - Genome schedule integration when Management-managed schedule is built.
   - Developer/staging banner changes.
5. **Old Production reachability:** Optional read-only check only if the owner wants it. Do not touch or retire the old site.

## 10. Student-side approval register and risk summary

| Item | Status | Reason / risk |
|---|---|---|
| Protect public MCQ bank from anonymous bulk reads | **Needs Student LMS approval** | Current Staging public policy allows anonymous SELECT. Any protection can affect question loading; high regression/performance/maintenance risk if the access path is redesigned poorly. Not urgent today; decide before real students or paid content. |
| Remove “General Topic” / “General Chapter” fallbacks | **Needs Student LMS approval** | Owner has finalized display rule, but Student rendering/filter code must change. Low-to-moderate reliability risk; very small expected performance impact. |
| Five-option Student support | **Needs Student LMS approval** | Requires end-to-end changes to question UI, answer handling, scoring, review, history and retake; high risk. Option E remains draft-only meanwhile. |
| Report an Issue activation | **Needs Student LMS approval** | Requires working submission/persistence and Management handling. Moderate risk; keep isolated from exam/grading paths. |
| Management-managed Genome schedule integration | **Needs Student LMS approval** | Future schedule data/API/rendering contract may affect course tests; moderate-to-high risk if ordering or loading is incorrect. |
| Developer/staging banner change | **Needs Student LMS approval** | Visual-only changes are low risk; environment detection/routing changes can be higher risk. |
| Session enrollment enforcement | **Not implemented; future requirement** | Build later through Management; server must enforce per-session access. Not part of current audit and not a current defect. |

## 11. Save semantics — names pending

**Owner-decided / Finalized semantics**
1. Save current working draft.
2. Validate and save a question to the protected unpublished draft batch.
3. Save the question to the draft batch, then move to the next question only after successful save.

**Pending owner decision**
- Final button names and helper text.
- Earlier assistant wording (“Save Working Draft”, “Save to Draft Batch”, “Save to Draft Batch & Next”) was a proposal only, not selected by the owner.
- Every save label/helper must make clear that saving does not publish to students.
- Do not collapse the three distinct semantics into two actions or make Save & Next navigate before the save succeeds.

## 12. Explicit non-actions and approval gates

**Verified — no changes made during this documentation task**
- No application code changes.
- No database schema or data changes.
- No RLS, grant, permission or policy changes.
- No bulk MCQ download.
- No Student LMS change.
- No Management Auth data changes.
- No Vercel configuration or deployment.
- No DNS or old Production site changes.
- No merge or production promotion.
- No V4 proposal update.

**Approval gates**
- Owner decision/finalization is not implementation approval.
- Documentation update approval does not authorize Student code changes.
- Each Student-side change requires explicit approval for its defined scope.
- Any future implementation requires its own plan, regression tests, performance/reliability review and rollback approach.

## 13. Source documents and code references

### Core V4 design and decision records
- [V4 Consolidated Design Proposal — 29 November 2026](SJN_CONTENT_STUDIO_V4_CONSOLIDATED_DESIGN_PROPOSAL_2026-11-29.md) — do not update until pending owner decisions are resolved.
- [Project Handover — 29 November 2026](SJN_MEDNEST_PROJECT_HANDOVER_2026-11-29.md)
- [Master Product, Architecture & Decision Record](SJN_MEDNEST_MASTER_PRODUCT_ARCHITECTURE_DECISION_RECORD.md)
- [V4 Owner Review Corrections — 24 November 2026](SJN_CONTENT_STUDIO_V4_OWNER_REVIEW_CORRECTIONS_2026-11-24.md)
- [V4 Source Reconciliation & Design Traceability — 24 November 2026](SJN_CONTENT_STUDIO_V4_SOURCE_RECONCILIATION_AND_DESIGN_TRACEABILITY_2026-11-24.md)
- [Student LMS → Management Panel Compatibility Audit — 24 November 2026](SJN-STUDENT-LMS-MANAGEMENT-PANEL-COMPATIBILITY-AUDIT-2026-11-24.md)

### Student source files inspected
- [`public/index.html`](https://github.com/sumairniz/SJN-MDCAT-LMS/blob/sjn-secure-content-publishing/public/index.html)
- [`public/sjn-phase4-preview.js`](https://github.com/sumairniz/SJN-MDCAT-LMS/blob/sjn-secure-content-publishing/public/sjn-phase4-preview.js)
- [`public/sjn-dashboard.js`](https://github.com/sumairniz/SJN-MDCAT-LMS/blob/sjn-secure-content-publishing/public/sjn-dashboard.js)
- [`public/sjn-courses.js`](https://github.com/sumairniz/SJN-MDCAT-LMS/blob/sjn-secure-content-publishing/public/sjn-courses.js)
- [`server.js`](https://github.com/sumairniz/SJN-MDCAT-LMS/blob/sjn-secure-content-publishing/server.js)

### Security evidence
- Staging database project: `aozknkrwafowsrehdwlr`.
- Read-only inspection found `anon` and `authenticated` SELECT grants on `public.mcqs` and a public-read policy with an unrestricted true condition.
- Table includes answer and explanatory content fields.
- No bulk extraction was run. Production comparison was dropped by owner instruction.

---

## 14. New-chat startup instruction

A new assistant/chat must:
1. Start every reply with the Owner attention box (maximum six lines).
2. Read this handoff and the V4 proposal before asking questions or continuing work.
3. Treat current Staging as the authoritative Student LMS.
4. Treat the old original Production as outdated and not the reference; do not touch it.
5. Respect all status labels. Do not convert a proposal into a decision or a decision into implementation approval.
6. Do not ask the owner to repeat settled clarifications.
7. Ask only for pending decisions in Section 9 when the owner is ready.
8. Do not update the V4 proposal until the pending decisions are resolved and the owner requests/approves that documentation update.
9. Do not change Student LMS code/data/policies or any deployment without separate explicit owner approval.
10. Keep the current work limited to Question Content Studio.

**End state:** The project is paused for owner review. The next expected action is to resolve the pending owner decisions, then update the V4 specification and related decision record. No implementation is authorized by this handoff.
