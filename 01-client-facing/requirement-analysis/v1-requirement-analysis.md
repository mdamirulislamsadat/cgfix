# CGFix — Requirement Analysis v1
Date: 2026-09-22
Status: DRAFT — awaiting owner review. Nothing below is built yet.

---

## 1. Goals

CGFix gives university students and tutors a shared home for:
1. Finding course materials across institutions, not just their own.
2. Practicing (MCQ, free-form, timed exam-style) at their own pace.
3. Finding and being matched with each other for paid tutoring.
4. Getting AI help woven through all of the above.

The wedge is the tutor↔student marketplace — most other features earn their keep by supporting an active tutoring relationship, not by standing alone.

---

## 2. User roles (proposed)

- **Student** — browses/searches materials, practices, finds/requests tutors, attends sessions, pays.
- **Tutor** — creates a profile, applies to student requests or gets found, runs sessions, builds/grades practice content, gets paid.
- **Platform admin (you)** — not a public-facing role, but the app needs at least a bare internal view for moderation (bad materials, disputes) from day one, even if it's just a protected route, not a full dashboard, in v1.

No "university admin" role in v1 — Section 6D's personalization layer is data-driven (tag content/users by university), not a role with its own permissions, for now.

---

## 3. Quick research

### 3a. Browser exam anti-cheat — what's actually achievable
Confirms what the earlier plan already assumed, with current detail: Fullscreen API + Page Visibility API + focus/blur events reliably detect and log tab-switches, window-minimizing, and fullscreen exit — that part is solid and cheap to build. What they **cannot** see: a second device, or in 2026 specifically, invisible AI overlays (e.g. Cluely-style tools that hide from screen capture) and on-device/local LLMs (Ollama, llama.cpp) that produce zero network traffic to detect. Lockdown browser products marketed for this have the identical blind spot — they control the one window, not the device. **Implication for v1:** build the detect-and-log layer (cheap, honest, deters casual cheating), be explicit in the UI that it's a deterrent and integrity log, not a guarantee, and don't promise tutors more than that. Webcam proctoring stays a v2+ option, not v1.

### 3b. FastAPI vs Flask
2026 data backs the framework doc's lean: FastAPI benchmarks 6-8x Flask's raw throughput, and more relevantly, it's ASGI/native-async by design, where Flask's async support is a bolt-on. That matters directly for two CGFix features: the exam timer (needs to hold many concurrent timed sessions cleanly) and the AI assistant backend (I/O-bound calls to an LLM provider — async avoids blocking workers on every chat request). Adoption-wise FastAPI passed Flask in GitHub stars in Dec 2025 and is now the default choice for new API-first Python services. **Recommendation: FastAPI**, fairly confidently — bringing this from "open question" to "proposed default, confirm or override" (see Section 6 below).

Sources: [Lockdown browser limitations](https://testlify.com/lockdown-browser/), [Preventing AI cheating 2026](https://aiseptor.com/blog/prevent-ai-cheating-online-assessments), [FastAPI vs Flask 2026 benchmarks](https://pynions.com/fastapi-vs-flask), [FastAPI vs Flask senior guide](https://uvik.net/blog/fastapi-vs-flask/)

---

## 4. Proposed MVP (v1) scope vs. later phases

Using the project feature list as raw input. Nothing here is cut permanently — it's a sequencing proposal.

### A. Course Material Library — MOSTLY IN v1
- IN: upload/browse materials by course, cross-university search, own-university-first ranking, star/community rating.
- DEFER: any recommendation/ranking beyond "own-uni first, then rating" (e.g. personalized relevance) — that's the AI assistant's job later, not v1 search logic.

### B. Practice Module — IN v1, exam-mode scoped down
- IN: MCQ practice, free-form/self-graded practice, exam-mode with timer-on-open, warning screen, Fullscreen+Visibility-API violation logging, lock-on-timeout, online submission.
- IN but simplified: offline submission mode (tutor marks a session "collected in person," platform doesn't need to model the physical paper at all — just a status flag).
- DEFER: webcam proctoring (per research above — real v2+ feature once there's demand to justify the cost/complexity).

### C. Tutor↔Student Marketplace — IN v1, this is the spine
- IN: tutor profiles, student search/discovery, students posting needs + tutors applying, filtering, matching, session-by-session attendance.
- IN but simplified: payments — build the workflow (agreed amount, session logged, "paid/unpaid" status) but **defer real payment gateway integration** until Section 8's gateway question is answered (bKash/Nagad/SSLCommerz vs. international — needs its own research pass, not guessed here). Platform's cut can be a stored percentage from day one even before real money moves.
- DEFER (explicitly, per brief): identity verification for either role.
- OPEN (needs owner decision, see Section 6 below): exact gating of practice/exam features behind an active tutor match.

### D. University Personalization Layer — MOSTLY DEFERRED
- IN: tag users and materials by university (powers "own-university first" in A).
- DEFER: routine/schedule creation, academic advising, closed-credit vs. open-credit-aware logic. This is a meaningfully sized feature on its own and isn't load-bearing for the marketplace — better as a v2 push once there's a real user base to design it for.

### E. AI Assistant — SCOPED DOWN for v1, not cut
- IN: a chat surface that can answer questions against material/tutor data and recommend materials/tutors from it (retrieval over what's already in the DB).
- DEFER: "open the relevant in-app window based on query" (deep-linking/navigation control) and "help tutors build exams/question sets" (generation, not retrieval) — both are real features but are v2 lifts once the core data model (materials, questions, tutors) actually exists to build on.

### F. Monetization — DEFERRED (per brief, explicitly not v1)

### G. Trust & Safety / Verification — DEFERRED (per brief, explicitly not v1)

---

## 5. What this means the v1 build order roughly looks like
1. Auth + Student/Tutor profiles + university tagging.
2. Material library (upload, cross-uni search, rating).
3. Practice module (MCQ, free-form, exam-mode with logging-only anti-cheat).
4. Marketplace (profiles, search, matching, attendance, payment-status tracking without a live gateway).
5. AI assistant (retrieval-only: recommend materials/tutors, answer questions).

(This is a sequencing proposal for discussion in Phase 1, not a sprint plan — no dates attached yet.)

---

## 6. Open questions for the owner

1. **Framework:** proposing **FastAPI** as the default (see Section 3b) — confirm, or say no and I'll use Flask/Django instead.
2. **Frontend:** separate React/JS SPA calling the FastAPI backend, vs. server-rendered templates (FastAPI+Jinja)? Leaning SPA given the exam-timer UI needs real interactivity (Fullscreen API, live countdown, violation events) — but this is genuinely your call, not a default I'd assume.
3. **Exam-mode gating:** which of Practice/Exam-mode requires an active matched tutor vs. is open to any registered user? The brief hints at gating but doesn't nail down where the line is.
4. **Payment gateway:** confirm bKash/Nagad/SSLCommerz as the direction before I do the real integration research pass.
5. **AI assistant backend:** which provider/model, once we have a rough usage-volume estimate to cost against.
6. **Verification direction (not built now, just so later work isn't wasted):** even a one-line steer — e.g. "university email domain check for both roles eventually" — helps avoid designing the user model in a way that's awkward to retrofit.
7. Anything in Section 4's MVP cut list above that you'd actually pull forward into v1, or push further out?

---

**Not proceeding to design or code until you've reviewed this.**
