# CGFix — Requirement Analysis v4
Date: 2026-09-22
Status: DRAFT — awaiting owner review. Corrects a significant error in v3's monetization model. v1-v3 stay as-is for history; FEATURES.md is being updated to match this directly since it's the actual scope contract.

---

## 1. Correction: the free/paid line was wrong in v3

v3 had almost everything free (materials, practice, exam/quiz, AI) and charged only on the tutor-salary payment. That's not what the owner described. Correct model:

**Free (acquisition-only, deliberately thin):**
- Sign-up (student or tutor)
- Matching / marketplace discovery (search, post needs, apply, get matched)
- Materials/notes (browse, upload, search, rate)
- Practice — plain MCQ and free-form only, no timer, no exam-mode mechanics

**Paid only — nothing below is free in any form:**
- **Exams, both types** — this reverses v2/v3 Decision #6, which had the "open self-quiz" as ungated. It is not. Any exam-mode mechanics (timer, warning screen, anti-cheat logging, lock-on-timeout) sit behind payment, whether it's a tutor-run exam or a self-quiz.
- **AI assistant, entirely.** Not scoped-down-and-free as v3 had it — fully paid-gated. Free users don't get AI in any form. A further, separate AI-specific paid tier ("pay more, get more from AI") is real but explicitly deferred — direction only, not specced now.
- **The full class-conducting suite** — video sessions, attendance tracking, in-platform recording, and the shared whiteboard — bundled into an active paid tutoring relationship (personal or coaching batch), charged as part of the monthly salary flow, not as a separate fee on top.

## 2. The actual monetization thesis (why this shape, not the v3 shape)

The free tier exists purely to get people in the door (sign-up, find each other, browse materials, casual practice) — it is not meant to make the product usable end-to-end for free. The real pitch is to tutors and students already committed to working together: **use CGFix instead of ad-hoc tools because it's a genuinely better one-stop setup** — attendance handled automatically, the class recording available immediately after the session ends, a platform whiteboard used live and shared with students right after, and the payment itself bundled into the salary flow so there's no separate payment-collection hassle. Nothing stops a matched pair from just using Google Meet and settling payment privately instead — the bet is that the bundled experience is good enough that they don't want to.

**Open question this raises:** is paid access (exams, AI) reachable *only* by being in an active paid tutoring relationship, or should there be a standalone subscription a user can buy without a tutor at all? This matters concretely for the open self-quiz feature — it was designed for solo use with no tutor, so "charged via the salary" doesn't apply to it. Either it needs its own subscription path, or it gets cut/reworked for v1. Need your call before FEATURES.md can be fully accurate here.

## 3. Recording — flagged as a real technical risk, not solved yet

The free public Jitsi instance (`meet.jit.si`) does not reliably support "record now, get the file right after class" — it offers YouTube live-streaming or an inconsistent Dropbox save, and true server-side recording (the Jibri component) requires self-hosting a Jitsi server, which is real infrastructure the $0 demo budget doesn't cover. Whiteboard is fine — genuinely free, built-in, works out of the box on the public instance. For recording, realistic v1 options once we get to building it: (a) browser-side recording via the MediaRecorder API against the local media stream (client-side, zero infra, rougher reliability/quality), or (b) defer real recording until there's budget for self-hosting. Not deciding this now — flagging it so the "recording available immediately after class" promise doesn't get written into FEATURES.md as solved when it isn't yet.

---

**Not proceeding to design or code until you've reviewed this — specifically the open question in Section 2.**
