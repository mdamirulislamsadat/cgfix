# CGFix — Requirement Analysis v3
Date: 2026-09-22
Status: DRAFT — awaiting owner review. Additive to v1/v2 (both left untouched); this covers monetization, the coaching model, a new live-class feature, and unverified-account behavior.

---

## 1. Monetization model (resolves v2's payment note)

**No charge for**: signing up as student or tutor, being matched with a tutor, materials/notes, practice, exam/self-quiz, AI-personalized prep, routine-making. All of that stays free — it's the acquisition funnel, not the product.

**Charge point**: only when the student pays the tutor's **monthly salary/fee** for an active arrangement (personal or coaching batch) — platform takes its cut there, as a config percentage (per v2 Decision #1, no real gateway yet). This is a materially different shape than v2 assumed (v2 left it generic; this pins down *where* in the flow money actually changes hands) — worth being explicit that free-tier features aren't a "trial," they're permanently free, only the ongoing tutoring relationship is paid.

---

## 2. Featured/live-class banner (new)

A tutor running a live class can be featured on the homepage via a banner. Students sign up for that specific class and pay to join through the platform. This is essentially a promoted instance of the coaching-batch flow below (Section 3) with homepage placement — not a separate system, just a "featured" flag + banner slot on a coaching-batch listing.

---

## 3. Coaching model — refined, online-only for v1

Confirms and narrows v2 Decision #4: **coaching batches are online-only in v1.** Offline coaching is explicitly deferred ("think about it later") — offline stays available for **personal 1:1** tutoring only, unchanged from v2.

Two ways a batch forms:
1. **Tutor-initiated** — tutor posts an open coaching listing, optionally with a capacity cap (e.g. 2-3) and optionally with schedule/duration pre-set, or left open to decide with students later. Students sign up individually. Tutor gets notified on every signup, and again specifically when the cap fills. Once the tutor is happy with the headcount, they move to discussing salary and schedule with the group.
2. **Student-initiated** — a student who finds 1:1 lessons too expensive alone can recruit other students from the platform to join a shared arrangement under the same tutor, turning a personal match into a batch.

Both converge on the same batch entity — origin differs, mechanics don't.

**Communication**: an in-platform chat box between matched/interested parties, or — only if both sides opt in — sharing direct contact info (e.g. phone number). Platform doesn't force disclosure either way.

---

## 4. Unverified-account behavior (resolves v2 Section 7, question 1 — supersedes v2's looser proposal)

Stricter than what v2 guessed. An unverified account **can see** the nav entries for the features relevant to their chosen role (materials/notes, practice, find-a-tutor/find-a-student), but **clicking into any of them is blocked**:
- Not yet applied for verification → modal: "Please verify your account" with a button that starts the verification form.
- Already applied, pending review → modal: "Your verification is under review — please wait for a moderator."

So verification gates actual use of every core feature, not just the "trust-facing" ones I'd guessed in v2 — free-to-use (Section 1) and usable-at-all are two separate gates.

---

## 5. Staff role — confirmed combined (resolves v2 Section 7, question 2)

One Staff role for v1, handling both verification review and material/dispute moderation. No split.

---

## 6. Process note — two new persistent files

Per owner instruction this session:
- **`FEATURES.md`** (project root) — the authoritative functional + non-functional requirements list, doubling as the build-status tracker. Rule going forward: **if it's not in FEATURES.md, it doesn't get built; if it's in FEATURES.md, the software must eventually have it.** This is now the actual scope contract, tighter than the requirement-analysis docs (which stay as the narrative/reasoning trail behind it).
- **`03-research/stack-decision.md`** — brief tech-stack reference (what's used for what, why, one line each), separate from DECISIONS_LOG's full reasoning trail.


---

## 7. AI backend — timing clarified

Confirmed Groq (v2 Decision #7) as the eventual backend, but **implementation is deferred to the last build phase**, not built now. What happens now instead: the system gets designed with a single internal AI-service boundary (one module, typed functions for recommend/generate/chat) that stays stubbed/mocked until that last phase, so wiring in the real Groq calls later touches one file, not a refactor across the app. Detailed in `03-research/stack-decision.md`.

---

**Not proceeding to design or code until you've reviewed this.**
