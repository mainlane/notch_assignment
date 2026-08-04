# The First AE Call — The Hanover Insurance Group

Product marketing take-home, prepared for Jack Mackey.

*Time spent: about 2h50m against the 3h cap. Where I ran out of road, I've said so rather than padded.*

---

## The short version

- Hanover has already built document ingestion and triage, and their COO said so on the Q1 earnings call. The competitor on this call is their own roadmap.
- So the pitch can't be "we read your documents." It has to be about the thing summarization doesn't fix: which document has a clock running on it.
- That argument belongs in the loss line, not the expense line. Their expense ratio is bad for reasons claims mail can't fix. Their liability reserves are the pressure point.
- The asset I'd build is a worksheet, not a one-pager, because a worksheet audits their process instead of describing our capability. You can't rebut an audit of your own workflow with a slide about your roadmap.
- Notch's biggest gap at this account is evidence. I've flagged where I'd close it and what happens if we don't.

---

## Before Part 1: two things I checked

Both of these change the work, so I want them stated up front rather than buried.

### There is no VP of Claims Operations at Hanover

The brief names one. The org chart doesn't have one. Two people own this workload:

**Carmen Sharp, SVP Claims.** Her remit covers "new claim intake, claims administrative support, compliance and QA for all lines."

**Kiran Mallavarapu, SVP Claims.** Strategy, analytics, vendor management, SIU. Formerly EVP Legal at Liberty Mutual. He also sits on the advisory boards of LegalMation and Neota, both legal-document-automation companies.

I've written to the role as briefed. But the AE should establish in his first five minutes which of these two his contact reports into. If it's Mallavarapu, he is talking to someone who evaluates document AI recreationally, and every soft claim will get priced accordingly.

### Hanover already built this

This is the single most important fact on the call, and it reframes everything.

Dick Lavey, their COO and CEO-elect, on the Q1 2026 earnings call:

> "this ingestion and triage agent, that will help us receive, codify, and synthesize submissions"

> "we have agents that are built to help us synthesize really complex contracts, medical records, claims files… These documents can be 100 to 300 pages long. What used to take hours now takes minutes."

CEO Jack Roche, on the same call, described an "enterprise ingestion foundation, now used across many underwriting, customer service, and claims operations," and said Hanover is "intentionally building reusable AI capabilities… to reduce complexity."

Their May 2026 investor deck lists "Document Summarization" and "AI-Enabled Triage" as executed or in progress (p.21). They've licensed Foundation AI for unstructured document extraction. ClaimCenter has been in production since 2007.

So the real competitor here isn't FurtherAI or Liberate. It's Hanover's own roadmap. Any pitch that opens with "we can read your documents" is answering a question their COO has already told investors he solved.

---

## Part 1 — Landscape scan

### Who's actually in the room

I looked at the two vendors named in the brief, plus three more I think matter more.

| Vendor | What they actually sell | Threat on this call |
|---|---|---|
| **FurtherAI** | Submission processing. $25M Series A (a16z, Oct 2025) | Low |
| **Liberate** | Voice/SMS/email FNOL capture. $50M Series B (Battery, Oct 2025) | Positional |
| **Roots Automation (Bevaya)** | Guidewire-validated ClaimCenter document indexing | High |
| **Indico Data** | Claims and underwriting ingestion. Guidewire is an investor | Medium |
| **CCC Medhub / internal build** | Demand-package evaluation, and Hanover's own team | Highest |

A few notes on why I've scored them that way.

**FurtherAI lists claims but sells submissions.** Every named logo on their site is an MGA, broker, or program manager — Leavitt Group, McGowan Excess Casualty, Euclid, Accelerant, Upland, RMA, Novacore. Not one carrier claims department.

**Liberate is a real threat, just not a direct one.** Voice and SMS FNOL capture is conversational, not inbound document triage, so they compete for the same budget line and the same executive sponsor without competing for the same work. Worth knowing: Marcus Ryu, Guidewire's co-founder, sits on their board, which buys meetings Notch can't get.

**Roots is the one I'd actually worry about.** Their Document Indexing Accelerator went live on the Guidewire ClaimCenter Marketplace on 7 January 2026, promising to "classify more than 70 document types with 98%+ accuracy and extract data directly into ClaimCenter." For a shop that's run ClaimCenter for nineteen years, the Marketplace *is* the discovery channel. If there's a third vendor on this buyer's list, it's probably this one.

**And the two that can kill the deal without ever showing up as competitors** are Hanover's internal build and CCC's Medhub for Casualty, which is purpose-built for "workflows supporting the evaluation of demand packages." Roughly 80% of Hanover's auto physical damage settles through virtual appraisal, so CCC is almost certainly already under contract. That makes "just add Medhub to the existing agreement" a procurement-free path to no.

### What every vendor says, so none of it lands

**"Purpose-built for insurance."** Liberate says "insurance-native AI agents." FurtherAI says "insurance in its DNA." Notch says "AI Built for Regulated Industries." Nobody running a 1,400-person claims org is shopping for domain understanding.

**One big percentage, no denominator.** Liberate publishes both 80% and 88% for the same metric on two different pages. FurtherAI headlines "90% of claims automated" while the body of that same page says ">90% of *intake* runs automatically." This buyer knows that 90% of the easiest decile is 9%.

**"99% accuracy."** Universal, and always measured on the vendor's own corpus. Texas Bulletin B-0036-20 is why it's worthless: carriers are "responsible for the accuracy of the data used in… claims handling – even if the data is provided by a third party." The carrier eats your error. Only accuracy on *their* documents counts.

**"Full audit trail."** Everyone says it, nobody defines it. The concrete version, which nobody offers, is what NAIC Model 902 §4 actually requires: each document noted "as to date received, date processed or date mailed."

**"Deployed in weeks."** Notch's own site says 4–6 weeks in one place, 3–6 in another, and "as little as 7 weeks" in a third. Anyone who's lived through a Guidewire program knows the binding constraint is third-party risk review, not vendor build time.

### Where a challenger could own ground

**The clock, not the content.** Every vendor's atomic unit is the document: classify it, extract it. Nobody has claimed the *obligation* — which of these has a statutory clock running, and how many hours are left. Only two players are anywhere near this (CLARA's July 2026 DocIntel Pro, and CCC's Medhub).

**Selectivity over comprehensiveness.** Owl sells "it reads what no one has time to read." Wisedocs sells "1,500+ medical document types." Hyperscience sells "nearly 1.5 million pages." Everyone sells volume as a virtue. Nobody sells deliberately ignoring most of it — which matters here specifically, because Lavey has already publicly claimed the summarization win.

**Arrival provenance.** Every vendor's story starts once the document is already sitting in a queue. Nobody sells proof of when it arrived and who touched it, in a form that survives a market conduct exam.

**The exception queue.** Nobody publishes what happens to the documents the system won't touch, or admits that automating the easy ones concentrates everything hard onto your best adjusters.

---

## Part 2 — The message

### Positioning statement

> **Claims doesn't have a document problem. It has an ordering problem.**
>
> For claims leaders whose inbound documents arrive through every channel at once, Notch is the intake layer that orders work by consequence rather than by arrival time. Unlike document AI built for submission intake — which is tuned to surface *opportunity* — Notch is tuned to surface *exposure*: the time-limited demand, the statutory clock, the coverage signal, before they age. It runs inside the carrier's own SOPs with full traceability, and its agents never make coverage or legal decisions. They make sure the right file reaches the right adjuster while there's still time to act.

### Why I'd bet the call on this

The instinct with any claims automation pitch is to sell efficiency. At Hanover that's the wrong line on the income statement, and I think it's how you lose the deal.

Their expense ratio is 31.1% against an industry 25.2%. That looks like an opportunity until you understand *why* it's high: 33 offices across 23 states and an independent-agency promise they can't centralize away from. It's structural. You will not fix it with claims mail, and offering to try tells the buyer you don't understand their business.

Meanwhile their loss and LAE ratio is 60.5% against an industry 71.2% — dramatically *better*, which means the conventional levers there are already pulled. What's left in a best-in-class loss ratio is the tail. And the tail is visible in their own filings: umbrella and GL gross reserves went from $662.9M to $753.9M to $869.9M, up 31% in two years. Commercial auto is up 18%. Both are developing adversely, currently subsidized by favorable Specialty development. Roche's own words: "The severity of liability cases… are dramatically higher than they were historically."

That's the pressure point, and it's where the clock argument lives. Submission triage ranks by opportunity — Lavey said as much, describing "70,000 submissions in E&S last year, a portion of which is frankly missed opportunity because of underwriter capacity." Claims triage has to rank by consequence instead.

Here's the crux: a model tuned to surface your best submissions will happily bury a time-limited demand, because on every feature that model was trained to weight, that document looks like low-value inbound mail. That's the gap an ingestion foundation built for summarization doesn't close, and it's why this is a genuinely different problem rather than a configuration project.

### Three core messages

**1. Order, not speed. The clock is the unit of triage.**

*Say it as:* "Your queue is sorted by when things arrived, not by what they cost you."

*Proof:* the fact sheet's "email and document packet intake, hierarchical classification, time-sensitive demand detection, deadline prioritization." That last phrase is the only line on the sheet no competitor's public copy claims.

*Why it lands:* Georgia's O.C.G.A. § 9-11-67.1 gives at least 30 days to accept. California CCP § 999.1 gives 30–33. Miss one and the policy limit stops being a ceiling. In *First Acceptance v. Hughes*, $25K limits produced a $5.3M judgment. In *Harvey v. GEICO*, $100K limits produced $9.2M — despite the carrier tendering limits two days after the accident, because of one mishandled request inside the file.

**2. Inside your rules, not on top of them.**

*Say it as:* "It runs your SOPs. It doesn't have opinions about coverage."

*Proof:* "Agents do not make adjudication or legal decisions… deterministic validation layers, configurable guardrails (based on the customer's SOPs), and full traceability."

*Why it lands:* the NAIC Model Bulletin's proportionality factor (iii) is literally "the extent to which humans are involved in the final decision-making process." Massachusetts and Michigan — Hanover's two largest states, at 8.0% and 18.7% of net written premium — have both adopted it. Narrow scope mechanically reduces *their* compliance burden. This is a gate-opener rather than a wedge, so I'd deploy it in the back half of the call.

**3. Prove it before you buy it, on your documents, against your adjusters.**

*Say it as:* "Run it in shadow mode on 90 days of closed files. If it doesn't beat your current surface time, we've cost you nothing."

*Proof:* "4–6 weeks average to production for first workflow," system-of-record integration, SOC 2 Type 2, ISO 27001, US-only data residency.

*Why it lands:* NAIC Model Bulletin §3.4 names "measuring performance against expert review" as acceptable validation. So the pilot design is itself a compliance artifact they need whether or not they buy Notch. Of the three, this is the message I'd fight hardest to keep — for a reason I'll come back to in the wrap-up.

### Three things I deliberately left out

**The contact-centre metrics.** "70–73% autonomous resolution," "33% reduction in repeat callers," "15–20% CSAT/NPS improvement." The autonomous-resolution figure comes from a *voice* FNOL deployment on 15–20 minute phone calls. Carrying a voice containment rate into a document-triage conversation is probably the single most damaging move available on this call. It also contradicts the best line on the fact sheet — that agents don't make adjudication decisions — and a sharp buyer catches both in one meeting.

The sharpest specific: Hanover publishes a 71% claims NPS on p.23 of its own investor deck. Offering a 15–20% NPS lift to a 71-NPS claims org proves you didn't read it.

**Phoenix Insurance, unprompted.** It's the only insurance logo, and every instinct says lead with it. But it's an investor-customer, under a single national regulator, in compulsory motor, sold direct. That's about as far from US complex liability as P&C gets. Volunteering it invites "so you have no US carrier references" on a first call. And Notch's own CEO has already told Calcalist that it's "Phoenix, which is also an investor" — so if the buyer's analyst finds that sentence after the AE presented it as arm's-length proof, a weak reference becomes a trust problem.

What I would use is the substance of Gil Tamir's standard: explain every decision, keep it under control, trust that it's consistently accurate. That's a bar Notch can invite judgment against. But disclose the investor relationship first, or don't raise it at all.

**"The AI Operating System for Regulated Industries," and the whole platform argument.** This is genuinely Notch's strongest structural case against point solutions. It's also, *at this account specifically*, an argument against buying Notch. Roche has publicly committed to reusable capabilities that reduce complexity. Leading with "operating system" hands them their own rebuttal and routes the AE to the innovation team instead of a business owner. Hold it for call three, once someone in claims owns a metric.

---

## Part 3 — The asset

### What I'd build

**"The Ten-Day Clock" — a one-page, two-sided first-call working page.** Side A is buyer-facing and gets filled in *during* the call. Side B is the AE's operating instructions.

The AE asked two questions — what do I say, and what do I bring — and those are normally two separate artifacts. Here one object does both, because the page *is* the sequence. He works down it instead of memorizing it.

But the real reason for this format is that it's the only one that survives "we already built this." A one-pager, a talk track, and a battlecard are all ways of describing a capability, and the moment the AE describes document ingestion, Lavey's "what used to take hours now takes minutes" is already the rebuttal. A worksheet doesn't describe a capability. It audits a process, and you can't rebut an audit of your own workflow with a slide about your roadmap.

It also turns Notch's biggest weakness into an asset. A worksheet needs no reference customer, because its persuasive force comes from Hanover's own published intake architecture and from the blanks the buyer can't fill. The proof is his silence, not our logo wall.

**I rejected the battlecard.** It fights comparisons this buyer hasn't made yet, it tells him what to go ask the other two vendors, and the competitor it most needs to beat — the internal build — can't be attacked on a card without insulting the person across the table.

---

### Side A — buyer-facing

**The frame.**

*A time-limited demand with a ten-day response window arrives at The Hanover through at least six channels, one of which is a fax line shared by ten claim queues. Everything that happens after that is a race nobody is currently timing.*

**What changed on the other side of the table.**

*(Deliberately about the market, not about them. That's what makes it safe to say to a stranger in the first ten minutes.)*

EvenUp has raised roughly $385M at a $2B+ valuation and processes 10,000 cases weekly across 2,000+ plaintiff firms. Their own headline metric is "+69% Likelihood of Hitting Policy Limit." Add Supio ($91M) and Eve ($164M, 1,400+ firms).

That's roughly $640M of venture capital deployed specifically to increase the volume, polish, and page-density of what lands in your adjusters' queues. The cost of *producing* a well-built demand package has gone to nearly zero. The cost of *reading* one has not.

**The path a demand takes today — fill this in with me.**

1. Arrival channel mix — portal / `firstreport@hanover.com` / fax 800-399-4734 / fax 508-926-5660 ("non-first reports," shared across PIP/MedPay, BI, GL, property, WC, subrogation, marine, appraisal, APD, total loss) / agent via TAP / mail → ____%
2. Hours from arrival to association with the correct claim file → ____
3. Who reads page 1 first → ____
4. How a ten-day deadline buried on page 84 of a 200-page packet surfaces today → ____
5. Time-limited demands received per month, against 325,000 claims a year → ____
6. How you'd know today if one was missed → ____

*Every channel above comes from Hanover's own agent-facing Claim Leadership Contacts sheets (updated 1/2026) and published claim guides — including the A&E instruction to email "ALL SUIT PAPERS, DEMAND LETTERS OR OTHER CLAIM DOCUMENTS" to `msuarez@hanover.com`, an individual employee's mailbox.*

**Three questions worth asking all three vendors, and your own team.**

1. Not "what's your accuracy," but **"what's your recall on the documents that carry a deadline, measured on our files against our adjusters?"** Precision is a cost story. Recall is the liability story. They are not the same number.
2. **"What happens to the documents you're not confident about — where do they queue, and who ends up holding them?"**
3. **"What evidence do you produce, per document, of date received and date actioned?"** (NAIC Model 902 §4. And in May 2026 the California DOI cited State Farm for 398 violations across 114 of 220 sampled files, every one of them timeliness.)

**The ask.** Not a demo. A 90-day shadow run on closed files: Notch scores them, nobody acts on the output, and we compare surface-time against what actually happened. Under NAIC Model Bulletin §3.4, "measuring performance against expert review" is validation they need for their AIS program regardless of what they buy.

### Side B — AE operating notes

**Open with, roughly verbatim:**

*"Before I tell you anything about us — I read your Q1 call. Dick Lavey said you've got agents summarizing 200-page claims files and what took hours now takes minutes. So I don't think you have a document-reading problem. I think you might have a different one, and I'd like ten minutes to find out if I'm wrong."*

**Do not say:** autonomous resolution · repeat callers · CSAT/NPS · 20M interactions · "AI Operating System" · "purpose-built for insurance" · 99% accuracy · Phoenix (unless asked, and then disclose the investment first) · any competitor's name.

**Three landmines, with the honest answer to each:**

*"We already have an enterprise ingestion foundation. Why wouldn't we just extend it?"*
→ "You probably should, for summarization. My question is narrower: was it tuned to rank by opportunity or by consequence? Because those two weight the same document very differently." Don't fight this objection. Scope around it.

*"Who else in P&C runs this in production? Name one."*
→ "In claims, in the US, I can't name one. There's a major US carrier doing time-demand triage on our platform that I can describe but not name. That's the honest answer, and it's why I'm proposing you measure us on your own closed files rather than take a reference on faith."
This is Notch's weakest moment on the call. The only thing that survives it is not flinching.

*"Roots has a Guidewire-validated ClaimCenter accelerator. Do you?"*
→ "Not today." Then move straight to the shadow run.

**This call succeeded if** you leave with their number for line 5, the name of whoever owns intake, and a date for the shadow-run scoping session. Nothing else counts.

---

## Wrap-up

### If I had a week instead of two hours

**1. Close the evidence gap that decides this deal.** Notch's demand-detection capability has no product page, no case study, no metric, and one anonymous sentence repeated across four blog posts. Meanwhile CLARA shipped a productized version in July 2026 and CCC's Medhub targets the same workflow. I'd spend day one with the team behind that unnamed US carrier deployment, getting a recall number, a document mix, and permission for an anonymized proof point. Without it, this frame wins a first call and loses a bake-off — and I'd rather say that now than discover it at the reference check.

**2. Reconcile the contradictions before a buyer finds them.** The Platform video shows "Coverage decision, reserves and fraud check → Approve, deny, or escalate" on screen, which a claims VP will read directly against "agents do not make adjudication or legal decisions." Deployment time is quoted three different ways; interaction counts two ways. These are cheap to fix and expensive to get caught on.

**3. Build the claims-side story that doesn't exist yet.** The public document-ingestion page is written for underwriting — the example workflow ends at "underwriter receives structured file" and the headline metric is conversion rate. Same engine, wrong buyer. That's a page, not a repositioning.

**4. Decide the unit of proof, then instrument it.** "Deadlines surfaced before X hours remaining" is a metric Notch could own and nobody currently publishes. Define it, get one customer to validate it, put it on the site.

**5. Guidewire Marketplace validation.** For a ClaimCenter shop of nineteen years, this is a channel, not a badge. It's also the specific thing Roots has and Notch doesn't.

**6. Then the durable assets:** a discovery guide, the shadow-run playbook as a repeatable motion, and a competitive brief that treats the internal build as the primary competitor.

### How I used AI

Heavily, and it's most of the reason this fits in the time box.

I used Claude to run a parallel research fleet — about a dozen agents across Notch's live site, competitor copy, Hanover's 10-K, proxy, investor deck and four earnings-call transcripts, NAIC and state DOI primary sources, and case law. Standing instruction to every agent: quote verbatim, cite a URL, and mark anything unverified rather than fill the gap.

I then ran an adversarial pass in the voice of a skeptical claims VP against my own draft. That's what killed my first wedge — a cost-per-touch efficiency story — and surfaced the loss-ratio-versus-expense-ratio argument that replaced it.

What I didn't delegate: the choice of wedge, the decision to omit the contact-centre metrics, and the judgment that Hanover's internal build is the real competitor. The research surfaced the Lavey quotes. Deciding they reframed the entire call was mine.

### Where I ran out of road

I couldn't access the two product videos, since Vimeo blocks automated access. So Part 2 is written from the fact sheet and public site only. If the Platform video does contradict the "no adjudication decisions" line the way the still frames suggest, message 2 needs rework.

I didn't model the ROI case. I'd want Hanover's LAE-per-claim before putting a number in front of a CFO who has publicly declined to give forward expense guidance.

And I haven't verified whether Notch can ingest a **fax** queue. That matters, because fax 508-926-5660 is demonstrably where Hanover's supplemental documents arrive, and the fact sheet only says "email and document packet intake." That's a question for the AE to ask internally before the call, not a claim to make on it.
