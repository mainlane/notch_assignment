# The Hanover Insurance Group — Claims Operations Ground-Level Research
**Research date:** 4 August 2026 · **Ticker:** THG (NYSE) · **HQ:** 440 Lincoln Street, Worcester, MA 01653

---

## 0. ORIENTATION: Who owns claims (verified roster)

From [hanover.com/about-hanover/about-our-company/our-leadership](https://www.hanover.com/about-hanover/about-our-company/our-leadership):

| Name | Exact title |
|---|---|
| **David J. Lovely** | Executive Vice President, **Chief Claims Officer** |
| **Douglas L. Kratzer** | Senior Vice President, Claims |
| **Kiran Mallavarapu** | Senior Vice President, Claims |
| **Carmen Sharp** | Senior Vice President, Claims |
| **Richard W. Lavey** | Executive Vice President, **Chief Operating Officer** (also **CEO-elect**) |
| **Willard T. Lee** | Executive Vice President, **Chief Information and Innovation Officer** |
| **Brandon J. Roche** | Senior Vice President, Business Technology |
| **Basil C. Morris** | Senior Vice President, Chief Strategy Officer |
| **Jeffrey M. Farber** | EVP, CFO |
| **John C. Roche** | President & CEO (retiring 12/31/2026) |

**Lovely's background is the single most useful fact for a first call.** He joined 1/4/2023 from **PwC**, where per the press release he "was responsible for building a new practice to help clients strengthen their ability to deter, detect and respond to insurance fraud." Before that he was **UK & global chief claims officer of Aviva**, with prior claims leadership at **Chubb, Allianz, GE and Liberty Mutual** — explicitly including "strategy and operations… and transformation." CEO Jack Roche's quote: *"David is an accomplished claims and insurance leader who brings more than 35 years of visionary leadership, operational execution and transformation expertise."* He replaced **Mark Welzenbach**, who retired after 17 years.
Source: [PRNewswire, 2023](https://www.prnewswire.com/news-releases/the-hanover-appoints-david-j-lovely-chief-claims-officer-301713409.html) · [investors.hanover.com](https://investors.hanover.com/news/news-details/2023/The-Hanover-Appoints-David-J.-Lovely-Chief-Claims-Officer/default.aspx)

**Timing hook:** CEO succession announced **15 July 2026** — Roche retires 12/31/2026, **Dick Lavey (COO) named CEO-elect**. ([PRNewswire](https://www.prnewswire.com/news-releases/the-hanover-announces-ceo-succession-plan-john-c-roche-to-retire-as-president-and-ceo-at-the-end-of-2026-chief-operating-officer-richard-w-lavey-named-ceo-elect-302826836.html)). And an **Investor Day on 17 September 2026** where updated long-term financial targets — including expense ratio — will be published. That is ~6 weeks from today.

---

## 1. JOB POSTINGS — tech stack and pain, verbatim

I cracked The Hanover's applicant tracking system (Dayforce, client namespace `thg`) and pulled **full raw job descriptions** via its Next.js data API, since Indeed/Glassdoor/ZipRecruiter/LinkedIn/Teal all returned 403/404 to direct fetch. Working method for reproduction:

```
https://jobs.dayforcehcm.com/_next/data/HcY9xhVZedTERDvxCLCXg/en-US/thg/{BOARD}/jobs/{ID}.json
BOARD ∈ {ALLCAREERS, CLAIMS, CORPORATE}
```
There is a **dedicated CLAIMS job board**: `https://jobs.dayforcehcm.com/thg/CLAIMS` — separate from ALLCAREERS and CORPORATE.

### 1a. Pega is in the stack (Specialty Lines) — NAMED
**"Senior Business Systems Analyst (REMOTE OR MA BASED)"**, posted **2026-02-10**, ID 43200 — [link](https://jobs.dayforcehcm.com/thg/ALLCAREERS/jobs/43200)

> "Our Specialty Lines team is currently seeking a Sr Business Systems Analyst in our Worcester, MA location or remote work arrangement."

> "**BONUS POINTS FOR: Pega Platform Knowledge** — Understanding of **Pega's case lifecycle, data modeling, decision rules, and user interface capabilities**. Familiarity with **Pega terminology (e.g., work objects, flows, stages, rulesets)**. Ability to translate business requirements into Pega-specific features. Testing & Validation — Participation in UAT and validation of Pega applications against business requirements."

Also required, verbatim:
> "Experience with multiple types of the following data management activities **Data mapping, Data modeling, Data queries and Analysis Data Profiling, Data Integration Defining business/transformation rules in support of Data Migration**"

> "Experience in understanding database types and the associated components **Stored Procedures Stored Functions Packages Triggers**"

**Read:** Pega case management + an active data-migration workstream. This is the most concrete, least-known stack detail I found.

### 1b. Internal claims systems named: "CSS, PMS" and "paperless Claims systems"
**"Outside Property Adjuster – Nashville, TN"**, posted 2025-04-15, ID 35811 — [link](https://jobs.dayforcehcm.com/thg/ALLCAREERS/jobs/35811)

> "**Proficient using Claims systems (i.e. CSS, PMS, etc.)**"
> "**Preferred experience with Xactimate estimating software**"
> "Computer experience (MS Office, excel, word, etc)"

**"Auto PIP Adjuster - Remote"** (NY/NJ/TX PIP), posted 2025-01-15, ID 32504, on the CLAIMS board — [link](https://jobs.dayforcehcm.com/en-US/thg/CLAIMS/jobs/32504)

> "Responsible for the investigation, negotiation and resolution of claims… Includes **the input of claim data** and guiding insureds and claimants through the claim process and options."
> "**Proficient using paperless Claims systems**"

**Read:** "CSS" and "PMS" are Hanover-internal claims applications sitting alongside Guidewire ClaimCenter and Xactimate. Adjusters are expected to be fluent in a *set* of systems, and "input of claim data" is explicitly an adjuster duty — i.e. re-keying.

### 1c. Claims Analytics team — automation of reporting is an explicit ask
**"Claims Lead Data Analyst (REMOTE)"**, posted 2025-05-23, ID 36976, CLAIMS board — [link](https://jobs.dayforcehcm.com/thg/CLAIMS/jobs/36976)

> "Our **Claims Analytics team** is currently seeking a Claims Lead Data Analyst to join our growing team in our Worcester, MA office in a hybrid work arrangement or remote work location."

> "**Enhance claims reporting to provide automated and process solutions to remedy operational inefficiencies.**"

> "Assist the modeling team with building out **model monitoring reporting** and datasets that inform leadership on the effectiveness of models and **how our claim associates are taking action / responding to the models**."

> "The lead analyst will understand **where the data is housed across internal and external platforms**, basic data models and architecture, how to access and obtain data…"

> "Provide consultative recommendations on improving the **claims insights roadmap**"

Requirements: "**Expert knowledge of Excel and intermediate knowledge of SQL**" — note that a *lead* claims analytics role is anchored on Excel + SQL, not a modern data platform.

**Read:** "where the data is housed across internal and external platforms" is an admission of distributed claims data. And they are already measuring **model adoption by adjusters** — a mature-enough analytics posture to care about whether AI recommendations actually get used.

### 1d. There is (was) a "Claims Transformation" department and a VP-level digital claims role
**"Claims Process Design Consultant"**, Worcester — indexed at [LinkedIn job 3443855727](https://www.linkedin.com/jobs/view/claims-process-design-consultant-at-the-hanover-insurance-group-3443855727) and [eFinancialCareers](https://www.efinancialcareers.co.uk/jobs-United_States-Worcester-Process_Design_Consultant.id22391058). Per indexed description: *"The Hanover's **Claims Transformation** department is seeking a Process Design Consultant… analyzing information relevant to **roles, processes, sources of truth, and systems**, including performance metrics, to design logical and efficient target states."* (See Confidence Notes — I could not fetch the live page; this is search-index text.)

**"Claims Leadership - VP, Digital and Transformation"** — ID 6322, full text retrieved directly from Dayforce ([link](https://us232.dayforcehcm.com/CandidatePortal/en-US/thg/Site/CORPORATE/Posting/View/6322)). Posted 2020, so **historical**, but it defines the shape of the function:

> "Our Claims Senior Leadership team is seeking a VP, Claims - Digital and Transformation… **Responsible for establishing Claims digital and innovation strategy.**"
> "Direct ownership for the development and management of overarching **claims digital and innovation roadmap**."
> "Strives continuously to enhance organization efficiency and effectiveness through project delivery and process improvement, **diligent expense management** and, leveraging training, audit and technology across the claims organization."
> "**Owns customer experience metrics across claims.**"

### 1e. Other current-ish postings observed on the board
From ID enumeration (ALLCAREERS): `45136` **Salesforce.com Administrator (Hybrid/Remote)** (posted 2026-07-15), `42326` **AVP, Customer Service Center (HYBRID)**, `33756` VP and Chief Compliance Officer, `44516` Commercial Surety Manager, `45386` Specialty Alternative Markets – E&S Underwriter.
Indeed's company page currently lists ~**307 open jobs**, incl. "Sr Manager Specialized Claims" ($140k–$195k, remote), "Consultant Casualty Claims", "Virtual Sr Adjuster Field Service Claims", multiple WC adjuster roles. ([Indeed](https://www.indeed.com/cmp/The-Hanover-Insurance-Group/jobs))

The **Sr Mgr Specialized Claims – Major Case Unit** posting (indexed at [InsuranceClaimsWeb](https://www.insuranceclaimsweb.com/job/sr-mgr-specialized-claims-major-case-unit/82993790/)) covers "complex **construction defect** claims and **environmental and continuous trigger property damage** claims" — i.e. the long-tail, document-heavy exposures.

---

## 2. LINKEDIN / PEOPLE IN CLAIMS OPS & CLAIMS TECH

LinkedIn returns **HTTP 999** to automated fetch, so nothing below is from a directly-read profile. What I could corroborate off-platform:

**Kiran Mallavarapu — the single best claims-ops entry point.**
Public-facing title on hanover.com is "Senior Vice President, Claims." His fuller functional title, as indexed by RocketReach and The Org, is **"Senior Vice President, Claims Strategy, Insights and Performance Optimization."** ([RocketReach](https://rocketreach.co/kiran-mallavarapu-email_3029086) · [The Org](https://theorg.com/org/the-hanover-insurance-group/org-chart/kiran-mallavarapu)). Portfolio reported to include: **Claims Finance and Analytics, Predictive Modeling, Quality and Regulatory Compliance, Vendor Management, Claims Shared Services, and the Special Investigations Unit.**
Prior: **EVP, Legal at Liberty Mutual**, leading "Legal Strategy and Operations… in transforming the delivery of legal services." Advisory board member at **Neota** and **LegalMation** — both legal-process-automation / document-automation vendors. MBA Rochester; MS Mech. Eng. Virginia Tech.
**Why this matters:** he owns *Claims Shared Services* (i.e. the intake/support engine), he owns predictive modeling, and he personally advises document-automation startups. He is the buyer persona.

**Erin Price — Director, Business Operations.** Named in [Guidewire's 2025 All-Star Class](https://www.guidewire.com/resources/blog/general-interest/unveiling-the-2025-guidewire-all-star-class): *"Erin played a pivotal role in Guidewire product selection, leveraging deep understanding of business operations. Her expertise was crucial in implementing **E&S specialty lines** and determining pricing workflows."* — Confirms an **active, current Guidewire program**, and that E&S was the recent build.

**Erin Fenlon — "COO, VP Business Insurance Operations."** (title per LinkedIn search result headline, [profile](https://www.linkedin.com/in/erin-fenlon-07423317/)).

**Stephanie Behnke — Vice President for Claims Strategy** (quoted in 2019 vendor selection, below). Not verified as current.

Other Hanover claims-adjacent names surfaced but **NOT verified** as to title or claims relevance: Patrick Sullivan, Adam Hoover, Matthew Cohen, Timothy Keane, Scott Bentley, Allen Thompson, John Harrison (Claim Manager, Aurora), Jhami Montero (Prosci-certified change manager). See Confidence Notes.

**Regional claims leadership (from Hanover's own agent-facing contact sheets, updated 1/2026)** — useful for name-dropping real operators:
- **Marc De Luca** — Director, Claim Agency Relations, Northeast (508-855-6236); also manager for Special Accounts and Affinity Business
- **Stuart Scott** — Director, Claim Agency Relations, Pacific
- **Robert Leal** (Southeast), **Mike Carlson** (West/Pacific), **Mary Engler** (Midwest) — regional claim contacts
- Named queue managers incl. **Linda Okonpy / Joe Manzi** (Initial Loss Reporting), **Kristen Mikitarian / Barbara Lee** (Subrogation-Recovery), **Jeremy Feldman** (Auto Theft & Total Losses), **Cindy LeBlanc** (Glass & Roadside), **Nate Munro** (Property), **Amy Detch** (PIP/MedPay)
Sources: [Pacific](https://sites.hanover.com/linec/docs/claims-manager-contacts-pacific.pdf) · [Northeast](https://sites.hanover.com/linec/docs/claims-manager-contacts-northeast.pdf) · Southeast & Midwest at the same path pattern.

---

## 3. CONFERENCE APPEARANCES

### ITC Vegas 2025 — CONFIRMED, and it is a claims-AI session
**Session:** *"Analytics in Claims: Leveraging Data and AI to Transform Your Claims Process Presented by WTW IC&T"*
**Date/time:** Wednesday, **October 15, 2025, 11:25–11:45 AM**, Mandalay Bay Ballroom H · Data & Analytics Track · Format: Presentation

**Verbatim session description:**
> "Join **The Hanover Insurance Group** and WTW to explore how data science, advanced analytics, and AI can be applied to **transform your claims practices, improve claims operations, and enhance customer experience**."

**Speakers:**
- **Kiran Mallavarapu**, Senior Vice President, The Hanover Insurance Group
- Magda Ramada, Global InsurTech Innovation Leader, WTW IC&T
- Laura Doddington, Head of Personal and Commercial Lines, Americas, WTW IC&T
- Alena Kharkavets, Head of Claims, Americas, WTW IC&T

Sources: [ITC Vegas agenda page](https://vegas.insuretechconnect.com/2025-agenda/session-presented-by-wtw) · [WTW ITC sponsor page](https://www.wtwco.com/en-us/insights/campaigns/wtw-is-a-proud-title-sponsor-of-itc) (speaker list). Kiran also has a dedicated ITC speaker profile URL, `vegas.insuretechconnect.com/speakers/kiran-mallavarapu`, which now 404s post-event.

**I could not find any content/recording of what was actually said** — only the abstract. That is still a strong opener: *"I saw Kiran's ITC session with WTW on analytics in claims."*

### Everything else — negative findings
No Hanover claims speaker found at **Guidewire Connections**, **CLM**, **PLRB**, **DigIn**, **Insurtech Insights**, **ACORD**, or **NAMIC** for 2023–2026. Searches returned only conference landing pages, not Hanover-specific sessions. Treat as **not found**, not as *does not exist* — many of these agendas are behind registration or JS-rendered.

---

## 4. VENDOR RELATIONSHIPS / CASE STUDIES NAMING THE HANOVER

| Vendor / product | Evidence | Date | Confidence |
|---|---|---|---|
| **Guidewire ClaimCenter** | "The Hanover has been an **in-production ClaimCenter customer since 2007**" | 2007→ | **High** |
| **Guidewire BillingCenter** | "in-production BillingCenter customer since 2011" | 2011→ | **High** |
| **Guidewire (current)** | Erin Price, Director Business Operations, named to **2025 Guidewire All-Star Class** for "Guidewire product selection" and "implementing **E&S specialty lines**" | 2025 | **High** |
| **Guidewire Edge / iPad claims app** | 2012 Innovation Award, Product Innovation | 2012 | High (dated) |
| **360Globalnet — 360SiteView** | Selected as digital claims platform for P&C | 22 May 2019 | Medium |
| **Duck Creek — Policy** | Policy administration | 2018 | Medium |
| **Salesforce** | Live "Salesforce.com Administrator" req, ID 45136, posted 2026-07-15 | 2026 | **High** |
| **Pega** | "Bonus points" on 2026 Specialty BSA req (see §1a) | 2026 | **High** |
| **Xactimate (Verisk)** | "Preferred experience with Xactimate estimating software" in property adjuster reqs | 2025 | **High** |
| **Loveland Innovations** — drones/ML roof inspection | Vendor press release | July 2019 | Medium |
| **LenderDock** — Verification-as-a-Service, lienholder/mortgagee automation | Vendor press release | Apr 2021 | Medium |
| **Oracle PeopleSoft** (ERP), **Ceridian/Dayforce** (HCM + ATS) | AppsRunTheWorld; Dayforce confirmed live | 2013–now | High |

**Guidewire 2012 Innovation Award detail (verbatim-adjacent):** "The Hanover created a claims adjuster mobile application leveraging **Guidewire's Edge architecture**. The framework provided the major components of a fully functional application." HTML5, iPad-optimized, integrated with ClaimCenter, delivered in **10 weeks against a 4–6 month expectation**. ([Guidewire IR](https://ir.guidewire.com/news-releases/news-release-details/guidewire-congratulates-2012-innovation-award-winners-accident))

**360Globalnet selection (2019):** Quote from **Stephanie Behnke, Vice President for Claims Strategy, The Hanover**: *"360Globalnet stood out in a number of ways. One of the most compelling features was how quickly we could go to market with the tool."* Reported outcome: a claim settled **within 27 minutes of first notice of loss**. ([InsurTech World / Passle](https://www.insurtechworld.org/post/102fkov/the-hanover-insurance-group-choses-new-digital-claims-platform))

**Explicitly NOT found:** any case study or named relationship with **Snapsheet, Sapiens, EIS, ServiceNow, UiPath, Hyland/OnBase, Smart Communications, CCC, or Mitchell**. Also **no public evidence of a Guidewire Cloud migration** for Hanover (Markel's 2025 migration dominates those search results). Mark as UNVERIFIED.

---

## 5. NEWS / EXECUTIVE COMMENTARY 2023–2026 — the AI claims story, verbatim

This is the richest vein. Hanover's own executives are describing, on the record, exactly the problem space.

### Q1 2026 earnings call (30 April 2026) — the money quotes

**Dick Lavey, Chief Operating Officer and President of Agency Markets** (now CEO-elect), on where AI lands:
> "this idea of in the underwriting space, probably the most impactful, **that and claims**, but this **ingestion and triage agent**, that will help us **receive, codify, and synthesize submissions**"

**Lavey on the claims document problem — quote this one on the call:**
> "an AI agent, we have agents that are built to help us **synthesize really complex contracts, medical records, claims files, kind of searching for and summarizing specific answers to critical questions**"

> "**These documents can be 100 to 300 pages long. What used to take hours now takes minutes.**"

**Lavey on the scale of missed intake (E&S as pilot):**
> "We had **70,000 submissions in E&S last year**, a portion of which is, frankly **missed opportunity because of underwriter capacity**."

**Jack Roche, President & CEO:**
> "**Built on an enterprise ingestion foundation, now used across many underwriting, customer service, and claims operations**, these capabilities continue to scale."

> "We are intentionally building **reusable AI capabilities for the most common enterprise tasks** to reduce complexity, strengthen execution, and enable scale."

> "By accelerating our quoting processes, improving speed to answer, and **strengthening claims execution**, we are delivering better outcomes for customers, agents, and employees."

> "Risk scoring and **AI-enabled triage** are helping underwriters prioritize submissions and streamline **intake** and decision-making."

**Jeff Farber, CFO:** "The expense ratio for the quarter was **30.7%**, in line with our expectations"; full-year target **30.3%**.

Sources: [Motley Fool transcript, Q1 2026](https://www.fool.com/earnings/call-transcripts/2026/04/30/hanover-thg-q1-2026-earnings-transcript/) · [Investing.com transcript, Q1 2026](https://www.investing.com/news/transcripts/earnings-call-transcript-the-hanover-insurance-q1-2026-beats-eps-forecast-stock-rises-93CH-4659802)

### Q2 2026 earnings call — a named AI product, and an expense-ratio promise

**Jack Roche, CEO:**
> "our proprietary AI-driven tool, **Triage Pro**, helps underwriters prioritize the most attractive submissions and be more responsive to the best opportunities."
> "the combination of specialized expertise, data, and advanced technology will become an even greater differentiator for our company."
> (Surety) "new **workbench tools** are streamlining workflows and delivering more actionable insights"

**Jeff Farber, CFO:** "The expense ratio for the quarter of **31%** was modestly elevated compared to our expectations, primarily from higher variable compensation for agents and Personal Lines."

**Lavey, on expenses:** "We're highly focused on this topic, and **the technology will enable us to scale the business**…We'll say more about it **at our investor day**. Certainly you can expect some improvement."
Source: [Investing.com transcript, Q2 2026](https://www.investing.com/news/transcripts/earnings-call-transcript-the-hanover-tops-q2-2026-profit-forecasts-93CH-4820957)

### Q3 2025 earnings call — the origin of the intake agent

**Jack Roche:**
> "We're fine tuning and training a new **AI-powered underwriting tool that streamlines the intake and triage of submissions**"
> "This tool **leverages our existing systems and artificial intelligence to structure submission data**"
> "Speed has become increasingly important to agents and clients, so we've **redesigned workflows** to improve turnaround times"
> (WC platform) "This platform **eliminates manual rating and issuance** for eligible risks, consolidates policies… allows agents to generate quotes in just **eight keystrokes and in under two minutes**"

Critically, coverage of the call noted the engine's **"modular architecture, which enables future scalability and can be extended into middle market, marine, other specialty lines and even claims over time with modification and customization."**
Source: [Investing.com transcript, Q3 2025](https://www.investing.com/news/transcripts/earnings-call-transcript-hanover-insurance-q3-2025-beats-eps-forecasts-93CH-4320781)

### Hard financials (from the May 2026 Investor Presentation, retrieved and text-extracted)

**Expense ratio by quarter:** 1Q25 **30.8%** · 2Q25 **30.6%** · 3Q25 **31.3%** · 4Q25 **31.8%** · 1Q26 **30.7%** (Q2 2026 = 31.0% per call). FY26 target **30.3%**.
1Q26 combined ratio **91.7%**, improved 2.4 pts YoY. NPW 1Q26 $1,559.7M, +3.2%.
Specialty 2025 NPW **$1.4B**; Core Commercial 2025 NPW **$2.3B**.
Specialty "2026 Target: Elevate growth while **accelerating investments in technology and talent**"; Specialty driver: "**Accelerating technology investments to create efficiencies for agents**."
Source: [May 2026 Investor Presentation PDF](https://s205.q4cdn.com/822170610/files/doc_presentations/2026/May/22/May-2026-Investor-Presentation-vFinal.pdf)

### 10-K risk-factor language (FY2025 10-K, filed 20 Feb 2026)
> "**Our inability to adapt to or implement new technologies, including artificial intelligence, could adversely affect our business and results of operations**… We rely on a broad range of advanced technologies, including AI, to support our operations. As these technologies continue to rapidly evolve, our business could be adversely affected if we are unable to effectively **adopt, update, integrate, or scale new capabilities in a timely or cost-effective manner**."

> "We and certain third-party partners rely on the continuous availability and proper functioning of our information technology systems… These functions include providing insurance quotations, processing premium payments, servicing, and modifying existing policies, **filing and paying claims**, supporting agents, brokers, and policyholders…"

> "We rely extensively on the security, integrity, and availability of our information technology systems and those of our agents, brokers, **third-party administrators, claims vendors, catastrophe response partners**, and other service providers to underwrite policies, price risk, service policyholders, **adjust and pay claims**…"
Source: [SEC 10-K, thg-20251231.htm](https://www.sec.gov/Archives/edgar/data/944695/000119312526060983/thg-20251231.htm)

---

## 6. PUBLIC CLAIMS EXPERIENCE — the intake fragmentation map

This is the strongest, most call-ready evidence I found, and it comes from **Hanover's own published documents**. Their agent-facing "Claim Leadership Contacts" sheets — **updated 1/2026** — are public PDFs on `sites.hanover.com`, one per region (Pacific, Northeast, Southeast, Midwest).

### Consumer-facing channels ([hanover.com/claims](https://www.hanover.com/claims), [report-claim](https://www.hanover.com/claims/claims-services/report-claim), [report-claim-online](https://www.hanover.com/report-claim-online))
- **My Hanover Policy** portal — "Log in or create a My Hanover Policy account to report your claim or monitor an existing claim"
- **Report a claim without logging in** — web forms, "**No login required**"
- **Hanover Mobile** app
- **Agent portal: TAP (The Agency Place)** — `https://tap.hanover.com` — "log in to TAP to manage claims"
- **Phone:** 800-628-0250 (general/24-7) · 800-799-6977 (Platinum) · 877-922-2774 (Prestige)
- Separate **online glass claim portal**
- Escalation copy: "Are you unable to live in your home or occupy your business due to a fire or other unexpected claim event? If so, please contact us immediately at 1-800-628-0250."
- Online forms exist for: individual property & auto; business property, auto, general liability, workers' comp, international, professional liability, management liability, healthcare.

### Email intake addresses — **at least 7 distinct mailboxes**
| Address | Purpose | Source |
|---|---|---|
| `firstreport@hanover.com` | Initial loss reporting (all lines) | [Pacific](https://sites.hanover.com/linec/docs/claims-manager-contacts-pacific.pdf), [Northeast](https://sites.hanover.com/linec/docs/claims-manager-contacts-northeast.pdf), [agent flyer 221-8571](https://sites.hanover.com/linec/docs/221-8571.pdf) |
| `SPACCTCLAIM@Hanover.com` | Special Accounts first reports | Contact sheets |
| `AFFINITYCLM@Hanover.com` | Affinity Business first reports | Contact sheets |
| `incidents@hanover.com` | Specialty Healthcare / Eldercare / Human Services incidents | [Eldercare 126-0094](https://sites.hanover.com/linec/docs/126-0094.pdf), [healthcare claims services](https://sites.hanover.com/claims-healthcare-services.html), [human services](https://www.hanover.com/businesses/industries/human-services/reporting-occurrence-human-services) |
| `lawyerclaim@hanover.com` | Lawyers Professional Liability / AIX Surplus Lines | [AIX Claim Reporting Guidelines](https://www.nlada.org/sites/default/files/Hanover%20-%20Claim%20Reporting%20Guidelines.pdf) |
| `msuarez@hanover.com` | Architects & Engineers PL — **an individual employee's personal mailbox used as a claims intake channel** | [A&E claim guide](https://www.riskpro.us/architects-engineers-resources/downloads/HANOVER-WHAT%20TO%20DO%20IF%20YOU%20HAVE%20A%20CLAIM.pdf) |
| `cawcplhreq@hanover.com` | California workers' comp appeals | [Contact us](https://www.hanover.com/about-hanover/connect/contact-us) |

### Fax numbers — **at least 8 distinct, still published in Jan 2026**
| Fax | Purpose |
|---|---|
| **800-399-4734** | First reports — **all non-WC losses** |
| **800-762-7788** | First reports — **workers' compensation** |
| **508-926-5660** | "**Non-first reports**" — shared across **PIP/MedPay, Bodily Injury, BI–General Liability, Property, Workers' Comp, Subrogation-Recovery, Marine, Appraisal, Auto Physical Damage, Auto Theft & Total Losses** (10+ queues on one fax line) |
| **508-926-1230** | Special Accounts **and** Affinity Business faxed losses |
| **508-926-1279** | Specialty Healthcare / Eldercare claim forms (24-hour requirement) |
| **508-926-4789** | AIX Surplus Lines / Lawyers PL |
| **508-926-5074** | Architects & Engineers PL |
| **888-589-2827** | Glass invoices |

### Verbatim copy that proves fax/email are *promoted*, not vestigial
From Hanover's own agent flyer **221-8571**, "Early direct reporting — everyone wins":
> "It's easy to reach us — For quicker claim resolution encourage your clients to report a loss directly 24/7 by calling 800-628-0250. **If a phone call is not possible, losses may be reported: Online: hanover.com | Email: firstreport@hanover.com | Fax: 800-399-4734 or Workers' compensation fax: 800-762-7788**"

And the pitch to agents is explicitly about *typing and faxing burden*:
> "**Creates greater efficiencies** — Customer service representatives can remain focused on sales, growth and retention **rather than typing or faxing loss notices**."

From the **Eldercare** fact sheet:
> "Fill out The Hanover Insurance Group's Specialty Healthcare Claim Form enclosed with this fact sheet · **Fax to The Hanover Claims Department within 24 hours at (508) 926-1279 or email to incidents@hanover.com**"

From the **AIX Surplus Lines** Claim Reporting Guidelines:
> "Report a claim to The Hanover Insurance Group **by email, facsimile or online**… Phone: 800.628.0250 (ext. 8556281) **Fax: 508.926.4789**. You may also email us directly at lawyerclaim@hanover.com or online at www.hanover.com/hpro/pli."
> "Please provide a **written narrative** of the circumstances… **All pertinent letters or documents necessary for us to properly evaluate the claim (if there are numerous documents, please note this and provide those most pertinent)**"

From the **A&E** claim guide — an unstructured form emailed to one person:
> "Please complete and send **BY EMAIL** to Hanover Insurance Company at the following addresses: msuarez@hanover.com… **ATTACH COPIES OF ALL SUIT PAPERS, DEMAND LETTERS OR OTHER CLAIM DOCUMENTS.**"

**The read for a sales call:** Hanover runs at minimum **five parallel intake modalities** (portal, no-login web form, mobile app, agent portal TAP, phone) *plus* **7 email boxes and 8 fax lines** segmented by line of business, region, and even first-report-vs-supplemental. The "non-first report" fax `508-926-5660` is the tell: supplemental documents — medical records, estimates, demand packages, suit papers — arrive by fax into a single shared line serving ten-plus claims queues. That is precisely the document flow Lavey described as "100 to 300 pages long."

---

## 7. ANALYST / RATING AGENCY COMMENTARY

**AM Best — affirmation dated 31 July 2025.** FSR **A (Excellent)**, Long-Term ICR **"a+" (Excellent)**, outlook **stable**. ([AM Best press release](https://news.ambest.com/PR/PressContent.aspx?altsrc=3&RefNum=36291&URatingId=-1))

Assessment components: balance sheet strength **strongest**; operating performance **adequate**; business profile **favorable**; ERM **appropriate**.

**The operating-performance sentence is the one to know — it is a polite critique:**
> "**While pre-tax operating earnings have trailed the commercial casualty composite over the long term**, improved operating performance in 2024 reflects ongoing initiatives to enhance results inclusive of additional rate, combined with a reduction in reported catastrophe losses relative to 2023."

> "Risk-adjusted capitalization, which is at the strongest level, as measured by Best's Capital Adequacy Ratio (BCAR)."

> "The Hanover has implemented an appropriately designed and embedded ERM program… **appropriate for the scale, scope, and complexity of the organization** and the ability to monitor key risks and tolerances is well-established."

Reserves: "**stable loss reserve position and favorable development patterns**," offset partly by "higher premium and underwriting leverage measures." Drivers of the 2024 improvement were **rate, higher insurance-to-value, increased deductibles, and selective non-renewals** — i.e. **priced their way** to the improvement, not expense-led. That is exactly why the expense ratio (30.6%–31.8% band) and the Sept 17 Investor Day matter.

**Moody's / S&P / Fitch:** not retrieved. UNVERIFIED.

---

## 8. REGULATORY & LITIGATION

**Market conduct exams — all older, or not retrievable in full:**
- **New Jersey DOBI**, adopted report (2009 vintage): finding that Hanover "**failed to send the PIP application to the first party claimants within the required 10 working day period on 3 claims**." ([NJ DOBI PDF](https://www.nj.gov/dobi/division_consumers/insurance/mcexams/adoptedrpthanover_09.pdf)) — a *documentation-timeliness* finding, notable because that is an intake-workflow failure mode.
- **Virginia SCC / Bureau of Insurance** — exam of Hanover Insurance Company **commenced 6 December 2021, concluded 9 March 2023**. ([Virginia SCC report PDF](https://www.scc.virginia.gov/media/sccvirginiagov-home/regulated-industries/insurance/insurance-companies/for-companies/-market-conduct-examination-reports-/allmerica-financial-benefit-insurance-report.pdf)) — I did not retrieve the findings text.
- **Massachusetts DOI** (Dec 2011) and **North Carolina DOI** reports exist in state archives.
- **No 2024–2026 market conduct action, consent order, or fine found.**

**NAIC complaint index — CONFLICTING, do not cite either number on a call.**
- [NerdWallet](https://www.nerdwallet.com/blog/insurance/the-hanover-insurance-review) (three years of NAIC data): "State regulators received **fewer** customer complaints than expected about The Hanover, compared to similar-sized companies."
- A search-index summary attributed an auto complaint index of **3.3** to Hanover; I could **not** verify this against a primary source and it directly contradicts NerdWallet.
- [NJ DOBI 2024 auto consumer report](https://nj.gov/dobi/division_consumers/pdf/2024autoconsumerrpt.pdf): Hanover Ins Co ranked 6th, Valid Complaint Index **1.745** (better than average in NJ). Not independently re-verified by me.

**Notable claims-handling litigation 2024–2026:**
- **Vermont Superior Court (Chittenden), May 2026** — *Hanover Ins. Co. v. Media Factory* / VCAM counterclaims for **breach of contract, bad faith, negligence, and Consumer Protection Act violation** on a CGL policy. Court **denied Hanover's cross-motion for summary judgment** and granted VCAM's in part. Underlying Feb 2024 jury verdict: **$1.75M each to two claimants, $3.5M total**, accruing 12%/yr. ([CourtListener PDF](https://storage.courtlistener.com/pdf/2026/05/14/hanover_ins_co_v._media_factory.pdf))
- **Johnson v. Hanover Ins. Co.** (NJ) — homeowner hail/roof dispute; bad-faith claim dismissed at SJ under the "fairly debatable" standard; plaintiffs argued bad faith in **refusing to submit the dispute to appraisal**. ([Chambers NJ 2026 guide](https://practiceguides.chambers.com/practice-guides/insurance-reinsurance-2026/usa-new-jersey/trends-and-developments/O23805))
- **Hanover Insurance Group Inc. v. Frazier** (Fla. DCA 2024) — appellate court **reversed** a judgment against Hanover and its investigator, holding them **statutorily immune**, evidence failing to show fraud or bad faith. ([FindLaw](https://caselaw.findlaw.com/court/fl-district-court-of-appeal/116004409.html))
- **Hanover American Ins. Co.** (6th Cir. 2025). ([FindLaw](https://caselaw.findlaw.com/court/us-6th-circuit/117741558.html))

Nothing here is a pattern-of-abuse story. It is ordinary-course coverage litigation. **Do not lead with regulatory pain** — it isn't there.

---

## 9. EMPLOYEE REVIEWS — operational pain, in their words

**Directly fetched from Indeed** (Glassdoor blocked me with 401/403 throughout):

On systems and fragmentation:
> **"Systems outdated and it's difficult to find information with so many different programs."** — Senior Insurance Service Professional, **15 Jan 2024**
> "systems were antiquated and **manual workaround processes are the normal**." — Product Analyst, 5 Dec 2014
> "**Bad systems & poor support makes getting mundane processing a major time suck.**" — Comm lines, 16 Jul 2012
> "There are a lot of technical issues with different systems." — Sales Rep, 26 Aug 2021
> "hardest part of job is things constantly changing like computer systems and procedures." — Medical Bill Review Analyst, 3 Mar 2018
> **"Adoption of modern software and work flow practices is also low."** — Anonymous, **17 Dec 2025**
> "There is opportunity to improve technology which good make my work for efficient." *(sic)* — Supervisor, Atlanta GA, 26 Feb 2024

On claims workload and clerical burden:
> **"adjusters don't have the appropriate clerical support, and they have to do a lot of clerical work"** — General Workers' Compensation Claims Adjuster, 26 Sep 2018
> **"You are given cases that have been sitting around untouched for months then expected to crest miracles immediately."** — Claims Adjuster, Itasca IL, Nov 2023
> "As a claims adjuster, **if you take even a half day off work it is nearly impossible to ever catch up again**." — Auto Claims Adjuster, Howell MI, Jul 2022
> "The work load is unrealistic and you are set up to fail. In addition, their ever changing business practices" — Claims Adjuster, Worcester MA, Sep 2022
> "Not enough staff pulling people From different depts to do work." — Liability Claims Adjuster, Remote, Aug 2022
> "managing a demanding workload and maintaining performance expectations" — Claims and Liability Adjuster, **9 May 2026**
> "Call center so **back-to-back calls get old really quickly**." — Claims Service Rep, Howell MI, Mar 2024/2025
> "The salary does not equate to the workload." — Bodily Injury Claims Adjuster, Syracuse NY, Dec 2021

Sources: [Indeed reviews](https://www.indeed.com/cmp/The-Hanover-Insurance-Group/reviews) · [filtered: systems](https://www.indeed.com/cmp/The-Hanover-Insurance-Group/reviews?ftext=systems) · [filtered: claims](https://www.indeed.com/cmp/The-Hanover-Insurance-Group/reviews?ftext=claims) · [Claims Adjuster reviews](https://www.indeed.com/cmp/The-Hanover-Insurance-Group/reviews?fjobtitle=Claims+Adjuster)

**Glassdoor — HIGH VALUE BUT UNVERIFIED.** Two independent search passes over Glassdoor's Hanover review pages surfaced the same quotes, but **I could not fetch Glassdoor directly to confirm them** (401/403 on every attempt):
> "**They have no less that 13 systems and training was horrible.**"
> "Systems are outdated and glitchy."
> "Systems are slow and antiquated" / "so much red tape in order to get anything done"
> "overworked, understaffed"; "given tons of claims that are expected to be done in a timely manner, all while being expected to answer calls, return calls, and respond to emails"

Glassdoor rating context (per search-index): Claims Adjuster rating **3.3/5 across 47 reviews**; company-wide **995 reviews**. **Do not quote the "13 systems" line as verified fact on a call** — paraphrase it as "employee reviews describe more than a dozen systems," or verify manually first.

---

## CONFIDENCE NOTES — what I could NOT verify

**Blocked sources (hard technical failures, not absence of evidence):**
- **LinkedIn** — every profile returned HTTP 999. **Zero LinkedIn profile content in this report was read directly.** All named individuals' titles come from off-LinkedIn corroboration (hanover.com leadership page, ITC/WTW, Guidewire, The Org, RocketReach, or Hanover's own PDFs). Named programs supposedly on profiles ("intake transformation," "digital claims") — **NOT FOUND / UNVERIFIED**.
- **Glassdoor** — 401/403 on every URL. All Glassdoor quotes in §9 are **search-index-derived, not directly verified**, including "13 systems," "no less that 13 systems," "outdated and glitchy," and the 3.3/47-review figure.
- **ZipRecruiter, Teal, Zippia, TheLadders, InsuranceClaimsWeb, eFinancialCareers, Salary.com, RocketReach, Coverager, GuruFocus** — all 403/404/bot-wall.
- **Dayforce POST search API** (`/api/geo/thg/jobposting/search`) — 403. I enumerated postings by ID instead, which is **sampling, not a census**. I found no live August-2026 claims postings in ID ranges 44,000–47,600 on either the CLAIMS or ALLCAREERS board, but Indeed shows ~307 open Hanover reqs. **Treat my job-posting set as a representative sample, not the current full list.**

**Specific things I looked for and did not find:**
- **Any recording, recap, slides, or quote from Kiran Mallavarapu's ITC Vegas 2025 session.** Only the abstract and speaker list are verified. His ITC speaker-bio page now 404s.
- **Any Hanover claims speaker at Guidewire Connections, CLM, PLRB, DigIn, Insurtech Insights, ACORD, or NAMIC**, 2023–2026. Absence of evidence only — those agendas are largely gated or JS-rendered.
- **Vendor case studies for Snapsheet, Sapiens, EIS, ServiceNow, UiPath, Hyland/OnBase, Smart Communications, CCC, Mitchell.** None found naming The Hanover.
- **Guidewire Cloud migration status.** No public evidence either way. Hanover has been on ClaimCenter since 2007; whether it is on-prem or Guidewire Cloud in 2026 is **UNKNOWN**.
- **Which system "CSS" and "PMS" actually are.** Named in a 2025 property adjuster req; I found no expansion of the acronyms anywhere public.
- **Whether "Claims Transformation" is still a live department name.** The evidence is a job posting of uncertain vintage that I could only read via search index. The "VP, Claims - Digital and Transformation" req I read in full is from **2020** and expired 10/23/2020 — do not present it as current.
- **Whether 360Globalnet/360SiteView (2019) is still in production.** No confirmation after 2019.
- **Current status of Stephanie Behnke** (quoted 2019 as VP Claims Strategy) — not on the current leadership page.
- **Moody's, S&P, and Fitch commentary** — not retrieved.
- **Findings text of the Virginia 2021–2023 market conduct exam** — PDF located but contents not extracted.
- **A reliable NAIC complaint index number.** Sources conflict (NerdWallet: better than expected; an unverified figure of 3.3 for auto; NJ 2024: 1.745). **Do not cite a number.**

**Actively flagged as unreliable — do NOT use:**
- [kitalent.com/articles/article-worcester-insurance-talent-market](https://kitalent.com/articles/article-worcester-insurance-talent-market/) claims Hanover "invested **$47 million** in Worcester-based technology infrastructure over 2023 and 2024, with **60% directed toward artificial intelligence and machine learning platforms for claims triage**," expanded its data center by "12,000 square feet," and has "approximately 2,500 employees… plans to reach 2,800 by late 2026." **The article cites no sources for any of these figures**, attributing them only to "primary market sources and KiTalent's market-intelligence process," authored by a "Client Manager, Insurance" at a recruiting firm. These numbers appear nowhere in Hanover's filings, presentations, or press releases. **Treat as fabricated until proven otherwise.**
- Similar unsourced AI-generated-looking commentary on ainvest.com attributing Q2 2025 ROE directly to "AI/automation investments." Not corroborated by the transcripts.

**Verbatim-quote integrity note:** Earnings-call quotes in §5 were extracted by a summarization layer over transcript pages (Motley Fool, Investing.com) rather than by direct string-copy from the primary transcript. They are faithful in substance and phrasing but **spot-check the exact wording against [the Motley Fool Q1 2026 transcript](https://www.fool.com/earnings/call-transcripts/2026/04/30/hanover-thg-q1-2026-earnings-transcript/) before quoting verbatim in writing**. The job-posting quotes (§1), the claims-contact-sheet data (§6), the 10-K language (§7-adjacent), and the investor-deck expense ratios were extracted **directly from raw source text/PDF** and are exact.