# CGFix — Functional & Non-Functional Requirements (Scope Contract)
Last updated: 2026-09-22

**This file is the authoritative scope boundary.** If a feature is listed here, the software has to have it eventually. If it isn't listed here, the software doesn't get it — no silent scope creep either direction. New features go through the owner and a requirement-analysis doc first, then get added here.

**Level of detail:** every feature below spells out its actual step-by-step flow and the screens/UI elements involved — what exists and what it does — so nothing is left to guesswork at build time. This is *functional* detail (what happens, what's on screen, in what order), not *visual* design (colors, fonts, exact layout) — visual design still goes through the branding mockup approval (Section 5 of the project memory) before any real UI gets built. Think wireframe-level clarity, not a Figma file.

Each buildable item carries a status:
- `[ ]` Not started
- `[~]` In progress
- `[x]` Done

Everything below is currently `[ ]` — pre-code, Phase 0.

---

## Roles

- [ ] **Student** — browses/searches materials, does free practice, finds/requests tutors, joins coaching batches, pays into the paid bundle (exams, AI, class suite) either via an active tutoring relationship or a standalone monthly subscription (Section G), attends sessions.
- [ ] **Tutor** — creates a profile, applies to student posts or gets found, runs personal or batch tutoring, builds/authors exams (subject to AI content screening — Section C), teaches live sessions through the platform, gets paid (platform-mediated, minus the platform cut — Section D), can also use AI/Exam standalone via the subscription without matching.
- [ ] **Staff** — reviews verification submissions (info + uploaded documents) and pending materials, approves/rejects both; also handles dispute moderation and reconciling payment evidence (Section D/G, workflow TBD). One combined role for v1.
- [ ] **Owner** — superadmin, internal only, not a public-facing role. Can do everything Staff can plus manage Staff accounts and platform-wide settings (e.g. the platform-cut percentage, the featured-banner slot, subscription/initiation-payment pricing once set).

---

## A. Auth & Verification

**What it does:** every account starts unverified; verification is required before any core feature actually works, regardless of whether that feature is free or paid.

**Registration flow:**
1. User picks a role: Student or Tutor.
2. Basic account form: name, email, password, university (optional — a searchable dropdown of known universities, plus an explicit "Not affiliated with a university" option).
3. Account is created, status `unverified`. **A platform-assigned unique account ID is generated at this step** (e.g. a short numeric ID like Caretutors' "Guardian/Student ID: 438994") — distinct from the verification identifier below. This is the reliable identifier for support/help lookups: a phone number is 11 digits, a person can have several, and might not remember which one is on file; names collide across users. Asking "what's your ID" resolves that ambiguity. Displayed on the profile/dashboard (Section L) and used by Staff whenever a user needs to be identified — the verification queue, materials moderation, payment-evidence review, disputes.

**Verification flow:**
1. From account settings, or automatically when an unverified user hits a gated feature (see below), the user opens the verification form.
2. Form fields, role-specific:
   - Student: full name (must match ID), university/institution (optional if independent), student ID or admission-proof file upload.
   - Tutor: full name, subjects/qualifications, degree/certification file upload.
3. Submit → status becomes `pending`. User sees a confirmation screen ("Submitted — a moderator will review this shortly").
4. Staff sees the submission in a **verification queue**: a list, one row per pending applicant, showing name, role, submission date, and `[View Documents]` `[Approve]` `[Reject]` actions. Rejecting requires a short reason (free text), shown back to the applicant so they know what to fix before resubmitting.
5. Approve → status becomes `verified`, user gets an in-app notification (see Section J). Reject → status stays `unverified`, user gets the reason and can resubmit.

**Duplicate-identity prevention (planned, confirmed required — exact field not yet chosen, not being built yet):** verification will require the user to provide a unique identifier (candidates not yet decided between — e.g. national ID, student ID number) that gets checked against every existing user's stored identifier at submission time. A match blocks that verification/account outright — this is how the platform stops one person registering multiple accounts or using someone else's identity to verify. Owner's explicit direction: don't implement this until the identifier type is chosen, but it's a confirmed requirement, not optional — log it now so it isn't designed around later as an afterthought. **Not the same thing as the platform-assigned account ID above** — that one is auto-generated for every account at signup for support/display purposes; this one is user-provided, only collected at verification, and exists purely to catch duplicate/fraudulent accounts.

**Unverified-account gating:**
- Nav/dashboard shows the entries relevant to the user's role (Student: Notes, Practice, Find a Tutor; Tutor: Notes, Practice, Find Students / My Coaching) regardless of verification status — the features are visible, not hidden.
- Clicking into any of them while unverified opens a blocking modal:
  - Never applied: "Please verify your account to continue." + `[Start Verification]` button → opens the verification form.
  - Already applied, pending: "Your verification is under review. Please wait for a moderator." (informational only, closable, no action button).
- Once verified, the modal never appears again for that user — features behave normally (subject to the free/paid gating in Section G, which is separate from verification gating).

**University tagging:** optional field on the profile, editable later; feeds the ranking logic in Section B and the (mostly deferred) personalization layer in Section E.

---

## B. Course Material Library

**What it does:** any verified user (student or tutor) can submit study material, tagged with enough metadata to make it useful in cross-university search. Nothing goes live until Staff approves it — no exceptions, regardless of content type.

**Upload flow:**
1. Verified user clicks `[Upload Material]`.
2. Form: Title, Subject/Course, Topic/Tags, Description, University (optional — same searchable-dropdown-or-"independent" pattern as registration), File (PDF/slides/doc).
3. Submit → status `pending review`. **Not visible in search, not published, not usable by anyone but the uploader yet.** Uploader sees a confirmation screen ("Submitted — a moderator will review this before it's published").
4. Staff sees it in a **materials moderation queue** (same pattern as the verification queue in Section A): one row per pending item, showing title, uploader, subject, a `[Preview]` action, and `[Approve]` `[Reject]`. This is where Staff also sets the free/paid flag (Section G/Decision #22) — one review pass covers both suitability and the pricing tier, not two separate steps.
5. Approve → material publishes, becomes searchable, uploader notified (Section J). Reject → stays unpublished, uploader gets a reason and can revise and resubmit.

**Why pre-publish, not after-the-fact:** letting anything go live immediately risks unsuitable or genuinely harmful content being visible before anyone's looked at it — the community rating system is a quality signal over time, not a safety gate, so it can't be the thing standing between an upload and the public. Every publish-facing upload in the platform follows this same pre-publish-review pattern, not just materials — see the cross-reference in Section C for the pre-existing-MCQ question bank, which draws from this same approved pool.

**Search & ranking flow:**
1. Search bar + filters (subject, university).
2. Results ranked: the searching user's own university first, then best-rated platform-wide. Materials with no university tag sit in the general pool, ranked purely by rating. **Only approved/published materials are searchable — pending and rejected items never appear.**
3. Each result card shows: title, subject, uploader (name + role), university tag or "Independent," average rating, a `[View/Download]` action.

**Rating flow:** after opening/downloading a material, the user can rate it 1-5 stars, once per material per user; the average updates on the card.

**Access — individually flagged, not blanket-free:** every published material carries a free/paid flag, **set by Staff/Owner at the same review step that approves it for publishing** (resolved — not the uploader's own choice, not a separate pass). Nothing is guaranteed free just because it's material rather than a formal exam — Staff/Owner marks each one, especially practice sheets/past-question-paper-style uploads (these double as source input for the AI exam-session feature in Section C, and as the pool the pre-existing-MCQ exam exception in Section C draws from).

---

## C. Practice Module

**What it does:** casual practice is free and open. The Exam module is paid, with exactly **one** free exception — everything else about Exam requires payment, no other carve-outs.

**Where exam/practice questions actually come from (content model, resolved):** Materials (Section B) are general files — notes, slides, past papers — not structured, gradable question data. Questions (MCQ or written, each with an answer key or model answer) are a separate content type, created one of two ways, not via Section B's upload form:
1. **Tutor manual authoring** — a question-builder UI (add/edit/remove questions, set correct answers for MCQ). Before a tutor can use a set, it goes through an **automated AI content check** (screens for vulgar/inappropriate content, covers both MCQ and written formats) instead of Staff's review queue — this has to be fast, not day(s)-later, since a tutor may want to open an exam for their students right away. AI-clearance is what unblocks that tutor's own use of it.
2. **AI generation** — from a topic and/or existing materials used as reference (grounds the questions in real content instead of generic filler), powering both the tutor's optional `[Generate with AI]` authoring assist (Type 1 below) and the AI-generated exam session feature (Type 2 below).

A tutor's own AI-cleared question is immediately usable for their own matched student(s) — private, already-paid context, no further gate needed. It only goes through Staff review + the free/paid flag (Decision #22, #24) if/when it's contributed to the **shared question bank** other users can draw from — that's a separate, later step from the tutor's own private use.

**Free plain practice flow:**
1. User picks a subject/topic and a mode: MCQ or free-form.
2. Practice screen presents questions one at a time (or as a list, TBD at design time), no timer, no fullscreen requirement.
3. Submit → MCQ gets immediate auto-graded feedback (correct/incorrect, explanation if available); free-form gets a self-review view (model answer if one exists, otherwise just lets the student compare their own work).
4. **Access: free, no verification-tier restriction beyond being verified at all (Section A).**

**The one free exception inside the Exam module — pre-existing MCQ, individually flagged:**
1. Free (verified, unpaid) user picks a topic.
2. They're shown the **already-existing MCQ-format questions for that topic that Staff/Owner has specifically flagged as free** — pulled from the **shared question bank** (tutor-authored or AI-generated content that's been contributed into the shared pool and been through Staff review; never a raw material file from Section B directly, never anything still pending review, never freshly generated on demand). Being pre-existing and MCQ-format is necessary but not sufficient — a question is only attemptable for free if it's individually flagged free (same flagging mechanism as Section B's materials, set at that same Staff review step). Anything not flagged free — including other pre-existing MCQ questions — stays paid-only.
3. They can attend/take the flagged-free set — submit answers, get graded immediately (correct answers are already known, since nothing is being generated on the fly).
4. **This is the only free-tier access to Exam.** Not AI-generated questions, not written/free-form questions, not a tutor-authored exam, and not every pre-existing MCQ question either — only the ones flagged free. (A standalone paid subscription for full Exam/AI access now also exists, independent of a tutor relationship — see Section G — but this pre-existing-MCQ path is still the only thing available at zero cost.)

**Paid exam-mode mechanics (shared by both paid exam types below):**
1. Pre-exam warning/instructions screen: explains the rules, explicitly states that fullscreen-exit and tab-switching are detected and logged as violations — and explicitly states this is a deterrent/log, not a guaranteed lockdown (per the anti-cheat honesty non-functional requirement below). `[I Understand — Start Exam]` button.
2. On start: browser is pushed into fullscreen (Fullscreen API); a visible countdown timer begins.
3. During the exam: exiting fullscreen or switching tabs/losing focus (Page Visibility API) logs a timestamped violation; the student sees a small toast ("Violation logged: you exited fullscreen") so it's not a hidden trap.
4. At time-up: the question view locks/hides automatically and the submission flow begins — no further edits possible.

**Exam/Quiz type 1 — Tutor-run exam:**
1. Tutor authors questions through a question-builder UI (add/edit/remove questions, set correct answers for MCQ), with an optional `[Generate with AI]` button that drafts a question set from a topic the tutor can then edit before publishing. Either way, the set passes the AI content check described above before it's usable — fast enough that a tutor can author and open an exam in one sitting.
2. Tutor schedules/opens the exam for their matched student(s) or coaching batch.
3. Students see it appear on their dashboard ("You have an exam: *<name>*, opens at *<time>*").
4. Student takes it during the exam-mode flow above.
5. Submission mode, set per session by the tutor: **online** (auto-submitted into the platform; tutor gets a grading view — MCQ auto-scored, free-form graded manually) or **offline** (tutor marks the session "collected in person," enters a grade manually later, platform just tracks the status).
6. **Access: gated behind an active paid tutoring relationship (personal or batch) — this exam only exists in that context.**

**Exam/Quiz type 2 — Open self-quiz (AI-generated exam session):**

This is a distinct feature from AI question-generation — generating a set of questions alone is *practice* (free, Section C above). What makes this its own paid feature is that the AI builds a **whole exam session**, not just questions: a timed, structured thing the student is redirected into and actually *takes* under exam conditions, the same as any other exam.

1. User gives the AI an instruction: a topic, and/or their own uploaded resources (practice sheets, past papers) as source material — e.g. "make a quiz from these practice sheets and this topic." **This upload is private, feeds only that user's own AI generation, and is never published or shown to anyone else — it does not go through Section B's moderation queue, since it's never public.**
2. The AI generates a complete exam session from that input: a mix of question types (MCQ and/or written/free-form, depending on the source material and topic), each MCQ carrying its correct answer, each written question carrying a model/reference answer.
3. User is redirected straight into that generated session — it runs through the exact same exam-mode mechanics as any other exam (Section C above): warning screen, fullscreen + timer on start, violation logging, lock at time-up.
4. **Grading and post-exam flow, split by question type:**
   - **MCQ:** graded immediately on submission — marks shown right away, since the AI supplied the answer key at generation time.
   - **Written/free-form:** not auto-graded (handwritten/free-text grading isn't reliably automatable yet). Once the exam timer ends:
     - The student is shown the AI-generated model answer for each written question, alongside their own submitted answer, so they can compare directly.
     - **Optional self-scoring:** for each question (or each rubric point within a question), a simple `Yes/No` — "Did you write this?" — checklist the student can fill in to get a self-reported estimated mark. This step is entirely optional; a student can just read the model answers to cross-check without scoring themselves at all.
   - **Deferred, not v1 — stated direction only:** a real tutor correlated to that topic reviewing the submitted question + answer script within a given window and providing an actual score, or (further out) the AI itself reviewing a scanned/handwritten answer script directly and providing a probable score with solutions for wrong answers, once that's technically reliable. Neither is being built now — self-evaluation (above) is the actual v1 mechanism.
5. **Retention choice:** at generation time, the student is asked whether their AI-generated session content should be **deleted immediately after the exam ends**, or **auto-deleted 6 hours after** (giving them a short window to revisit results/model answers before it's gone). This content is private to that student (never shared, never enters the shared question bank), so there's no reason to keep storing it indefinitely by default.
6. **Access: paid-only** — this feature fundamentally requires AI to generate the session, and AI is paid-only in every form (Section F). Reachable either through an active paid tutoring relationship, or through the standalone monthly subscription described in Section G (revises Decision #21 — a standalone path does exist after all, just not needed for the free pre-existing-MCQ exception above, which stays the zero-cost option).

---

## D. Tutor↔Student Marketplace

**What it does:** the hero feature. Covers discovery/matching (free) and the full paid tutoring experience (personal or coaching-batch), including the "one-stop solution" class-conducting suite.

**Tutor profile creation:** bio, subjects taught, qualifications (visible once verified), optional displayed rate, availability.

**Student discovery:** search/filter tutors by subject, university, rating, price range. Tutor profile page shows a `[Request Tutoring]` button (personal) and/or `[Join Coaching Batch]` if the tutor has an open batch listing.

**Students posting needs:** a form (subject, description, preferred schedule) that lists publicly for tutors to browse and apply to.

**Personal 1:1 match flow:**
1. Student requests a tutor, or a tutor applies to a student's posted need.
2. Other side accepts → match created.
3. Delivery mode chosen: online / offline / hybrid.
4. Salary and schedule discussed via the in-platform chat (Section K).
5. Once agreed, the match is marked active. **Being active alone doesn't unlock the paid bundle** — the initiation payment (see Payment model below) does. This is a change from earlier drafts, which had "active" as the trigger; the owner's current direction ties unlocking to actual payment instead.

**Coaching batch — online-only in v1:**
- **Tutor-initiated:**
  1. Tutor creates a listing: topic, optional capacity cap (e.g. 2-3), optional pre-set schedule/duration (or "decide later with students").
  2. Listing publishes to the marketplace (and to the homepage if marked Featured — see below).
  3. Students sign up individually via `[Join Batch]`.
  4. Tutor gets a notification on every signup, and a distinct notification when the cap is reached (Section J).
  5. Once the tutor is satisfied with headcount, they open a group discussion (batch chat) to finalize salary and schedule with everyone who signed up.
  6. Batch becomes active once finalized. As with personal matches, the paid bundle unlocks for a student once their share of the initiation payment is made (below), not just because the batch is active.
- **Student-initiated:**
  1. A student with an existing personal match (or just browsing) can trigger "Invite others to split this tutor" — generates a shareable invite or lets them search-and-invite other platform users.
  2. Other students join the same way as above.
  3. Converges into the same finalize-then-activate flow.

**Featured/live-class homepage banner (free, editorial):**
1. Staff/Owner can mark a coaching-batch listing as Featured.
2. It appears on the homepage as a banner: tutor name/photo, class topic, date/time, `[Sign Up & Pay]`.
3. Student clicks → goes through the sign-up + payment-status flow (Section G — workflow/status only, no real gateway in v1) → joins the batch.

**Boost (new, paid, self-serve — distinct from the free banner above):** any tutor can pay to promote their own coaching listing to more prominent placement on the homepage or other listing pages, on top of (not instead of) the free Staff-picked banner — the two coexist, one editorial and free, one self-serve and paid. See `03-research/budget-and-revenue-plan.md` for proposed pricing.
1. Tutor clicks `[Boost this listing]` from their coaching-batch listing.
2. Picks a boost tier/duration (pricing TBD, see budget-and-revenue-plan.md) and pays.
3. Listing gets elevated placement for that duration — exact placement logic (homepage slot, top-of-search, etc.) is a build-time design detail, not specced further here yet.
4. A boosted listing that draws a genuinely large audience is exactly the case where the YouTube-Live-as-primary-delivery variant (Section I) becomes relevant, instead of the default Jitsi-based interactive class.

**Attendance:** per session, attendance is recorded (tutor-marked, or automatically inferred from join/leave events in the video call — implementation detail for later); visible to both sides, feeds the salary/session accounting.

**In-platform chat & contact sharing:** see Section K.

**The paid "one-stop" online session flow:**
1. Tutor clicks `[Start Class]` from their dashboard for a scheduled session.
2. A short pre-class form appears: **Lecture No. / Topic Name** (free text) — this is the only manual input the tutor provides.
3. The platform auto-fills the current date/time and combines it with the tutor's name and the entered topic into a standard naming pattern: `"<Tutor Name> — <Lecture No./Topic> — <YYYY-MM-DD>"`.
4. Before the room opens, the platform calls the YouTube Data API to create a live broadcast + bound stream using that exact name as the video title, with **privacy set to Unlisted at creation** (see Section I).
5. The embedded Jitsi room opens for the tutor; enrolled student(s) see a `[Join Class]` button light up live on their dashboard.
6. Jitsi's built-in whiteboard (Excalidraw-based) is available during the session.
7. The session streams to that pre-created YouTube broadcast automatically (Jitsi's live-stream-to-YouTube feature, fed the stream key from step 4 — no manual key entry by the tutor).
8. When the tutor ends the session, the platform calls the YouTube API to transition the broadcast to "complete," finalizing it into a normal archived video at the same unlisted link, same title.
9. As soon as that finishes, the platform automatically notifies every enrolled student (in-app notification + posted into the batch/session chat) with the YouTube video link and the whiteboard's exported content/link. No manual sharing step for the tutor.
10. The video and whiteboard links also get attached to that session's record in the student's/tutor's session history, so they're findable later, not just a one-time message.
11. **Nobody is forced onto this.** A matched pair can use Google Meet or anything else instead if they'd rather — the suite above is the value-add that's supposed to make them not want to.

**Payment model (owner direction, some of this still provisional — marked below):**
- **Custodial, not peer-to-peer:** the platform receives the payment from the student first, deducts the platform's cut, then disburses the remainder to the tutor. This is a real change from earlier drafts, which had the platform only tracking a peer-to-peer payment's status — it's now a money-handling middleman, not just a status tracker.
- **Cadence — PROVISIONAL, owner is still working this out:** current direction is an initiation payment to activate the match/batch (unlocks the paid bundle — see above), then ongoing payments on a monthly basis after that. Not finalized; treat as the current lean, not locked scope, until the owner confirms it.
- **Confirmation, evidence-based:** a payment gets marked paid with evidence attached (e.g. a screenshot of a bKash transaction), not just a bare status flip. The exact review/confirmation workflow (who checks the evidence, what happens on a dispute) is explicitly **not designed yet** — owner's own words: "will think about that later." Don't build a specific workflow here until that's given.
- **v1 reality check:** actually receiving and disbursing real money needs a real payment gateway/merchant integration, which stays deferred (Decision #8 and others). My read is that this custodial/evidence model describes the **target** flow — for v1 demo phase, it likely means Staff manually reviews submitted payment evidence and the actual money movement (sending the tutor their cut) happens outside the platform for now, with the platform just tracking status + evidence. Flagging this reconciliation rather than assuming it silently — correct me if v1 should attempt more automation than that.

**Access:** discovery/matching/posting is free once verified. Everything past the initiation payment (above) — exams, AI, the class suite — is the paid tier. A standalone monthly subscription for Exam + AI access, without any tutor match at all, also exists now (Section G) — this marketplace's paid tier is one way in, not the only one.

---

## E. University Personalization Layer

- [ ] University tagging on users and materials (powers ranking in Section B).
- Deferred to a later phase (not v1): full personalized portal, routine/schedule creation, academic advising, closed-credit vs. open-credit-aware logic.

---

## F. AI Assistant

**What it does:** paid-only, in every form. No free-tier access whatsoever.

**Chat/assistant surface:** a chat UI available to paid students/tutors, can:
1. Answer questions against the platform's own material/tutor data (retrieval, not open-ended web knowledge).
2. Recommend materials or tutors based on what's asked ("here's a list of tutors matching your preferences").
3. Generate quiz/exam content from a topic and/or existing materials (feeds free plain practice, tutor exam-authoring, and the AI-generated exam session feature — all in Section C).
4. Screen tutor-authored questions for vulgar/inappropriate content (Section C's content model) — fast, automated, unblocks a tutor's own use immediately.
5. Offer personalized prep/routine suggestions, university-aware where applicable.

**Build sequencing:** a single internal `ai_service` module gets built and wired into the app now, **stubbed/mocked** — every other part of the app calls through this module, never a provider SDK directly. Typed functions: `recommend()`, `generate_content()` (covers both practice-question and full-exam-session generation — renamed from `generate_quiz()`, which undersold what it actually does), `moderate_content()` (the tutor-question content check), `chat()`. The real backend (Groq, free tier — pending owner go-ahead) gets wired in during the **last build phase**, so that swap touches one file, not a refactor.

**Hard rule:** verification documents and other PII are never passed to any AI/LLM call, regardless of provider.

**Access:** paid-only, full stop (corrected — earlier drafts had this as a free acquisition feature, that was wrong). Reachable either through an active paid tutoring relationship, or through the standalone monthly subscription (Section G) for users who want AI + Exam without any tutor match. A further, separate, higher paid AI tier ("pay more, get more from AI") is real but not specced yet — direction only.

Deferred to a later phase: deep in-app navigation ("open the relevant window" based on a query).

---

## G. Monetization

**Free tier (acquisition only, deliberately thin):** sign-up, matching/marketplace discovery (search, post needs, apply, get matched), materials/notes flagged free by Staff/Owner (Section B), plain practice — MCQ and free-form only (Section C), and inside Exam specifically, only the pre-existing MCQ questions flagged free (Section C). Nothing else is free.

**Two paid paths, not one (revises Decision #21 — a standalone path does exist after all):**
1. **Via an active paid tutoring relationship (Section D):** the full bundle — Exam (Section C), AI (Section F), and the class-conducting suite (video, attendance, whiteboard, recording — Section D). Unlocked by the initiation payment, not just an active match (see Section D).
2. **Standalone monthly subscription, no tutor required:** for a student or tutor who isn't interested in matching at all, they can pay monthly directly for Exam (Section C's AI-generated exam sessions specifically — not the tutor-run exam type, which inherently needs an actual tutor) and AI (Section F) on their own.

**Payment model — see Section D for the full detail, summarized here:** the platform is a custodial middleman, not a pure status-tracker — it receives payment, deducts its cut, disburses the rest to the tutor. Cadence (an initiation payment, then monthly after) is the owner's current direction but **explicitly provisional, not finalized**. Confirmation is evidence-based (e.g. a payment screenshot), with the exact review workflow **not designed yet** — owner's own words: "will think about that later," so nothing beyond "evidence gets attached" should be treated as decided. For v1, actually moving money still needs a real payment gateway (deferred, below) — my working assumption is Staff manually reconciles evidence and disbursement happens outside the platform for now; flagged for confirmation rather than assumed silently.

**Budget reality:** the $0-budget constraint is specific to **this demo/development phase**, not a permanent limit — it shapes what gets built and which tools get chosen right now, but the architecture shouldn't assume there's never going to be money for infrastructure (e.g. self-hosted recording, a real payment gateway) once the product has traction. Don't over-invest in workarounds that would need to be ripped out the moment there's a real budget.

Deferred: real payment gateway integration (bKash/Nagad/SSLCommerz vs. international); the exact evidence-review/disbursement workflow; the deeper paid AI tier (Section F); the exact price of the standalone subscription and the initiation-payment amount; a future partnerships/deals revenue stream (third-party discount offers surfaced on the dashboard, Section L) — undecided, not part of the current revenue model, just noted so the idea isn't lost if partnerships materialize later.

---

## H. Trust & Safety

- [ ] Verification for both students and tutors — see Section A in full. In v1 (moved up from the original brief, which had this as future-only).
- [ ] Pre-publish content moderation for materials — see Section B in full. Nothing uploaded goes live before Staff approves it; this is a gate, not after-the-fact cleanup.
- [ ] Automated AI content screening for tutor-authored exam questions — see Section C's content model. Faster than the Staff queue, specifically so a tutor isn't blocked from opening an exam right away.
- Deferred: anything beyond the info+document verification flow (e.g. deeper identity checks, university email-domain verification); extending AI-assisted screening to materials (Section B) too, ahead of the Staff review queue — materials stay Staff-only for now.

---

## I. CGFix YouTube Channel — Public Resources & Private Class Recordings

**What it does:** one CGFix-owned YouTube channel serves two distinct purposes, kept clearly separated.

**1. Public "Resources" playlist:**
- A curated, genuinely public YouTube playlist of openly shareable educational content (platform intro, sample lessons, general tutorials).
- Surfaced inside the app — a "Resources"/"Learn" section links to or embeds this playlist.
- This is marketing/acquisition content, not paid-tier material — deliberately public.

**2. Private per-class recordings (the recording solution for Section D):**
- Every paid live class automatically becomes an **unlisted** YouTube video via the flow described in Section D's "one-stop session flow" — created via the YouTube Data API with the correct title and `privacyStatus: unlisted` *before* the class starts, streamed into via Jitsi's native YouTube live-streaming, finalized via API when the tutor ends the session.
- Unlisted means: viewable by anyone with the direct link, but not searchable, not listed on the channel publicly, not discoverable by general users. This is deliberate — a public recording would be a loss for the tutor, since it'd make their paid content freely available.
- These recordings are **never** added to the public Resources playlist — the two content types never mix.
- The link is delivered automatically to enrolled students only (Section D, step 9) and stays attached to that session's record for later access.

**Two live-delivery modes — clarified, not previously disambiguated:**
- **Default (the normal case):** Jitsi is the actual classroom — two-way audio/video, the "students can talk" experience, functionally the same as Google Meet. It simultaneously streams into the YouTube broadcast above purely for recording/archival — nobody watches the class *through* YouTube live in this mode, they're in the Jitsi room.
- **Large-audience variant (for genuinely big audiences — e.g. a boosted or featured class, Section D):** Jitsi's public instance has a practical ceiling around ~35 concurrent participants (per the original research behind Decision #7). Past that, YouTube Live itself becomes the delivery mechanism — a one-way broadcast, viewers use YouTube's chat/comments instead of live audio/video. This trades away two-way talking for reach, so it's reserved for cases where the audience is too large for Jitsi to handle, not a general substitute for the default mode — the reason to use CGFix over just going to Google Meet is the two-way default experience, so that stays the norm.

**One-time setup requirement (owner action, not per-class):** YouTube only enables live-streaming on a channel 24 hours after it's first requested, and requires a verified channel — this needs to be turned on for the CGFix channel at least a day before the first real class, not discovered as a blocker on launch day.

---

## J. Notifications

In-app notification center (bell icon or equivalent), covering every trigger below:
- Verification approved / rejected (with reason).
- Tutor applied to a student's posted need; student's request accepted by a tutor (personal 1:1 match flow, Section D) — the other side needs to know something happened, same as the batch-signup notification below.
- New signup to a tutor's coaching batch; batch capacity reached.
- Exam results available (tutor-run, once graded; open self-quiz, immediately).
- Class starting soon (reminder, both tutor and enrolled students).
- Class recording + whiteboard link ready (Section D/I) — this is the automatic post-class delivery, not just a generic notification.
- New chat message (Section K), if the user isn't actively viewing that chat.

---

## K. Chat / Communication

- In-platform chat tied to a match context: 1:1 for personal tutoring, group for coaching batches.
- Text-based; used for negotiating schedule/salary and general back-and-forth, and for the batch-formation discussion in Section D.
- **Optional direct-contact sharing:** either party can choose to post their own contact info (e.g. phone number) into the chat if they want to move off-platform for that — never forced, never auto-shared, just an ordinary thing either side can choose to type.
- **Access: free.** Chat has to be available before a match is paid, not after — salary/schedule negotiation (Section D) happens over chat *before* any payment exists, so gating it behind the paid tier would break the matching flow it's part of.

---

## L. Dashboard / Post-Login Landing

**What it does:** the first thing a verified user sees after sign-up or login — a synthesis of the already-specified features into one coherent home screen, not new scope of its own. Split by role and by paid-vs-free state, since the paid bundle (Section G) changes what's actually usable, not just what's visible.

**Shared by every verified user, regardless of role:**
- Notifications bell (Section J), unread count visible immediately.
- The featured live-class homepage banner (Section D), if one's currently live — Staff/Owner-picked, shown to everyone.
- Any Boosted listings in rotation (Section D) — same homepage/listing placement, paid.
- A link to the public Resources playlist (Section I).
- Profile/settings, showing the platform-assigned account ID (Section A) — resolved from the design references (Decision #34's open item): a visible ID, not name or phone, is what support lookups actually use.
- **The dashboard's content differs based on paid status, not just verification** — being verified only clears the "please verify" wall (Section A); it doesn't unlock the paid bundle by itself (Section G).

**Student:**
- Nav: Notes (materials), Practice, Find a Tutor, My Tutor(s)/Coaching (if matched), Exam, AI Assistant, Chat.
- **No active paid relationship or subscription yet:** dashboard leads with the two ways in — `[Find a Tutor]` (marketplace) and `[Subscribe]` (the standalone AI+Exam path, Section G) — plus what's already free: materials search, plain practice, and the one free pre-existing-MCQ exam exception (Section C).
- **In an active paid relationship or subscribed:** upcoming classes with join links, recent session recordings + whiteboard links (auto-delivered per Section D), exam results/pending exams, attendance history.

**Tutor:**
- Nav: Notes, Practice, Find Students/My Coaching, My Students, Exam authoring, AI Assistant, Chat, Boost.
- Upcoming scheduled classes with a prominent `[Start Class]` button (the one-stop session flow, Section D).
- Coaching batch management: pending signups to review, notification when a batch's cap fills, batch chat.
- Payment/earnings view: paid/unpaid status per relationship, platform cut visible, total earned (Section D/G).
- `[Create Exam]` shortcut (manual or AI-assisted authoring, Section C), and a `[Boost this listing]` entry point (Section D).
- Any of their own submitted materials/questions still pending Staff or AI-check review show a status indicator (Section B/C).

**Deferred, undecided — may or may not ship (not committed scope, just captured so the ideas aren't lost):**
- A localized daily-utility widget on the dashboard (e.g. prayer times + Bangla calendar, seen in a Caretutors reference screenshot) — cultural/local-relevance touch, no functional tie to any core feature.
- A partner-deals/discount carousel on the dashboard (also from the Caretutors reference) — relevant if CGFix later signs partnerships or deals with third parties; connects to Section G's monetization surface but isn't part of the current revenue model. Also noted there.

---

## Non-Functional Requirements

- **Anti-cheat honesty**: exam-mode's Fullscreen/Visibility-API detection is a deterrent and violation log, not a guaranteed lockdown — a second device or off-browser tooling can't be seen by the platform. This limitation is disclosed on the exam warning screen, not hidden from tutors/students.
- **Data privacy**: verification documents and other PII are never sent to any third-party AI/LLM provider, regardless of which one is wired in.
- **Verification document security**: uploaded ID/admission-proof and degree/certification files (Section A) are sensitive PII — access-restricted to the uploader and Staff/Owner reviewing that specific submission, never publicly servable by a guessable URL.
- **Session/token correctness**: every authenticated session is a unique, correctly-scoped token bound to exactly one user — no cross-user session bleed. This is what makes per-user UI (e.g. "Welcome back, *<name>*") always reflect the actual logged-in user, not a caching/session bug showing someone else's identity. Standard practice, stated explicitly here because it's a correctness requirement, not just an implementation detail to assume gets handled.
- **Feature discoverability**: every feature in Sections A–L needs a real, visible entry point somewhere a user would actually find it (the dashboard in Section L, nav, or a direct in-context prompt) — nothing ships functional but buried or undiscoverable. The concrete visual treatment of that is a Phase 2 branding/mockup concern, not decided here — this just states the principle so it isn't lost by the time real UI gets built.
- **Class recording privacy**: per-class recordings are Unlisted on YouTube (link-only access), never added to any public playlist, and the correct title/privacy must be set at broadcast-creation time, not patched in after the fact.
- **Budget (demo phase, not permanent)**: $0 for now. Every external dependency (video, AI, hosting, DB, YouTube API) needs a genuinely free tier sufficient for demo-scale traffic today — but the architecture should stay open to paid infrastructure (e.g. self-hosted recording, a real payment gateway) once there's real budget, not lock in workarounds that would need ripping out later.
- **Hosting constraints (demo phase)**: Vercel Hobby — ~10s default function duration, no persistent background workers/Docker, non-commercial-use terms. Anything long-running (e.g. AI generation, the YouTube broadcast lifecycle calls) needs to fit that window or run async/queued.
- **Database (demo phase)**: MongoDB Atlas free M0 (512MB) — fine for demo-scale document data (materials, profiles, questions); revisit once real usage volume exists.
- **YouTube API quota awareness**: free tier is 10,000 units/day; broadcast-lifecycle calls (create, bind, transition, update) are cheap (single-digit to low-hundreds of units each) — comfortably within demo-scale class volume, but worth monitoring once class volume grows.
- **Browser support**: exam-mode features (Fullscreen API, Page Visibility API) need evergreen browsers (current Chrome/Firefox/Edge/Safari) — no legacy-browser support target for v1.
- **Free-tier acquisition features must stay genuinely free**: no dark-pattern paywalling of sign-up, matching, materials, or plain practice once shipped. Conversely, exams, AI, and the class suite must never leak into the free tier either — the free tier is deliberately thin, not a trial.
