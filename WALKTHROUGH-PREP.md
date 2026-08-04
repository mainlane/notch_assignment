# Walkthrough prep — NOT part of the submission

They said: *"We will spend 30-45 minutes walking through your thoughts together. Expect questions about
what you rejected, not just what you kept."* That is where this is won or lost.

---

## 1. Terminology you must be able to define cold

If you can't define it under questioning, don't say it. These are the ones that expose an outsider.

**LAE is not the expense ratio.** In GAAP, loss adjustment expense sits inside the **loss & LAE ratio**
(Hanover: 60.5%). The **expense ratio** (31.1%) is DAC amortisation, commissions, and other operating
expense. Anyone who offers to "improve your expense ratio" by taking work out of the claims department has
never read a P&C income statement. **This is exactly why the submission argues the loss line, not the
expense line — if asked, that's the answer.** If they push to ALAE/ULAE: for statutory Schedule P, 1998
forward, the terms are **DCC and A&O**.

**"Adjudication" is not a P&C word.** It's health / utilisation-review vocabulary. In P&C you make a
**coverage determination**, a **liability decision**, and you **set reserves**. Notch's fact sheet says
"agents do not make adjudication decisions" — fine as a disclaimer, wrong as a description of the work.
The submission only ever uses it inside a direct quote. Keep it that way when speaking.
*Related trap:* never cite **California SB 1120** ("AI can't deny claims") at a P&C carrier. It governs
health care service plans and disability insurers in utilisation review. It does not touch them.

**The four demands are not synonyms.**
- **Time-limited demand** — any offer that expires by its terms.
- **Policy-limits demand** — defined by *amount*.
- **Stowers demand** — Texas term of art; requires all three *Garcia* prongs (within coverage, within
  limits, terms an ordinarily prudent insurer would accept).
- **Holt demand** — the Georgia analog, now governed by O.C.G.A. § 9-11-67.1.

**Missing a deadline is not bad faith.** It is a *predicate fact*, not a cause of action. It matters only
if the claimant obtains an excess judgment, the insured (or claimant as assignee) sues, and a fact-finder
concludes a prudent insurer would have accepted. **Overstate this and they'll assume you overstate
everything.** The precise version earns credit: *Florida § 627.4137 was not touched by the 2022–23 tort
reform; the ninety-day safe harbour is § 624.155(4).*

**The sender is a claimant's attorney.** Third party, adverse to their insured, whose satisfaction is not
a KPI. Any CSAT/NPS framing for this workflow reveals a support-ticket business — which is precisely the
argument the submission makes.

**FNOL is not supplemental document intake.** FNOL is first notice. The 400-page medical-and-demand packet
that arrives in month nine is not FNOL. Conflating them is the most common insurtech error.

*Smaller tells:* "Ready for Guidewire" is a specific validation programme with a Marketplace listing, not a
generic integration. Never write "adjustor." Don't treat carriers and MGAs as buying the same way.

---

## 2. The ten questions, hardest last

**10. "Which fact-sheet numbers did you not use, and why?"**
→ Baseline question. Answer is Part 2's omissions section. Lead with: the autonomous-resolution figure comes
from a *voice* FNOL deployment on 15–20 minute phone calls.

**9. "Why not lead with FNOL voice, where we have an actual case study with actual metrics?"**
→ Because the scenario is inbound documents, and FNOL voice is a different workload with a different buyer.
Also, honestly: the metrics are better there, and that's the temptation to resist. Using strong proof for
the wrong problem is how you lose a claims buyer in minute four.

**8. "Our own numbers disagree across our own site. What's your governance fix, and what do you tell the AE
who's already used 87% in three decks?"**
→ One source of truth with an owner, a dated provenance note per claim (what workload, what denominator,
which customer), and a quarterly review. For the AE: you don't retract publicly, you re-issue with the
denominator attached, because a number that survives "of what?" is worth more than a bigger number that doesn't.

**7. "We have no named insurance customer. Phoenix is an investor. Build messaging that survives that."**
→ Three substitutes for a logo: (a) anonymous-but-specific — *"I can't name them, here's exactly what they
do and what changed"*; (b) risk reversal — Notch already offers $0 until 30% autonomous resolution within 90
days, which is comfort a reference can't give; (c) **the MGA history** — Notch held US insurance licences and
bound policies in 45 states with HSB/Munich Re. *"We were an insurance company before we were an AI company"*
is a US regulatory proof point no Israeli logo can provide, and it's currently buried on a blog.

**6. "You want us to lead with demand-letter triage. We have no product page, no case study, no metric. Are
you writing a check product can't cash?"**
→ **Answer honestly — this is the strongest question and the honest answer is the good one.** Yes, if it's
pitched as a capability claim. No, if it's pitched as a diagnostic frame plus a shadow-run measurement,
which is exactly how the asset is built. The AE never asserts recall; he asks for their number and proposes
to measure. What Product must ship first: a recall figure on a named document set from the unnamed US carrier
deployment. Fallback if they don't: the frame still wins the first call, but you cannot win a bake-off against
CLARA or CCC Medhub on it, and I'd rather say that in week one than at the reference check.

**5. "Roots is Guidewire-validated in ClaimCenter since January. Indico has Guidewire as an investor.
What beats them in a Guidewire shop today?"**
→ Nothing, on their axis — so don't compete on it. Concede validation, then move the axis: they classify and
extract into ClaimCenter, which Hanover partly already does. Neither sells ranking by consequence or arrival
provenance. Long term, Marketplace validation is a channel and should be on the roadmap; the submission names
it as priority 5 for exactly this reason.

**4. "Our pricing is per ticket. What's a 'resolution' in a document workflow?"**
→ I don't have a defensible answer, which is why the asset deliberately keeps pricing off call one. Bringing
an undefined unit to a buyer who measures LAE per claim is a maths argument you lose in real time. Candidate
units to test with customers: per document with a deadline surfaced, per packet processed to a decision-ready
state, or per file-hour saved against a measured baseline. This is a pricing-and-packaging workstream, not a
messaging fix.

**3. "Our JD says 'AI agents that resolve customer support end-to-end.' Our URLs are
/ai-customer-support/insurance. Sequence the migration."**
→ Week one: nothing on the site changes; CX is where the revenue is and you don't strand it. What changes is
internal — proof-point provenance, and a claims-side page that doesn't end at "underwriter receives structured
file." Month six: insurance becomes a named vertical with its own proof, CX becomes a *proof source* rather
than the headline, and the category claim earns its way up. You never remove the CX story; you stop letting it
be the first thing a claims buyer sees.

**2. "Why do they buy anything at all? And if the answer is tail risk, why does a CFO holding a 30.3%
expense-ratio target fund it from the loss budget?"**
→ Because that's where the money actually is. Their expense ratio is structurally worse than industry for
distribution reasons they can't centralise away from — you won't fix 31.1% with claims mail. Their loss & LAE
ratio is *better* than industry, which means the conventional levers are exhausted and what's left is the
tail. And the tail is in their own filings: umbrella/GL reserves +31% in two years, commercial auto +18%, both
developing adversely. The purchase isn't justified by cost per touch; it's justified by one avoided excess
verdict. **The honest caveat: this is a harder sale, with a longer approval chain, and it needs the Chief
Claims Officer and probably Legal. That's a real cost of the strategy and worth conceding.**

**1. "Everything depends on 'the second use case is a configuration, not a rebuild' — which appears in one
blog post. If it's false, what survives?"**
→ If it's false, the *platform* argument dies and the **4–6 week deployment claim dies with it** — those are
the same claim wearing two hats. What survives: the wedge itself (ranking by consequence is a product-design
argument, not a platform argument), the governance messaging, and the shadow-run motion. What I'd retract:
anything implying cheap expansion to a second workflow. How I'd find out in two weeks — not by asking Product,
who will say yes. I'd ask **Solutions/Delivery** for the actual hours logged on the second workflow at the
three most recent customers, and whether a forward-deployed engineer was on-site. The number is in someone's
timesheet.

---

## 3. The kill list — bring this unprompted

They told you what they're grading. Volunteer a short list of what you'd change:

- **Three sets of numbers that don't reconcile** across Notch's own properties: 20M interactions (homepage)
  vs 10M+ (/llm-information); 70–73% vs 67–87% vs "70% to 85%" resolution; 4–6 vs 3–6 vs 7 weeks deployment.
- **The Platform video contradicts the fact sheet.** On-screen: *"Coverage decision, reserves and fraud check
  → Approve, deny, or escalate."* Fact sheet: *"agents do not make adjudication or legal decisions."* A claims
  VP will reconcile these out loud if you don't.
- **The document-ingestion page is written for underwriting** — example workflow ends at "underwriter receives
  structured file," headline metric is conversion rate — and it carries a live typo ("Underwiting").
- **The best US proof point is buried on an SEO comparison page**: a major US carrier doing time-demand triage.
- **Phoenix is presented without the investor relationship attached**, while the CEO has already disclosed it
  to Calcalist. Disclose first or don't raise it.

Say this plainly and without relish. The point isn't that you found flaws; it's that you know which ones cost
deals and in what order you'd fix them.

---

## 4. If you get stuck

Three sentences that are always available and always true:

- *"I don't know — here's how I'd find out."* (Then name the actual source: Solutions' timesheets, the
  customer's recall number, Hanover's LAE per claim.)
- *"That's the strongest argument against my pick, and here's the cost I accepted."*
- *"I had two hours. That was the trade I made, and this is what I'd have done with more."*

They wrote the time cap into the brief and asked you to name what you'd cut. Using that is compliance with the
assignment, not an excuse.

## 5. The one thing to remember

You are not going to out-domain a claims veteran, and you shouldn't try. What you can demonstrate is that you
reached a defensible point of view on an unfamiliar domain in two hours, and that you know exactly where your
own argument is weak. **Every opinion in the submission carries its own evidence** — when pushed, point at the
evidence, not at your experience. That's the move that works regardless of years in seat, and it's the same
move a founding PMM makes every week.
