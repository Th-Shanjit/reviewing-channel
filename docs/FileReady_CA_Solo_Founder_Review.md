# FileReady CA — Solo Vibe-Coder Founder Review

**Lens:** A single founder, no co-founder, no team, building with AI coding tools (Cursor / Claude / Replit), looking for the shortest path to a real, profitable business — not a feature-rich product.

**Inputs reviewed:**
- `FileReady_CA_PRD_Review_v1.md` (the refined PRD with Parts A/B/C)
- `Micro-SaaS Business Strategy Review` (pricing + DPDPA blueprint)
- `FileReady CA Founder Review & Build Readiness Decision` (Claude's latest correction loop)
- `fileready_ca_founder_review.html` (the parameter scorecard)
- The user's own synthesis note (the four-gap correction at the top of this task)

**Date:** May 2026
**Status of the PRD:** v1, refined. Already absorbed 3 review loops.

---

## 0. The verdict, in one paragraph

The product thesis is real. The scope discipline is genuinely rare. The services-led wedge is correct. **You should proceed — but not as the PRD currently reads.** The PRD is written like a small team is building a SaaS. You are one person building a paid concierge service that happens to use software you wrote. Those are different documents, with different priorities, different risks, and different cash flows. This review rewrites the PRD through that lens, calls out what the prior reviews kept missing because they were thinking like an investor or a strategist instead of a solo operator, and gives you an unambiguous 90-day execution path with kill gates.

**One-line decision:** Stop reviewing. Lock the six artifacts in Section 11. Sell two pilots before writing a line of production code. Build the minimum software needed to deliver those pilots. Anything else is procrastination wearing a PRD.

---

## 1. What changes when "the team" is you

Every prior review (the refined PRD, the strategy blueprint, the founder-review build-readiness doc) implicitly assumes:

- Someone is selling while someone else is building.
- A "managed chasing operator" can be hired at ₹25k/month when MRR justifies it.
- A 6-sprint build plan can run in parallel with outreach.
- Pricing, growth loops, DPDPA architecture, RLS audit, referral triggers can all be done — sequenced, but all done.

None of that is true for you.

You have:
- **One pair of hands.** When you're chasing documents for a pilot, you are not coding. When you're coding, you are not selling. Context switches cost ~1–2 hours each.
- **One brain that fatigues.** GST cycles cluster around the 11th, 20th, and the month-end. During those windows you cannot also be shipping features.
- **AI as a code multiplier, not a teammate.** Cursor/Claude will 3–5x your throughput on well-scoped CRUD work. They will introduce subtle, dangerous bugs in anything multi-tenant, anything auth-related, anything involving file uploads, and anything involving date/timezone math. Three of those four are core to FileReady.
- **No senior engineer to catch a row-level-security mistake.** A single leak between two CA firms ends the business overnight.
- **No ops person.** Every WhatsApp reminder, every "did you upload it?", every "the link expired, send me a new one" — that's your phone vibrating.

This changes seven things in the PRD that no review has properly addressed.

### 1.1 Sprint count is not the right unit

The PRD has 6 sprints. Sprint = 2 weeks = 12 weeks of build. That's 3 months of pure-build calendar time. For a solo founder running paid pilots simultaneously, 12 weeks of build = ~6 months of real wall-clock time, because half your hours go to running the concierge service that's funding the build.

**Reframe:** Drop "sprints." Use "ship gates" — each gate releases a slice of functionality that unblocks the next pilot milestone. Gate 1 = can run one pilot manually with the link + dashboard. Gate 2 = can run three pilots without dying. Gate 3 = can take payment automatically. There are only three.

### 1.2 Your hourly cost is the binding constraint

The strategic review's CAC analysis says "up to 9 hours of founder time per managed-chasing acquisition." For a solo founder also coding, sleeping, and running pilots, you do not have 9 hours per acquisition. You have ~3–4 hours per acquisition before the unit economics of *your week* collapse. This bounds outreach volume, demo length, and onboarding complexity — not the spreadsheet LTV math.

### 1.3 You are the managed-chasing operator until ~Month 6

The PRD treats "hire an operator when managed-chasing MRR > ₹20k" as a clean trigger. Reality: you will run the chasing yourself for the first 4–6 firms because (a) you need to feel the pain to build the right software, (b) hiring a B.Com fresher takes 2–3 weeks you don't have, and (c) ₹20k MRR is one month of breathing room, not enough cash buffer to risk a hire that takes 30 days to become useful.

This means **your bandwidth is the cap on pilot count**, not the price point. One person can comfortably chase ~80–100 clients across 3–4 firms in a GST cycle. Past that, quality drops, and the entire wedge — *the thing that proves the readiness score is trustworthy* — breaks.

### 1.4 The "must-have" list is too long for one person

V1 must-haves in the refined PRD: firm account, client mgmt, checklist templates, no-login upload link, readiness score with Blocked logic, CA dashboard, file review system, WhatsApp deep link generator, reminder log, export packet. Plus: critical-flag schema, link expiry middleware, role-based access, audit log.

That is roughly **14–18 weeks of solo build at honest velocity**, assuming AI assists and zero rework. With pilots running in parallel, double it.

You need a smaller V1. See Section 8.

### 1.5 You cannot afford to vibe-code the security layer

Vibe coding is excellent for: form generation, dashboards, table CRUD, copy generation, status pills, ZIP exports, basic auth flows.

Vibe coding is dangerous for: Supabase Row Level Security policies, signed-URL generation, token expiry checks, webhook signature verification, multi-tenant query scoping, deletion cascades.

For FileReady, items 1–3 of the second list are literally on the critical path. A misconfigured RLS policy means Firm A's clients see Firm B's checklist. One screenshot of that on a CA WhatsApp group ends the company. This is the single most important thing this review will tell you. **You must hand-write, hand-test, and adversarially-test every RLS policy. Do not trust AI for this layer.**

### 1.6 Customer success is also you

When a pilot CA messages "the link isn't working for one of my clients," that's your support ticket. There is no support inbox. Your phone is the inbox. This caps active paying firms at roughly 8–12 before you become the bottleneck — which is *exactly the firm count the financial model assumes by Month 6*. So Month 6 is not the "scale up" milestone; it's the "hire or die" milestone.

### 1.7 The PRD does not have a "founder burnout" risk row

It should. Three GST cycles of solo chasing + solo coding + solo selling, and you will quit. This is the single biggest predictor of failure for this exact business. See Section 10.

---

## 2. Re-scoring the PRD through the solo lens

The HTML scorecard rates the thing at 7.1/10. I think it's directionally right but the parameter weights are wrong for a solo founder. Here's my version:

| Parameter | HTML score | My score | Why I differ |
|---|---|---|---|
| Problem clarity & urgency | 9.0 | 9.0 | Agree. WhatsApp chaos pre-deadline is real, recurring, near money. |
| Scope discipline (V1) | 8.8 | 7.5 | The *intent* is excellent. The *list* is still too long for one person. Marked down on solo-feasibility, not on quality of thinking. |
| Services-led validation logic | 8.8 | 9.0 | This is the single best decision in the doc. You will not die building unsold software. |
| Competitive positioning | 7.8 | 8.0 | WhatsApp+Drive framing is correct. Solo founders win on positioning more than features — this is leverage you have over TaxDome. |
| GTM realism | 7.2 | 6.0 | The GTM assumes 100 messages/month + 8 demos. As a solo, you can do that during a non-cycle week. During a cycle week (which is ~50% of the calendar) outreach drops to zero. Marked down for ignoring founder-time seasonality. |
| Technical feasibility | 8.2 | 6.5 | Buildable, yes. Buildable by one person in 8 weeks with AI tools and pilots running? Optimistic. Marked down for solo reality + the RLS landmine. |
| Pricing architecture | 4.2 | 5.5 | I'm less harsh than the strategic review — but only because their ₹2,499/₹4,999/₹8,999 tier proposal is for a polished SaaS, not a vibe-coded concierge tool. Solo pricing is a different question (Section 6). |
| Revenue ceiling clarity | 5.2 | 4.5 | The refined PRD's Month 6 stack adds to ~₹30k. That isn't a business. The strategic review's ₹75k+ is achievable but requires firm count you can't service solo. Real ceiling for solo Year 1: ~₹1.2–1.8L MRR. |
| Client adoption plan | 3.5 | 2.5 | Agree this is the kill risk. The PRD has zero mechanism for the 70% of clients who will keep WhatsApp-ing. The Claude review caught this — it must become the front of the product, not a footnote. |
| Managed-chasing unit econ | 4.0 | 5.0 | Worth more than the strategic review credits, because in Months 0–6 the operator IS you, and your true marginal cost is opportunity cost of coding hours, not ₹25k/month. The math changes at the hire point. |
| Referral / growth loop | 4.5 | 5.5 | Agree it's underbuilt, disagree on urgency. You need 1 referral mechanism in V1 (the upload-page footer), nothing more. Bigger ref engines are Month 6+. |
| SaaS transition mechanism | 3.8 | 3.0 | The user's note is right — "transition after two cycles" is a hope. Without a contracted 3-cycle limit on managed chasing, you build a BPO. |
| DPDPA moat (realistic) | 5.0 | 3.0 | The strategic review massively oversells DPDPA as a Day-1 sales weapon. Solo GST consultants do not get client questions about data compliance. They get questions about whether the GSTR-3B is ready. DPDPA is a 2027 enterprise-tier story. Build the security posture; do not build the sales pitch around it. |
| Review quality (AI loop) | 6.8 | 6.5 | The reviews are smart but they don't agree with each other on pricing, on DPDPA, on the build order — which means *you* still have to make the calls, and that's why this document exists. |

**Solo-adjusted overall:** ~6.2/10. Still proceedable. But the gap between "good PRD" and "thing one person can profitably ship" is wider than any prior review has admitted.

---

## 3. The four kill risks (user's note, deepened)

The user's synthesis correctly named four things the cumulative review loop missed or buried. I agree with all four. Here is how each one needs to be operationalized.

### 3.1 Client upload adoption — the manual fallback is the V1 product

The PRD's whole edifice — readiness score, Blocked badge, Delay Report, export packet — depends on the dashboard knowing what's been received. If 70% of documents arrive on WhatsApp and the dashboard doesn't know, the readiness score is fiction and the CA loses trust on cycle 1.

The prior reviews handled this as "client adoption risk." That framing is wrong. Adoption is not a metric to track; it's a structural assumption that will fail.

**What to build instead:**

The fundamental data unit is `ReceivedDocument`, with a `source` field: `upload_link | whatsapp | email | offline | manual`. The dashboard's first-class action is **"Mark received"** with a one-tap chooser (photo from camera roll → tag against checklist item → save). Inside the client detail view, this lives next to "Send reminder" with equal visual weight. The readiness score uses `accepted` status regardless of source.

**Critical detail no review has stated:**

The "Mark received" flow must accept *the actual file*, not just a checkbox. If the CA's staff is going to upload the WhatsApp PDF into FileReady anyway, the export packet still works. If you only let them check a box ("yes, received"), the export packet is incomplete and the entire wedge collapses on the day of filing.

So the manual flow is not a fallback. It is the *primary* flow for cycle 1. The client upload link is an aspirational secondary flow that gradually wins ground over 2–4 cycles as the client trains.

**Positioning:** "FileReady tracks documents *no matter where they arrive*." That sentence, not the readiness score, is what you put on the landing page. The dashboard is the product. The upload link is one of three inputs into it.

### 3.2 The Delay Report — name it, sell it, hand it over

The refined PRD has all the ingredients (reminder log, audit log, missing summary, readiness report) but treats them as components of an export ZIP. That is wrong.

The Delay Report is a single, named, brandable PDF artifact. It exists for one purpose: **to give the CA professional cover in a client conversation when filing is delayed.** Format:

> **Filing Delay Report — [Client Name] — April 2026 GSTR-3B**
>
> Requested on: 3 April 2026
> Documents requested: 7 items (3 critical)
> Reminders sent: 5 (dated, channel logged)
> Documents received on time: 4
> Critical items still missing at deadline: 2 (Purchase Register, GST 2A reconciliation)
> Filing status: Blocked at deadline
> Prepared by: [Firm Name] using FileReady CA

That PDF — generated in one click from the dashboard, downloadable, printable, mailable — is what the CA forwards to their client when the client tries to blame the CA for the delay. It is the single artifact that converts a free pilot into a paying renewal, because every CA has had the "you should have reminded me earlier" conversation, and this gives them the receipts.

**Implementation cost:** Trivial once the reminder log and checklist data exist. ~1 day of vibe-coded HTML→PDF generation. **It must ship in V1, on its own SKU, not buried inside ZIP export.**

**Marketing line for the landing page:** *"When clients delay, you get proof — not arguments."* (Lifting this directly from the founder-review doc. It's the right line.)

### 3.3 Managed chasing transition — contractual, not aspirational

Every review says "transition after 2 cycles." Every review treats this as an ops decision. It is a sales conversation, and you will not have the leverage to have it once the customer is happy.

**The fix is paperwork-light but psychologically heavy.** The pilot contract — the same one you use to collect the ₹2,999 (or ₹12,999) setup fee — must explicitly state:

> *Managed chasing is included for the first three filing cycles. From cycle four onward, your firm transitions to self-serve operation of the FileReady dashboard, with managed chasing available as a premium add-on at ₹299/client/month for firms that prefer to delegate.*

This is one sentence. It costs nothing. It does three things:
1. Sets the customer's expectation at peak goodwill (signup).
2. Gives you a non-awkward script for cycle 3 ("as we discussed at signup…").
3. Lets you keep managed chasing as a premium tier without having to renegotiate.

**Why no review caught this properly:** Strategy reviews think in terms of business models. The actual lever is a contractual term in the onboarding email. Boring; correct.

### 3.4 DPDPA — 2027 positioning, not Day 1

The strategic review weaponizes DPDPA into the headline sales pitch. The founder-review doc walks this back. **The founder-review doc is correct.** Here's the test: when you cold-message a solo GST consultant on WhatsApp, do you open with:

(a) "Your staff is spending 8 hours a week chasing documents — let's fix that for ₹2,999."

(b) "DPDPA 2023 exposes your firm to ₹250 crore in penalties if you continue using WhatsApp."

Option (b) is true, technically. It will close zero deals from a solo CA who has never received a single client query about data residency.

**The right posture:**

- *Build the security posture* — RLS, signed URLs with expiry, audit log, India-residency hosting (Supabase Mumbai or AWS Mumbai), basic privacy notice on the upload page. This is non-negotiable but invisible to the buyer.
- *Mention compliance only when the buyer asks* — never lead with it.
- *Save the DPDPA pitch for 2027 enterprise upsells* — when you have 2–5 person CA firms upgrading to "Scale" and starting to ask about DPAs, that's when you ship a real DPA template and start the compliance theater.

The strategic review's mistake is treating DPDPA the way a B2B SaaS sells to enterprises in 2026. Your buyer is a 1–3 person firm in a Tier-2 city in 2026. Their pain is time, not risk.

---

## 4. Gaps the reviews missed (solo-specific)

Everything in Section 3 came from the user's synthesis or the AI reviews. This section is what *no* review has surfaced.

### 4.1 The "two-week black hole" around every GST deadline

GST monthly deadlines: 11th (GSTR-1) and 20th (GSTR-3B). For ~12 days each month, every pilot CA is in crunch mode, every reminder you send carries higher emotional weight, every bug you ship causes a support call you can't ignore.

This means:
- **You cannot ship code during the 7–25th of any month.** Ship between the 26th and the 6th. That's 11–12 build days per month, max.
- **Pilot launches should happen on or around the 3rd–5th of a month**, giving you 6+ days before reminders start landing.
- **Outreach is best between the 22nd and the 3rd** — that's when CAs have just exhaled from a cycle and have 30 minutes to take a demo.

No prior review treats the calendar as a constraint. It is the constraint.

### 4.2 You will eat your own dogfood as Client Zero

Before the first pilot CA, run *your own* version of the workflow against yourself or one friendly accountant. Use a Google Sheet as the dashboard, a Google Form as the checklist, WhatsApp Business as the reminder channel. Time every action. Count every keystroke. The numbers you collect here become the demo pitch ("our CA partner reduced reminder time from 18 minutes to 2 minutes per cycle").

This is the *single highest-leverage day of work* in the entire 90-day plan, and zero reviews mention it.

### 4.3 The "first 20 minutes" of a pilot is the entire onboarding

Solo founders cannot afford a 60-minute onboarding call per pilot. You also cannot afford a poorly-onboarded pilot — they will churn at cycle 2 and never refer. The compromise: **a 20-minute onboarding script that is recorded as a Loom**, sent to the pilot after they pay, with one 10-minute Zoom for questions.

Onboarding script must answer (in this order):
1. Where to send your client list (Google Sheet template they fill in).
2. How you'll set up their checklist templates (you do this in the next 24 hours).
3. How they'll see the dashboard (one login link, no app to install).
4. How reminders work (your team — i.e., you — handles cycle 1 entirely).
5. What the Delay Report looks like (show a real one from a prior pilot if available).
6. The 3-cycle transition rule (mention it once, clearly).

Total: 18–22 minutes. Reusable across every pilot. No prior review specified this. It is the most important deliverable in the GTM toolkit.

### 4.4 The "Cycle Wrap Call" is your renewal moment

PRDs don't have post-cycle calls. They should. After filing for any pilot is done (by the 22nd–25th), you owe them a 15-minute "Cycle Wrap" call. Agenda:

1. Walk through their Delay Report.
2. Show the time saved vs. previous month (numbers, not feelings).
3. Ask: "Do you want to keep going next cycle?"
4. If yes — collect next month's payment then and there.
5. If no — *ask why, in detail.* This is the only data source for churn cause that actually works.

This is your renewal mechanism. No SaaS billing automation needed for the first 6 firms. A WhatsApp message + UPI link works fine.

### 4.5 The "dead client" problem

Inside a single CA firm, 10–20% of clients are dormant or non-responsive even to the firm itself. The PRD's readiness score penalizes the firm for these clients (they sit at 0%, dragging the firm-level dashboard down). The dashboard becomes psychologically unusable if half the rows are red for reasons unrelated to the product.

**Fix:** Add a `client_status` field with `active | dormant | exited` on the Client record. Dormant clients are excluded from readiness aggregation and from reminder loops by default. The CA toggles them back to active when needed. Trivial to build; absent from every review.

### 4.6 The "preparer hand-off" is invisible to the PRD

In most CA firms, the person *chasing* documents (junior staff or office manager) is different from the person *filing* the return (the CA themselves or a senior staffer using Tally / GST portal). The export packet exists to bridge these two people.

The PRD treats this as a ZIP export. The right model is:

- Folder structure mirrors what Tally / Computax / GST portal expects (cycle/client/document-type).
- File naming follows a convention preparers actually use (e.g., `2026-04_GSTR3B_PurchaseRegister.xlsx`).
- A README inside the ZIP lists what's included, what's missing, what was rejected, and any preparer notes from the reviewer.

This is 4–6 hours of careful work, not a feature. But it's what makes the preparer recommend the tool to the CA. The preparer is a hidden buyer the PRD does not address.

### 4.7 The trust-recovery moment

When (not if) FileReady misses something — a critical document marked accepted that turns out to be the wrong file, a reminder that didn't send, a link that expired before the client opened it — you have ~24 hours to recover the trust. The product must surface failures, not hide them.

**Concretely:** A weekly "Health Check" email to the firm owner: items rejected, reminders unsent, links expired without uploads. Five lines, sent every Sunday at 6 PM. This is the highest-trust output you can ship for ~2 hours of work. Build it in V1.

### 4.8 The "demo screenshot" trap

The PRD says "use a mock dashboard screenshot in demos." Solo founders should never demo with mocks because (a) mocks signal you haven't built it yet, which kills price anchoring, (b) you only need to build the dashboard *once* to use it across all demos, and (c) the dashboard itself is the cheapest thing to vibe-code.

**Sequence:** Build the dashboard view first, with fake but realistic data, as a public marketing demo URL. Demo against the live URL. This is also your landing-page hero asset.

### 4.9 The single biggest hidden cost: re-onboarding clients between cycles

Each filing cycle (each month, for GST), the firm must re-send the upload link or re-open the checklist for every client. If this is manual, the firm dies. If it's auto-rollover, the firm thrives. The PRD touches this lightly (Filing Cycle creation) but does not surface it as the *recurring* operational action.

**Build:** A one-click "Open next cycle for all clients" button at the firm level, which clones the checklist template, generates new tokenized links, sets new expiries, and queues the first reminder. This is a Month 2 feature in the refined PRD; it should be a Month 1 feature, because without it cycle 2 onboarding is the same labor as cycle 1.

---

## 5. The hidden risks of vibe-coding this specific product

This is the section no PRD review will write, because no PRD reviewer thinks about the failure modes of AI-assisted single-developer codebases. Each of these has shipped at least one micro-SaaS this year.

### 5.1 Row-Level Security is where the company dies

Supabase RLS is excellent — *if you write the policies yourself and test them adversarially.* The vibe-coding failure mode is:

- AI generates a `select` policy that uses `auth.uid()` correctly.
- Two weeks later you ask it to add a "team admin can see all firm data" feature.
- AI adds a permissive policy *without removing the restrictive one*, and the new policy applies firm-wide instead of team-wide.
- Three weeks later, Firm A's owner logs in and sees a row from Firm B.

**Defense:**
- Write one integration test per table that creates two firms, logs in as Firm A, queries every endpoint, and asserts zero rows from Firm B. Run it on every deploy. No exceptions.
- Treat RLS policies as code that requires diff review (even if you're the only reviewer — read every change in plain English before committing).
- Use Supabase's policy debugger weekly; do not assume it works because the app works.

This is the *single* engineering practice that, if neglected, ends the business. Above pricing, above churn, above features.

### 5.2 Signed URLs with leaky expiries

For client document uploads, you'll likely use Supabase Storage with signed URLs. The vibe-coding failure mode: AI generates 7-day expiry by default, you forget to override, and a client's uploaded PAN sits on a publicly-accessible-by-URL link for a week. Anyone with the URL can read the file.

**Defense:**
- All signed URLs ≤ 60 minutes by default.
- For upload-back-to-bucket URLs (the client uploading TO you), use short-lived (5-minute) one-shot tokens via your own API, not direct-from-browser signed URLs.
- Every file URL the dashboard renders is signed per request, never cached.

### 5.3 Webhook handlers without signature verification

Razorpay/Stripe webhooks are easy to vibe-code wrong. AI will often generate a handler that processes the JSON body without verifying the HMAC signature. Anyone who knows your webhook URL can then forge payment success events. You ship a "free month" to whoever wants one.

**Defense:** Read the webhook handler line by line, *manually*. Test with a forged payload and confirm it's rejected.

### 5.4 Background jobs that silently fail

Reminders, link-expiry checks, cycle rollovers — all of these are scheduled jobs. AI-generated cron handlers tend to swallow errors and report success. A reminder that didn't send is invisible to you until the CA texts "why didn't my client get a reminder yesterday?"

**Defense:**
- Every scheduled job writes to an `event_log` table with `status=success|failure` and an error string.
- A weekly Sunday-night email to your own inbox lists any failures.
- For reminders specifically, log the actual outbound message + timestamp, and surface this in the firm's dashboard so the CA can self-verify.

### 5.5 Timezone math on filing deadlines

GST deadlines are IST. Server logs are UTC. AI-generated date handling is roughly a coinflip. A reminder scheduled for "11 May 2026 evening" might fire at 11:30 PM IST on the 10th, or 5:30 AM IST on the 11th, depending on which side of the AI rolled.

**Defense:**
- All deadlines stored as `date` (no time component) + IST as project convention.
- All scheduled triggers computed in IST explicitly.
- Test once with daylight-saving edge cases (India doesn't have DST, but server timezone changes during cloud provider maintenance will bite).

### 5.6 Migration drift between local and prod

You'll iterate on schema 3–4 times per week early. AI tools encourage `supabase db reset` patterns that work locally and silently corrupt prod data if you don't gate them carefully.

**Defense:** Migrations go through git. Production schema changes happen via PRs to a migrations folder. Period. Even when you're the only developer.

### 5.7 The "AI agreed with me" trap

You will, repeatedly, ask Cursor "is this RLS policy correct?" and it will say yes, because it agrees with the user 80%+ of the time. This is the most insidious failure mode.

**Defense:** For security-critical code, always frame the question as "tell me three ways this could leak" or "act as a pen-tester and find the bug." Asking for confirmation gets confirmation.

---

## 6. Pricing — what to actually charge

The pricing question across the prior reviews has three different answers:

- **Refined PRD:** ₹999/₹2,499 + ₹149/client managed chasing.
- **Founder-review build-readiness doc:** ₹12,999 single-cycle pilot, then ₹2,499/₹4,999/₹8,999 + ₹299/client.
- **Strategy blueprint:** ₹2,499/₹4,999/₹8,999 annual upfront, ₹249/client.

For a solo vibe coder, here is the actually correct answer.

### 6.1 The pilot offer (Days 1–14, locked, no negotiation)

> **FileReady GST Readiness Pilot — ₹12,999 for one full GST filing cycle.**
> Includes: setup of up to 25 clients, checklist templates, upload link generation, managed chasing (done by us), readiness dashboard, full reminder trail, Filing Delay Report, export packet, and a cycle-end wrap call. No subscription. No commitment.

This is the founder-review doc's number and it's right for three reasons:

1. **It's a single, round, defensible price.** Solo CAs negotiate. ₹2,999 + ₹149 × N is negotiable. ₹12,999 is not.
2. **It funds your build week.** Two paid pilots = ₹25,998 = your hosting + tooling + one month of subsistence for the next cycle.
3. **It filters out tire-kickers cleanly.** Anyone who pays ₹12,999 for a one-month pilot is a serious customer.

The strategic review's ₹4,999 setup + ₹249/client × 20 = ₹9,979 produces a similar number but with three line items. Three line items is two negotiations too many for a solo founder.

### 6.2 Post-pilot pricing (Months 2+)

| Tier | Price | Includes |
|---|---|---|
| Starter | ₹2,499/month or ₹24,990/year | Up to 30 active clients, dashboard, upload links, Delay Report, export packet, self-serve |
| Growth | ₹4,999/month or ₹49,990/year | Up to 100 active clients, all Starter features, weekly health-check email, priority WhatsApp support |
| Managed chasing add-on | ₹299/client/month | Available on any tier, only after the 3-cycle pilot period |

**Why these numbers (not the refined PRD's ₹999):**

- ₹999/month for a tool that protects a ₹1.5L/month revenue line is signaling weakness, not affordability. CAs pay ₹2,500/month for Tally licenses without thinking. ₹2,499 sits in the same mental bucket — *real software*.
- Annual billing at ~10× monthly is standard, gives you cash for product investment, and halves churn.
- Drop the "Scale" tier entirely for Year 1. You cannot service 5–15-staff firms solo, and the decoy effect doesn't matter when you have 8 customers.

### 6.3 Managed chasing pricing — ₹299, not ₹149 or ₹249

The strategic review's math is right: at ₹149 you operate at a loss the moment you hire. ₹249 puts you at break-even. ₹299 gives you margin headroom for inflation and the inevitable scope creep.

**But here is the more important point for a solo founder:** you should *not* be optimizing managed chasing for gross margin in Year 1. You should be optimizing it for *fewer customers paying more*, because the constraint is your time, not their wallet. ₹299/client × 80 clients = ₹23,920/month from one firm-worth of chasing labor. That's a real income contribution.

### 6.4 Don't undersell the Delay Report

If you ever want a $9 PDF as an upsell, the Delay Report is it. After Year 1, consider charging ₹499/Delay Report on the Starter plan (free on Growth+). This is the artifact CAs perceive as having direct client-conversation value.

---

## 7. Unit economics for one person (the real version)

The PRD's unit economics use ₹1,000/hour implied founder cost, ₹25k operator cost, etc. Useful for benchmarking. Wrong for solo planning.

Real solo numbers:

| Metric | Value | Reasoning |
|---|---|---|
| Available founder hours/week | 50 | Real, not aspirational. Assumes 7 hours/day × 7 days, less calls and life. |
| Hours/week available for code (non-cycle weeks) | 35 | Outreach + admin + sleep eats 15. |
| Hours/week available for code (cycle weeks, 7th–22nd) | 10–12 | Pilot operations eat the rest. |
| Active build weeks per quarter | ~6 | 12-week quarter, but cycle weeks halve productivity. |
| Hours to ship one full vibe-coded feature (well-scoped) | 8–14 | With AI assistance, including testing. Closer to 14 if it touches auth/RLS. |
| Hours per pilot per cycle (managed chasing, 20–25 clients) | 18–25 | First cycle. Drops to 12–15 by cycle 3. |
| Max pilots before founder breaks | 4 | Hard ceiling on simultaneous concierge. |
| Cash collected at 2 pilots × ₹12,999 | ₹25,998 | One-time, repeatable monthly if pilots renew |
| Cash collected at 4 pilots × ₹12,999 | ₹51,996 | Bandwidth ceiling for solo concierge |

The "fourth pilot" is the trigger to hire — not "₹20k MRR." If you have four firms paying ₹12,999 each (₹51,996 from one cycle), you can afford a ₹25k/month operator with two cycles of runway.

**Renewal scenario (Months 2–3):** 4 pilot firms × ₹4,999 Growth + 4 × 20 clients × ₹299 managed = ₹19,996 + ₹23,920 = **₹43,916 MRR by Month 3.** That's a real number. It assumes 100% pilot-to-renewal conversion, which is unrealistic — at 50% conversion the number is ~₹22k MRR, which is roughly the PRD's original Month 6 target hit in Month 3.

---

## 8. The build order for a solo founder (replaces the 6-sprint plan)

Three gates. Not six sprints.

### Gate 1: Concierge-deliverable (Weeks 1–3, ~80 hours)

The smallest thing you can use to run a paid pilot.

- Auth (Supabase auth, magic link, single role for now).
- Firm + Client tables, with strict RLS tested adversarially.
- Filing Cycle creation (manual, no template logic yet).
- Checklist Item table with `critical` flag.
- **`ReceivedDocument` table with `source` field.**
- Dashboard: list of clients with manual % readiness + Blocked badge.
- **"Mark received" button with file upload — works regardless of where the file came from.**
- Reminder text generator (no deep link yet — just a copy-to-clipboard button).
- Loom-recorded onboarding video (1 hour).

That's it. No upload link for clients yet. No deep link. No export packet. No payment. The pilot CA pays via UPI/Razorpay link manually. You handle all the chasing on WhatsApp. The software is your operational console.

**Ship target:** First pilot live by Day 21.

### Gate 2: Renewable-product (Weeks 4–8, ~120 hours, spread across pilot operations)

The minimum needed for a pilot to *renew* and self-serve.

- No-login tokenized upload link with 30-day expiry middleware.
- Mobile-friendly upload page (works on iPhone/Android browsers — no app).
- WhatsApp deep link generator (wa.me with prefilled missing-items list).
- Reminder log with timestamps and channel.
- **Delay Report (one-click HTML→PDF).**
- Export packet (ZIP with structured folders + README).
- "Open next cycle for all clients" one-click action.
- Weekly Sunday Health Check email.
- A `client_status` toggle (active/dormant) on the client row.
- Audit log on uploads, accept/reject, link extensions, reminders.

**Ship target:** All by Day 60. The first three pilot firms should each have at least one renewal cycle by Day 90.

### Gate 3: Billing + scale (Weeks 9–12, ~80 hours, only if Gate 2 is renewing)

The thing you don't ship unless you have ≥2 paid renewals.

- Razorpay subscription automation (recurring monthly).
- Pricing page + checkout flow.
- Self-serve onboarding (firm creates account, picks plan, pays, creates first client).
- Help docs (5–10 articles, written by you in one weekend).
- The upload-page footer referral badge.
- The post-export referral prompt ("share this with another CA, get a month free").

**Ship target:** By Day 90. If Gate 2's renewals don't materialize, do not build Gate 3 — return to selling.

### Explicitly NOT in V1

The PRD has these in or near must-have. Cut all:

- Custom checklist templates (use defaults; let CAs request changes via WhatsApp; you edit in Postgres).
- Multiple staff roles (single login per firm in V1; add staff in V2).
- Configurable expiry lengths (hardcode 30 days; revisit at customer #10).
- Reminder cadence configuration (you decide; based on what works for your pilots).
- Email reminders (WhatsApp deep link only; email is a Month 4 feature).
- In-app notifications (email is fine).
- Mobile app (never. Not in 2026. Not in 2027.).

---

## 9. The 90-day plan

Compressed to one table. Each row is a week.

| Week | Build | Sell/Operate | Cash | Kill criteria check |
|---|---|---|---|---|
| 1 | Landing page (one-pager). Public demo dashboard URL with fake but realistic data. Loom onboarding video. | Build 50-contact warm list. Send 30 WhatsApp outreach messages. Self-pilot: run your own GST chasing on a friend-CA for the cycle. | 0 | — |
| 2 | Auth + firm/client/cycle tables + RLS tests + Mark received flow. | 5 demo calls. Close 1 pilot. | ₹12,999 | If 0 demos by end of W2, problem is outreach copy. Rewrite. |
| 3 | Dashboard + readiness math + Blocked badge + reminder copy generator. | Onboard pilot 1 (Loom + 10-min Zoom). Close pilot 2. | ₹25,998 | If 0 paid pilots by end of W3, problem is offer. Move to free cycle, charge on renewal. |
| 4 | Upload link + token + expiry + mobile upload page. | Run chasing for pilot 1 + 2. ~40 clients across both. | — | Cycle weeks start (7th–22nd, ish). |
| 5 | WhatsApp deep link generator. Reminder log. | Heavy chasing. Cycle wrap-up for both pilots. | — | — |
| 6 | Delay Report PDF generation. Export packet ZIP. | Cycle wrap calls. Renewal collection. Ask for 2 referrals from each. | ₹25,998 renewals (if both renew) | If 0 renewals, product not delivering. Stop building; debrief in detail. |
| 7 | Audit log. Health check email. `client_status`. "Open next cycle" button. | Outreach to 2 referrals + 20 fresh contacts. | — | — |
| 8 | RLS audit (whole afternoon, pen-tester mindset). Bug fixes. | Pilot 3 + pilot 4 onboarding. | ₹25,998 (2 new pilots) | If solo bandwidth feels near max with 4 pilots, this is the signal to plan operator hire for M4. |
| 9 | Razorpay subscription setup. Self-serve onboarding flow. | Cycle 2 chasing for pilots 1 + 2. Cycle 1 chasing for pilots 3 + 4. | renewals continue | — |
| 10 | Pricing page + checkout. Help docs (5 articles). | Cycle wrap calls × 4. Renewal collection. | renewals | If < 50% renewing past cycle 2, the product isn't sticky. Investigate. |
| 11 | Upload-page footer referral badge. Post-export referral prompt. | Outreach to community (CA Facebook groups, one problem-framing post). | — | First inbound from content? |
| 12 | Polish, bug bash, write the founder essay ("what we learned running 4 paid pilots"). | Hire decision: at ₹50k+ MRR, post a part-time operator role. | — | Decision point: is this a real business or a paid hobby? |

**Cumulative cash target by Day 90:** ₹80k–₹1.2L collected (mix of pilots + renewals + a couple of new pilots in M3). Roughly ₹35–45k MRR run-rate. Below ₹20k MRR by Day 90 means the wedge isn't sharp enough; pause and re-interview 10 CAs.

---

## 10. The risk register (only the ones that actually matter)

Five risks. Ranked by founder-killing potential.

### 10.1 Founder burnout (P ≈ 35% by Month 4)

Most likely failure mode for this exact business. Triggered by simultaneous cycle-week chasing + bug fixing + outreach.

**Mitigation:**
- Hard cap 4 simultaneous pilots until you have an operator.
- Designate the first 4 days of every month as "no outreach, no code" — pure ops and reflection.
- Track your own hours weekly. If you cross 60 hours/week three weeks running, kill the lowest-LTV pilot.

### 10.2 RLS / data leak between firms (P ≈ 10%, impact = total)

Quietly the most expensive risk. Mitigations in Section 5.1. The only risk on this list where the cost of mitigation (10 hours of careful testing) is dwarfed by the cost of incident (everything).

### 10.3 Client upload adoption stays below 30% across all pilots (P ≈ 60%)

This is the kill risk the user's note correctly flagged. Mitigation = the manual fallback flow is the product (Section 3.1). If at the end of cycle 3 across 4 pilots, fewer than 30% of all clients have ever opened the upload link, **that's fine** — as long as the readiness score still works because of `source=manual` entries. The kill threshold is not link adoption; it's dashboard trust.

### 10.4 Pilot churn after cycle 1 (P ≈ 40%)

Two pilots paid; one doesn't renew. Root cause is almost always: the CA expected the tool would also do the filing or also handle bookkeeping. Mitigation = the pilot pitch must be ruthlessly explicit about what FileReady does *not* do.

**Pitch script:** "We do not file your returns. We do not talk to your clients on your behalf. We do not touch Tally. What we do: make sure every document is collected before the 17th, and give you a Delay Report when a client tries to blame you."

### 10.5 Managed chasing becomes the whole business (P ≈ 50%)

This is the user's flagged risk. The 3-cycle contractual clause (Section 3.3) is the only mitigation that has historical evidence of working. Even with it, you should plan as if 50% of customers will end up on managed chasing permanently — and that's *fine* if you've priced it at ₹299/client and your operator economics work. The failure mode is *not* having explicit operator economics, hiring too late, and burning out.

Risks that are NOT on this list but appear in prior reviews:

- DPDPA enforcement → real but 2028+ for SMB CAs.
- Competitor enters → TaxDome won't go downmarket; Indian incumbents (Jamku, CA Office Auto) won't go narrower.
- Razorpay/Supabase outages → real, but no remediation worth the time at <50 customers.

---

## 11. The six artifacts to lock before you write production code

Not new — the founder-review build-readiness doc named these. Reiterating because they are the right list, and you should literally check them off before opening a code editor.

1. **Locked pilot offer** — ₹12,999, one cycle, the exact wording in Section 6.1. Printed, taped above your desk.
2. **Screen-by-screen MVP spec** — list of 8 CA-side screens + 5 client-side screens, sketched on paper, no Figma.
3. **Data model with the `source` field** — Section 4.1's `ReceivedDocument` table is the table the AI will not generate correctly on its own. Write the schema yourself.
4. **Pilot SOP** — 1-page document. The 8 steps from cold reply to cycle wrap call.
5. **Validation script** — the 10 questions from the founder-review doc, used verbatim on every demo call.
6. **Build/no-build gates** — the renewal gate at Day 60 is the only one that matters. Two paid renewals = continue. Zero = pause and re-interview.

If any of these six is missing on Day 1, you're not ready. If all six exist on Day 1, you can start coding tomorrow.

---

## 12. What to do tomorrow morning

In order. No skipping.

1. **Spend two hours rewriting the pilot offer page.** One paragraph. ₹12,999. What's included. What's not. Phone number to WhatsApp. Live by end of day.
2. **Build the 50-contact outreach list.** 20 warm (people who know you), 20 lukewarm (mutual connections), 10 cold (ICAI directory). Spreadsheet, name + phone + relationship.
3. **Record the 18-minute Loom onboarding video** — *using mockups*. The first version is throwaway; it forces you to define the onboarding flow precisely.
4. **Run yourself through the workflow as Client Zero.** Pick one friendly accountant. Tell them you'll handle their next GST cycle for free as a test. Use Google Sheets + WhatsApp Business + UPI. Take notes on every keystroke.
5. **Send 10 outreach messages by end of day 1, 20 by end of day 2, 30 by day 3.** No pitch on first message. "I'm building a tool to fix WhatsApp document chaos before GST deadlines. 15-minute call this week?"
6. **Schedule your first 5 demo calls in week 2.** Block out the slots before you have the demos. The constraint of empty calendar slots will force you to fill them.

Do not open a code editor for the first 4 days. Do not architect the database. Do not pick a tech stack (it's Next.js + Supabase + Tailwind + Razorpay — the answer is already chosen). Do not write a feature spec.

The only thing that produces signal in week 1 is reply rate from outreach.

---

## 13. Closing founder note

The PRD is a 7/10 strategy document and a 5/10 execution document for a solo founder. Every prior review treated it as if it were the latter. The user's synthesis correctly identified the four execution gaps — client upload adoption, the Delay Report as a named artifact, the managed-chasing transition contract, and DPDPA as a 2027 play, not a Day 1 weapon.

What this review adds on top:

- The calendar is the binding constraint, not money.
- The RLS layer is where the company dies; vibe coding does not get a pass here.
- The build order is three gates, not six sprints — and Gate 1 is just "concierge tool."
- The Delay Report is not a feature, it's the renewal mechanism.
- Manual fallback is not a fallback, it's the primary data path for cycle 1.
- Your bandwidth is the ceiling on customer count until Month 4–5; price accordingly.
- The 3-cycle transition clause is paperwork, not strategy — write it into the contract and move on.

The single most important thing this document tells you is in Section 5: write your own RLS policies, test them adversarially, run a two-firm leak test on every deploy. Do that one thing right, and most of the other risks are recoverable.

The single most important thing about *running* this business is: stop reviewing. The PRD is done. This review is the last review. The next document you read should be the response from the first CA you message tomorrow.

---

*Prepared as a solo-founder-lens overlay on PRD v1, the Strategic Commercialization Blueprint, the Founder Review & Build Readiness Decision, and the parameter scorecard. May 2026.*
