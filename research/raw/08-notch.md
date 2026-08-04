# How US Insurance Carriers Actually Buy AI in 2026 — Governance Environment & Deal Mechanics

**Research date:** August 4, 2026. Primary sources fetched directly (NAIC, NYDFS, Colorado DOI, CDI, TDI, Texas Legislature) wherever possible. Where only secondary/low-authority sources exist, this is flagged explicitly.

**Methodology note:** WebSearch quota was exhausted at session start. All research was conducted via direct WebFetch of primary documents plus DuckDuckGo/Bing HTML endpoints as a search substitute. Several NAIC/Colorado/NYDFS PDFs were downloaded and text-extracted locally to get verbatim statutory language rather than relying on summaries. Extracted source texts are in `/tmp/claude-0/-home-user-notch-assignment/3b034755-3430-52ad-8539-30663a788b3c/scratchpad/r/`.

---

## 1. NAIC Model Bulletin on the Use of Artificial Intelligence Systems by Insurers

**Source (full text extracted verbatim):** [NAIC Model Bulletin PDF](https://content.naic.org/sites/default/files/inline-files/2023-12-4%20Model%20Bulletin_Adopted_0.pdf)

### Status and legal character

Adopted by the **Executive (EX) Committee and Plenary, December 4, 2023**; adopted by the **Innovation, Cybersecurity, and Technology (H) Committee, December 1, 2023**.

Critically, this is a **bulletin, not a model law**. It creates no new legal duty — it restates existing law and announces what regulators will ask for. The bulletin's own framing, verbatim:

> "This bulletin is issued by the [] (Department) to remind all Insurers that hold certificates of authority to do business in the state that decisions or actions impacting consumers that are made or supported by advanced analytical and computational technologies, including Artificial Intelligence (AI) Systems (as defined below), must comply with all applicable insurance laws and regulations."

### The legal hooks it hangs on — note the claims hook

The bulletin's Section 1 anchors to five existing NAIC models:

| Model | What it does | Claims relevance |
|---|---|---|
| **Unfair Trade Practices Model Act (#880)** | Defines unfair methods of competition / deceptive acts | Indirect |
| **Unfair Claims Settlement Practices Model Act (#900)** | "sets forth standards for the investigation and disposition of claims" | **DIRECT — this is the claims hook** |
| **Corporate Governance Annual Disclosure Model Act (#305)** and Reg (#306) | Governance reporting | Board-level exposure |
| **Property and Casualty Model Rating Law (#1780)** | Rates not excessive/inadequate/unfairly discriminatory | Underwriting/pricing only |
| **Market Conduct Surveillance Model Law (#693)** | Framework for market conduct actions/exams | **Exam exposure** |

Verbatim: *"Actions taken by Insurers in the state must not violate the UTPA or the UCSPA, regardless of the methods the Insurer used to determine or support its actions."*

**This is the single most important sentence for a claims-AI vendor.** Unlike NYDFS (underwriting/pricing only — see §3), the NAIC bulletin explicitly reaches claims via the UCSPA.

### What an "AIS Program" is

Verbatim:

> "all Insurers authorized to do business in this state are expected to develop, implement, and maintain a written program (an "AIS Program") for the responsible use of AI Systems that make, or support decisions related to regulated insurance practices. The AIS Program should be designed to mitigate the risk of Adverse Consumer Outcomes"

**Proportionality test.** The bulletin says controls should be "reflective of, and commensurate with, the Insurer's own assessment of the degree and nature of risk posed to consumers," considering five factors — verbatim:

> "(i) the nature of the decisions being made, informed, or supported using the AI System; (ii) the type and Degree of Potential Harm to Consumers resulting from the use of AI Systems; (iii) the extent to which humans are involved in the final decision-making process; (iv) the transparency and explainability of outcomes to the impacted consumer; and (v) **the extent and scope of the insurer's use or reliance on data, Predictive Models, and AI Systems from third parties**."

Factor (v) means *buying from a vendor mechanically increases the carrier's own compliance burden*. Factor (iii) means human-in-the-loop design directly reduces it. **These two factors are the entire commercial argument for how a claims-AI product should be positioned.**

**AIS Program Guidelines (Section 3, 1.0 General):**
- **1.2** — "should address governance, risk management controls, and internal audit functions"
- **1.3** — responsibility vested "with senior management accountable to the board or an appropriate committee of the board"
- **1.5** — may rely on a third-party framework, naming "the National Institute of Standards and Technology (NIST) Artificial Intelligence Risk Management Framework, Version 1.0"
- **1.6** — covers the lifecycle "including areas such as product development and design, marketing, use, underwriting, rating and pricing, **case management, claim administration and payment, and fraud detection**"
- **1.7** — "all phases of an AI System's life cycle, including design, development, validation, implementation (both systems and business), use, on-going monitoring, updating and retirement"
- **1.8** — "should address the AI Systems used with respect to regulated insurance practices **whether developed by the Insurer or a third-party vendor**"
- **1.9** — "processes and procedures providing notice to impacted consumers that AI Systems are in use"

### Third-party vendor requirements — THE KEY PART

**Definition of "Third Party" (Section 2), verbatim:**
> "'Third Party' for purposes of this bulletin means an organization other than the Insurer that provides services, data, or other resources related to AI."

**Section 3, 4.0 "Third-Party AI Systems and Data" — reproduced verbatim in full:**

> "Each AIS Program should address the Insurer's process for acquiring, using, or relying on (i) third-party data to develop AI Systems; and (ii) AI Systems developed by a third party, which may include, as appropriate, the establishment of standards, policies, procedures, and protocols relating to the following considerations:
>
> **4.1** Due diligence and the methods employed by the Insurer to assess the third party and its data or AI Systems acquired from the third party to ensure that decisions made or supported from such AI Systems that could lead to Adverse Consumer Outcomes will meet the legal standards imposed on the Insurer itself.
>
> **4.2** Where appropriate and available, the inclusion of terms in contracts with third parties that:
> &nbsp;&nbsp;a) Provide audit rights and/or entitle the Insurer to receive audit reports by qualified auditing entities.
> &nbsp;&nbsp;b) Require the third party to cooperate with the Insurer with regard to regulatory inquiries and investigations related to the Insurer's use of the third-party's product or services.
>
> **4.3** The performance of contractual rights regarding audits and/or other activities to confirm the third-party's compliance with contractual and, where applicable, regulatory requirements."

**Section 4 (exam considerations), Part 2 "Third-Party AI Systems and Data" — verbatim:**

> "if the investigation or examination concerns data, Predictive Models, or AI Systems collected or developed in whole or in part by third parties, the Insurer should also expect the Department to request the following additional types of information and documentation.
>
> **2.1** Due diligence conducted on third parties and their data, models, or AI Systems.
>
> **2.2** Contracts with third-party AI System, model, or data vendors, including terms relating to **representations, warranties, data security and privacy, data sourcing, intellectual property rights, confidentiality and disclosures, and/or cooperation with regulators.**
>
> **2.3** Audits and/or confirmation processes performed regarding third-party compliance with contractual and, where applicable, regulatory obligations.
>
> **2.4** Documentation pertaining to validation, testing, and auditing, including evaluation of Model Drift."

Also, Section 4, **1.2**: *"Information and documentation relating to the Insurer's **pre-acquisition/pre-use diligence**, monitoring, oversight, and auditing of data or AI Systems developed by a third party."*

**Practical translation:** Section 4.2 of the model bulletin is the reason every carrier's contract redline will demand audit rights and regulator-cooperation clauses. A vendor that pre-offers both removes the two most predictable legal blockers. Section 2.2's list is effectively the carrier legal team's checklist.

### Adoption as of mid-2026

**Source (authoritative, NAIC's own tracker):** [NAIC Implementation Map, status as of July 7, 2026](https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf)

**25 jurisdictions have adopted (24 states + DC):**

Alaska (B 24-01, 2/1/24) · Arkansas (13-2024, 7/31/24) · Connecticut (MC-25, 2/26/24) · Delaware (Bulletin 148, 2/5/25) · **District of Columbia** (24-IB-002-05/21, 5/21/24) · Hawaii (Memo 2025-13A, 12/10/25) · Illinois (CB 2024-08, 3/13/24) · Iowa (Bulletin 24-04, 11/7/24) · Kentucky (2024-02, 4/16/24) · Maryland (24-11, 4/22/24) · Massachusetts (2024-10, 12/9/24) · Michigan (2024-20-INS, 8/7/24) · Nebraska (IGD-H1, 6/11/24) · Nevada (24-001, 2/23/24) · New Hampshire (INS 24-011-AB, 2/20/24) · New Jersey (25-03, 2/11/25) · North Carolina (24-B-19, 12/18/24) · Oklahoma (2024-11, 11/14/24) · Pennsylvania (Notice 2024-04, 4/6/24) · Rhode Island (2024-03, 3/15/24) · Vermont (Bulletin 229, 3/12/24) · Virginia (Admin Letter 2024-01, 7/22/24) · Washington (TAA 2024-02, 4/22/24) · West Virginia (24-06, 8/9/24) · Wisconsin (3/18/25)

**Separately, 4 states have insurance-specific AI regulation/guidance instead:** California (Bulletin 2022-5), Colorado (3 CCR 702-10), New York (Circular Letter No. 7), Texas (Bulletin B-0036-20).

**Independent corroboration:** Capgemini's *2026 World Property and Casualty Insurance Report* also cites **25 US jurisdictions as of July 7, 2026** — [Insurance Business](https://www.insurancebusinessmag.com/us/news/technology/most-pandc-insurers-remain-stuck-in-the-ai-pilot-stage--report-583646.aspx).

**Adoption has plateaued.** Note the date distribution: 20 of 25 adoptions happened in 2024, only 4 in 2025, 1 in Dec 2025, **zero in 2026 through July**. The bulletin wave is over; the action has moved to the third-party vendor framework (§2).

---

## 2. NAIC 2025–2026 Activity — What Actually Changed

### Big Data and Artificial Intelligence (H) Working Group — 2026 charges

**Source (NAIC, verbatim):** [content.naic.org/committees/h/big-data-artificial-intelligence-wg](https://content.naic.org/committees/h/big-data-artificial-intelligence-wg)

> "The Big Data and Artificial Intelligence (H) Working Group will:
> - Research the use of big data and AI (including ML) in the business of insurance.
> - Monitor state, federal, and international activities on AI, including updates to the regulatory framework for the oversight of AI, to: i) respond to such activities, where appropriate, ii) address potential impacts on existing state insurance laws or regulations, and iii) support adoption of the Model Bulletin on the Use of AI Systems by Insurers.
> - Facilitate discussion on AI systems evaluation, including coordination across the NAIC, to identify and/or develop tools, resources, materials, training, and guidance to assist regulators in their review of AI systems used by licensees.
> - Facilitate and coordinate foundational and contextual educational content for regulators..."

**NAIC's own AI/ML adoption survey data** ([NAIC CIPR AI topic page](https://content.naic.org/cipr-topics/artificial-intelligence)): **88% of auto insurers, 70% of homeowners insurers, 58% of life insurers, 92% of health insurers** reported using or planning to use AI/ML models.

**Live item:** NAIC's calendar lists a Big Data and AI (H) WG public Webex on **August 31, 2026**, purpose: *"provide an update on the **AI Risk Evaluation Supplement**."* Substance of this supplement is **UNVERIFIED** — I could not retrieve a document describing it; it appears to be new and may become an annual-statement-style filing.

### AI Systems Evaluation Tool — live 12-state pilot right now

**Source:** [Fenwick, "NAIC Expands AI Systems Evaluation Tool Pilot Program to 12 States"](https://www.fenwick.com/insights/publications/naic-expands-ai-systems-evaluation-tool-pilot-program-to-12-states-key-updates-for-insurers-and-ai-vendors-supporting-insurers)

- **What it is:** a regulator-facing tool that "complement[s] existing market conduct, financial analysis, and financial examination procedures for reviewing AI systems"
- **12 pilot states:** California, Colorado, Connecticut, Florida, Iowa, Louisiana, Maryland, Pennsylvania, Rhode Island, Vermont, Virginia, Wisconsin
- **Pilot ran/runs March 2, 2026 – September 2026**; updates Sept–Oct 2026; **public re-exposure and adoption expected at the November 2026 NAIC Fall National Meeting**
- **Four exhibits:** Exhibit A (quantify AI usage), Exhibit B (governance risk assessment framework), Exhibit C (details on high-risk AI systems), Exhibit D (AI data details, incl. a new "Reasonable Accommodations or Policy Modifications" field)
- Regulators will "prioritize examining high-risk AI systems that could cause serious consumer or financial issues"
- Fenwick explicitly addresses vendors: *"AI vendors working with insurance companies should also take note of ongoing developments here. Having a clearer understanding of the regulators' primary concerns will provide AI vendors with valuable insights as they develop and refine products for use by insurance companies."*

**Deal implication:** if the carrier is domiciled in one of those 12 states, its AI inventory (Exhibit A) and high-risk classification (Exhibit C) are being actively examined *right now*. A vendor arriving with pre-built Exhibit A/C documentation is doing the carrier's homework.

### Third-Party Data and Models (H) Working Group — the big 2026 development

This is the most consequential thing for an AI vendor selling into carriers, and it is **new**.

**Source (NAIC, 2026 charges, verbatim):** [content.naic.org/committees/h/third-party-data-models-wg](https://content.naic.org/committees/h/third-party-data-models-wg)

> "The Third-Party Data and Models (H) Working Group will:
> - Develop and propose a framework for the regulatory oversight of third-party data and predictive models.
> - Monitor and report on state, federal, and international activities related to governmental oversight and regulation of third-party data and model vendors and their products and services."

**The draft framework** ([Mondaq / NAIC Fall Meeting Update](https://www.mondaq.com/unitedstates/insurance-laws-and-products/1718464/naic-fall-meeting-update-third-party-data-and-models-h-working-group-exposes-risk-based-regulatory-framework-for-third-party-data-and-model-vendors)):

- Exposed **December 9, 2025**, with a **60-day comment period**
- Would "provide insurance regulators with access to third-party data and establish governance standards for vendors"
- **Not licensing or examination — a registration system.** Vendors would have to **register with state departments of insurance before their materials and data can be utilized by insurers**
- Registration requires "submission of vendor/entity information and model documentation"
- **"an annual attestation would have to be made as to adherence to third-party model vendor governance program requirements"**
- Confidentiality protections match those afforded to insurers' proprietary information
- Industry pushback: administrative burden on smaller vendors, innovation chilling, requests for interstate reciprocity, and "work to be done definitionally for key terms such as 'data.'"

**Spring 2026 status** ([Mondaq, NAIC Spring 2026 Meeting, March 23, 2026](https://www.mondaq.com/unitedstates/insurance-laws-and-products/1765580/naic-spring-2026-meeting-third-party-data-and-models-h-working-group-march-23-2026)):

- "The Framework is still contemplated to recommend significant registration and regulatory review components."
- Would "establish a registration-based approach for certain third-party data and model vendors whose products are used in insurer operations with direct consumer impact"
- **Scope explicitly includes claims:** the framework targets functions including **"pricing, underwriting, claims, utilization review, marketing, and fraud detection"**
- Comments raised "[w]hether mandatory vendor registration would create operational burdens, increase costs, or chill innovation," state authority over vendors, confidentiality/trade secrets, and calls to narrow scope
- The WG said registration stays, but they "would discuss commentors proposals to narrow applicability of the registration requirements"

**Next milestone:** Third-Party Data and Models (H) WG met on a public Webex **July 16, 2026**, and meets at the **2026 Summer National Meeting, Wednesday August 12, 2026, 11:45 AM–12:45 PM ET** (Hilton Tower 401, Bellows Ballroom A-D). *This is eight days from now.* A vendor who can speak to this by name on a first call is demonstrating live regulatory literacy.

**Whether this becomes a model law, guideline, or handbook framework is UNVERIFIED** — the Mondaq Spring 2026 coverage explicitly says no details were given on format or implementation timeline. One secondary source ([actuary.info](https://actuary.info/insights/naic-third-party-framework-comment-letters-industry-pushback-2026)) claims **23 comment letters** called it unworkable; **I could not verify this count against a primary source or a named law firm, and actuary.info appears to be AI-generated SEO content — treat the "23 letters" figure as UNVERIFIED.**

### Was there a new NAIC model law on AI?

**No.** As of August 2026, there is no adopted NAIC model *law* on insurer AI use. The bulletin remains guidance; the third-party vendor framework is the closest thing to a new instrument and is still in draft with unresolved format.

---

## 3. State-Level AI Regulation Touching Claims — The Precision That Matters

**This is the single highest-leverage distinction in the entire brief.** Most published summaries flatten it. Getting it right is a credibility marker; getting it wrong is disqualifying.

### Summary table — claims vs. underwriting/pricing

| Jurisdiction | Instrument | Underwriting/Pricing | **Claims** | Third-party vendor language |
|---|---|---|---|---|
| **NAIC Model Bulletin** (25 jurisdictions) | Bulletin | Yes | **YES** — via UCSPA #900; guideline 1.6 names "claim administration and payment" | Extensive (§4.0, §4 Part 2) |
| **New York** | Circular Letter No. 7 (7/11/24) | Yes | **NO — expressly excluded** | Yes, but only for UW/pricing |
| **New York** | 23 NYCRR Part 500 + Oct 2024 AI letter | N/A (cyber) | **Yes — use-case agnostic** | Extensive (500.11) |
| **Colorado** | SB21-169 / § 10-3-1104.9 | Yes | **YES — statutorily defined in** | Statute enables rules |
| **Colorado** | Reg 10-1-1 (governance) | Yes | **YES — "in any insurance practice"** (life, PPA, health only) | Yes, §5.B |
| **Colorado** | Reg 10-1-2 (quantitative testing) | Yes | **NO — life underwriting only** | — |
| **California** | CDI Bulletin 2022-5 (6/30/22) | Yes | **YES — named in the title and body** | Implicit |
| **California** | SB 1120 | N/A | **Yes — but health plans/disability insurers, utilization review only. NOT P&C.** | — |
| **Texas** | Bulletin B-0036-20 (9/30/20) | Yes | **YES — "claims handling" named** | **YES — explicitly third-party data** |
| **Texas** | TRAIGA / HB 149 (eff. 1/1/26) | — | — | **Insurance carve-out** |
| **Illinois** | Company Bulletin 2024-08 (3/13/24) | Yes | **YES — cites 215 ILCS 5/154.5 Improper Claims Practices** | Adopts NAIC §4.0 |
| **Illinois** | HB 3773 / PA 103-0804 | **N/A — EMPLOYMENT law, not insurance** | N/A | N/A |

### New York — NYDFS Circular Letter No. 7 (July 11, 2024)

**Source:** [dfs.ny.gov/industry-guidance/circular-letters/cl2024-07](https://www.dfs.ny.gov/industry-guidance/circular-letters/cl2024-07)

**The scope sentence, verbatim — this is the one to know cold:**

> "This Circular Letter is not intended to address phases of the insurance product lifecycle other than underwriting and pricing."

**CL7 does NOT apply to claims.** Anyone who tells a New York-domiciled carrier that CL7 governs their claims AI is wrong, and a claims-focused NY carrier's compliance officer will know it. Conversely, a vendor who correctly says *"CL7 doesn't reach you here — your exposure is the UCSPA and Part 500"* is instantly more credible than the field.

**Third-party responsibility (verbatim):**
> "Insurers retain responsibility for understanding any tools, EDCIS, or AIS used in underwriting and pricing for insurance that were developed or deployed by third-party vendors and ensuring such tools, EDCIS, or AIS comply with all applicable laws, rules, and regulations."

**Definitions:** "ECDIS" (External Consumer Data and Information Sources) explicitly **excludes** MIB Group member exchanges, motor vehicle reports, prescription drug data, and criminal history searches.

**Other CL7 requirements** (all UW/pricing-scoped): board oversight + senior management day-to-day; written policies with annual board review; AIS/ECDIS inventories; a cross-functional committee spanning legal, compliance, risk, product, underwriting, actuarial, data science; insurers must "[n]ot rely solely on vendor claims of non-discrimination"; quantitative testing using Adverse Impact Ratio, Denials Odds Ratios, Marginal Effects, Standardized Mean Differences, Z/T-tests, Drivers of Disparity; a three-step framework (assess disparate effect → legitimate business rationale → document search for less discriminatory alternatives, repeated annually); testing before deployment and "on a regular cadence thereafter, as well as whenever material updates or changes" occur.

**But NY still reaches claims AI via cyber.** See §4 — 23 NYCRR 500.11 and the October 2024 AI industry letter are use-case agnostic and absolutely apply to a claims AI vendor touching NPI.

### Colorado — the most nuanced, and the most misreported

**Statute: SB21-169 / C.R.S. § 10-3-1104.9.** Source: [Colorado General Assembly, signed bill text](https://leg.colorado.gov/sites/default/files/2021a_169_signed.pdf)

**The definition that matters, verbatim from the enacted statute:**

> "(c) 'INSURANCE PRACTICE' MEANS MARKETING, UNDERWRITING, PRICING, UTILIZATION MANAGEMENT, REIMBURSEMENT METHODOLOGIES, **AND CLAIMS MANAGEMENT** IN THE TRANSACTION OF INSURANCE."

The legislative declaration also states insurers use these tools "in their insurance rating, underwriting, **claims**, and other business practices."

**So claims management is statutorily in scope in Colorado.** The common claim that "Colorado is underwriting-only" is wrong at the statutory level. What is true is that the *rules* adopted so far are split:

**Regulation 10-1-1 (Governance and Risk Management Framework) — reaches claims.** Source: [Amended Regulation 10-1-1, full text](https://www.insurereinsure.com/wp-content/uploads/sites/919/2025/08/Amended-Regulation-10-1-1.pdf); [Colorado DOI Notice of Adoption](https://doi.colorado.gov/announcements/notice-of-adoption-amended-regulation-10-1-1-governance-and-risk-management-framework)

- **Section 3 Applicability (verbatim):** "This regulation shall apply to all insurers authorized to do business in the state of Colorado and offering the following types of insurance: A. Individually issued life insurance; B. Private passenger automobile insurance; and C. Health benefit plans."
- **Section 5.A (verbatim):** "Insurers that offer products listed in Section 3 and that use ECDIS, as well as algorithms and predictive models that use ECDIS **in any insurance practice**, must establish a risk-based governance and risk management framework…"
- **Section 4.G (verbatim):** "'Insurance Practice' shall have the same meaning as set forth in § 10-3-1104.9(8), C.R.S."

→ **Chained together: Reg 10-1-1's governance obligations attach to ECDIS-driven claims management for life, private passenger auto, and health benefit plan insurers.**

- **Effective October 15, 2025.** Life insurers: framework available on request since Dec 1, 2024. **Private passenger auto and health: available upon Division request July 1, 2026, and annually thereafter.** Interim narrative progress report for auto/health was due **December 1, 2025** (Reg §6.A).
- **Debevoise** confirms dates: [Colorado Approves Extension of AI Regulation to Health and Auto](https://www.debevoise.com/insights/publications/2025/09/colorado-approves-extension-of-ai-regulation-to). Debevoise also notes the final version **removed** a proposed requirement "to require that the documentation of third-party oversight include an evaluation of adherence to the intended use of ECDIS."

**Regulation 10-1-2 (Quantitative Testing) — does NOT reach claims.** Life insurance underwriting only ([Mayer Brown](https://www.mayerbrown.com/en/insights/publications/2023/10/colorado-releases-draft-regulation-on-ai-testing-for-life-insurers); [Debevoise](https://www.debevoise.com/insights/publications/2023/10/the-final-colorado-ai-insurance-regulations-whats)). No parallel quantitative-testing regulation for private passenger auto has been confirmed — **UNVERIFIED whether one is in development.**

**The Colorado third-party vendor clause — read this one carefully (Reg 10-1-1, §5.B, verbatim):**

> "If an insurer uses third-party vendors and other external resources with respect to ECDIS, as well as algorithms and predictive models that use ECDIS, the insurer remains responsible for ensuring all requirements in Section 5.A. are met, including the production of any documents or information that the Division deems necessary to ensure compliance with regulatory requirements. The insurer must establish and document a process for the selection and oversight of all external resources and third-party vendors as part of the governance structure and risk management framework.
>
> **Insurers may satisfy requests for documentation and information by third-party vendors providing the requested documents or information directly to the Division on behalf of the insurer.**"

That last sentence is a **vendor obligation in all but name.** A Colorado carrier will want contractual assurance that the vendor will respond to the Division directly. Also required (§5.A.13, verbatim): "Documented description of the process used for selecting external resources including third-party vendors that supply ECDIS, algorithms, and/or predictive models that use ECDIS including the intended use…" and (§5.A.12) "Documented description of ongoing monitoring regarding the performance of algorithms and predictive models that use ECDIS **including accounting for model drift**."

### California — claims are squarely and explicitly covered

**CDI Bulletin 2022-5 (June 30, 2022).** Source: [California Department of Insurance, full PDF](https://www.insurance.ca.gov/0250-insurers/0300-insurers/0200-bulletins/bulletin-notices-commiss-opinion/upload/Bulletin-2022-5-Allegations-of-Racial-Bias-and-Unfair-Discrimination-in-Marketing-Rating-Underwriting-and-Claims-Practices-by-the-Insurance-Industry.pdf)

Title, verbatim: *"Allegations of Racial Bias and Unfair Discrimination in Marketing, Rating, Underwriting, **and Claims Practices** by the Insurance Industry."*

Verbatim:
> "insurance companies and other licensees must avoid both conscious and unconscious bias or discrimination that can and often does result from the use of artificial intelligence, as well as other forms of 'Big Data' … when marketing, rating, underwriting, **processing claims**, or investigating suspected fraud relating to any insurance transaction that impacts California residents, businesses, and policyholders."

**The two examples CDI names are claims AI failure modes, verbatim:**
> "Allegations that insurers are unfairly flagging claims from certain inner-city ZIP Codes and referring these claims to their Special Investigative Unit (or SIU). Many of these claims are then denied or the claimant is offered unreasonably low settlements…"
>
> "Allegations that insurers are using biometric data obtained through facial recognition technology to influence whether to pay or deny claims."

**This is the sharpest claims-AI regulatory text in the country and it is four years old.** Any claims-AI product with a routing, triage, fraud-referral or severity-scoring component needs an answer to the ZIP-code-proxy question in California.

**California SB 1120 (Physicians Make Decisions Act)** — signed Sept 30, 2024. Requires "a denial, delay, or modification of health care services based on medical necessity be made by a licensed physician or other health care provider competent to evaluate the specific clinical issues." Applies to **health care service plans and disability insurers in utilization review** — **not P&C claims.** Sources: [CA Senate District 13 press release](https://sd13.senate.ca.gov/news/press-release/september-30-2024/landmark-law-prohibits-health-insurance-companies-using-ai-to); [bill text](https://calhealthplans.org/wp-content/uploads/2024/11/SB-1120-Text.pdf). It's the most-cited "AI can't deny claims" law and it is frequently misapplied to P&C — **do not let it be cited loosely.**

### Texas — short, old, and the best third-party quote in the country

**Bulletin B-0036-20 (September 30, 2020).** Source: [TDI](https://www.tdi.texas.gov/bulletins/2020/B-0036-20.html). Re line: *"Insurers' use of third-party data."* Reproduced essentially in full, verbatim:

> "The Texas Department of Insurance reminds all regulated entities, their agents, and their representatives that they are **responsible for the accuracy of the data used in rating, underwriting, and claims handling – even if the data is provided by a third party.**
>
> The obligations of regulated entities are set out in several Texas Insurance Code provisions. This bulletin does not create a new legal duty, obligation, or standard of care…
>
> TDI may pursue enforcement action against an insurer if its use of inaccurate data harms policyholders. Insurers are encouraged to provide policyholders with a way to review and correct data being used by the insurer."

Six years old, three sentences, and it says the quiet part: **the carrier owns the vendor's data errors, in claims.** This is the cleanest statement anywhere of why carrier diligence on extraction accuracy is not theater.

**Texas TRAIGA (HB 149)**, effective **January 1, 2026** — [enrolled bill text](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm). Contains an insurance carve-out at **Sec. 552.056(d)**, verbatim:

> "This section does not apply to an insurance entity for purposes of providing insurance services if the entity is subject to applicable statutes regulating unfair discrimination, unfair methods of competition, or unfair or deceptive acts or practices related to the business of insurance."

→ TRAIGA's discrimination provision does **not** add a layer for insurers. Useful to know so you don't over-warn.

### Illinois — adopted the NAIC bulletin nearly verbatim, and it reaches claims

**Company Bulletin 2024-08 (March 13, 2024).** Source: [Illinois DOI](https://idoi.illinois.gov/content/dam/soi/en/web/insurance/companies/companybulletins/CB2024-08.pdf). Near-verbatim adoption of the NAIC model, with Illinois citations substituted. Verbatim:

> "**Improper Claims Practices: 215 ILCS 5/154.5** sets forth standards for the investigation and disposition of claims arising under policies or certificates of insurance issued to residents of Illinois."
>
> "Insurers are expected to adopt practices, including governance frameworks and risk management protocols, that are designed to ensure that the use of AI Systems does not result in: 1) unfair trade practices, as defined in 215 ILCS 5/421 et seq.; or 2) unfair claims settlement practices, as defined in 215 ILCS 5/154.5."

Carries the NAIC "Third Party" definition verbatim and the full §4.0 third-party section.

**Illinois HB 3773 / Public Act 103-0804 is an EMPLOYMENT law, not insurance.** It amends the Illinois Human Rights Act to regulate AI in recruitment, hiring, promotion, discipline, discharge; bans race or ZIP code as a proxy for race in employment decisions; requires notice; **effective January 1, 2026.** Several AI-generated "AI law tracker" sites incorrectly list it under insurance — it is not an insurance law. Sources: [Hinshaw](https://www.hinshawlaw.com/), [LegiScan HB3773](https://legiscan.com/IL/bill/HB3773/2023).

---

## 4. Vendor / Third-Party Risk Management — What InfoSec and TPRM Actually Demand

### The regulatory floor (these are not optional, and they are not "enterprise nice-to-haves")

**NAIC Insurance Data Security Model Law (#668), Section 4.F — verbatim.** Source: [NAIC model-law-668.pdf](https://content.naic.org/sites/default/files/model-law-668.pdf)

> "**F. Oversight of Third-Party Service Provider Arrangements**
> (1) A Licensee shall exercise due diligence in selecting its Third-Party Service Provider; and
> (2) A Licensee shall require a Third-Party Service Provider to implement appropriate administrative, technical, and physical measures to protect and secure the Information Systems and Nonpublic Information that are accessible to, or held by, the Third-Party Service Provider."

*(NAIC publishes state adoption maps for #668 — [April 1, 2026](https://content.naic.org/sites/default/files/cmte-h-cybersecurity-wg-state-adoption-map-model-668.pdf) and [July 4, 2026](https://content.naic.org/sites/default/files/legal-adoption-map-668-idsm.pdf) — but both are graphical with no extractable reference list. **Exact adopting-state count as of mid-2026 is UNVERIFIED.** South Carolina was first, in 2018.)*

**NYDFS 23 NYCRR § 500.11 — Third-party service provider security policy. Verbatim, in full** (as amended Nov 2023; source: [NYDFS Second Amendment text PDF](https://www.dfs.ny.gov/system/files/documents/2023/10/rf_fs_2amend23NYCRR500_text_20231101.pdf)):

> "(a) Each covered entity shall implement written policies and procedures designed to ensure the security of information systems and nonpublic information that are accessible to, or held by, third-party service providers. Such policies and procedures shall be based on the risk assessment of the covered entity and shall address to the extent applicable:
> (1) the identification and risk assessment of third-party service providers;
> (2) **minimum cybersecurity practices required to be met by such third-party service providers in order for them to do business with the covered entity;**
> (3) due diligence processes used to evaluate the adequacy of cybersecurity practices of such third-party service providers; and
> (4) periodic assessment of such third-party service providers based on the risk they present and the continued adequacy of their cybersecurity practices.
>
> (b) Such policies and procedures shall include relevant guidelines for due diligence and/or contractual protections relating to third-party service providers including to the extent applicable guidelines addressing:
> (1) the third-party service provider's policies and procedures for access controls, **including its use of multi-factor authentication as required by section 500.12**…;
> (2) the third-party service provider's policies and procedures for **use of encryption as required by section 500.15** to protect nonpublic information in transit and at rest;
> (3) **notice to be provided to the covered entity in the event of a cybersecurity event** directly impacting the covered entity's information systems or the covered entity's nonpublic information being held by the third-party service provider; and
> (4) **representations and warranties addressing the third-party service provider's cybersecurity policies and procedures** that relate to the security of the covered entity's information systems or nonpublic information."

**This is literally the carrier's vendor questionnaire, written into law.** MFA, encryption in transit and at rest, breach notification SLA, and security reps & warranties are the four things a NY-regulated carrier is *required* to extract from you. There is no negotiating them away.

**NYDFS AI cybersecurity industry letter (October 16, 2024).** Source: [dfs.ny.gov](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20241016-cyber-risks-ai-and-strategies-combat-related-risks). Requires TPSP policies with "guidelines for conducting due diligence before a Covered Entity uses a TPSP," and evaluating "the threats facing TPSPs from the use of AI and AI-enabled products and services; how those threats, if exploited, could impact the Covered Entity." For AI vendors, entities should "consider incorporating **additional representations and warranties related to the secure use of Covered Entities' NPI, including requirements to take advantage of available enhanced privacy, security, and confidentiality options.**"

→ That last clause is the regulatory root of the "do you train on our data?" question (see §9).

### The commercial artifact stack a carrier TPRM review will request

Based on the regulatory requirements above plus standard financial-services TPRM practice:

| Artifact | What it proves | Notes |
|---|---|---|
| **SOC 2 Type 2** | Controls operated effectively over a period | The default gate. Type 1 (point-in-time) is usually rejected as insufficient. |
| **ISO/IEC 27001** | ISMS certification | Often accepted in lieu of / alongside SOC 2, especially for non-US carriers |
| **ISO/IEC 42001** | AI management system | Newer; increasingly requested of AI vendors specifically |
| **Penetration test report** | External validation, recent | Usually annual; carriers often want the full report or at least an attestation letter, not just a summary |
| **Subprocessor list** | Downstream data flow | Drives the "which LLM provider, in which region" conversation |
| **DPA + data residency** | Contractual data handling | US-only processing is a common hard requirement |
| **Cyber insurance certificate** | Financial backstop | Limits are negotiated against contract value and data volume |
| **Financial viability review** | Vendor won't disappear | **The startup killer** — see below |
| **SIG / SIG Lite** (Shared Assessments) | Standardized questionnaire | **800+ questions across 18 risk domains**; "[u]sed by many commercial, retail, and investment banks around the world" — [Microsoft Learn](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-shared-assessments), [Google Cloud](https://cloud.google.com/security/compliance/sig) |
| **CSA CAIQ / STAR** | Cloud-specific self-assessment | ~**300 questions**; published to STAR registry for reuse; **a questionnaire, not a certification** — [Cloud Security Alliance](https://cloudsecurityalliance.org/blog/2021/09/01/what-is-caiq) |
| **Model cards / model documentation** | AI-specific | Driven by NAIC §3.3(a)-(b) model inventory and documentation requirements |

**Volume context:** Whistic reports an **average of 237 vendors per company in 2024** — [Whistic TPRM guide](https://www.whistic.com/resources/guides/a-complete-guide-to-third-party-risk-management-tprm-in-2025). A carrier TPRM team is not reviewing you in isolation; you are in a queue.

### Timelines — and the caveat

**SOC 2 Type 2:** the observation window is typically **3 to 12 months** (6 months most common), with total elapsed time to a first report roughly **6–12 months** — 1–3 months readiness, 3–12 months observation, 4–8 weeks fieldwork and reporting. **ISO/IEC 42001:** roughly **6–12 months**, with cost estimates spanning **$30K–$300K** all-in first year (registrar audit fees alone $5K–$25K).

⚠️ **Source-quality caveat:** these timeline and cost figures come from vendor-marketing and SEO-optimized compliance sites ([CompassITC](https://www.compassitc.com/blog/selecting-your-soc-2-type-2-observation-period), soc2auditors.org, areebi.com, brightdefense.com, etc.), several of which appear to be AI-generated content farms. The AICPA's own public pages do not state a required observation window. **Treat the 3–12 month range as well-established industry practice but the specific cost figures as UNVERIFIED.** The directional point — that a Type 2 cannot be conjured in the middle of a sales cycle because it requires elapsed time by definition — is structurally certain and is the part that matters.

### How this kills startup deals

The mechanism is not that startups fail security review. It is:

1. **Type 2 is time, not effort.** A vendor without a Type 2 report cannot obtain one inside a 90-day evaluation. The observation period has to have already happened. This is a hard, non-negotiable gate that no amount of sales urgency compresses.
2. **Financial viability review kills pre-Series-B vendors on non-security grounds.** Carriers ask for audited financials, runway, and customer concentration. A startup that clears every security control can still be rejected as a going-concern risk on a system that will sit in the claims critical path. **This is the most under-anticipated killer** and it is invisible in the security questionnaire.
3. **The questionnaire is 800+ questions** (SIG) and typically routed to a security/compliance function the startup doesn't have. Response quality degrades, which reads as immaturity.
4. **Cyber insurance limits** demanded often exceed what an early-stage company carries, requiring a mid-deal policy increase.
5. **Subprocessor disclosure** surfaces the foundation-model provider, which reopens the data-training question with a new party in the chain (§9).
6. **Sequencing.** Security review typically starts *after* commercial terms are agreed, so a failure here restarts the whole cycle rather than redirecting it.

**Published sales-cycle timelines** ([Iterators](https://www.iteratorshq.com/blog/enterprise-sales-for-startups-security-legal-and-procurement-requirements/), insurtech GTM blogs) cite carrier deals "often running 6 to 18 months through procurement, security questionnaires, legal, and pilot phases," with SOC 2 preparation recommended "3-6 months before your first enterprise deal." **These are low-authority sources — directionally consistent with the regulatory analysis above but not independently verified.**

---

## 5. Typical Buying Process and Timeline — Mid-Size Carrier Buying Claims AI

### Hard data on where carriers actually are

| Metric | Figure | Source |
|---|---|---|
| P&C insurers still at exploration or PoC stage | **60%** | Capgemini *2026 World P&C Insurance Report*, **344 senior insurance executives across 18 markets**, published **July 24, 2026** — [Insurance Business](https://www.insurancebusinessmag.com/us/news/technology/most-pandc-insurers-remain-stuck-in-the-ai-pilot-stage--report-583646.aspx) |
| Insurers **not using KPIs** to measure AI investment effectiveness | **42%** | Capgemini 2026, ibid. |
| AI spend to technology vs. change management | **72% / 28%** | Capgemini 2026, ibid. |
| Insurers with gen AI implemented in ≥1 business function | **76%** (L&A 82%, P&C 70%) | Deloitte, **200 US insurance executives (100 L&A, 100 P&C), June 2024** — [Scaling gen AI in insurance](https://www.deloitte.com/us/en/insights/industry/financial-services/scaling-gen-ai-insurance.html) |
| Insurance leaders who believe gen AI benefits outweigh risks | **45%** (majority think risks outweigh, or undecided) | Deloitte, ibid. |
| GenAI projects abandoned after PoC by end of 2025 | **≥30%** | [Gartner, July 29, 2024](https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025) |
| B2B deals involving procurement professionals | **60% in 2026**, up from **53% in 2025** | [Forrester 2026 B2B predictions](https://www.digitalcommerce360.com/2025/10/28/forrester-b2b-buyers-demand-proof-not-promises/) |

Deloitte's stated **top barriers to scaling**, in order: (1) **lack of business line support — cited as the most important failure factor**, (2) poor data and AI foundations, (3) legacy IT infrastructure, (4) inadequate collaboration between business and tech functions. Deloitte also found the **largest cluster of respondents still in the "scoping" stage post-PoC**, and that respondents rated **talent as their least-equipped readiness area**. Their top governance concerns, in priority order: **data security and privacy, AI trustworthiness, explainability of results.**

Capgemini's stated top barrier: **poor data quality**, with insurers storing information across separate legacy systems in different formats and quality levels.

### The realistic stage model

| Stage | Who drives | Typical duration | What kills it |
|---|---|---|---|
| **Initiation** | VP Claims / Claims Ops / Chief Claims Officer — a business owner with a metric problem (cycle time, LAE, adjuster capacity, leakage). Rarely IT. Rarely "innovation." | — | Innovation-team-sourced deals die when the business line never owned it — this is **Deloitte's #1 failure factor** |
| **Discovery / problem fit** | Business owner + claims ops analysts | 2–6 weeks | Vendor pitches capability instead of the specific metric |
| **PoC / pilot** | Business owner, data team, often on sanitized or historical data | 4–12 weeks | Data access takes longer than the pilot; success criteria never defined (**42% of insurers don't use AI KPIs**) |
| **Security / TPRM review** | InfoSec, TPRM, sometimes runs parallel, often serial | **6 weeks – 6 months** | No SOC 2 Type 2; financial viability; subprocessor disclosure |
| **Legal / contracting** | Procurement + legal + privacy | 4–12 weeks | Data training rights, IP, audit rights, liability caps, indemnity (§9) |
| **Compliance / regulatory sign-off** | Chief Compliance Officer, sometimes Chief Actuary | 2–8 weeks | AIS Program fit; whether the use case is "high-risk" under the carrier's own taxonomy |
| **Board / ERM visibility** | If material spend or consumer-facing decisioning | varies | NAIC guideline 1.3 puts AI strategy accountability at senior management reporting to the board |
| **Production rollout** | IT + claims ops + core-system integration | 8–24 weeks | Guidewire/Duck Creek integration effort (§8) |

**Realistic elapsed time, first call to production, mid-size carrier: 9–18 months.** Faster is possible only where (a) the vendor already has a SOC 2 Type 2 and a completed SIG on the shelf, (b) the use case is read-only/advisory rather than decisioning, and (c) a validated core-system integration already exists.

**The compounding effect:** these stages are largely serial, and a failure at security or legal sends you back to the start of that stage, not to the next one. The single largest lever on total elapsed time is **having the security and legal artifacts complete before the pilot ends**, so those stages run in parallel with the pilot rather than after it.

**Regulatory scrutiny is mostly indirect.** No state requires pre-approval of a claims AI vendor today. The exposure is: (a) market conduct exam under Model #693 / the AI Systems Evaluation Tool in 12 pilot states, (b) the carrier's own AIS Program documentation obligations, (c) Colorado's July 1, 2026 auto/health governance availability deadline, and (d) — prospectively — the NAIC third-party vendor **registration** framework, which would make this direct for the first time.

---

## 6. What "Proof" Carriers Actually Accept

### The regulator has already told you what validation means

**NAIC Model Bulletin §3.4, verbatim:**

> "Validating, testing, and retesting as necessary to assess the generalization of AI System outputs upon implementation, including the suitability of the data used to develop, train, validate and audit the model. **Validation can take the form of comparing model performance on unseen data available at the time of model development to the performance observed on data post-implementation, measuring performance against expert review, or other methods.**"

This is the most useful sentence in the bulletin for a vendor, because it **names two acceptable proof formats**: (1) held-out/unseen data performance vs. post-implementation performance, and (2) **performance measured against expert review** — i.e., benchmarking the model against what the carrier's own adjusters produced. A pilot designed to produce exactly these two artifacts hands the carrier its §3.4 documentation.

Paired with §3.3(c), which requires assessment of "interpretability, repeatability, robustness, regular tuning, reproducibility, traceability, **model drift**, and the auditability of these measurements," and §1.7's requirement to cover "on-going monitoring" — the carrier needs *ongoing* measurement, not a one-time benchmark.

### What carriers accept, ranked

**Accepted, strongest first:**

1. **Accuracy benchmarks on the carrier's own documents**, held-out, with the carrier's own adjusters as the reference standard. This is §3.4's "measuring performance against expert review" — it's the format the regulator named, and it's the only evidence that survives the "your documents aren't like our documents" objection.
2. **Shadow-mode / parallel run** — the model runs alongside humans on live volume without touching the decision. Produces §3.4 evidence continuously, carries near-zero consumer risk, and sidesteps the human-in-the-loop question during evaluation (NAIC proportionality factor (iii)).
3. **Named reference customers of comparable size and line of business**, ideally reachable for a direct call. Guidewire's own specialization criteria require competency "as validated by Guidewire certification achievements **and customer references**" — references are institutionalized in the ecosystem.
4. **Third-party validation** — SOC 2 Type 2, ISO 42001, independent model audit.
5. **Product trials.** Forrester predicts **over 50% of business buyers will use product trials as a decisive step before purchase commitment**, and warns "B2B sellers must treat trials as strategic differentiators, not as pre-sales giveaways" ([Forrester 2026 B2B predictions](https://www.digitalcommerce360.com/2025/10/28/forrester-b2b-buyers-demand-proof-not-promises/)).

**Dismissed:**

- **Vendor-published accuracy on vendor-chosen benchmarks.** NYDFS CL7 tells insurers directly to "[n]ot rely solely on vendor claims of non-discrimination" — the posture generalizes.
- **Demos on synthetic or cherry-picked documents.**
- **Logo walls without contactable references.**
- **Aggregate ROI claims without the carrier's own baseline.** With **42% of insurers not using KPIs for AI investment** (Capgemini 2026), the carrier often *cannot* validate your ROI claim against their own numbers — which makes them trust it less, not more.
- **"Powered by [frontier model]" as a differentiator.** Gartner's "agent washing" finding (§7) has made this a negative signal.

**Build-vs-buy tailwind:** MIT's report found purchasing from specialized vendors with partnerships succeeded **~67%** of the time versus **~33%** for internal builds — "one-third as often" ([Fortune](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/)). Caveat the source (§7), but it is the most-cited number in the buy-side argument and cuts *for* vendors.

⚠️ **Gap flag:** there is little authoritative *published* research on shadow-mode/parallel-run adoption specifically in insurance claims. Searches surfaced mainly vendor blogs and LinkedIn posts. The practice is well-attested in ML deployment generally and is strongly implied by NAIC §3.4, but **specific insurance-claims shadow-mode adoption rates are UNVERIFIED.**

---

## 7. 2026 AI Buyer Skepticism — Hard Numbers

### The MIT NANDA "95% of AI pilots fail" study — and why you should handle it carefully

**The claim.** MIT Media Lab's NANDA initiative, *The GenAI Divide: State of AI in Business 2025* (published ~August 2025). As reported by [Fortune](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/):

- "about 5% of AI pilot programs achieve rapid revenue acceleration; the vast majority stall, delivering little to no measurable impact on P&L"
- "The 95% failure rate for enterprise AI solutions represents the clearest manifestation of the GenAI Divide"
- Root cause identified as a **"learning gap"** — not model quality — where generic tools fail to adapt to enterprise workflows
- Build vs. buy: **~67% success purchasing from specialized vendors vs. ~33% for internal builds**
- Lead author Aditya Challapally: "Some large companies' pilots and younger startups are really excelling with generative AI."
- Fortune reported methodology as **150 interviews, 350 employee survey respondents, 300 public AI deployments**

**The critique — and it is substantial.** Source: [NewMR, "Myth Number 2: MIT Showed That 95% of AI Pilots Fail"](https://newmr.org/blog/myth-number-2-mit-showed-that-95-of-ai-pilots-fail/)

- **The 95% is not a pilot failure rate.** The report's own funnel: **60% of organizations investigated AI tools, 20% reached pilot stage, 5% achieved successful implementation.** That means **~25% of actual pilots met the success threshold — not 5%.** The widely-quoted "95% of pilots fail" misreads a top-of-funnel figure as a pilot conversion rate.
- **Stringent success bar:** "deployment beyond pilot, with measurable KPIs, and ROI measured six months after the pilot."
- **Not peer-reviewed.** The document self-described as **"Preliminary Findings"** and stated "views are those of the authors and not their affiliated employers." The original MIT-hosted link now redirects.
- **Sample inflation in the press.** The document itself cited **"52 interviews and 153 leaders"**; Fortune reported **"150 interviews and survey of 350 employees."** The "zero return" finding rested on **just 52 interviews**.
- Authors acknowledged figures were only **"directionally accurate,"** based on interviews rather than official reporting, with possible selection bias.
- **Kevin Werbach** (Wharton) concluded the MIT association was "potentially misleading" and "the central claim insufficiently supported."
- **Paul Roetzer** noted the success definition ignored "efficiency gains, cost reductions, churn reduction and other indirect value."
- **Conflict of interest:** the working paper came from NANDA, which builds agentic AI infrastructure, and recommended agentic infrastructure as the solution.

**How to use this:** buyers will cite the 95% at you. The disarming move is to know the funnel math (60/20/5 → ~25% of pilots succeed) and the 52-vs-150 sample discrepancy better than they do — then agree with the underlying point anyway, because the *real* finding (generic tools fail, workflow-adapted tools succeed, bought beats built) supports a well-scoped vendor.

### Gartner on agentic AI — the sharpest numbers

**Source:** [Gartner press release, June 25, 2025](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), as reported by [RCR Wireless](https://www.rcrwireless.com/20250627/business/agentic-ai-gartner) *(Gartner's own page returns 403 to automated fetch; figures below via RCR Wireless reporting)*

| Finding | Figure |
|---|---|
| Agentic AI projects canceled by end of 2027 | **over 40%** |
| Vendors of "thousands" actually offering genuine agentic capability | **130** |
| Enterprise applications with agentic AI **today** | **less than 1%** |
| Enterprise applications expected to embed agentic AI by 2028 | **33%** |
| Day-to-day work decisions made autonomously by 2028 | **15%** |
| Jan 2025 poll: significant investment in agentic AI | **19%** |
| conservative investment | **42%** |
| no investment | **8%** |
| waiting or unsure | **31%** |
| Poll sample | **3,412 webinar attendees** |

**"Agent washing"** — Gartner's term for vendors rebranding existing AI assistants, chatbots, or RPA as "agentic AI" without delivering true capability.

**Anushree Verma, Senior Director Analyst, Gartner — verbatim:**
> "Most agentic AI projects right now are early-stage experiments or proof of concepts that are mostly driven by hype"
>
> "Many use cases positioned as agentic today don't require agentic implementations"
>
> "To get real value from agentic AI, organizations must focus on enterprise productivity, not just individual task augmentation"

**Hype cycle position:** agentic AI sits at the **Peak of Inflated Expectations** — "the precipice before the inevitable slide into the Trough of Disillusionment." *(Placement of insurance-specific AI on the Gartner hype cycle: **UNVERIFIED** — I could not retrieve an insurance-specific hype cycle.)*

**Direct implication:** the word "agent" in a first-call pitch is now a liability, not an asset. **130 of thousands** is a ~2-5% genuineness rate by Gartner's own count, and sophisticated buyers know it.

### Broader B2B buyer skepticism

**Forrester 2026 B2B predictions** ([Digital Commerce 360](https://www.digitalcommerce360.com/2025/10/28/forrester-b2b-buyers-demand-proof-not-promises/)):

- **19% of business buyers reported lower confidence in purchases due to AI-generated inaccurate or misleading results**
- **60% of B2B deals will involve procurement professionals** (up from 53% in 2025)
- **Over 50% of business buyers will use product trials as a decisive step**

Verbatim:
> "B2B buying will be defined by tangible evidence, accountability, and continued buyer empowerment."
>
> "As buyers confront information overload and misinformation from AI, they are turning back to people they can trust."
>
> "Brand still matters, but in an age of scrutiny, confidence now comes from proof that products deliver measurable value."

**INFUSE Voice of the Buyer 2026** ([infuse.com](https://infuse.com/insight/voice-of-the-buyer-ai-research-reality-check-from-hype-to-proof/)): identifies a "Trust Gap as the defining condition of B2B buying in 2026: despite more access to information than ever from vendors, buyer confidence in their purchase decisions is at an all-time low." *(Vendor-published research — treat as directional.)*

### Insurance-specific disillusionment

- **60% of P&C insurers still at exploration or PoC** — Capgemini 2026, n=344, 18 markets
- **42% don't use KPIs to measure AI investment effectiveness** — Capgemini 2026
- **72% of AI spend to technology, 28% to change management** — Capgemini 2026; ReSource Pro's Mark Breading (n=40+ executives), verbatim: *"Organizations winning with AI are treating it as a business transformation, not an IT initiative."*
- **≥30% of GenAI projects abandoned after PoC by end of 2025** "due to poor data quality, inadequate risk controls, escalating costs or unclear business value" — Gartner
- **45% of insurance leaders believe gen AI benefits outweigh risks**; the majority think risks outweigh or are undecided — Deloitte, n=200

⚠️ **Numbers I deliberately did NOT use.** Several searches surfaced attractive figures — "48% of global insurers run generative AI in production," "22% planning agentic AI by year-end 2026," "production deployments jumping from 37% to 61%," "STP rates reaching 70-90%," "only 7% of insurance AI initiatives advance beyond pilot," "65% of insurers planning scaled AI agents for claims in 2026," "claims resolved 75% faster with 30-40% cost reductions," "GenAI spending from $70M to $320M." **All of these trace to actuary.info, swept.ai, stealthagents.com, bevaya.ai, vantage/door3 and similar sites that appear to be AI-generated SEO content attributing figures to Celent, Datos Insights, or Capgemini without retrievable primary sources.** Celent's own pages return 403 to automated fetch, so I could not verify. **Treat all of these as UNVERIFIED and do not repeat them in a customer-facing setting** — citing a fabricated Celent number to a carrier that subscribes to Celent is a fatal credibility event.

---

## 8. Guidewire Ecosystem — and Duck Creek's Equivalent

### Guidewire PartnerConnect structure

**Source:** [Guidewire PartnerConnect enhancement announcement, October 23, 2024](https://www.businesswire.com/news/home/20241023935135/en/Guidewire-Unlocks-Business-Transformation-and-Growth-with-Enhanced-PartnerConnect-Program-and-Exceptional-Ecosystem-Momentum/)

**Two tracks, restructured in Oct 2024:**

- **Consulting Partners:** Select → Advantage → Global (Premier and Strategic)
- **Technology Partners** (formerly "Solution" partners): **Growth** (merging the former Access and Select tiers) → **Advantage** → **Premier**

**Ecosystem scale (note the figures vary by date and by what's being counted):**

| Metric | Figure | Date / source |
|---|---|---|
| Technology partners | **210+** | Oct 2024 |
| Integrations in Marketplace | **250+** | Oct 2024 |
| Cloud-native integrations | **110+** | [Jan 10, 2025](https://www.businesswire.com/news/home/20250110757220/en/Guidewire-PartnerConnect-Ecosystem-Surpasses-110-Cloud-Native-Integrations-Enables-Insurers-to-Accelerate-Business-Growth-and-Unlock-New-Opportunities) |
| **Extensions in Marketplace** | **500+** | [Current Marketplace page, 2026](https://www.guidewire.com/products/technology/guidewire-marketplace) |
| Consultants trained/experienced | **25,000+** | Oct 2024 |
| Specializations achieved | **246 across 27 SI partners** | Oct 2024 |

### What "Ready for Guidewire" validation means

**Verbatim, from Guidewire:**

> "All *Ready for Guidewire* integrations are validated for quality and compatibility with Guidewire, and can be found on the Guidewire Marketplace." (Oct 2024)
>
> "All of our Ready for Guidewire partner solutions are validated for **security, quality, and compatibility** with Guidewire" (Jan 2025)
>
> "*Ready for Guidewire* accelerators developed by PartnerConnect Solution members have been **rigorously reviewed by Guidewire, adhere to Guidewire software design principles, and meet established criteria**." (Oct 2024)

**From the current Marketplace page** ([guidewire.com/products/technology/guidewire-marketplace](https://www.guidewire.com/products/technology/guidewire-marketplace)):

> "Every partner is vetted and every extension is tested, so you can trust the solutions you download are secure, compliant, and fully compatible."
>
> "100% Validated—Every extension is tested by Guidewire for security, compliance, and compatibility."
>
> "every extension is triple-validated for security, compliance, and compatibility"

Four-step model: Guidewire Validation → Marketplace Publication (only solutions passing strict validation standards) → Instant Access → Seamless Deployment. Validated solutions are published to the Marketplace and available to customers **at no charge**.

Specializations require partners to "demonstrate skills, knowledge, and competency in a specific Guidewire product or solution, **as validated by Guidewire certification achievements and customer references**."

⚠️ **The detailed technical criteria, fee structure, and timeline for obtaining Ready for Guidewire validation are not published publicly** — `marketplace.guidewire.com/s/about-ready-for-guidewire` returns 404 to automated fetch, and the requirements appear to sit behind the PartnerConnect portal. **Specific validation requirements, cost, and elapsed time are UNVERIFIED.**

### Does being (or not being) validated matter to a carrier buyer?

**Yes, materially — for three distinct reasons:**

1. **It is a pre-cleared security signal.** Guidewire says it validates for *security and compliance*, not just compatibility. That is a partial substitute for a slice of the carrier's own TPRM review — and given §4, anything that shortens TPRM is worth real money.
2. **It collapses integration cost and risk.** The competitive framing is explicit — FurtherAI describes its Guidewire partnership as delivering a "pre-integrated solution for the Guidewire Marketplace" so that "AI agents for insurance will be pre-integrated with the core systems carriers already use" ([FurtherAI](https://www.furtherai.com/blog/furtherai-partners-with-guidewire-to-close-a-long-standing-gap-in-insurance-ai)). Without it, the carrier's IT organization owns a custom integration — which lands in a queue behind the core modernization roadmap.
3. **The claims-AI category is already crowded with validated competitors.** Indico Data, expert.ai, CLARA, Roots, Ushur, and Liberate have all launched validated ClaimCenter accelerators through the Marketplace. **Not** being validated is now a visible gap rather than a neutral fact, because the buyer can see the alternatives on the Marketplace.

**Honest counterweight for a first call:** validation is a *distribution and friction* advantage, not a capability claim. It does not prove extraction accuracy on the carrier's documents. If you are unvalidated, the correct posture is to name it before the buyer does, state where you are in the process, and redirect to §6 proof — accuracy on their documents against their adjusters. Pretending it doesn't matter reads as ignorance of the ecosystem.

### Duck Creek's equivalent — materially weaker and less formalized

**Sources:** [Duck Creek Content Exchange](https://www.duckcreek.com/content-exchange/), [Become a Partner](https://www.duckcreek.com/become-a-partner/), [Anywhere Ecosystem press release](https://www.duckcreek.com/resource/press-releases/the-duck-creek-anywhere-ecosystem-expands-with-enhanced-content-exchange-and-new-collection-of-anywhere-enabled-integrations/)

- **Three partner types:** Systems Integrators, Solution Partners, Consulting Partners. No published tier structure equivalent to Guidewire's Growth/Advantage/Premier.
- **Content Exchange:** **more than 180 assets**, including pre-configured line of business kits, reports, and integrations, comprising "the Duck Creek Anywhere API, Anywhere Managed Integrations, and new Anywhere Enabled Integrations." **More than 50 third-party integrations.**
- **Onboarding:** a **Partnership Request Form**, reviewed "by a member of our Partner Ecosystem team."
- CEO Michael Jackowski, verbatim: "Duck Creek's objective is to enable P&C carriers to be connected, smart, and nimble" by remaining "open both in terms of technology and partnerships."

⚠️ **Duck Creek publishes no equivalent to "Ready for Guidewire" validation.** The press release describes no certification, validation, or vetting process for partner integrations, and the definition of "Anywhere Managed Integrations" vs. "Anywhere Enabled Integrations" is not stated publicly. **Whether Duck Creek performs security/quality vetting is UNVERIFIED.**

**Comparative implication:** ~500 Marketplace extensions and 210+ technology partners (Guidewire) vs. ~180 total assets and 50+ third-party integrations (Duck Creek). Guidewire's ecosystem is roughly an order of magnitude more developed and far more formalized as a trust signal. For a Duck Creek carrier, ecosystem membership carries less weight — which means proof (§6) and security artifacts (§4) carry proportionally more.

---

## 9. Data and Model Terms Carriers Fight Over

Every item below traces to a specific regulatory requirement — which is why they are non-negotiable rather than posturing. The vendor who understands *why* the carrier is asking closes faster than the one who treats it as procurement friction.

### 9.1 Does the vendor train on carrier data?

**No US insurance regulation expressly prohibits it.** The pressure is contractual, and it derives from three places:

- **NAIC Model Bulletin §3.5:** "The protection of non-public information, particularly consumer information, including unauthorized access to the Predictive Models themselves."
- **NYDFS Oct 2024 AI letter:** entities should "consider incorporating **additional representations and warranties related to the secure use of Covered Entities' NPI, including requirements to take advantage of available enhanced privacy, security, and confidentiality options.**"
- **NYDFS 500.11(b)(4):** "representations and warranties addressing the third-party service provider's cybersecurity policies and procedures."

**Standard carrier ask:** no training on carrier data; no cross-customer model improvement; contractual flow-down to the foundation-model subprocessor. **The subprocessor flow-down is the part startups most often cannot answer**, because it depends on their LLM provider's enterprise terms — and disclosing the subprocessor (required) immediately raises it.

### 9.2 IP ownership of extracted data

**NAIC Section 4, Part 2.2 explicitly lists this as an exam request item, verbatim:** contracts "including terms relating to representations, warranties, data security and privacy, **data sourcing, intellectual property rights**, confidentiality and disclosures, and/or cooperation with regulators."

Because the regulator has named IP rights as something it will ask to see, carrier legal treats it as a documented position, not a throwaway. Typical fault lines: ownership of extracted/structured output from carrier documents (carrier expects to own it outright); ownership of derived aggregates and benchmarks; whether the vendor may retain anything post-termination; data deletion and return on exit.

### 9.3 Model versioning and change notification

**This is the most under-appreciated term for AI vendors, and it is squarely regulator-driven.**

- **NAIC §2.4:** processes for "designing, developing, verifying, deploying, using, updating, and monitoring Predictive Models, including a description of methods used to detect and address errors, performance issues, outliers, or unfair discrimination"
- **NAIC §3.3(c):** assessments including "interpretability, repeatability, robustness, regular tuning, reproducibility, traceability, **model drift**, and the auditability of these measurements"
- **NAIC §1.7:** the AIS Program must address "**updating** and retirement"
- **NAIC Section 4, 1.3(d) and 2.4:** documentation "pertaining to validation, testing, and auditing, including **evaluation of Model Drift**"
- **Colorado Reg 10-1-1 §5.A.12:** "Documented description of ongoing monitoring regarding the performance of algorithms and predictive models that use ECDIS **including accounting for model drift**"
- **NYDFS CL7:** testing required before deployment and "on a regular cadence thereafter, as well as **whenever material updates or changes**" occur

**Why this bites AI vendors specifically:** a carrier's AIS Program requires an inventory of models and documentation of each version's validation. A vendor that silently swaps the underlying foundation model, or ships continuous updates, **breaks the carrier's compliance posture without either party noticing.** Carriers increasingly demand advance written notice of material model changes, the right to re-validate before a change takes effect, and version pinning.

**A vendor who proactively offers version pinning + change notice + re-validation windows is solving a problem the carrier's compliance team has and hasn't yet articulated to procurement.** This is arguably the strongest single differentiator available on a first call, because almost no vendor leads with it.

### 9.4 Right to audit

**NAIC §4.2, verbatim** — contracts should "Provide audit rights and/or entitle the Insurer to receive audit reports by qualified auditing entities" and "Require the third party to cooperate with the Insurer with regard to regulatory inquiries and investigations related to the Insurer's use of the third-party's product or services." **§4.3** requires actual "performance of contractual rights regarding audits."

**Colorado goes further, Reg 10-1-1 §5.B, verbatim:** "Insurers may satisfy requests for documentation and information by third-party vendors **providing the requested documents or information directly to the Division on behalf of the insurer.**"

→ In Colorado, the vendor may need to deal with the regulator directly. Most startup MSAs have no provision for this at all.

**The prospective step-change:** the NAIC Third-Party Data and Models framework would replace negotiated audit rights with **state registration plus annual attestation** — converting a contract term into a licensing-adjacent obligation the vendor owes the state, not the carrier.

### 9.5 Explainability and adverse-action requirements

**In claims, the operative standard is the Unfair Claims Settlement Practices Act, not fair-lending-style adverse action.** UCSPA Model #900, Section 4.L, verbatim:

> "Failing in the case of claims denials or offers of compromise settlement to promptly provide a **reasonable and accurate explanation of the basis for such actions**"

*(Extracted from the NAIC Unfair Claims Settlement Practices Act model text.)*

**This is the sharpest constraint on claims AI.** If a model contributes to a denial or a reduced settlement offer, the carrier must be able to give the claimant a reasonable and accurate explanation. A model that cannot produce a traceable basis for its output makes the carrier's UCSPA compliance harder — which is exactly the risk NAIC's proportionality factor (iv) ("the transparency and explainability of outcomes to the impacted consumer") tells the carrier to weigh.

Related: **NAIC §1.9** requires "processes and procedures providing notice to impacted consumers that AI Systems are in use and provide access to appropriate levels of information based on the phase of the insurance life cycle in which the AI Systems are being used."

Note the counterweight in **NAIC §2.0**: governance should prioritize transparency, fairness, and accountability "**recognizing that proprietary and trade secret information must be protected.**" The regulator explicitly acknowledges the vendor's trade-secret interest — this is the hook for a "documented and auditable, not open-sourced" position.

### 9.6 Where deals actually stall in legal

Ranked by how often they are structural rather than negotiable:

1. **Training on carrier data + subprocessor flow-down** — structural; depends on the vendor's own upstream contracts
2. **Model change notification and version pinning** — structural for continuously-shipping products; often requires re-architecting release process
3. **Regulator-direct cooperation (Colorado-style)** — usually absent from startup paper entirely
4. **Liability caps and indemnity for model output** — carriers push for uncapped or super-capped liability where output touches a claim decision
5. **IP in extracted/derived data** — usually resolvable
6. **Audit rights** — usually resolvable; cheapest to pre-concede

---

## Synthesis: What a First Call Must Accomplish, and What Quietly Kills Deals

### What a first call must accomplish

1. **Establish which regulatory regime actually applies to this carrier** — by domicile, by line, by use case. Getting NYDFS CL7's claims exclusion right, or Colorado's statutory inclusion of claims management right, separates you from every vendor reciting generic "AI regulation is coming" copy.
2. **Find the business owner with the metric.** Deloitte's #1 failure factor is "lack of business line support." An innovation-team-sourced deal is already impaired.
3. **Define the success criterion in the carrier's own numbers** — before the pilot. 42% of insurers have no AI KPIs; supplying the measurement framework is a service, not an ask.
4. **Surface the security/legal artifact state honestly and early**, so TPRM runs parallel to the pilot rather than after it. This is the single largest lever on total elapsed time.
5. **Reduce, don't increase, the carrier's AIS Program burden.** NAIC proportionality factor (v) means buying from you raises their compliance load by default; factor (iii) means human-in-the-loop lowers it. Say which side you're on.

### What quietly kills deals

| Killer | Why it's quiet |
|---|---|
| **No SOC 2 Type 2** | Cannot be fixed inside a sales cycle — the observation window is elapsed time by definition |
| **Financial viability review** | Non-security rejection of a vendor that passed security; startups don't see it coming |
| **Model change notification** | Nobody raises it until legal review; then it's structural |
| **Subprocessor disclosure reopening the data question** | Required disclosure triggers a new round with a new party |
| **No business-line owner** | Deal looks alive in CRM for months, then evaporates |
| **Undefined pilot success criteria** | Pilot "succeeds" and still doesn't convert — nothing to point at |
| **Reciting a fabricated market stat** | Instantly fatal with a Celent/Gartner-subscribing carrier |
| **Leading with "agentic"** | Gartner counts 130 genuine vendors of thousands; buyers have learned to discount the word |
| **Citing CL7 or SB 1120 to a claims buyer they don't apply to** | Compliance officer knows; credibility gone in one sentence |
| **Not being on the Guidewire Marketplace when six named competitors are** | Buyer sees the gap on the Marketplace without asking you |

### The three things happening right now worth naming on a call

1. **NAIC Third-Party Data and Models (H) Working Group meets August 12, 2026** — a vendor **registration** regime whose scope explicitly names claims. Nobody's first-call script mentions this yet.
2. **The AI Systems Evaluation Tool pilot runs through September 2026 in 12 states**, with adoption expected at the November 2026 Fall National Meeting. If the carrier is in one of those 12, its AI inventory is being examined now.
3. **Colorado's July 1, 2026 deadline just passed** for private passenger auto and health insurers to have their governance framework available on Division request — covering ECDIS use in *any* insurance practice, claims included.

---

## Source Index

**Primary — regulatory**
- [NAIC Model Bulletin: Use of AI Systems by Insurers (Dec 4, 2023)](https://content.naic.org/sites/default/files/inline-files/2023-12-4%20Model%20Bulletin_Adopted_0.pdf)
- [NAIC AI Model Bulletin state adoption map — status July 7, 2026](https://content.naic.org/sites/default/files/legal-adoption-map-ai-model-bulletin.pdf) · [status April 1, 2026](https://content.naic.org/sites/default/files/cmte-h-big-data-artificial-intelligence-wg-map-ai-model-bulletin.pdf)
- [NAIC Big Data and Artificial Intelligence (H) Working Group — 2026 charges](https://content.naic.org/committees/h/big-data-artificial-intelligence-wg)
- [NAIC Third-Party Data and Models (H) Working Group — 2026 charges](https://content.naic.org/committees/h/third-party-data-models-wg)
- [NAIC CIPR — Artificial Intelligence topic page](https://content.naic.org/cipr-topics/artificial-intelligence)
- [NAIC Insurance Data Security Model Law #668](https://content.naic.org/sites/default/files/model-law-668.pdf)
- NAIC Unfair Claims Settlement Practices Act (Model #900)
- [NYDFS Insurance Circular Letter No. 7 (July 11, 2024)](https://www.dfs.ny.gov/industry-guidance/circular-letters/cl2024-07)
- [NYDFS 23 NYCRR Part 500 Second Amendment text](https://www.dfs.ny.gov/system/files/documents/2023/10/rf_fs_2amend23NYCRR500_text_20231101.pdf)
- [NYDFS industry letter on AI cybersecurity risks (Oct 16, 2024)](https://www.dfs.ny.gov/industry-guidance/industry-letters/il20241016-cyber-risks-ai-and-strategies-combat-related-risks)
- [Colorado SB21-169 enacted text](https://leg.colorado.gov/sites/default/files/2021a_169_signed.pdf)
- [Colorado Amended Regulation 10-1-1 full text](https://www.insurereinsure.com/wp-content/uploads/sites/919/2025/08/Amended-Regulation-10-1-1.pdf) · [Colorado DOI Notice of Adoption](https://doi.colorado.gov/announcements/notice-of-adoption-amended-regulation-10-1-1-governance-and-risk-management-framework)
- [California CDI Bulletin 2022-5](https://www.insurance.ca.gov/0250-insurers/0300-insurers/0200-bulletins/bulletin-notices-commiss-opinion/upload/Bulletin-2022-5-Allegations-of-Racial-Bias-and-Unfair-Discrimination-in-Marketing-Rating-Underwriting-and-Claims-Practices-by-the-Insurance-Industry.pdf)
- [Texas TDI Commissioner's Bulletin B-0036-20](https://www.tdi.texas.gov/bulletins/2020/B-0036-20.html)
- [Texas HB 149 (TRAIGA) enrolled text](https://capitol.texas.gov/tlodocs/89R/billtext/html/HB00149F.htm)
- [Illinois DOI Company Bulletin 2024-08](https://idoi.illinois.gov/content/dam/soi/en/web/insurance/companies/companybulletins/CB2024-08.pdf)
- [California SB 1120 text](https://calhealthplans.org/wp-content/uploads/2024/11/SB-1120-Text.pdf) · [CA Senate press release](https://sd13.senate.ca.gov/news/press-release/september-30-2024/landmark-law-prohibits-health-insurance-companies-using-ai-to)

**Law firm / professional analysis**
- [Fenwick — NAIC AI Systems Evaluation Tool pilot expands to 12 states](https://www.fenwick.com/insights/publications/naic-expands-ai-systems-evaluation-tool-pilot-program-to-12-states-key-updates-for-insurers-and-ai-vendors-supporting-insurers)
- [Mondaq — NAIC Fall Meeting: Third-Party Data and Models WG exposes framework](https://www.mondaq.com/unitedstates/insurance-laws-and-products/1718464/naic-fall-meeting-update-third-party-data-and-models-h-working-group-exposes-risk-based-regulatory-framework-for-third-party-data-and-model-vendors)
- [Mondaq — NAIC Spring 2026 Meeting, Third-Party Data and Models WG, March 23, 2026](https://www.mondaq.com/unitedstates/insurance-laws-and-products/1765580/naic-spring-2026-meeting-third-party-data-and-models-h-working-group-march-23-2026)
- [Debevoise — Colorado extends AI regulation to health and auto](https://www.debevoise.com/insights/publications/2025/09/colorado-approves-extension-of-ai-regulation-to)
- [Willkie — Colorado DOI adopts amended AI governance regulation](https://www.willkie.com/publications/2025/09/colorado-division-of-insurance-adopts-amended-ai-governance-regulation)
- [Mayer Brown — Colorado draft regulation on AI testing for life insurers](https://www.mayerbrown.com/en/insights/publications/2023/10/colorado-releases-draft-regulation-on-ai-testing-for-life-insurers)

**Market data and surveys**
- [Gartner — Over 40% of agentic AI projects will be canceled by end 2027 (June 25, 2025)](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027) · [via RCR Wireless](https://www.rcrwireless.com/20250627/business/agentic-ai-gartner)
- [Gartner — 30% of GenAI projects abandoned after PoC by end 2025 (July 29, 2024)](https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025)
- [Capgemini 2026 World P&C Insurance Report via Insurance Business](https://www.insurancebusinessmag.com/us/news/technology/most-pandc-insurers-remain-stuck-in-the-ai-pilot-stage--report-583646.aspx)
- [Deloitte — Scaling gen AI in insurance (n=200, June 2024)](https://www.deloitte.com/us/en/insights/industry/financial-services/scaling-gen-ai-insurance.html) · [Deloitte 2026 global insurance outlook](https://www.deloitte.com/us/en/insights/industry/financial-services/financial-services-industry-outlooks/insurance-industry-outlook.html)
- [Fortune — MIT report: 95% of generative AI pilots failing](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/)
- [NewMR — Myth Number 2: MIT Showed That 95% of AI Pilots Fail (critique)](https://newmr.org/blog/myth-number-2-mit-showed-that-95-of-ai-pilots-fail/)
- [Forrester 2026 B2B predictions via Digital Commerce 360](https://www.digitalcommerce360.com/2025/10/28/forrester-b2b-buyers-demand-proof-not-promises/)

**Ecosystem**
- [Guidewire Marketplace](https://www.guidewire.com/products/technology/guidewire-marketplace) · [PartnerConnect enhancement (Oct 2024)](https://www.businesswire.com/news/home/20241023935135/en/Guidewire-Unlocks-Business-Transformation-and-Growth-with-Enhanced-PartnerConnect-Program-and-Exceptional-Ecosystem-Momentum/) · [110+ cloud-native integrations (Jan 2025)](https://www.businesswire.com/news/home/20250110757220/en/Guidewire-PartnerConnect-Ecosystem-Surpasses-110-Cloud-Native-Integrations-Enables-Insurers-to-Accelerate-Business-Growth-and-Unlock-New-Opportunities)
- [Duck Creek Content Exchange](https://www.duckcreek.com/content-exchange/) · [Become a Partner](https://www.duckcreek.com/become-a-partner/) · [Anywhere Ecosystem press release](https://www.duckcreek.com/resource/press-releases/the-duck-creek-anywhere-ecosystem-expands-with-enhanced-content-exchange-and-new-collection-of-anywhere-enabled-integrations/)
- [Shared Assessments SIG via Microsoft Learn](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-shared-assessments) · [via Google Cloud](https://cloud.google.com/security/compliance/sig) · [CSA — What is CAIQ](https://cloudsecurityalliance.org/blog/2021/09/01/what-is-caiq)
- [Whistic TPRM guide (237 vendors/company, 2024)](https://www.whistic.com/resources/guides/a-complete-guide-to-third-party-risk-management-tprm-in-2025)

**Explicitly flagged UNVERIFIED:** NAIC third-party framework final format and timeline; "23 comment letters" count; NAIC AI Risk Evaluation Supplement contents; Model #668 adopting-state count as of mid-2026; Ready for Guidewire specific criteria/cost/timeline; Duck Creek validation process existence; insurance-specific Gartner hype cycle placement; Celent 2025-26 production percentages; Datos Insights 37%→61% figure; all ROI/STP figures sourced to actuary.info, swept.ai, stealthagents.com, bevaya.ai and similar AI-generated SEO sites; SOC 2 and ISO 42001 specific cost figures; insurance-claims shadow-mode adoption rates.