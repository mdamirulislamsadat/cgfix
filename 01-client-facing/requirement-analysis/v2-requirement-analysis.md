# CGFix — Requirement Analysis v2
Date: 2026-09-22
Status: DRAFT — awaiting owner review. Supersedes v1's scope where noted below; v1 stays as-is for history.
Changed from v1 based on owner feedback on: roles/verification, online classes, materials upload, exam/quiz split, payments, AI backend, frontend.

---

## 1. Resolved from v1's open questions

- **Framework: FastAPI.** Confirmed. Closes v1 open question #1.
- **Frontend: separate React SPA (Vite) calling the FastAPI backend.** Decided — owner delegated this call. Reasoning: the exam timer, Fullscreen/Visibility API hooks, the embedded Jitsi video call, and live quiz interactions all need real client-side state and event handling that's awkward to bolt onto server-rendered templates. A clean API/SPA split also means a future mobile app is just another API consumer, not a rewrite.
- **Payments:** confirmed as v1 proposed — build the workflow (agreed amount, session logged, paid/unpaid status, platform-cut as a config percentage) but no real gateway integration in v1. Owner flagged the monetization model itself may change, so nothing here should hardcode assumptions about *how* CGFix eventually charges.
- **AI backend (demo phase, $0 budget): proposing Groq's free tier (Llama 3.3 70B or newer available Llama model).** ~30 requests/min, ~14,400 requests/day, ~500K tokens/day, no card required — comfortably covers quiz generation, the chat assistant, and recommendations at demo scale, and it's fast enough for a chat-like feel. Gemini Flash was the alternative but its free tier's terms allow Google to use submitted content to improve their product — a bad fit for a platform that will eventually handle real student data. **Hard rule regardless of provider: verification documents and other PII never get sent to an LLM call** — AI features stay scoped to materials/recommendations/quiz content, not identity data. This is a real architecture decision, flagging for your explicit go-ahead rather than just building it in.

---

## 2. Roles — expanded

v1 had Student / Tutor / Owner(internal). Verification requires a fourth:

- **Student** — as before, plus: submits verification info + documents.
- **Tutor** — as before, plus: submits verification info + documents.
- **Staff** (new) — reviews verification submissions (info + uploaded files) and marks accounts verified/rejected. Same role can double as material-moderation/dispute-handling per v1's "admin" note — one role covering both for v1, split into separate roles later only if volume demands it.
- **Owner** — you, superadmin, not a public-facing role.

**Verification flow (proposed):** registration → role-specific form (info fields + file upload, e.g. student ID/admission proof, tutor degree/certification) → queued for Staff review → approved/rejected → account gets a `verified` flag.

**Open question:** what exactly should an *unverified* account be allowed to do in the meantime — browse and practice freely but not be bookable as a tutor / not have materials show in main search until verified? Brief didn't say; my instinct is "verification gates trust-facing actions (being found/booked as a tutor, materials appearing in public search), not basic platform use (browsing, practicing)" — but this is your call, confirm or correct.

---

## 3. Marketplace — coaching model added

v1 assumed 1:1 tutor↔student matches only. Now two shapes:

- **Personal tutoring** — 1:1 match, as in v1: student requests or is matched with one tutor.
- **Coaching batch** — a tutor opens a group offering (one tutor, many students), like a mini coaching center. Same underlying attendance/session machinery as personal tutoring, just with a capacity >1.

Both shapes carry a **delivery mode** per session or per offering: **online, offline, or hybrid** — tutor and student(s) pick whichever is convenient, not a platform-wide setting.

- **Offline** sessions: no platform involvement beyond scheduling/attendance logging, same as v1.
- **Online** sessions: embedded video via **Jitsi Meet iframe** (see Section 1) — platform generates a room per session, no custom video infrastructure to build or pay for.

---

## 4. Materials upload — structured form, open to all users

v1 assumed materials were mostly university-affiliated. Now: **any registered user (student or tutor) can upload**, through a form that captures proper metadata rather than a bare file drop — title, subject/course, topic/tags, description, uploader, and **university (optional/nullable)**. A student or tutor can upload something that isn't tied to any university (their own notes, a practice sheet they made) — it stays fully searchable and ratable, it just doesn't get the "own-university first" ranking boost, and sits in the general cross-platform pool ranked by rating like v1 already proposed for non-home-university results.

---

## 5. Practice module — gating clarified, exam/quiz split in two

**Practice (MCQ + free-form): open to any registered user, no gating, no tutor required.** This resolves v1's open question #3 for practice specifically.

**Exam/Quiz splits into two distinct types**, both using the timer/warning-screen/lock-on-timeout machinery from v1, but different in who controls them and who can take them:

1. **Tutor-run exam** — the tutor authors the questions (optionally AI-assisted generation off a topic/syllabus) and runs the exam/quiz for their own student(s) through the platform, with full grading control. This is inherently gated: it only exists in the context of an active tutor relationship (personal or batch), since there's no other reason for it to exist. Full anti-cheat logging (Fullscreen + Visibility API, per v1's research) applies here since it's higher-stakes.
2. **Open/self quiz** — no tutor involved. Questions come from one of: AI-generated MCQs off a chosen topic, a pool of previously shared tutor/student material, or an existing practice sheet auto-converted into quiz format. Open to any registered user, auto-graded, no gating. Anti-cheat logging is optional/lighter here since there's no tutor on the other end grading it — it's self-practice with exam-style pressure, not an assessment anyone relies on.

This resolves v1's open question #3 in full: **practice and open/self quizzes are ungated; tutor-run exams are inherently gated by having an active tutor relationship.**

---

## 6. What's unchanged from v1

Course material cross-university search + rating (Section 4A), university personalization layer scoped down to tagging only (Section 4D), AI assistant scoped to retrieval + generation (recommend materials/tutors, generate quiz content) with deep in-app navigation still deferred (Section 4E), monetization and trust/safety-beyond-verification still explicitly future (Sections F/G in the original brief).

---

## 7. Remaining open questions

1. Unverified-account permissions (Section 2 above) — confirm or correct the proposed default.
2. Staff role: one combined role for verification + moderation in v1, or split now? (Proposing combined.)
3. Coaching-batch capacity — any cap in mind, or fully tutor-defined?
4. AI backend (Groq, Section 1) and the Jitsi embed (Section 3) are real architecture calls — need your explicit go-ahead before they get designed in.

---

**Not proceeding to design or code until you've reviewed this.**
