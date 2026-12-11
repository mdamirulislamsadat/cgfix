# CGFix — Budget & Revenue Plan
Researched 2026-09-22. All figures sourced from live searches on this date unless marked "estimate" — those are calculated from assumed usage volumes, not published prices, because usage-based costs (AI, payment-gateway fees) can't be known before there's real traffic. Currency conversions use the USD/BDT rate at time of research, ~123 BDT per USD (Investing.com/XE, 2026-09-22) — this moves, so re-check before locking in any figure that matters.

**Scope:** this covers *running* the platform past the $0 demo phase (Decision #17) — not one-off development cost, which is the owner's own time.

---

## 1. Redone properly — wider comparisons, second pass corrections included

The first two passes still defaulted too quickly (a single AI vendor, Namecheap for the domain, an optimistic Railway estimate). This pass widens every category and corrects what didn't hold up, including one explicit bias check.

### 1a. AI — widened deliberately, with a bias disclosure

**Bias check:** the previous pass recommended Claude Haiku 4.5, so this pass asks whether that was genuine best-value analysis or a blind spot. It compares real alternatives from every major lab, not just Anthropic's tiers, on the two things that actually matter for this workload (structured full-exam-session generation, retrieval chat, content moderation): **price**, and **whether the paid API trains on submitted data** (the standard this project already set when Gemini's *free* tier was rejected in Decision #7).

**Correction to that earlier reasoning, verified this round:** Decision #7 rejected Gemini specifically because its *free* tier trains on submitted content. Checked directly — **Google's paid Gemini API does not train on prompts/responses**, same no-training default as OpenAI's and Anthropic's paid APIs. The free-tier concern never applied to the paid tier CGFix would actually run on. That reopens Gemini (and OpenAI) as fair candidates, which the earlier pass wrongly skipped.

| Model | Price (per 1M tokens, in/out) | Trains on paid API data? | Verdict |
|---|---|---|---|
| DeepSeek V4 Flash | $0.15–$0.30 / $0.60–$1.20 (off-peak/peak) | Not independently verified this round — China-based, data-sovereignty terms not confirmed to this project's bar | Cheapest of the credible options, but the unverified data policy is a real gap for a platform that will eventually hold student data, even though AI calls themselves never touch PII |
| DeepSeek V4 Pro | $0.66–$1.32 / $1.98–$3.96 | Same caveat as above | Genuinely capable — Artificial Analysis ranks it 7th of 112 on their Intelligence Index — but same unverified-policy gap |
| Qwen3.8 Flash (Alibaba) | $0.14 / $0.42 | Not verified this round — same China-based caveat | Cheap, capability likely fine for this workload, same data-policy gap as DeepSeek |
| GLM-5.3-Flash (Zhipu) | $0.15 / $0.50 | Not verified this round — same caveat | Same trade-off |
| **GPT-5.6 Luna (OpenAI) — recommended** | **$0.20 / $1.20** | **No** — OpenAI's API baseline excludes customer content from training by default, confirmed | Cheapest option from a lab with a verified no-training paid-API policy — 5x cheaper than Claude Haiku 4.5 on input |
| Gemini 3.5 Flash-Lite (Google) | $0.30 / $2.50 | **No**, confirmed this round — paid tier only, free tier still trains | Close second, same privacy guarantee, slightly pricier than Luna |
| Claude Haiku 4.5 (Anthropic) | $1.00 / $5.00 | No, confirmed | The previous pick — not wrong on capability, but not the cheapest defensible option either, which is exactly what the owner was right to question |
| Claude Sonnet 5 / Gemini 3.6 Flash | $2–$2 / $10–$7.50 | No | More capable than this workload needs |
| Claude Opus 5 / GPT-5.6 Sol | $5+ / $25–$30+ | No | Frontier-tier, not needed here |

**Recommended: GPT-5.6 Luna.** Cheapest model from a lab with a verified no-training paid-API policy — meaningfully cheaper than Claude Haiku, without taking on the unverified data-policy risk of the China-based options. If the owner wants an even cheaper route and is comfortable with that risk, DeepSeek/Qwen are worth a second look once their commercial terms are actually checked — not done here, flagging rather than assuming either way. **This supersedes both the Groq recommendation (Decision #28) and the Claude Haiku recommendation (Decision #29)** — still pending owner go-ahead, nothing here is locked in.

### 1b. Frontend hosting — Cloudflare Pages confirmed, Netlify checked as an alternative

| Option | Cost | Verdict |
|---|---|---|
| Vercel Hobby | $0 | **Ruled out** (Decision #30) — commercial-use ToS violation once monetized, hard bandwidth cap |
| **Cloudflare Pages — recommended** | **$0** | Commercial use explicitly allowed, unlimited bandwidth for static sites, no cap |
| Netlify | $0 (credit-based: 300 credits/month ≈ 15GB, then the site goes offline until next cycle or upgrade) | Commercial use explicitly allowed too, but the free tier has a real hard cap unlike Cloudflare Pages — inferior safety margin for the same price |

**Recommended: Cloudflare Pages**, unchanged — Netlify was the closest alternative and lost only on the bandwidth cap.

### 1c. Backend hosting — Railway confirmed, but the earlier cost estimate was too optimistic

**Correction:** the earlier "$10–15/month" figure for Railway was a marketing-quoted "typical solo workload," not what an *always-on* backend actually costs. A genuinely always-on 1 vCPU / 1GB RAM service prices nearer **$30/month** at Railway's published usage rates — the app needs to be reachable any time a student opens an exam, so it can't scale to zero. Corrected below, and Google Cloud Run added as a real alternative:

| Option | Cost | Verdict |
|---|---|---|
| Vercel Pro (backend as serverless functions) | $20/seat/month | Still the wrong fit — function-duration limits fight AI generation calls and persistent behavior |
| **Railway — recommended** | **~$15–30/month realistically for an always-on service**, corrected from the earlier $10–15 estimate | Usage-based, runs as a normal persistent process, no cold starts — matters directly for UX (see Cloud Run note below) |
| Google Cloud Run | Pay-per-use, scale-to-zero; genuinely free-to-cheap at low/moderate traffic (2M requests + 180K vCPU-seconds free/month) | Cheaper than Railway at low traffic, **but scale-to-zero means cold starts** — the first request after idle time is slower. For a live product with an exam timer and real-time chat, that's a genuine UX risk, not just a technical footnote. Keeping an instance warm to avoid it (`min-instances`) removes most of the savings, landing near Railway's cost anyway |
| Render | $7/month minimum (Starter), $25/month flat Pro | Free tier spins down after 15 min idle — same cold-start problem as unconfigured Cloud Run |
| Fly.io | Pure pay-as-you-go | Best latency, least predictable billing for a small team starting out |

**Recommended: Railway, ~$15–30/month**, specifically *because* it stays warm — given the last correction was about UX risk, trading a cheaper cold-start-prone option for a slightly pricier always-warm one is the right call here, not a wasted dollar.

### 1d. Database — MongoDB stays the right *model* (document-shaped data), reconsidered which host

The original reasoning for MongoDB (loosely-structured, document-shaped data — materials, profiles, questions) still holds; switching to a relational database (Supabase/Neon, both genuinely cheap and checked below) would mean redesigning the data model, not just swapping a vendor — a bigger decision than infrastructure cost alone, so noted but not recommended on cost grounds alone.

| Option | Cost | Verdict |
|---|---|---|
| **MongoDB Atlas Flex — recommended for Minimum** | $8–30/month, hard-capped, usage-based | Unchanged from the last pass — still the best fit for unpredictable early-stage load |
| MongoDB Atlas M10, single node | ~$57–58/month | No redundancy at that price — not worth it over Flex at this stage |
| MongoDB Atlas M10, 3-node replica (real redundancy) | ~$171/month+ | The previous "Comfortable" pick — genuinely expensive for what it delivers |
| **DigitalOcean Managed MongoDB, HA cluster — recommended for Comfortable instead of Atlas M10** | **~$45/month** (3 nodes × $15) | Same MongoDB engine, real automatic-failover redundancy, **less than a third of Atlas's 3-node price** — found this round, a genuine correction to the earlier Comfortable-tier pick |
| Supabase (Postgres) | $25/month production tier, bundles auth/storage/realtime | Cheap and well-regarded, but means moving off the document model — a data-model decision, not just a hosting one; not recommended without that separate conversation |
| Neon (Postgres, serverless) | $0.106/CU-hour + $0.35/GB storage, no minimum | Same paradigm-switch caveat as Supabase |

**Recommended: MongoDB Atlas Flex for Minimum, DigitalOcean Managed MongoDB (HA) for Comfortable** — a real correction from the last pass, same database engine throughout, no migration needed between the two.

### 1e. Domain — the owner's instinct was right, corrected to total cost of ownership

Namecheap's first-year price looked cheapest last pass because first-year promo pricing is what it's designed to look like — renewal is 2x the first-year rate. Comparing 3-year total cost instead:

| Registrar | Year 1 | Renewal/year | 3-year total (approx.) | Verdict |
|---|---|---|---|---|
| Namecheap | $6.98–9.58 | $13.98–15.88 | ≈ $35–41 | **Not actually cheapest** — the previous pick, wrong on a multi-year view |
| **Cloudflare Registrar — recommended** | **$10.44** | **$10.44 (flat, no renewal markup)** | **≈ $31.32** | At-cost (no margin added), same price every year, and bundles Cloudflare's free DNS/CDN/security — genuine ancillary value, not just a domain |
| Porkbun | $11.08 | $11.08 (flat) | ≈ $33.24 | Solid no-tricks alternative if avoiding Cloudflare nameservers matters for any reason |
| Spaceship | ~$2.90 | ~$9.98–10.18 | ≈ $23.26 (per one source) | Cheapest by sticker price, but a newer/less-established registrar — not independently corroborated across multiple sources here, flagging rather than recommending on one source |
| .com.bd via BTCL | 700 BDT (~$5.69) flat | 700 BDT flat | ≈ 2,100 BDT (~$17) | Still cheapest in absolute terms, but ties the brand to Bangladesh specifically and typically needs local business/NID verification |

**Recommended: Cloudflare Registrar** — confirms the owner's instinct that Cloudflare beats Namecheap past year one, and it's a well-established provider (unlike the technically-cheaper Spaceship, which isn't corroborated enough here to recommend outright). Namecheap was genuinely the wrong pick on a multi-year view, not just a slightly worse one.

---

## 2. Monthly running costs — two tiers, using the corrected picks above

### Minimum (bare, keep-the-lights-on — first real paying users, past free-tier limits)

| Item | Monthly cost | Source/basis |
|---|---|---|
| Frontend hosting — Cloudflare Pages (free) | 0 BDT | Static SPA, commercial use allowed, no bandwidth cap |
| Backend hosting — Railway (always-on, corrected estimate) | ~$15–30 (≈ 1,845–3,690 BDT) | [Railway pricing 2026](https://temps.sh/blog/railway-pricing-2026) — an always-on 1vCPU/1GB service prices near $30/month at published rates, not the lower "typical workload" marketing figure |
| Database — MongoDB Atlas Flex | $8–15 at this scale (≈ 984–1,845 BDT) | [Atlas Flex costs](https://www.mongodb.com/docs/atlas/billing/atlas-flex-costs/) |
| AI (GPT-5.6 Luna, modest volume) | **Estimate: ~200–620 BDT (~$1.6–5)** | Calculated from ~50 paying users, moderate exam-generation/chat usage, at $0.20/$1.20 per 1M tokens — not a quote |
| Domain (Cloudflare Registrar, flat rate, amortized) | ~107 BDT (৳1,284/year ÷ 12) | [Cloudflare Registrar pricing](https://www.stackscored.com/pricing/domain-registrars/cloudflare-registrar/) |
| SSL certificate | 0 | Let's Encrypt / included with Railway and Cloudflare |
| Staff/moderation | 0 | Owner covers this personally at minimum scale |
| **Total** | **≈ 3,150–6,270 BDT/month (~$26–51)** | |

### Comfortable (real buffer, part-time help, room to grow)

| Item | Monthly cost | Source/basis |
|---|---|---|
| Frontend hosting — Cloudflare Pages (free) | 0 BDT | Still free at any traffic level — no bandwidth cap, commercial use allowed |
| Backend hosting — Railway, scaled up | ~$30–60 (≈ 3,690–7,380 BDT) | Usage-based, scales with real traffic, corrected baseline from above |
| Database — DigitalOcean Managed MongoDB, HA cluster (real redundancy) | ~$45 (≈ 5,535 BDT) | [DigitalOcean Managed MongoDB pricing](https://www.digitalocean.com/products/managed-databases-mongodb) — 3 nodes × $15, corrected from the Atlas M10 3-node pick (~$171/month) in the previous pass |
| AI (GPT-5.6 Luna, higher volume) | **Estimate: 1,170–3,000 BDT (~$9.5–24)** | Scaled up from the Minimum estimate for a larger paid user base |
| Self-hosted video capacity (optional — only once the free public Jitsi instance's ~35-participant ceiling is a real constraint) | $24–42 (≈ 2,950–5,170 BDT) | [DigitalOcean Droplet pricing](https://www.digitalocean.com/pricing/droplets), 4GB tier |
| Part-time Staff/moderator | ~7,000–16,000 BDT | Anchored to entry-level Bangladesh customer-support salary, [14,000–16,000 BDT/month full-time](https://www.usemultiplier.com/bangladesh/average-salary) — part-time scaled down |
| Domain | ~107 BDT | Same as above |
| Marketing/acquisition | **Not costed here** | Highly variable and wasn't specifically researched — treat as a flexible allocation (e.g. a % of revenue) the owner sets, not a fixed line |
| **Total (excluding marketing, including optional video)** | **≈ 20,450–37,200 BDT/month (~$166–302)** | |

**One-time cost, either tier:** SSLCommerz setup fee, 15,000 BDT (~$122), if/when a real payment gateway integration begins. [SSLCommerz pricing](https://sslcommerz.com/pricing/)

---

## 3. Per-transaction payment gateway fees (not a fixed monthly line — scales with revenue)

| Gateway | Fee | Source |
|---|---|---|
| bKash (direct merchant) | 1.5–2% | [Moneybag gateway fee breakdown](https://moneybag.com.bd/gateway-fees-breakdown-bkash-vs-cards/) |
| Nagad | ~1.65–1.8% + ৳1.50 | [Moneybag / Nagad merchant pay](https://nagad.com.bd/services/?service=merchant-pay) |
| SSLCommerz — mobile wallets | 1.85–2.1% | [Moneybag guide](https://moneybag.com.bd/guide-to-payment-gateways/) |
| SSLCommerz — Visa/Mastercard | 2.5% | [SSLCommerz pricing](https://sslcommerz.com/pricing/) |

These come out of every transaction (subscriptions, initiation payments, boosts) — factor them into pricing, don't just subtract them from the platform-cut margin as an afterthought.

---

## 4. Revenue model

### 4a. Standalone subscription (Section G/C — AI + Exam access without a tutor match)

Three tiers, priced for Bangladesh price sensitivity. Reference point: entry-level monthly income in Bangladesh sits around 14,000–16,000 BDT (same salary source as above), so a monthly subscription needs to read as genuinely affordable, not a rounding error next to a laptop bill. A third-party group-buy listing for 10 Minute School content at ~99 BDT/month surfaced during research — unofficial, not 10MS's actual price, but a real signal that Bangladeshi ed-tech willingness-to-pay often sits well under 500 BDT/month for a personal-use tier.

| Tier | Price | Positioning |
|---|---|---|
| Basic (minimal profit) | 149 BDT/month | Light AI + exam-session usage cap — the "just try it" tier |
| Standard (moderate profit) | 349 BDT/month | Higher usage cap, the expected default |
| Premium (highest profit) | 699 BDT/month | Heaviest usage, priority AI response, longer exam-content retention window |

### 4b. Platform cut on tutor–student salary payments (Section D)

**Proposed: 12%.** Deliberately undercuts the established competitors — [Preply tiers from 18% up to 33% for new tutors](https://tutorlingua.co/blog/preply-commission-explained-2026), [Wyzant ~25% on a tutor's first payment per student](https://supatutor.in/how-much-does-wyzant-take-from-tutors/). A new, Bangladesh-first marketplace needs to win tutors onto the platform before it has leverage to charge incumbent-level rates — pricing below Preply/Wyzant is a deliberate liquidity play, not just "being nice."

### 4c. Boost (Section D — new, self-serve paid promotion)

Reference point: [Facebook's boosted-post spend commonly runs $5–$20/day for anything that moves a metric](https://www.admetrics.io/post/facebook-boost-post-cost-dtc-ecommerce-48576), i.e. roughly 615–2,460 BDT/day. Per the owner's ask ("something like Facebook but a little less"):

| Tier | Price | What it gets |
|---|---|---|
| Basic boost | 99 BDT/day | Elevated placement within listing/search pages |
| Standard boost | 249 BDT/day | Homepage rotation slot |
| Premium boost | 499 BDT/day | Top homepage placement + surfaced to matched-interest students/tutors |

Multi-day bundles at a discount (e.g. a 7-day Standard bundle under the daily-rate total) are a reasonable addition once this is built — common pattern, not researched separately here.

---

## 5. Connecting budget to revenue — illustrative break-even

Using the Standard subscription (349 BDT/month) as a blended average subscriber value, and ignoring tutoring-commission and boost revenue (both real, but not projectable without knowing tutor volume yet — so this is a floor, not the full picture):

- **Minimum budget (~4,710 BDT/month midpoint):** ≈ **13–14 paying subscribers** to break even.
- **Comfortable budget (~28,825 BDT/month midpoint):** ≈ **83 paying subscribers** to break even.

These are close to the previous pass's numbers, not because nothing changed — a cheaper AI pick (GPT-5.6 Luna) roughly offset a corrected, more realistic Railway backend estimate and a database pick that's now recommended per-tier instead of one-size-fits-all. The overall shape holds: modest infrastructure, low subscriber counts needed to sustain it.

Actual breakeven would arrive sooner once tutoring-commission and boost revenue are added — this is deliberately the conservative floor, calculated from the one revenue stream that's cleanly per-user and doesn't depend on tutor-side adoption.

---

## 6. Sources

[Vercel Pro Plan](https://vercel.com/docs/plans/pro-plan) · [Vercel Hobby plan / fair use guidelines](https://vercel.com/docs/limits/fair-use-guidelines) · [Cloudflare Pages pricing 2026](https://dev.to/nayankyada/cloudflare-pages-pricing-2026-free-tier-limits-workers-costs-when-to-upgrade-2ono) · [Netlify free tier limits 2026](https://temps.sh/compare/vs-netlify) · [Render vs Railway vs Fly.io pricing, 2026](https://hostim.dev/blog/render-vs-railway-vs-fly-pricing/) · [Railway pricing 2026](https://temps.sh/blog/railway-pricing-2026) · [Google Cloud Run pricing](https://cloud.google.com/run/pricing) · [MongoDB Atlas cluster costs](https://www.mongodb.com/docs/atlas/billing/cluster-configuration-costs/) · [MongoDB Atlas Flex costs](https://www.mongodb.com/docs/atlas/billing/atlas-flex-costs/) · [DigitalOcean Managed MongoDB pricing](https://www.digitalocean.com/products/managed-databases-mongodb) · [Supabase vs MongoDB 2026](https://www.bytebase.com/blog/supabase-vs-mongodb/) · [Neon pricing 2026](https://neon.com/pricing) · [bKash fee breakdown](https://moneybag.com.bd/gateway-fees-breakdown-bkash-vs-cards/) · [Nagad merchant pay](https://nagad.com.bd/services/?service=merchant-pay) · [SSLCommerz pricing](https://sslcommerz.com/pricing/) · [DigitalOcean Droplet pricing](https://www.digitalocean.com/pricing/droplets) · [LLM API pricing comparison, 2026](https://www.cloudzero.com/blog/llm-api-pricing-comparison/) · [DeepSeek V4 pricing/benchmarks](https://www.morphllm.com/deepseek-v4) · [Qwen API pricing 2026](https://www.eesel.ai/blog/qwen-pricing) · [OpenAI API data usage policy](https://meetily.ai/llm-privacy/openai) · [Google Gemini paid-API data policy](https://meetily.ai/llm-privacy/gemini) · [Anthropic — is my data used for model training?](https://privacy.claude.com/en/articles/10023580-is-my-data-used-for-model-training) · [Bangladesh average salary](https://www.usemultiplier.com/bangladesh/average-salary) · [BTCL domain pricing](https://www.hiya.digital/domain-name-prices-bangladesh) · [Cloudflare Registrar pricing 2026](https://www.stackscored.com/pricing/domain-registrars/cloudflare-registrar/) · [Porkbun domain pricing 2026](https://www.stackscored.com/pricing/domain-registrars/porkbun/) · [Cheapest .com registrars, 3-year cost, 2026](https://domaindetails.com/registrars/cheapest) · [Namecheap .com pricing, 2026](https://www.stackscored.com/pricing/domain-registrars/namecheap/) · [Facebook boost cost](https://www.admetrics.io/post/facebook-boost-post-cost-dtc-ecommerce-48576) · [Preply commission](https://tutorlingua.co/blog/preply-commission-explained-2026) · [Wyzant fee](https://supatutor.in/how-much-does-wyzant-take-from-tutors/) · [USD/BDT rate](https://www.investing.com/currencies/usd-bdt)

**Not found via search, explicitly not guessed:** 10 Minute School's actual official subscription pricing (only an unofficial third-party group-buy price surfaced) — don't treat the 99 BDT figure above as their real price, it's cited only as a market signal. DeepSeek/Qwen/GLM's commercial API data-training policies — flagged as unverified rather than assumed either way.
