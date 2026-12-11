# CGFix — Requirement Analysis v5
Date: 2026-09-22
Status: DRAFT — awaiting owner review. Adds the YouTube channel/recording solution and a budget-framing correction; FEATURES.md is now the detailed reference, this doc stays short since the substance lives there.

---

## 1. Budget framing corrected

The $0 constraint is specific to this demo/development phase, not a permanent limit on the product. This changes how I should be thinking about trade-offs going forward: it's fine to pick the free option *for now* without assuming it has to stay that way forever, and the architecture shouldn't get contorted trying to permanently avoid ever spending money. Logged as Decision #17.

## 2. Recording — solved

Section 3 of v4 flagged recording as a real unsolved gap. It's resolved now: a CGFix-owned YouTube channel, with per-class recordings created as **unlisted** live broadcasts via the YouTube Data API (title and privacy set before the class starts, not patched afterward), streamed into via Jitsi's native YouTube integration. The link auto-delivers to enrolled students the moment the class ends, alongside the whiteboard content — no manual step for the tutor beyond typing the lecture topic when they start the class. Full flow and the one prerequisite (YouTube needs live-streaming enabled on the channel 24h in advance) are in FEATURES.md Sections D and I. Logged as Decision #18.

The same channel also hosts a public "Resources" playlist — openly shareable content, linked/embedded in the app — kept strictly separate from the unlisted class recordings.

## 3. FEATURES.md is now the detailed spec

Per owner instruction, FEATURES.md has been rewritten so every feature has its actual step-by-step flow and the screens/UI elements involved, not just a checklist line. That file is now the primary reference for "what does this feature actually do" — this requirement-analysis series stays the reasoning/narrative trail behind those decisions, not a duplicate of the detail. Logged as Decision #19.

---

**Still open, unresolved (see FEATURES.md Section G):** whether paid access requires an active tutor relationship or should also be buyable as a standalone subscription — this blocks finalizing the open self-quiz feature.

**Not proceeding to design or code until you've reviewed this.**
