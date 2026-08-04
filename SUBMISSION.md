# The First AE Call — The Hanover Insurance Group

**Product Marketing Take-Home · Prepared for Jack Mackey**

*Time spent: ~2h50m against a 3h cap. Where I ran out of road, I've said so rather than padding.*

---

## A note on the premise, before Part 1

Two things I checked early, because both change the work:

**There is no "VP of Claims Operations" at The Hanover.** The two people who own this workload are **Carmen Sharp, SVP Claims** — whose remit includes *"new claim intake, claims administrative support, compliance and QA for all lines"* — and **Kiran Mallavarapu, SVP Claims** (strategy, analytics, vendor management, SIU; formerly EVP Legal at Liberty Mutual; sits on the advisory boards of LegalMation and Neota, both legal-document-automation companies). I've written to the role as briefed, but the AE's first five minutes should establish which of these two the contact reports into. If it's Mallavarapu, this buyer evaluates document AI recreationally and every soft claim gets priced accordingly.

**Hanover is not a greenfield buyer, and this is the single most important fact on the call.** Their COO and CEO-elect, Dick Lavey, on the Q1 2026 earnings call:

> *"this **ingestion and triage agent**, that will help us receive, codify, and synthesize submissions"*

> *"we have agents that are built to help us synthesize really complex contracts, **medical records, claims files**… **These documents can be 100 to 300 pages long. What used to take hours now takes minutes.**"*

CEO Jack Roche, same call: *"Built on an **enterprise ingestion foundation**, now used across many underwriting, customer service, and claims operations."* And: *"We are intentionally building **reusable AI capabilities**… to **reduce complexity**."* Their May 2026 investor deck lists "Document Summarization" and "AI-Enabled Triage" as already executed or in progress (p.21). They have licensed Foundation AI for unstructured document extraction. ClaimCenter has been in production since 2007.

So the competitor on this call is not FurtherAI or Liberate. **It is Hanover's own roadmap**, and any pitch that opens with "we can read your documents" is answering a question their COO has already told investors he solved.

---

## Part 1 — Landscape scan

### The vendors, briefly

I looked at the two named plus the players I think are actually in this room.

**FurtherAI** — *"Trusted AI for Insurance Professionals."* $25M Series A (a16z, Oct 2025). Every named logo on their site is an MGA, broker, or program manager: Leavitt Group, McGowan Excess Casualty, Euclid, Accelerant, Upland, RMA, Novacore. **Not one carrier claims department.** They list claims; they sell submission processing. Low threat here.

**Liberate** — *"Insurance-native AI agents for sales, servicing, and claims."* $50M Series B (Battery, Oct 2025, $300M post). Modalities are voice, SMS, email, digital. This is conversational FNOL capture, not inbound document triage. Real threat, but positional: they compete for the same budget line and the same executive sponsor, not the same workload. Note **Marcus Ryu, Guidewire's co-founder, sits on their board** — that buys meetings Notch cannot.

**The two I'd add, and I think they matter more than the two named:**

**Roots Automation (now Bevaya)** — their Document Indexing Accelerator was **Guidewire-validated and live on the ClaimCenter Marketplace on 7 January 2026**: *"classify more than 70 document types with 98%+ accuracy and extract data directly into ClaimCenter."* For a shop that has run ClaimCenter for nineteen years, the Marketplace *is* the discovery channel. This is the most likely other vendor on the list.

**Indico Data** — *"automating the ingestion and orchestration of underwriting, claims and servicing work."* **Guidewire is an investor.** Allstate, Markel, Everest, BHSI as logos.

**And two nobody counts as vendors, which is why they win:** Hanover's own internal build, and **CCC's Medhub for Casualty**, which is purpose-built for *"workflows supporting the evaluation of demand packages."* Given ~80% of Hanover's auto physical damage is settled via virtual appraisal, CCC is almost certainly already under contract — making "add Medhub to the existing agreement" a procurement-free path that can kill this deal without ever appearing as a competitive bid.

### Claims that have become wallpaper

- **"Purpose-built / insurance-native AI."** Liberate: *"Insurance-native AI agents."* FurtherAI: *"insurance in its DNA."* Roots: *"trained on 300M+ insurance documents."* Notch: *"AI Built for Regulated Industries."* Nobody in a 1,400-person claims org is shopping for domain understanding.
- **A single percentage called "resolution" or "automation," with no denominator.** Liberate publishes **80%** and **88%** for the identically-labelled metric on two different pages. FurtherAI headlines *"90% of claims automated"* while the body of the same page says *">90% of **intake** runs automatically."* This buyer knows 90% of the easiest decile is 9%.
- **"99% / 95% accuracy."** Universal, and always on the vendor's corpus. Texas Bulletin B-0036-20 is the reason it's worthless: carriers are *"responsible for the accuracy of the data used in… claims handling – even if the data is provided by a third party."* The carrier eats your error, so only accuracy on *their* documents counts.
- **"Full audit trail / every decision explainable."** Said by everyone, defined by no one. The concrete version nobody offers: NAIC Model 902 §4 requires each document be noted *"as to date received, date processed or date mailed."*
- **"Deployed in weeks."** Notch's own site says 4–6 weeks, 3–6 weeks, and "as little as 7 weeks" in three places. Anyone who has lived a Guidewire program knows the binding constraint is third-party risk review, not vendor build time.

### Where a challenger could own ground

- **The clock, not the content.** Every vendor's atomic unit is the *document* — classify it, extract it. The unclaimed unit is the *obligation*: which of these has a statutory clock running, and how many hours are left. Contested by exactly two (CLARA's July 2026 DocIntel Pro release, CCC's Medhub) and nobody else.
- **Selectivity instead of comprehensiveness.** Owl: *"It reads what no one has time to read."* Wisedocs: *"1,500+ medical document types."* Hyperscience: *"nearly 1.5 million pages."* Everyone sells volume as virtue. Nobody sells *we deliberately ignore most of it* — which matters here, because Lavey has already publicly claimed the summarization win.
- **Arrival provenance as a compliance artifact.** Every vendor's story begins once the document is already in a queue. Nobody sells proof of *when it arrived and who touched it* in a form that survives a market conduct exam.
- **The exception queue.** Nobody publishes what happens to the documents the system won't touch — or admits that automation concentrates the residual onto your best adjusters.

---

## Part 2 — The message

### Positioning statement

> **Claims doesn't have a document problem. It has an ordering problem.**
>
> For claims leaders whose inbound documents arrive through every channel at once, **Notch is the intake layer that orders work by consequence rather than by arrival time.** Unlike document AI built for submission intake — which is tuned to surface *opportunity* — Notch is tuned to surface *exposure*: the time-limited demand, the statutory clock, the coverage signal, before they age. It runs inside the carrier's own SOPs with full traceability, and its agents never make coverage or legal decisions. They make sure the right file reaches the right adjuster while there is still time to act.

**The strategic bet in one line: the clock, not the content — and it belongs in the loss line, not the expense line.**

Here is why I'd bet the call on that. Hanover's expense ratio is 31.1% against an industry 25.2%, and it is structurally worse for distribution reasons — 33 offices across 23 states and an independent-agency promise they can't centralize away from. **You will not fix that with claims mail, and pitching efficiency into it is how you lose.** Their loss & LAE ratio is 60.5% against an industry 71.2% — far *better*, which means the conventional levers are already exhausted. The remaining lever in a best-in-class loss ratio is the tail. And the tail is visible in their own filings: umbrella/GL gross reserves went **$662.9M → $753.9M → $869.9M, up 31% in two years**, commercial auto up 18%, both developing adversely and subsidized by favorable Specialty development. Roche: *"The severity of liability cases… are **dramatically higher than they were historically**."*

Submission triage ranks by *opportunity* — Lavey said it plainly, *"70,000 submissions in E&S last year, a portion of which is frankly missed opportunity because of underwriter capacity."* Claims triage has to rank by *consequence*. **A model tuned to surface your best submissions will happily bury a time-limited demand, because on every feature that model was trained to weight, that document looks like low-value inbound mail.** That is the one thing an ingestion foundation built for summarization does not address, and it is why this is a different problem rather than a configuration project.

### Three core messages

**1. Order, not speed — the clock is the unit of triage.**
*"Your queue is sorted by when things arrived, not by what they cost you."*
**Proof:** *"email and document packet intake, hierarchical classification, **time-sensitive demand detection, deadline prioritization**."* This is the only line on the fact sheet no competitor's public copy claims.
**Why it lands:** Georgia's O.C.G.A. § 9-11-67.1 gives ≥30 days to accept; California CCP § 999.1 gives 30–33. Miss one and the policy limit stops being a ceiling — *First Acceptance v. Hughes*, $25K limits, $5.3M judgment; *Harvey v. GEICO*, $100K limits, $9.2M, **despite the carrier tendering limits two days after the accident**, because of one mishandled request inside the file.

**2. Inside your rules, not on top of them.**
*"It runs your SOPs. It doesn't have opinions about coverage."*
**Proof:** *"Agents do not make adjudication or legal decisions… **deterministic validation layers, configurable guardrails (based on the customer's SOPs), and full traceability**."*
**Why it lands:** the NAIC Model Bulletin's proportionality factor (iii) is literally *"the extent to which humans are involved in the final decision-making process."* Massachusetts and Michigan — Hanover's two largest states at 8.0% and 18.7% of NPW — have both adopted it. A narrow scope mechanically reduces *their* compliance burden. This is a gate-opener, not a wedge; deploy it in the back half.

**3. Prove it before you buy it — on your documents, against your adjusters.**
*"Run it in shadow mode on 90 days of closed files. If it doesn't beat your current surface time, we've cost you nothing."*
**Proof:** *"4–6 weeks average to production for first workflow,"* SOR integration, SOC 2 Type 2 / ISO 27001 / US-only residency.
**Why it lands:** NAIC Model Bulletin §3.4 names *"measuring performance against expert review"* as acceptable validation — so the pilot design is itself a compliance artifact they need whether or not they buy Notch. This is the message I'd fight hardest to keep, for a reason I'll come to.

### Three things I deliberately chose not to say

**1. "70–73% autonomous resolution," "33% reduction in repeat callers," "15–20% CSAT/NPS improvement."** These are contact-centre metrics — the autonomous-resolution figure comes from a *voice* FNOL deployment on 15–20 minute phone calls. Carrying a voice containment rate into a document-triage conversation is the single most damaging move available. Worse, "autonomous resolution" directly contradicts the best line on the fact sheet — that agents don't make adjudication decisions — and a sharp buyer catches both in one meeting. Sharpest specific: Hanover publishes a **71% claims NPS** on p.23 of its own investor deck. Offering a 15–20% NPS lift to a 71-NPS claims org proves you didn't read it.

**2. Phoenix Insurance, unprompted.** It's the only insurance logo and every instinct says lead with it. But it's an investor-customer under a single national regulator, in compulsory motor, sold direct — about as far from US complex liability as P&C gets. Volunteering it invites *"so you have no US carrier references"* on a first call, and Notch's own CEO has already told Calcalist *"Phoenix, which is also an investor."* If the buyer's analyst finds that sentence after the AE presented it as arm's-length proof, a weak reference becomes a trust problem. Use the substance of Gil Tamir's standard — explain every decision, keep it under control, trust that it's consistently accurate — as the bar Notch invites judgment against. Disclose the investor relationship first or don't raise it.

**3. "The AI Operating System for Regulated Industries" — and the whole platform argument.** This is genuinely Notch's strongest structural case against point solutions. It is also, *at this account*, the argument against buying Notch: Roche has publicly committed to *reusable capabilities* that *reduce complexity*. Leading with "operating system" hands them their own rebuttal and routes the AE to the innovation team instead of a business owner. Hold it for call three, after someone in claims owns a metric.

---

## Part 3 — The asset

**What I'd build: "The Ten-Day Clock" — a one-page, two-sided first-call working page.**
Side A is buyer-facing and gets filled in *during* the call. Side B is the AE's operating instructions.

**Why this format over the alternatives.** The AE asked two questions — what do I say, and what do I bring — and they're normally two artifacts. Here one object does both, because the page *is* the sequence: he works down it rather than memorising it. More importantly, it's the only format that survives *"we already built this."* A one-pager, a talk track, and a battlecard are all ways of **describing a capability** — and the moment the AE describes document ingestion, Lavey's *"what used to take hours now takes minutes"* is already the answer. A worksheet doesn't describe a capability; **it audits a process**, and you can't rebut an audit of your own workflow with a slide about your roadmap. It also converts Notch's biggest weakness into an advantage: a worksheet needs no reference customer, because its persuasive force comes from Hanover's own published intake architecture and from the blanks the VP can't fill. The proof is the buyer's silence, not Notch's logo wall.

**I rejected the battlecard.** It fights comparisons this buyer hasn't made yet, it tells him what to go ask the other two, and the competitor it needs to beat — the internal build — can't be attacked on a card without insulting the person across the table.

---

### SIDE A — buyer-facing

**The frame.** *A time-limited demand with a ten-day response window arrives at The Hanover through at least six channels, one of which is a fax line shared by ten claim queues. Everything that happens after that is a race nobody is currently timing.*

**What changed on the other side of the table.** *(Deliberately about the market, not about them — this is what makes it safe to say to a stranger in the first ten minutes.)*
EvenUp: ~$385M raised, >$2B valuation, **10,000 cases processed weekly** across 2,000+ plaintiff firms. Their own headline metric is **"+69% Likelihood of Hitting Policy Limit."** Add Supio ($91M) and Eve ($164M, 1,400+ firms). **Roughly $640M of venture capital is now deployed specifically to increase the volume, polish and page-density of what lands in your adjusters' queues.** The cost of *producing* a well-built demand package has gone to nearly zero. The cost of *reading* one has not.

**The path a demand takes today — fill this in with me.**
1. Arrival channel mix — portal / `firstreport@hanover.com` / fax 800-399-4734 / **fax 508-926-5660** ("non-first reports," shared across PIP/MedPay, BI, GL, property, WC, subrogation, marine, appraisal, APD, total loss) / agent via TAP / mail → ____%
2. Hours from arrival to association with the correct claim file → ____
3. Who reads page 1 first → ____
4. How a ten-day deadline buried on page 84 of a 200-page packet surfaces today → ____
5. Time-limited demands received per month, against 325,000 claims a year → ____
6. How you'd know today if one was missed → ____

*(Every channel above is from Hanover's own agent-facing Claim Leadership Contacts sheets, updated 1/2026, and their published claim guides — including the A&E instruction to email **"ALL SUIT PAPERS, DEMAND LETTERS OR OTHER CLAIM DOCUMENTS"** to `msuarez@hanover.com`, an individual employee's mailbox.)*

**Three questions worth asking all three vendors — and your own team.**
1. Not "what's your accuracy" but **"what's your recall on the documents that carry a deadline, measured on our files against our adjusters?"** Precision is a cost story; recall is the liability story, and they are not the same number.
2. **"What happens to the documents you're not confident about — where do they queue, and who ends up holding them?"**
3. **"What evidence do you produce, per document, of date received and date actioned?"** *(NAIC Model 902 §4 — and in May 2026 the California DOI cited State Farm for 398 violations across 114 of 220 sampled files, every one of them timeliness.)*

**The ask.** Not a demo. A 90-day shadow run on closed files: Notch scores them, nobody acts on the output, and we compare surface-time against what actually happened. Under NAIC Model Bulletin §3.4, *"measuring performance against expert review"* is validation you need for your AIS program regardless of what you buy.

### SIDE B — AE operating notes

**Open with (verbatim):** *"Before I tell you anything about us — I read your Q1 call. Dick Lavey said you've got agents summarising 200-page claims files and what took hours now takes minutes. So I don't think you have a document-reading problem. I think you might have a different one, and I'd like ten minutes to find out if I'm wrong."*

**Kill list — do not say:** autonomous resolution · repeat callers · CSAT/NPS · 20M interactions · "AI Operating System" · "purpose-built for insurance" · 99% accuracy · Phoenix (unless asked, and then disclose the investment first) · any competitor's name.

**Three landmines, with the honest answer:**
- *"We already have an enterprise ingestion foundation. Why wouldn't we just extend it?"* — **"You probably should, for summarisation. My question is narrower: was it tuned to rank by opportunity or by consequence? Because those weight the same document differently."** Do not fight this objection; scope around it.
- *"Who else in P&C runs this in production? Name one."* — **"In claims, in the US, I can't name one. There's a major US carrier doing time-demand triage on our platform that I can describe but not name. That's the honest answer, and it's why I'm proposing you measure us on your own closed files rather than take a reference on faith."** This is Notch's weakest moment; the only thing that survives it is not flinching.
- *"Roots has a Guidewire-validated ClaimCenter accelerator. Do you?"* — **"Not today."** Then move to the shadow run.

**Exit criteria — this call succeeded if:** you have their number for line 5, the name of whoever owns intake, and a date for the shadow-run scoping session. Nothing else counts.

---

## Wrap-up

### If I had a week instead of two hours, in order

1. **Close the evidence gap that decides this deal.** Notch's demand-detection capability has no product page, no case study, no metric, and one anonymous sentence repeated across four blog posts — while CLARA shipped a productised version in July 2026 and CCC's Medhub is aimed at the same workflow. I'd spend day one with the team behind that unnamed US carrier deployment getting a recall number, a document mix, and permission for an anonymised proof point. **Without it, this frame wins a first call and loses a bake-off**, and I'd rather say that now than discover it at the reference check.
2. **Reconcile the contradictions before a buyer finds them.** The Platform video shows *"Coverage decision, reserves and fraud check → Approve, deny, or escalate"* on screen, which a claims VP will read against *"agents do not make adjudication or legal decisions."* Deployment time is quoted three different ways; interaction counts two ways. These are cheap to fix and expensive to be caught on.
3. **Build the claims-side story that doesn't exist.** The public document-ingestion page is written for underwriting — the example workflow ends at *"underwriter receives structured file"* and the headline metric is conversion rate. Same engine, wrong buyer. This is a page, not a repositioning.
4. **Decide the unit of proof, then instrument it.** "Deadlines surfaced before X hours remaining" is a metric Notch could own and nobody publishes. Define it, get one customer to validate it, put it on the site.
5. **Guidewire Marketplace validation.** For a ClaimCenter shop of nineteen years this is a channel, not a badge — and it's the specific thing Roots has and Notch doesn't.
6. **Then** the durable assets: a discovery guide, the shadow-run playbook as a repeatable motion, and a competitive brief that treats the internal build as the primary competitor.

### How I used AI

Heavily, and it's most of why this fits in the time box. I used Claude to run a parallel research fleet — roughly a dozen agents across Notch's live site, competitor copy, Hanover's 10-K, proxy, investor deck and four earnings-call transcripts, NAIC and state DOI primary sources, and case law — with a standing instruction to quote verbatim, cite a URL, and mark anything unverified rather than fill the gap. I then ran an adversarial pass in the voice of a sceptical claims VP against my own draft, which is what killed my first wedge (a cost-per-touch efficiency story) and surfaced the loss-ratio-versus-expense-ratio argument that replaced it.

What I did **not** delegate: the choice of wedge, the decision to omit the contact-centre metrics, and the judgment that Hanover's internal build is the real competitor. The research surfaced the Lavey quotes; deciding they reframed the entire call was mine.

**Where I ran out of road.** I could not access the two product videos (Vimeo blocks automated access), so Part 2 is written from the fact sheet and public site only — if the Platform video contradicts the "no adjudication decisions" line as the still frames suggest, message 2 needs rework. I did not model the ROI case; I'd want Hanover's LAE-per-claim before putting a number in front of a CFO who has publicly declined to give forward expense guidance. And I have not verified whether Notch can ingest a **fax** queue — which matters, because fax 508-926-5660 is demonstrably where Hanover's supplemental documents arrive, and the fact sheet says "email and document packet intake." That's a question for the AE to ask internally before the call, not a claim to make on it.
