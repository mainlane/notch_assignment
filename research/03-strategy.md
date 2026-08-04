# The strategy — v2, revised after research

**What changed:** research overturned the framing. Two findings did it.

---

## Finding 1 — The Hanover has already built this. For underwriting.

They are not a greenfield "we have no AI" buyer. On the record:

- **Dick Lavey**, COO and **CEO-elect** (Q1 2026 earnings call): *"this idea of in the underwriting space,
  probably the most impactful, that and claims, but this **ingestion and triage agent**, that will help us
  receive, codify, and synthesize submissions"*
- **Lavey, same call**: *"we have agents that are built to help us synthesize really complex contracts,
  **medical records, claims files**, kind of searching for and summarizing specific answers to critical
  questions… **These documents can be 100 to 300 pages long. What used to take hours now takes minutes.**"*
- **Jack Roche**, CEO: *"Built on an **enterprise ingestion foundation**, now used across many underwriting,
  customer service, and claims operations, these capabilities continue to scale."* And: *"We are
  intentionally building **reusable AI capabilities** for the most common enterprise tasks to **reduce
  complexity**."*
- Q2 2026: a named product — ***"our proprietary AI-driven tool, Triage Pro"*** — for underwriting submissions.
- May 2026 investor deck p.21 lists, under For Employees: *"Claims System (CMX) / Microsoft Copilot /
  **Document Summarization** / Workflow Automation / **AI-Enabled Triage**"* — already executed or in progress.
- **"Transformation 2030"** — a compensation-scored AI program in the 2026 proxy. Lavey owns it.
- Guidewire **ClaimCenter in production since 2007**. Duck Creek Policy since 2018. Microsoft Power Platform
  CoE. ~$45M/yr in technology partnerships.

**Implication: the competitor is not FurtherAI or Liberate. It is Hanover's own roadmap.** Q3 2025 coverage
noted the intake engine's *"modular architecture, which enables future scalability and can be extended into…
even claims over time."* The objection that kills this deal is **"why isn't this a use case on the platform
we already built?"** — and a CEO publicly committed to *reducing complexity* is the argument against adding
a vendor.

### The reframe this forces — and it is much stronger than what I had
Submission intake and claims intake look like the same machine. They are optimizing for opposite things.

> **Submission triage ranks by opportunity. Claims triage has to rank by consequence.**
> Lavey said it himself: *"70,000 submissions in E&S last year, a portion of which is frankly missed
> opportunity because of underwriter capacity."* Missed submission = lost opportunity. Missed demand letter
> = bad-faith verdict. **A model tuned to surface your best submissions will happily bury a time-limit demand,
> because on every feature that model was trained to weight, that document looks like low-value inbound mail.**

This is respectful (credits a real achievement), specific to them (their own earnings calls), and it converts
build-vs-buy from a cost question into a **design question**. It is the whole call.

---

## Finding 2 — Their intake fragmentation is publicly documented. By them.

Hanover's own agent-facing "Claim Leadership Contacts" PDFs, **updated 1/2026**, on sites.hanover.com:

- **5 intake modalities**: My Hanover Policy portal, no-login web form, Hanover Mobile, agent portal (TAP), phone
- **≥7 distinct claims email boxes**: `firstreport@`, `SPACCTCLAIM@`, `AFFINITYCLM@`, `incidents@`,
  `lawyerclaim@`, `cawcplhreq@`, and **`msuarez@hanover.com`** — an individual employee's mailbox published as
  an intake channel for Architects & Engineers PL
- **≥8 published fax lines**, still promoted in Jan 2026

**The single best detail in the entire research pack:**
> Fax **508-926-5660** is designated for ***"non-first reports"*** and is shared across **PIP/MedPay, Bodily
> Injury, BI–General Liability, Property, Workers' Comp, Subrogation-Recovery, Marine, Appraisal, Auto
> Physical Damage, and Auto Theft & Total Losses** — ten-plus queues on one fax line.

"Non-first reports" is exactly the supplemental flow: medical records, estimates, **demand packages, suit
papers**. And the A&E claim guide instructs: *"Please complete and send BY EMAIL to… msuarez@hanover.com…
**ATTACH COPIES OF ALL SUIT PAPERS, DEMAND LETTERS OR OTHER CLAIM DOCUMENTS**."*

**You do not have to assert the ordering problem. You can point at their own published PDF.** A time-limit
demand faxed to 508-926-5660 lands in an undifferentiated queue behind an auto glass appraisal. If the A&E
mailbox owner is on vacation, a demand letter waits.

> ⚠️ Handle with care. This is evidence, not a gotcha. Used as "look how bad your process is," it humiliates
> him and the call is over. Used as *"this is what every carrier's intake looks like, including ours before we
> fixed it — the question is which of these paths a time-limit demand can take"* it is the most credible thing
> the AE could possibly say.

---

## Finding 3 — The "why now," and it is not efficiency

The claims org is **already performing**: 1,400 professionals, 325k claims paid/yr, **71% NPS**, ~80% of auto
physical damage settled by virtual appraisal, combined ratio 91.2% (record Q2). **A well-run claims shop
delaying a year is the rational default.** Efficiency arguments lose to that.

What does not lose to it: **the volume shock is coming from the other side of the table.** EvenUp
(*"Proactive AI for Personal Injury Firms"*) and its category industrialize the production of demand packages —
medical chronologies, itemized specials, cross-referenced exhibits — at a marginal cost approaching zero.

> **The intake process was designed for a world where producing a demand package took a paralegal three
> weeks. That world is ending. Your inbound volume and document density are about to be set by someone
> else's software.**

That is the "why now" that survives a CFO holding a 30.3% expense-ratio target.

---

## The wedge (final)

**Order, not speed** — but framed through build-vs-buy, not vendor-vs-vendor.

> "You've already built ingestion and triage, and it works. Extending it to claims looks like a configuration
> project. I think it's a different problem — because submission triage ranks by opportunity and claims triage
> has to rank by consequence. That's the conversation I'd like to have."

**Runner-up, rejected:** "capacity without headcount." Most crowded claim in the category; competes with
fifteen other efficiency projects; invites a feature-and-price bake-off against two vendors — the fight a
challenger with no US carrier reference should not pick. Also: they have ~4,900 employees, **all US-based**,
no offshore captive, and a claims org already hitting its numbers. Efficiency is not the sore spot.

---

## Positioning statement

**Thesis:**
> Claims doesn't have a document problem. It has an ordering problem.

**Formal:**
> For claims operations leaders at carriers whose inbound documents arrive through every channel at once,
> **Notch is the intake layer that reads every document on arrival and orders the work by consequence rather
> than by arrival time.** Unlike document AI built for submission intake — which is tuned to surface
> opportunity — Notch is tuned to surface exposure: the time-limit demand, the statutory clock, the coverage
> signal, before they age. It runs inside the carrier's own SOPs with full traceability, and its agents never
> make coverage or legal decisions. They make sure the right file reaches the right adjuster while there is
> still time to act.

---

## Three core messages
*Architecture: what's different → why it's safe → why it's easy to start.*

**1. Order, not speed.** *"Your queue is sorted by when things arrived, not by what they cost you."*
→ Proof: *"email and document packet intake, hierarchical classification, **time-sensitive demand detection,
deadline prioritization**."* The only fact-sheet line no competitor's public copy claims.

**2. Inside your rules, not on top of them.** *"It runs your SOPs. It doesn't have opinions about coverage."*
→ Proof: *"Agents do not make adjudication or legal decisions… **deterministic validation layers, configurable
guardrails (based on the customer's SOPs), and full traceability**."* This is what survives the compliance
review — and Hanover already has an "AI Governance and Model Oversight" function to satisfy.

**3. One workflow, six weeks, provable.** *"Don't bet the department. Prove it on one document type."*
→ Proof: *"**4-6 weeks average to production for first workflow**"* + Guidewire/Duck Creek integration + SOC 2
Type 2 / ISO 27001 / US-only residency.

---

## What I deliberately chose not to say
1. **The autonomous-resolution, repeat-caller and CSAT numbers.** Contact-center proof in a claims-liability
   conversation. "70-73% autonomous resolution" also contradicts the strongest line on the sheet — that agents
   do not make adjudication decisions — and a sharp buyer will catch both in one meeting.
2. **Phoenix Insurance, unprompted.** Only insurance logo, and every instinct says lead with it. But it is an
   investor-customer in a different regulatory regime, and volunteering it invites *"so you have no US carrier
   references"* on a first call. Use the substance of Gil Tamir's explainability requirement; hold the logo
   until he asks for references.
3. **"The AI Operating System for Regulated Industries."** On a first call about a specific document problem,
   a horizontal category pitch signals *not a claims specialist* — and to a CEO publicly committed to *reducing
   complexity*, "operating system" sounds like more complexity. Land the platform as the reason to expand.
4. **Competitive attacks on the other two vendors.** He has not formed comparisons yet, and attacking first
   tells him what to go ask them.

---

## Part 1 — the landscape scan writes itself, and it has a real finding

**The two vendors the assignment named are both mis-cast for this deal.**
- **FurtherAI** — *"Trusted AI for Insurance Professionals"* / *"Domain-specific AI for insurers, MGAs, and
  brokers."* $25M Series A (a16z, Oct 2025). Every named logo is an MGA, broker or program manager — Leavitt
  Group, McGowan Excess Casualty, Euclid, Accelerant, Upland, RMA, Novacore. **Not one carrier claims
  department.** Distribution/underwriting-side.
- **Liberate** — *"The Most Trusted AI in Insurance"* / *"Insurance-native AI agents for sales, servicing, and
  claims."* $50M Series B (Battery, Oct 2025, $300M post). Modalities are **voice, SMS, email, digital** —
  conversational FNOL capture, **not inbound document triage**. Named carriers are small/mid personal lines
  (Branch, Indigo, Allied Trust, Signature). Competes for the same budget line and sponsor, not the same workload.

**The four that actually matter here** (this is the "find two more yourself" answer, and they are *more*
relevant than the two named):
1. **Hanover's own internal build** — the real incumbent.
2. **Roots Automation / Bevaya** — Guidewire-validated Document Indexing Accelerator, live on the ClaimCenter
   Marketplace **Jan 7 2026**; "classify 70+ document types at 98%+, extract directly into ClaimCenter";
   claims 3 of the top 5 P&C carriers. For a ClaimCenter shop since 2007, the Marketplace *is* the discovery
   channel. Rebranded to Bevaya May 2026.
3. **Indico Data** — *"automating the ingestion and orchestration of underwriting, claims and servicing work."*
   **Guidewire is an investor.** Allstate, Markel, Everest, BHSI logos.
4. **Hyland OnBase** — the sleeper. Ready-for-Guidewire ClaimCenter integration, AI document classification
   added Feb 2026, agentic document processing June 2026. If Hanover already owns it, it is a licensed,
   integrated, zero-procurement competitor.

**Wallpaper** (each verifiable in the corpus with named vendors + quotes): human-in-the-loop; "99%/98%
accuracy" with no named document set; cycle-time reduction; "purpose-built for insurance"; SOC 2 as a claim;
"seamless Guidewire integration" unqualified; "autonomous/agentic." Notch's own copy is guilty of at least
three — worth saying out loud.

**Open ground:** (a) ordering by consequence rather than throughput; (b) the exception queue — nobody publishes
what happens to documents the system won't touch, or that automation concentrates the residual onto your best
adjusters; (c) the plaintiff-side volume shock as the "why now"; (d) proof denominated in *deadlines met*
rather than *documents processed*.

---

## Part 3 — the asset

**A first-call plan whose centerpiece is a co-built evaluation scorecard.**

The AE asked two questions — "what do I say" and "what do I bring" — and they are different artifacts. You get
one. "What do I bring" is the weaker: a first call has not earned a leave-behind, and one-pagers get forwarded
and misread by people who weren't in the room.

Notch is 1 of 3 and cannot win in 45 minutes. But it can shape the criteria the other two get measured against
— **and, more importantly, the criteria the internal build gets measured against.** So the asset structures
the conversation *and* contains one page the AE walks him through: *"here are the four questions I'd ask all
three of us, and your own team."*

Rejected alternative to name in the doc: the **battlecard**. Wrong tool for call one — it fights comparisons
the buyer has not made yet, and the real competitor isn't on it.
