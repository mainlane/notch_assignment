# My walkthrough — in my own words

This is the version I actually say out loud. Plain language, short sentences,
nothing in here I can't explain if someone stops me.

Built as I talked it through. `WALKTHROUGH-SCRIPT.md` is the strategy behind it;
this is the spoken version.

---

## TWO RULES FOR THE WHOLE CONVERSATION

### Rule 1 — diagnosis is not a landing

Every time I trail off and think *"I don't know where to go from here"* — it's
because I stopped at the diagnosis and never delivered the turn.

**Get to "so the pitch has to be this instead."**

### Rule 2 — don't say what I concluded, say what I checked

If I feel like I'm reading the document aloud, it's because I am. They've already
read it. The walkthrough is the *reasoning that produced it.*

Every section is the same shape:

> the obvious answer was X → so I went and checked → here's what I found → so I went
> with Y instead

Two checks that came back no, one thing that came back yes, then a decision. That
shape works for the intro, for "why this angle," for Part 3, and for every rejected
item.

---

## THE INTRO

### Beat 1 — who I am, and the rule

> "Before we get started I just want to be upfront — I'm not from insurance. I've
> worked around it, I'm at Parloa and we obviously have a lot of insurance
> customers, but that's more on the customer service AI side of things. It's not
> claims.
>
> So I set this up so I wouldn't have to fake it. Basically one rule: everything in
> the doc has to be something I can say out loud and defend. If I couldn't verify
> it, I cut it or I flagged it."

⚠️ **Don't drop the rule.** "I'm not from insurance" on its own is an apology. The
rule is what turns it into a method.

### Beat 2 — what I thought the answer was

> "And before I did any research I wrote down what I thought the answer was going to
> be. I put it in the README on purpose, because I wanted an initial hypothesis I
> could check myself against. What I wrote was — this is an efficiency story. Cost
> per touch, hours saved. Basically, what does it cost every time a person has to
> handle a piece of paperwork, and how do we get that number down?
>
> That turned out to be wrong."

### Beat 3 — STOP

Don't fill the silence. They'll ask what it was.

### Beat 4 — why it died

Three reasons, in this order. The third one turns into the pitch.

> "A couple of things. One, it's the obvious answer. After I did the research, every
> vendor in this space is already saying it — so the buyer isn't going to hear that
> as a differentiator.
>
> Two, their costs are high for a reason. They've got thirty-three offices across
> twenty-three states, and that's so they stay close to the agents who sell their
> policies. That's on purpose, it's not waste. So offering to fix it kind of says
> you didn't understand the business.
>
> But the real problem is that it's a phone support way of thinking. It counts how
> many things you handle, not what they're worth. So a lawyer's letter with a ten
> day deadline, and a repair estimate from a body shop — those both count as one
> thing. Same weight. Which means if you build a system to get that number down,
> what you actually end up with is something that's really fast at not noticing
> which piece of paper is the dangerous one.
>
> And that's the actual problem. So the thing I started with was basically the thing
> causing it."

⚠️ **Land the payoff.** The lawyer's letter / repair estimate setup is only half of
it. It has to arrive at *"fast at not noticing which piece of paper is the dangerous
one."*

### Beat 5 — STOP again

### Beat 6 — the pivot

This is the landing. The intro isn't finished without it.

> "Because Hanover already built AI that reads long claims documents. Their COO said
> it on the Q1 earnings call — medical records, claims files, a hundred to three
> hundred pages, what used to take hours now takes minutes.
>
> So the pitch can't be 'we can read your documents.' They already do that. It has
> to be the part that reading doesn't solve — which is, which document has a
> deadline on it."

Then stop and let them pick where to go.

### Notes on delivery

- **Two silences in ninety seconds** — after "that turned out to be wrong," and
  after "the thing causing it." They're doing work. Every question they ask after
  that is one I already have an answer to.
- **Don't lead with AI.** It's in the wrap-up of the doc and I have a good answer
  ready if they ask. Volunteering it in sentence two puts the conversation on
  authorship before I've shown any judgment.
- **Parloa is not a credential.** It's where my wrong instinct came from. Framing it
  as "but I'm a little bit familiar with insurance" is the worst of both — it
  weakens the rule and invites "familiar how?"
- **"Customer service AI side of things"** — keep that phrasing. Better than
  "contact center," which is jargon.

---

## STUFF I NEED TO ACTUALLY UNDERSTAND

Plain-English versions of things that came up. If I can't say these, I shouldn't
use the words.

### What is Hanover?

A property & casualty insurer. About $6.3B in premium. Two halves:

- **Personal lines** — home and auto for individuals.
- **Commercial lines** — insurance for businesses: their buildings, their
  vehicles, workers' comp, liability.

They don't sell direct like GEICO. They sell through **independent agents** — which
is exactly why the 33 offices in 23 states exist. They stay physically close to the
agents who sell their policies. That footprint is a strategy, not waste.

Claims org: ~1,400 people, ~325,000 claims paid per year.

### Cost per touch

Take the whole cost of running the operation — people, systems, overhead — and
divide it by the number of times a person has to handle something. "A touch" is one
handling event: one email read, one letter opened, one file picked up.

It comes from call centers. It's how outsourcing contracts get priced and it's the
standard argument for automation: a human handles it for $6, a bot handles it for
30 cents, so cut the number of times a human handles it.

**Why it's the wrong lens here:** it counts events and treats them all as equal. A
lawyer's letter with a ten-day clock and a body shop repair estimate are both one
event. Same weight. So optimizing for it builds a system that's efficient at not
knowing which document is the expensive one.

Don't say "touch" on the call. Say "every time someone has to handle a piece of
paper."

### The two document flows — this is the one to get right

Both involve fat documents. For opposite reasons.

**Flow 1 — new business (underwriting).** A company wants insurance. Their broker
sends Hanover a "submission": the application, five years of claims history, a list
of every building they own, forms. For a big commercial account that really does run
to hundreds of pages. An underwriter reads it to decide *do we want this risk, and
at what price.* Hanover's COO said they got 70,000 of these in one line of business
last year and admitted some good ones get missed because underwriters run out of
capacity. So they built AI to read them and surface the good ones.

→ **Missed document = lost revenue.**

**Flow 2 — claims.** Something bad already happened. A claim is open. Now documents
pour in about it: medical records, police reports, repair estimates, letters from
the other side's lawyer. A demand package from a plaintiff's firm is routinely 200+
pages — medical chronology, every bill, exhibits — and somewhere inside is a letter
saying *accept our offer within ten days or we go to trial.*

→ **Missed document = a bad-faith verdict.**

**Nobody reads a 200-page packet to find new business.** Underwriting reads long
documents to find opportunity. Claims reads long documents to avoid catastrophe. My
scenario is entirely flow 2.

### Careful: the line that's an argument, not a fact

My sharpest line is *"software built to spot your best new business will bury a
deadline letter."*

That's reasoning by analogy. Their triage engine was built for submissions, where
the job is ranking by opportunity. I'm arguing that if you extend that same engine
into claims, it'll keep ranking by opportunity, because that's what it was designed
to do. **I don't have proof of how their claims AI actually ranks things.**

So don't assert it. Ask it — which is already how I wrote it in the landmines
section:

> "Was it built to rank by opportunity or by consequence? Those sort the same
> document very differently."

If he says "our claims AI isn't the underwriting engine," I lose nothing. I say
**"good, then you're halfway there — how does it rank?"** and I'm still in the
conversation. If I'd asserted it as fact, I'm now wrong in public.

**Safe version if it comes up:**

> "You've already got AI reading claims files — your COO said so. My question isn't
> whether it can read them. It's what it does with what it finds. Summarizing tells
> you what's in the document. It doesn't tell you which one is on a clock."

### "The expensive tail" — what that actually means

**Tail** = how long it takes for a claim to be fully paid out and closed.

- **Short tail** — hail dents your car, body shop fixes it, done in three weeks.
  Hanover is excellent at these: ~80% of auto damage settled by virtual appraisal.
- **Long tail** — someone slips in a parking lot. You don't know for years how badly
  they're hurt. Surgery? Lawsuit? Jury award? That claim can stay open five or seven
  years with money trickling out the whole time.

**Reserves** = when an insurer opens a claim, they estimate what it will eventually
cost and set that money aside on the balance sheet. It's a prediction, and it's
publicly reported.

So "reserves for large liability lawsuits up 31% in two years" ($663M → $870M) is
Hanover, in their own filings, saying *we now think these claims will cost us a lot
more than we used to think.* Their CEO said it out loud too: liability severity is
*"dramatically higher than it was historically."*

**Why this is the connective tissue for the whole pitch:** the short-tail stuff is
where efficiency lives and they've already wrung it out. The long-tail stuff is where
the money is going now. And **demand letters and legal deadlines only exist in the
long tail.** So the deadline angle isn't a random wedge — it aims at exactly the part
of their book that's getting more expensive, by their own numbers.

⚠️ **"Tail" is jargon with two meanings** (long-duration claims, and rare
catastrophic outcomes). My doc slightly blends them. Don't say it — say the plain
version:

> "The cheap, fast claims are where efficiency lives, and they've already done that —
> eighty percent of their auto damage is settled virtually. What's getting more
> expensive is the slow stuff. The claims that take years and end up in court.
> They've put aside thirty-one percent more money for those in two years, and their
> CEO said on the record that liability severity is dramatically higher than it used
> to be.
>
> And that's the part with deadlines in it. Nobody sends a ten-day demand letter
> about a windshield."

*(That last line does more work than the 31% does.)*

### Why the deadline, and not something else

The lawyer's letter beats the repair estimate for two reasons stacked:

1. It has a **clock** — a legal deadline. Often ten days, sometimes thirty,
   depends on the state.
2. It has **consequence** — miss it and the policy limit stops protecting you.
   That's the Harvey case: $100,000 policy, $9.2M judgment.

The repair estimate has neither. If it sits three days, nothing happens.

**But the pitch is not "rank the deadlines against each other."** It's one step
earlier. Right now the pile isn't ranked at all — it's in arrival order.

> "It's not that we're ranking deadlines against each other. It's that today nothing
> is ranked at all — it's just in the order it showed up. A demand letter with a
> ten-day clock sits behind whatever came in before it."

**Why sort on the deadline specifically:** consequence is the real target, but you
can't measure consequence on page one. A deadline you can actually detect, and it's
the closest reliable stand-in — a document with a legal clock on it is nearly always
the expensive one. That's why the pitch narrows to *"which document has a deadline
on it"* instead of something fuzzy like "which document is important."

---

## CORRECTIONS TO MAKE IN THE DOC

Found while checking the sheet against the brief and the research.

1. **"71% claims satisfaction score" is actually NPS.** Hanover's May 2026 investor
   deck p.23 says *"71% Net promoter score."* The argument doesn't change — offering
   a 15–20% CSAT/NPS lift to a 71-NPS claims org still lands the same way — but a
   claims person will hear the slip. Say **"71% claims NPS."**

2. **Fax and mail aren't in the brief's channel list.** The brief names *email,
   portal upload, chat, SFTP*. Side A says *portal / email / fax / agent / mail*, and
   the fax detail carries the whole ordering argument. It's defensible — it's from
   Hanover's own Jan 2026 claim guides, fax 508-926-5660 shared across ten-plus
   queues — but I'm adding channels the brief didn't give me. Don't let it land as a
   correction. Frame it as *"your published guides list more paths than the four I'd
   have guessed."*

3. **Harvey v. GEICO — the $9.2M is right, "two days" has a source conflict.**
   $100K limits, $8.47M underlying wrongful-death verdict, $9.2M judgment against
   GEICO, Florida Supreme Court reinstated 4–3. One source says limits were tendered
   two days after the accident, another says nine. Say **"within days"** and I can't
   be wrong on the one hard number in Message 1.

4. **CLARA isn't in the Part 1 table but is the named threat in the wrap-up.** If
   it's the thing that beats us, someone will ask why it isn't a row. Answer: the
   table is threats *to this deal today*; CLARA is a threat to the *product*.

---

## PART 1 — THE LANDSCAPE

**The frame, and it's what makes this a decision instead of a list:** the table is
not sorted by who has the best product. It's sorted by **how hard they are to see
coming.** The two rated Low are the ones I'd actually be in a bake-off against. The
ones rated High and Highest can take this work without ever being in the room.

### Opening

> "So, part one, the landscape. The brief gave me FurtherAI and Liberate and said
> find at least two more. I found four more, and honestly the four I found matter
> more than the two I was given.
>
> And the thing I'd point out about this table is it's not ranked by who's got the
> best product. It's ranked by how likely they are to take this deal — and the ones
> at the top are the ones that never show up as a competitor."

### FurtherAI — Low

> "FurtherAI's real, they raised $25M from a16z last year. But if you look at who
> they actually name as customers, it's all brokers and MGAs — Leavitt, McGowan,
> Accelerant. Not one carrier claims department. And what they do is read
> applications for the people writing new policies. So it's the other side of the
> house. It's a good company aimed at a different problem."

### Liberate — Low

> "Liberate's bigger, $50M Series B. And they do say 'claims' on their site. But
> when you look at what they actually do, it's voice, SMS, email — they're having
> conversations. Taking a claim over the phone. Which is a real job, it's just not
> this one. Nothing arrives as a document.
>
> They'll be in the room, though. Same budget, same sponsor. They're just not
> competing for the same work."

### Roots — High *(now called Bevaya)*

> "Roots is the first one that actually worries me. They do exactly this job — sort
> claim documents, 70-plus document types, push it straight into the claims system.
> And here's the part that matters: they're live in Guidewire's app store,
> validated, since January. Hanover has run Guidewire ClaimCenter since 2007. So
> that app store is basically where they shop. Roots is already sitting on the
> shelf, and we're not."

### Indico — Medium

> "Indico does more or less the same job and they've got real carrier logos —
> Allstate, Markel, Everest. And Guidewire is an investor in them.
>
> I put them medium rather than high because that's a relationship, not a listing.
> Roots is something Hanover can go find today. Indico is someone who'll get
> introduced."

### CCC — High

> "CCC's the one I almost missed. They've got a product specifically for evaluating
> demand packages, which is exactly the wedge I'm pitching. But the bigger issue is
> they're probably already in the building — about 80% of Hanover's auto damage is
> settled through virtual appraisal, and CCC is who does that.
>
> So for CCC this isn't a sale, it's a line item added to a contract that already
> exists. No procurement, no security review, no new vendor. That can kill this deal
> without anyone ever calling it a competition."

### Hanover's own team — Highest

> "And then the highest, which is their own team. They've already built it. Their
> COO said on the Q1 call they've got AI summarizing medical records and claims
> files, hundred to three hundred pages. They've got a named tool, Triage Pro. Their
> investor deck lists document summarization and AI-enabled triage as already in
> flight. And their CEO has said publicly they're building reusable AI capabilities
> to *reduce complexity*.
>
> So the argument against us isn't 'your product is worse.' It's 'why is this a
> vendor and not a ticket on our own roadmap?' And you never get to answer that,
> because it doesn't happen in a meeting you're invited to."

### The turn — don't skip this

> "Which is the whole reason the table looks like this. The three that can actually
> kill this deal — Roots, CCC, and Hanover themselves — none of them arrive as a
> bid. Two of them are already inside the building. That changes what the AE should
> be doing on this call, because he's not there to win a comparison. He's there to
> make sure a comparison happens at all."

### Claims that have become wallpaper

**The frame that ties all four together:** none of them survive a follow-up
question. Three of them fail the exact same one — *of what?* That's the rule I wrote
in my own README: no number without a denominator.

> "The other half of part one is the claims that have gone stale. And the thing they
> all have in common is none of them survive one follow-up question."

**1. "Purpose-built for insurance."**

> "Liberate says it, FurtherAI says it, Roots says it. And so does Notch — we say a
> version of it too. When four companies say the same sentence it stops being a
> differentiator, it's just table stakes phrased as a claim."

*(Saying Notch is guilty of one of the four is cheap to say and makes the other
three land harder. Don't skip it.)*

**2. A big percentage with nothing behind it.**

> "Liberate publishes two different resolution rates for the same metric — eighty
> and eighty-eight. And FurtherAI says ninety percent of claims automated, but when
> you read it, it's ninety percent of *intake*.
>
> Which isn't a lie, it's just a number with the denominator taken off. Intake is
> the first step of a claim and it's the easiest one, because it's the structured
> part — name, date, policy number, what happened. Everything expensive comes after
> that. So ninety percent of intake isn't ninety percent of the claim."

> 📖 **What intake is:** a claim goes report → investigate → evaluate what it's worth
> → negotiate → pay → close. Intake is step one. It's the easy step.
>
> ⚠️ **Why I cut "90% of the easiest 10% is 9%":** the logic was right, but I'd made
> up the 10% — I didn't actually know what share of claims work intake is. In a
> document arguing that vendors publish numbers with nothing behind them, that's the
> one mistake it can't make. Make the point without inventing a figure.

**3. "99% accuracy."**

> "Ninety-nine percent measured on documents the vendor picked. Accuracy only means
> something against a specific pile — and if you get to choose the pile, clean typed
> forms, ninety-nine isn't hard. Hanover's actual mail is handwritten notes, faxes
> that came through crooked, two-hundred-page packets with exhibits stapled in.
> Nobody publishes accuracy on that.
>
> And it doesn't really matter anyway, because when the one percent goes wrong it's
> Hanover's problem. The regulator doesn't go after the software company. So it
> sounds like reassurance and it isn't."

> 📖 **Why the carrier eats the error:** Hanover holds the insurance license, Hanover
> owes the duty to the policyholder, Hanover is the one defending the bad-faith
> suit. You can't outsource that liability to a vendor. So "99% accurate" transfers
> no risk at all — the 1% lands entirely on the carrier, and one miss inside it can
> be a $9.2M problem.

**4. "Deployed in weeks."**

> "Everybody advertises deployment speed, and Liberate's own site gives four
> different numbers, six weeks to four months. But the honest problem is it's
> measuring the wrong thing. Nothing at a carrier this size is gated by
> implementation. It's gated by security review — and that alone can be two or three
> months."

> 📖 **The word is security review** (sometimes "third-party risk assessment"), plus
> procurement and legal contracting. At a public carrier it can run 8–12 weeks
> before anyone touches a system. Vendors quote the clock that starts *after* that.

### ⚠️ The counter I need to be ready for

Notch's fact sheet says **"4–6 weeks average to production for first workflow"** —
and I use it as the proof point for Message 3. So I'm criticising a deployment-time
claim in Part 1 and leaning on one in Part 2. Say the qualifier before they do:

> "And I'd point out I used that same kind of number in Part 2 — the four to six
> weeks. The difference is I'd want us to say four to six weeks *from what.* From
> contract signature, or from the day we get data access? Because if it's the second
> one, his real answer is six weeks plus however long his security team takes. I'd
> rather we said that than let him find out."

That answer is worth more than the criticism itself — it shows I applied the same
test to my own side.

### Open ground a challenger could own

**Only the first one becomes the pitch.** The section's job is to show I looked at
four and then *chose* — which is what they said they're grading.

> "And then the second half is where I think there's open ground — four things
> nobody in this category is claiming."

**1. The deadline, not the document.**

> "Every vendor sorts by what a document *is* — this is a medical record, this is an
> invoice, this is a police report. Which is useful, but it tells you the category,
> not the urgency. A medical record can be totally routine, or it can be the exhibit
> in a demand package with a clock running on it. Same category, completely
> different consequence.
>
> Nobody's sorting by which ones have a legal deadline on them. And that's the one I
> built the whole pitch on."

> ⚠️ **Be precise on two words.** It's not a "short timeline," it's a **legal**
> clock — a statutory deadline where being late has legal consequence. And it
> doesn't "cost more money," it **removes the cap**. Harvey: the $100K policy
> stopped protecting them and it became $9.2M.

**2. Reading less, not more.**

> "Every vendor's pitch is a volume brag — we process twenty million documents, we
> handle seventy document types. But volume is the buyer's problem, it's not his
> goal. He doesn't want to read more, he wants to read the right thing.
>
> And if you summarize all two hundred documents, you haven't really helped him.
> You've given him two hundred shorter documents. What he actually wants is: these
> three need you today, the rest can wait a week.
>
> Nobody sells that, because offering to skip things means claiming you know what's
> safe to skip. That's a much bigger claim than 'we read everything,' and most
> vendors won't make it. Which is exactly why it's open."

**3. Proof of when it arrived.**

> "Third one is about the record, not the reading.
>
> If a demand letter gets faxed in at five on a Friday and somebody scans it into
> the system on Monday — when did Hanover receive it? Legally, Friday. But their
> system might only have a Monday timestamp. And in a bad-faith case the timeline
> *is* the evidence. The other side's lawyer builds a chronology — we sent it on the
> third, you responded on the twenty-eighth.
>
> Every vendor's product starts after the document is already in the queue. Nobody's
> establishing when it actually arrived, at the front door, across all the channels,
> in a form you could hand a regulator two years later."

> 📖 **This one is about the record, not the reading.** Regulators and courts ask two
> questions: when did you receive it, and how fast did you respond. The gap between
> when a document hit the fax line and when it got a timestamp in the system is
> where carriers lose these cases — they can't prove when the clock started, so the
> other side's version of the timeline stands.

**4. The exception queue.**

> "And the last one is the opposite of what it sounds like — it's not about
> automating more.
>
> If you automate the easy eighty percent, the twenty percent that's left isn't
> twenty percent of the old job. It's the hardest twenty percent, back to back.
> Before automation an adjuster's day was a mix — a few quick ones, a few hard ones.
> After, every single file that reaches a human is a hard one. All day.
>
> So you get burnout, you get slower handling because each file genuinely is harder,
> and you lose your best people, because they're the ones you handed the hard queue
> to.
>
> Nobody will say that out loud. Every vendor's story ends at 'your adjusters are
> freed up for higher-value work,' which doesn't survive five minutes with someone
> who actually manages adjusters."

> ⚠️ **Don't get this backwards.** It is NOT "build another queue that automates the
> complex cases." It's about what automation does to the humans who get the residual.

### The turn for open ground

> "I only used the first one. And honestly, two of the others are second-meeting
> conversations, not first-call material. The exception queue I left alone for a
> different reason — we don't have a position on it either. It'd be a bit rich to
> call it open ground and then have nothing to say about it."

*(That last line is the strongest thing in the section — it's the same test I applied
to competitors, applied to my own side.)*

### Two questions to have ready

**"How did you find the four?"**
> The Guidewire ClaimCenter Marketplace. Hanover has run ClaimCenter since 2007, so
> that's literally where they shop for this. Looking at what's already validated
> there is a better competitive scan than searching "AI claims vendors."

**"Where's CLARA?"** — I name CLARA in the wrap-up as the reason I'd lose a
bake-off, but they aren't a row in the table.
> "The table is threats to this deal today. CLARA is a threat to the product — they
> shipped in July, aimed at exactly this, and that's why closing the evidence gap is
> number one on my week list."

---

## PART 2 — THE MESSAGE

### The positioning statement

> **Claims doesn't have a document problem. It has an ordering problem.**

📖 **"Document AI"** is just a category name — software that reads documents and
pulls information out of them. The old version was OCR, which only turned a scan
into text. Modern document AI works out what kind of document it is, pulls specific
fields like dates and dollar amounts, and can summarize. **I don't have to use the
term.** "Software built to read documents" is plainer and I never have to defend it.

### Why this angle

*(This is Rule 2 in action: two checks that came back no, one that came back yes,
then a decision. About ninety seconds, and I never describe the document.)*

> "So, why this angle.
>
> The obvious pitch for claims software is 'we'll save you money.' So the first
> thing I did was go check whether Hanover actually needs saving. And two things said
> no.
>
> One, their costs are high on purpose. Thirty-three offices, twenty-three states, so
> they stay close to the agents who sell their policies. That's a strategy, not
> waste.
>
> Two, they're already better than the industry at controlling what they actually pay
> out. So the easy savings are gone. They've done that work.
>
> So then the question becomes — okay, what *is* getting worse? And that's in their
> own filings. They've set aside thirty-one percent more money for big liability
> lawsuits in two years, and their CEO said on the record that severity is
> dramatically higher than it used to be.
>
> So the money isn't in doing the cheap work faster. It's in not blowing one
> expensive case."

**The line that makes it a positioning decision and not just a preference:**

> "And that's really the whole call I made. I'm not selling a cost saving, I'm
> selling an avoided loss. Which matters, because a cost saving has to compete with
> every other cost-saving project they've got on the list. Not losing a
> nine-million-dollar verdict doesn't compete with anything."

**Then why *ordering* specifically:**

> "And then why ordering, rather than reading or speed — because they already read
> the documents. Their COO said so on the earnings call. So reading isn't the gap.
> The gap is what you do with it once you've read it.
>
> Which is the whole positioning statement. Claims doesn't have a document problem.
> It has an ordering problem."

### The three core messages — and why in this order

> "I picked these three on purpose, and the order matters. One is what's different.
> Two is why it's safe. Three is why it's easy to start."

---

#### Message 1 — sort by deadline, not by arrival

**Say:** "Your queue is sorted by when things arrived, not by what they cost you."

**Proof from the fact sheet:** *"time-sensitive demand detection, deadline
prioritization."* The one line on the sheet no competitor's public copy claims.

**The Harvey case — how to frame it.** ⚠️ Don't present it as a case I discovered.
It's one of the best-known bad-faith cases in the industry; a claims VP will likely
know it, and presenting it as a find reads naive. Present it as *what I went looking
for*:

> "I went looking for what actually happens when one of these gets missed. The case
> that kept coming up was Harvey v. GEICO. Hundred thousand dollar policy, ended in a
> nine point two million dollar judgment against the insurer.
>
> And the reason it's the right example is GEICO did the money part right — they paid
> the full policy limit within days of the accident. They still lost, because of how
> one request inside the file got handled.
>
> So it's not a speed-of-payment problem. It's a did-you-miss-the-item problem. Which
> is the whole argument for ordering."

⚠️ Say **"within days,"** not "two days." My sources disagree on two versus nine and
it changes nothing.

---

#### Message 2 — it works inside your rules

**Say:** "It runs your procedures. It doesn't have opinions about coverage."

**Proof:** *"Agents do not make adjudication or legal decisions… configurable
guardrails based on the customer's SOPs, and full traceability."*

📖 **What this actually means.** The thing that scares people about AI in claims is
it making a decision it shouldn't — deciding whether a claim is covered, what to pay,
whether to deny. Those are legal decisions, regulated in every state, and *"the model
decided"* is not a defense. Hanover answers for it either way.

📖 **The regulator bit, plainly.** The narrower the tool, the easier it is to get
approved. Hanover has an internal AI governance function that has to sign this off. A
tool that sorts mail is a *much* shorter review than a tool that decides whether you
owe someone money. It's not a product benefit — it's a **procurement-speed** benefit.

> "Second one is it works inside your rules — and this isn't really a selling point,
> it's a gate.
>
> What scares people about AI in claims is it making a call it shouldn't. Deciding if
> something's covered, or what to pay. Those are legal decisions, and 'the model
> decided' doesn't hold up.
>
> So the message is just: it doesn't do that. It sorts and routes, it follows the
> procedures they already wrote, and everything's logged.
>
> And the practical reason that matters is the narrower the tool, the faster it gets
> approved internally. Sorting the mail is a much easier conversation with their
> compliance team than a tool that decides whether they owe someone money.
>
> I'd hold it for the back half though. Nobody buys because you're safe. But you can
> definitely lose because you're not."

---

#### Message 3 — prove it before you buy it

**Say:** "Run it on 90 days of closed files. Nobody acts on what it finds. If it
doesn't spot deadlines faster than your team does today, we've cost you nothing."

**Proof:** *"4–6 weeks average to production for first workflow"* + full **Guidewire**
integration + SOC 2 Type 2, ISO 27001, US-only data residency.

⚠️ It's **Guidewire**, not "guardrail." Guidewire is Hanover's claims system — the
software their whole claims department runs in. They've had it since 2007.

📖 **Closed files** = claims already finished, where you know how it turned out. So
you run the system over them, nobody acts on anything, and you compare what it
flagged against what actually happened. Zero operational risk, zero regulatory risk,
real answer. (Same idea as a sandbox / simulation run at Parloa.)

📖 **The regulator bit here.** Hanover has to document and govern its AI use
regardless — that's a regulatory expectation now. One accepted way to validate an AI
system is to compare its output against what qualified people decided. Which is
exactly what this trial is. So it isn't only a sales pilot — it produces the evidence
their own governance team needs anyway.

> "Third one is prove it before you buy it. Run it on ninety days of closed files —
> already finished, outcome known. Nobody acts on what it finds. Then compare what it
> flagged against what actually happened.
>
> What I like about it is it doesn't ask him to trust us. It asks him to check.
>
> And there's a second thing. They have to document and govern their AI use anyway.
> One accepted way to validate an AI system is to compare it against what qualified
> people decided — which is exactly what this is. So it's not just a sales pilot, it
> generates the evidence their own governance team needs."

📖 **The supporting proof points in plain terms:** four to six weeks to get a first
workflow live; it plugs into Guidewire, which they already run; SOC 2 Type 2 and ISO
27001 mean an outside auditor has checked their security controls over time; US-only
data residency means the data never leaves the country. **None of these win
anything** — they just stop the security review from killing it.

### Three things I left out on purpose

**The frame that makes this judgment rather than editing:** all three are on the fact
sheet Notch handed me, and none of them are bad. They're all good material for a
different conversation.

> "And then three things I left out on purpose. All three are on the fact sheet Notch
> gave me, which I think is the point — the brief says use what earns its place. So
> it's less about what I found and more about what I could tell doesn't belong.
>
> And none of them are bad. They're all good material for a different conversation."

**1. The call-centre numbers** — 70–73% autonomous resolution, 15–20% CSAT/NPS.

> "The autonomous resolution numbers and the satisfaction lift — those come from AI
> answering phone calls, not reading documents. But the real reason isn't that
> they're off topic. It's that Notch's whole problem here is looking like a phone
> company moving into claims, and bringing phone numbers to a claims buyer just
> confirms it.
>
> And specifically — Hanover publishes seventy-one percent NPS in their own investor
> deck. So offering them a fifteen to twenty percent lift on satisfaction says you
> didn't read it."

⚠️ **Say "71% NPS," not "satisfaction score."** It's written as satisfaction in my
doc and it's the one thing in this section a claims person would catch.

**2. Phoenix Insurance.**

📖 **What a "reference" is:** an existing customer the buyer can phone up and ask
*"did this actually work for you?"* At a regulated company it's often decisive.
Before Hanover signs anything, someone asks *"who else like us runs this in
production, and can we talk to them?"* Notch's only insurance logo is Phoenix —
Israeli (different regulator, different laws) **and an investor**, so the endorsement
isn't independent.

> "Phoenix is Notch's only insurance logo, so every instinct says lead with it. But
> Phoenix is also an investor, and our own CEO has said that publicly.
>
> So if the AE presents it as independent proof and the buyer's team looks it up —
> which they will — a weak reference becomes a trust problem.
>
> And the second thing is, the moment you bring up references, the next question is
> 'who else, in US claims?' And the answer is nobody I can name. So you've walked
> into your own worst question. If he asks, answer honestly. Just don't volunteer
> it."

**3. "The AI Operating System for Regulated Industries."**

📖 **Why, precisely.** It's not that Hanover already reduces complexity. It's that
their CEO **publicly said** they're building reusable AI capabilities *to reduce
complexity.* So a platform pitch hands him a ready-made objection sourced from his
own boss.

> "And the platform pitch — 'the AI Operating System for Regulated Industries.'
> That's probably Notch's strongest argument in general. It's the wrong one here.
>
> Their CEO has publicly committed to building reusable AI capabilities to reduce
> complexity. So if you walk in with 'we're an operating system,' you've handed him
> his own rebuttal. He doesn't have to think of it — his CEO already said it for him.
>
> It's not that the platform story's wrong. It's just the second conversation, not
> the first."

---

## PART 3 — THE ASSET

⚠️ **Keep the two executives straight.** **Dick Lavey, the COO**, is the one who said
they've got AI reading 100–300 page claims files. **Jack Roche, the CEO**, is the
"reusable capabilities, reduce complexity" quote I use against the platform pitch. I
use both. Don't blur them.

> "Part three is the biggest format call I made. I built a two-sided worksheet. Side
> A gets filled in during the call, side B is the AE's notes. I called it The Ten-Day
> Clock.
>
> Here's how I got there. A one-pager, a talk track, a battlecard — underneath,
> they're all the same format. They're all ways of asserting something about what we
> do. And the problem is that on this call, every assertion we could make has already
> been answered by their own COO. The second the AE says 'we read your documents,'
> the buyer's thinking *we already do that.*
>
> So a worksheet doesn't assert anything. It asks him about his own process.
>
> And the actual mechanism is this — there are six questions on side A, and he won't
> be able to answer all of them. He won't know how many demand letters with deadlines
> come in a month. He probably won't know how one buried on page eighty-four gets
> noticed today. That silence does more work than anything the AE could have claimed,
> because it's his own gap, not our pitch.
>
> The other reason, and honestly this is the strategic one — a worksheet needs no
> reference customer. Every other format eventually needs proof, a logo, a case
> study. We don't have one in US claims. So I picked the format that doesn't need
> one.
>
> And the battlecard specifically, because that was the real alternative. A battlecard
> needs a competitor you can attack. The competitor that most needs beating here is
> Hanover's own team. You can't attack the buyer's own work in front of him. So the
> mechanism just doesn't work.
>
> And it's two-sided because the AE asked two questions — what do I say, and what do
> I bring. Side B is what he says. Side A is what he brings."

**Then name the cost — good walkthroughs do:**

> "The risk I took is that it's unusual. If the AE runs it like a form, it's a
> disaster. It only works if he treats it as the structure of a conversation — which
> is why side B has the opener and the landmines on it, so he's not just reading
> questions off a page."

*(That's also my pre-loaded answer to "a worksheet on a first call — isn't that
odd?")*

### The four things I nearly left out of this section

1. **The mechanism** — he *can't answer* some of the questions. That silence is the
   pitch. Don't soften this into "questions that point to why Notch is relevant."
2. **It needs no reference customer.** The strategic half. Every other format
   eventually needs a logo or a case study; Notch has none in US claims.
3. **All three alternatives are assertion formats.** A worksheet is a question
   format. Cleaner than listing them one by one.
4. **Two-sided because the AE asked two questions.** What do I say / what do I bring.

### What's actually on the sheet, and why

#### Side A — the frame

📖 **The $640M.** Three companies — EvenUp, Supio, Eve — have raised roughly that
between them, selling AI to **plaintiff's personal injury firms** for producing
demand packages: the medical chronology, the itemised bills, the exhibits. EvenUp
runs 10,000 cases a week and its headline pitch is *"+69% likelihood of hitting
policy limit."*

> "A demand package used to take a paralegal three weeks. Now it's software. So the
> volume and the page count of what lands in an adjuster's inbox is about to be set
> by somebody else's product. That's the why-now — and it's the only one that
> survives a well-run claims department saying 'we're fine, we'll look at this next
> year.' It's not that Hanover got worse. It's that the other side got faster."

#### Side A — why those six questions

**It's a designed arc, not a list.**

- **Q1** how demands arrive · **Q2** hours to reach the right file · **Q3** who reads
  page 1 → **he can answer all three.** He feels competent, he's talking about his own
  operation, rapport is building.
- **Q4** how a deadline on page 84 gets noticed · **Q5** how many deadline letters a
  month · **Q6** how you'd know if one was missed → **he probably can't answer any.**

> "The order is the whole design. If you lead with question six it's an ambush. If he
> gets there having answered the first three, he's walked himself into it.
>
> And six is the one that lands, because the honest answer is *you find out when you
> get sued.* There's no feedback loop. Which is why it never gets budget — nobody can
> see it."

#### Side A — the footnote

*"Every channel above is from Hanover's own published claim guides."*

> "That line's there for credibility. I didn't guess at their process or use a
> generic list — I read their own agent-facing PDFs, updated January 2026. And it
> means if he says 'we don't really get faxes,' the AE isn't arguing with him. He's
> pointing at Hanover's own document."

⚠️ **Handle carefully.** As *"look how messy your intake is"* it humiliates him and
the call is over. As *"this is what every carrier's intake looks like — the question
is which of these paths a demand can take"* it's the most credible thing the AE says
all meeting.

#### Side A — the question to ask all three vendors

Not *"how accurate are you"* but ***"how many deadline documents do you miss, on our
files?"***

📖 **Why: the two errors are wildly unequal.** Miss a real deadline → potentially
millions. Flag something that turns out to be nothing → someone glances at it for
five minutes. **"99% accuracy" blends both into one number and hides that.**

> "So the right question isn't how accurate are you, it's how many do you miss —
> because misses are the only error that costs real money.
>
> And that's the AE setting the scorecard. If all three vendors *and their own team*
> get judged on misses against their own files, that's a criterion built around our
> pitch and nobody else's."

#### Side A — the ask

Yes, it's for after the call. **The key word is "quietly."**

> "No procurement, no announcement, no commitment. Low stakes is what makes it an
> easy yes. And what he actually leaves with is their number for question five, the
> name of whoever owns intake, and a date to scope it."

#### Side B — the opener

> "It does three things in one breath. It proves he read their earnings call. It
> concedes their strength before they have to defend it. And it makes a tiny ask —
> ten minutes — framed as 'find out if I'm wrong,' which nobody refuses.
>
> And 'before I tell you anything about us' inverts the normal vendor call. It
> signals he's not there to pitch."

#### Side B — why a don't-say list exists at all

> "The AE has a fact sheet full of impressive numbers, and under pressure he'll reach
> for them. The list is a guardrail for the moment he gets nervous."

Each item is there because it is:
- **phone-support proof** — autonomous resolution, CSAT/NPS
- **handing him a rebuttal** — "AI Operating System"
- **wallpaper** — 99% accuracy, "purpose-built for insurance"
- **inviting a question we can't answer** — Phoenix
- **doing a competitor's prospecting for them** — any competitor's name

#### Side B — the three landmines

**They share one pattern, and it's worth saying out loud: concede fast, then
redirect.** All three objections are *true*. Arguing with a true objection is how you
lose the room.

| Objection | The move |
|---|---|
| *"We already built this. Why wouldn't we extend it?"* | "You probably should, for summarizing." Then narrow it — was it built to rank by opportunity or consequence? **Don't fight the premise, change the question.** |
| *"Who else in insurance runs this in production?"* | "In US claims, I can't name one." **Not flinching is the only thing that gets you through it.** Any hedge reads as evasion. Then convert it into the ask — which is exactly why we're proposing he measure on his own files. |
| *"Roots is in Guidewire's app store. Are you?"* | **"Not today."** Two words, then move. A longer answer sounds defensive about something we can't change. |

---

## THE WRAP-UP

### If I had a week — and why in this order

> "They're ordered by what costs a deal soonest. One loses the bake-off. Two loses
> trust while you're in the room. Three loses the follow-up."

**1. Close the evidence gap.**

> "The whole pitch rests on Notch spotting deadlines, and there's no public proof it
> does — no product page, no case study, no number. CLARA shipped a version of this
> in July. So without proof, this wins a first call and loses the bake-off."

⚠️ **The proof does NOT come from Phoenix.** I spent all of Part 2 explaining why
Phoenix can't carry proof — investor, Israeli, invites *"so you have no US
references."* Don't hand it back. **The source is the unnamed US carrier deployment**
buried on a comparison page. Get one real number out of that.

**2. Fix the contradictions.**

📖 Two of them, both Notch's own material fighting itself. The Platform video shows
on screen *"coverage decision, reserves and fraud check → approve, deny, or
escalate."* The fact sheet says *"agents do not make adjudication or legal
decisions."* Opposite claims.

> "We've got a video showing the system approving or denying claims, and a fact sheet
> saying it never makes those decisions. Those can't both be true. And one of my three
> messages depends on the second one, so a claims VP who watches that video kills my
> message and probably thinks the AE was overselling.
>
> And we publish three different answers to 'how long does it take to go live.' Which
> is exactly what I called out a competitor for in Part 1, so we should fix ours."

**3. Write the claims version of the product story.**

📖 Notch has a public document-ingestion page, but the example workflow on it has
seven steps and ends at *"underwriter receives structured file."* The headline number
is **conversion rate** — a new-business metric measuring how many quotes turn into
policies. Meaningless to a claims VP.

> "We have a document page and it's written for underwriting. The example workflow
> literally ends with 'underwriter receives structured file,' and the headline number
> is conversion rate, which is a new-business metric. Same product, wrong reader.
>
> Which matters because the AE is going to send that link after the call. And that
> link undoes the meeting."

### How I used AI

*(The brief says they care about how I get leverage from AI — so frame it as
leverage, not fandom.)*

**Step 1 — research.** Claude Chat with Opus. Researched competitors, got a sense of
the industry and the landscape, read competitor sites directly. Used that to put
together a rough first draft of my thinking — going in with the efficiency
hypothesis, which turned out to be wrong.

**Step 2 — setup.** Created a GitHub repo with the assignment and a README laying out
how I wanted the project to go, then turned that README into a long detailed prompt
for Claude Code describing specifically what I wanted and what I was looking for.

**Step 3 — iteration.** Sparred with Claude Code to stress-test the thinking from
step 1, then ran a fleet of agents to execute and refine.

**The standing rule, and why it's the important part:**

📖 The failure mode with AI research is a fluent, plausible summary you can't trace
back to anything. Paraphrase hides where a claim came from. So the rule forces a
verbatim quote and a URL behind every claim, and an honest *"couldn't confirm"*
instead of something that merely sounds right.

> "The rule I kept throughout was: quote exactly, cite a source, and flag anything you
> can't verify instead of filling the gap. Because the failure mode with AI research
> is a really fluent summary you can't trace back to anything.
>
> And that rule is what killed my first angle. Not me being smart about it — once
> every claim has to have a source attached, you end up reading the actual earnings
> call, and the efficiency story doesn't survive that."

**Then close with this — the most important sentence in the section, and the answer
to "how much of this did AI write?" before they ask it:**

> "What I didn't hand over was the choice of angle, the decision to drop Notch's own
> headline numbers, and the call that Hanover's own team is the real competitor. The
> research surfaced the COO's quotes. Deciding they changed the whole pitch was mine."

---

## THE REJECTED LIST

📖 **Two different requirements, don't confuse them.** Part 2 asked for *"two or three
things you deliberately chose not to say to this buyer"* — that's a **document**
requirement and I've met it with three. The ground rules separately say *"expect
questions about what you rejected, not just what you kept"* — that's about the
**conversation**, it isn't capped at three, and it's them telling me in advance what
they'll push on.

So when they ask *"what else did you cut?"*, I either repeat the three from the doc,
or I have more. Five of the seven are already covered above:

| Rejected | Where it's covered |
|---|---|
| The efficiency / cost-per-touch angle | The intro |
| Notch's headline numbers | Part 2, things left out |
| Phoenix | Part 2, things left out |
| "AI Operating System" | Part 2, things left out |
| "90% of the easiest 10% is 9%" | Part 1, wallpaper |

The two that aren't:

### The org-chart finding

The brief says the AE is meeting *"the VP of Claims Operations."* Hanover doesn't
have one — two SVPs split the work. So I found an error in the thing I'm being graded
on, had it in for several drafts, and cut it.

> "I did find one thing about them I decided not to use. There isn't actually a VP of
> Claims Operations at Hanover — two SVPs split that work. It was in for a few drafts
> and I took it out, because the brief builds that role as the scenario. Correcting
> it reads as point-scoring, and it costs me my opening for no gain."

### The regulatory citation

> "I also had a Texas bulletin I liked, supporting the point that the carrier eats
> the vendor's error. I cut it because Hanover's biggest states are Massachusetts and
> Michigan. I'd picked it because it was the crispest quote I found, not because it
> was the relevant one — which is backwards, and a sharp reader would spot it."

*(Small, but it's a clean example of my own sourcing rule catching me rather than
catching someone else.)*

---

## IF I GET STUCK

Three sentences that are always available and always true:

- *"I don't know — here's how I'd find out."* Then name the actual source.
- *"That's the strongest argument against my pick, and here's the cost I accepted."*
- *"I had two hours. That was the trade I made, and here's what I'd have done with
  more."*

They wrote the time cap into the brief and asked me to name what I cut. Using that is
compliance with the assignment, not an excuse.

**And if they use a term I don't know:** ask. *"I don't know that one — what does it
cover?"* is a better look than guessing. The whole premise of my opening is that I
won't fake it.
