# The First AE Call — The Hanover Insurance Group

Product marketing take-home, prepared for Jack Mackey.

*Time spent: about 2h50m against the 3h cap. Where I ran out of road, I've said so rather than padded.*

---

## The short version

- Hanover has already built AI that reads and summarizes long claims documents. Their COO said so on the Q1 earnings call. The competitor here is their own roadmap.
- So the pitch can't be "we read your documents." It has to be about the thing summarization doesn't fix: which document has a clock running on it.
- That argument belongs in the loss line, not the expense line. Their expense ratio is bad for reasons claims mail can't fix. Their liability reserves are the pressure point.
- The asset I'd build is a worksheet, not a one-pager, because a worksheet audits their process instead of describing our capability. You can't rebut an audit of your own workflow with a slide about your roadmap.
- Notch's biggest gap at this account is evidence. I've flagged where I'd close it and what happens if we don't.

---

## Before Part 1: what changes the pitch

### Hanover has already built a version of what we're selling

This is the most important fact on the call, and it reframes everything else.

On their Q1 2026 earnings call, COO and CEO-elect Dick Lavey described two systems already running. The first is what he called an "ingestion and triage agent" — software that receives incoming documents, sorts them, and pulls out the key information. The second is a set of agents that read long claims files and medical records and summarize them:

> "These documents can be 100 to 300 pages long. What used to take hours now takes minutes."

CEO Jack Roche, on the same call, described this as an "enterprise ingestion foundation" already in use across underwriting, customer service, and claims. Their May 2026 investor deck lists "Document Summarization" and "AI-Enabled Triage" as done or in progress. They've also licensed a vendor, Foundation AI, to pull data out of unstructured documents.

In short: they can already read a 200-page file and tell you what's in it.

So the competitor on this call isn't FurtherAI or Liberate. It's Hanover's own roadmap. If the AE opens with "we can read your documents," he's answering a question their COO has already told investors he solved.

### One prep note on the title

Hanover has no VP of Claims Operations. The work sits with two SVPs of Claims: Carmen Sharp, who owns claim intake and compliance, and Kiran Mallavarapu, who owns strategy, analytics, and vendor selection.

Which one the contact reports to is worth knowing in the first five minutes. Mallavarapu was a legal executive at Liberty Mutual and sits on the advisory boards of two legal-document-automation companies, so he already knows this category well, and every soft claim will get priced accordingly.

---

## Part 1 — Landscape

### The vendors

The brief names two. Three others matter more.

| Vendor | What they actually do | Threat |
|---|---|---|
| **FurtherAI** | Reads applications for the teams that write policies | Low |
| **Liberate** | Handles claim calls and texts by voice and chat, not documents | Low |
| **Roots (Bevaya)** | Sorts and files claim documents. Already in Guidewire's app store | High |
| **Indico Data** | Same job as Roots. Guidewire is an investor | Medium |
| **CCC** | Already reads demand packages. Hanover almost certainly pays them today | High |
| **Hanover's own team** | Already built it | Highest |

The two named in the brief aren't really competing for this work. FurtherAI sells to the people who write policies, not the people who handle claims — a different buyer with a different budget. Liberate does phone and text conversations. Both compete for the same executive's attention without competing for the same job.

The ones to worry about are the ones that never show up as a bid. Roots is already listed in Guidewire's app store, which is where a carrier that has run Guidewire since 2007 goes looking for vendors. CCC almost certainly has a contract already — roughly 80% of Hanover's auto damage claims settle through their appraisal system — so adding CCC's demand-package product is a purchase order, not a procurement process. And Hanover's own team can simply extend what they've built.

### Claims that have become wallpaper

- **"Purpose-built for insurance."** Liberate, FurtherAI, Roots and Notch all say a version of it on their homepages. Nobody running a 1,400-person claims department is shopping for that.
- **One big percentage with nothing behind it.** Liberate publishes both 80% and 88% for the same metric on two different pages. FurtherAI's "90% of claims automated" turns out, in its own body copy, to mean 90% of *intake*. This buyer knows that 90% of the easiest 10% is 9%.
- **"99% accuracy."** Always measured on the vendor's own test files. Texas regulators put the risk on the carrier anyway: they are "responsible for the accuracy of the data used in… claims handling – even if the data is provided by a third party." Only accuracy on *their* documents counts.
- **"Full audit trail."** Said by everyone, defined by no one. What regulators actually ask for is per-document proof of the date received, processed, and mailed. Nobody offers that specifically.
- **"Deployed in weeks."** Notch's own site gives three different numbers — 4–6 weeks, 3–6 weeks, and "as little as 7 weeks." Anyone who has installed software at a carrier knows the delay is the security review, not the build.

### Open ground a challenger could own

- **The deadline, not the document.** Every vendor sorts documents by what they *are*. Nobody sorts them by what's about to *expire*. Only two companies are anywhere near this.
- **Reading less, not more.** Everyone advertises volume: "1,500+ document types," "nearly 1.5 million pages." Nobody offers to deliberately skip most of it — which is the only pitch that works on a buyer whose COO has already claimed the summarizing win.
- **Proof of when it arrived.** Every vendor's story starts once the document is already in a queue. Nobody sells evidence of when it landed and who touched it, which is exactly what a regulator's audit asks for.
- **The exception queue.** Nobody says what happens to the documents the system won't touch, or admits that automating the easy ones dumps everything hard onto your best adjusters.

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
