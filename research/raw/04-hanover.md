Research complete — 40+ sources verified. Writing up.

# AI Document Ingestion & Triage in Claims — 2026 Competitive Landscape

**Prepared for:** Notch, in the context of a VP of Claims Operations evaluation at The Hanover Insurance Group
**Method:** ~45 live searches/fetches, Aug 2026. Every substantive claim carries a URL. Sites were loaded directly where hero copy is quoted. Gaps are marked **UNVERIFIED**.

---

## 0. Buyer context first — this changes the whole ranking

Before naming competitors, five verified facts about the account reframe who is realistically in the room. **Assumption flagged:** the assignment's "The Hanover" is read as The Hanover Insurance Group (NYSE: THG). If it is a different Hanover, Sections A and B need rework.

| Fact | Source |
|---|---|
| **In-production Guidewire ClaimCenter customer since 2007**, BillingCenter since 2011. Verbatim: *"The Hanover has been an in-production ClaimCenter customer since 2007 and an in-production BillingCenter customer since 2011."* | [Guidewire IR](https://ir.guidewire.com/news-releases/news-release-details/guidewire-congratulates-2012-innovation-award-winners-accident) |
| **Duck Creek Policy** (2018) for policy administration | [AppsRunTheWorld](https://www.appsruntheworld.com/customers-database/customers/view/the-hanover-insurance-group-inc-united-states) |
| **They already have an ingestion platform in production.** CEO Jack Roche, Q1 2026 earnings call, verbatim: *"Built on an enterprise ingestion foundation, now used across many underwriting, customer service, and claims operations, these capabilities continue to scale."* and *"We are intentionally building reusable AI capabilities for the most common enterprise tasks to reduce complexity, strengthen execution, and enable scale."* | [Motley Fool Q1 2026 transcript](https://www.fool.com/earnings/call-transcripts/2026/04/30/hanover-thg-q1-2026-earnings-transcript/) |
| **Tech strategy slide lists, under "For Employees":** "Claims System (CMX) / Microsoft Copilot / Document Summarization / Workflow Automation / AI-Enabled Triage" — i.e. document summarization and AI triage are *already named as executed or in-progress* | [May 2026 Investor Presentation, p.21](https://s205.q4cdn.com/822170610/files/doc_presentations/2026/May/22/May-2026-Investor-Presentation-vFinal.pdf) |
| **Claims org scale:** "An organization of 1,400 professionals", **325k claims paid per year**, 71% NPS, ~80% of auto physical damage settled with virtual appraisal, 50-person medical management team. NPW $6.3B (2025) | [Investor Presentation, pp. 18, 23](https://s205.q4cdn.com/822170610/files/doc_presentations/2026/May/22/May-2026-Investor-Presentation-vFinal.pdf) |

Also relevant: The Hanover runs a Microsoft-based **Enterprise Automation Practice** center of excellence, and *"Microsoft Power Platform, especially Microsoft Power Automate, is The Hanover's go-to solution when it needs to rapidly scale reliable solutions"* ([Microsoft customer story](https://www.microsoft.com/en/customers/story/1508140281036678253-hanover-insurance)). Reported ~$45M/yr in technology partnerships ([AppsRunTheWorld](https://www.appsruntheworld.com/customers-database/customers/view/the-hanover-insurance-group-inc-united-states)).

**Implication:** This is *not* a greenfield "we have no AI" buyer. Guidewire-ecosystem fit and "does this collapse into what we already built" are the two axes that decide this deal. That reshuffles the threat rankings substantially — Guidewire-validated vendors move up, generic horizontal IDP moves down.

---

## 1. The two named anchors — verified, and one is mis-cast

### Notch (the incumbent position)
- **URL:** https://www.notch.cx
- **Verbatim hero (document ingestion page):** *"Document Ingestion AI Agent for Underwiting and claims"* [sic — typo is theirs on the live page] / *"Turn unstructured insurance documents into clean, usable data your teams can act on."*
- **Funding:** $30M Series A, March 2026, led by Headline, with Illuminate, Jibe Ventures, Lightspeed, and the investment arm of Phoenix Insurance. Total $45M. Founded 2021 by Rafael Broshi (CEO), Elool Jacoby (CPO), Yuval Peled (CTO); ~50 people, Israel + US. ([Calcalist](https://www.calcalistech.com/ctechnews/article/hjdpyrwjze), [SiliconANGLE](https://siliconangle.com/2026/03/25/notch-raises-30m-expand-ai-operating-system-regulated-industries/), [fintech.global](https://fintech.global/2026/03/26/notch-raises-30m-series-a-for-ai-agents-in-insurance/))
- **Positioning:** "AI operating system for regulated industries," ICP stated as global insurers, large brokers, financial institutions.
- **Claims doc intake/triage:** **Yes.** Named sub-workflows: FNOL Document Intake, Claims Documents, Photos and Supporting Evidence, Estimates and Invoices, Police/Medical. Claimed metrics: "99% accuracy", "20 million interactions", "28% reduced processing time", "-80%" scanning department cost.
- **Notable gap:** no named customers and **no named Guidewire/Duck Creek integrations on the document-ingestion page** — a real liability against this specific buyer.

### FurtherAI — **named in the assignment, but ICP-mismatched**
- **URL:** https://www.furtherai.com
- **Verbatim hero:** *"Trusted AI for Insurance Professionals"* / *"Domain-specific AI for insurers, MGAs, and brokers that automates busywork in insurance workflows."*
- **Funding:** $25M Series A led by a16z, Oct 2025 (Nexus Venture Partners, Y Combinator); total ~$30M per company/press. Tracxn reports $40.6M total across 12 investors — **figures conflict; treat $30M as the press-confirmed number.** ([FurtherAI blog](https://www.furtherai.com/blog/%20furtherai-announces-25m-series-a-from-andreessen-horowitz-to-transform-insurance-workflows-with-ai-automating-busywork), [Reinsurance News](https://www.reinsurancene.ws/furtherai-secures-25m-series-a-to-transform-insurance-workflows-with-ai/), [Tracxn](https://tracxn.com/d/companies/furtherai/__x-ydePLjR0ovcx1BASHUAbXPikaiFaWJbe-n8qX71Qg))
- **Claims doc intake:** **Partial.** Claims Processing and FNOL are listed modules, but the product surface is submission-processing-led (Submission Processing, Policy Comparison, Underwriting Audit, SOV Intake, Authority Check, Tower Analysis, Bind Order Verification).
- **ICP evidence (this is the finding):** every named logo on the homepage is an MGA, broker, or program manager — **Leavitt Group, McGowan Excess Casualty, Euclid Program Managers, Accelerant Risk Exchange, Upland, Euclid Security Programs, RMA Insurance, Novacore.** Not one carrier claims department.
- **Threat: MEDIUM-LOW in this deal.** FurtherAI is a distribution/underwriting-side company that lists claims. At a $6.3B-NPW carrier's claims org, they have no reference story. They are a threat to Notch generally, not here.

### Liberate — **named in the assignment, but it is not a document company**
- **URL:** https://www.liberate.ai
- **Verbatim hero:** *"The Most Trusted AI in Insurance"* / *"Insurance-native AI agents for sales, servicing, and claims integrated into your core system."*
- **Funding:** $50M Series B, Oct 2025, led by Battery Ventures; $300M post-money; total $72M (Canapi, Redpoint, Eclipse, Commerce Ventures). ([TechCrunch](https://techcrunch.com/2025/10/15/liberate-bags-50m-at-300m-valuation-to-bring-ai-deeper-into-insurance-back-offices/), [GlobeNewswire](https://www.globenewswire.com/news-release/2025/10/15/3167392/0/en/Liberate-Raises-50M-to-Build-the-First-Ever-Reasoning-AI-Agents-for-Insurance.html))
- **Named carriers:** Branch Insurance, Indigo, Allied Trust, Signature Insurance Group — all small/mid personal lines.
- **Claims DOCUMENT intake:** **No.** Modalities are Voice, SMS, Email, Digital. Site describes *"Customers can file claims entirely through AI quickly and easily, from identity verification to claim submission"* — conversational FNOL capture, not inbound document triage.
- **Threat: MEDIUM (positional, not functional).** Liberate wins the "AI in claims" budget line and the exec relationship, then expands. They compete for the *same dollar and the same sponsor*, not the same workload. Worth arguing explicitly in the deal: channel AI ≠ document AI.

---

## 2. Ranked finalist list — 12 more, most-likely-in-the-room first

Ranking criterion: probability a VP of Claims Ops at a $5–8B NPW US P&C carrier on Guidewire ClaimCenter puts them on a 2026 evaluation list for **inbound claims document ingestion + triage**.

### TIER 1 — Very likely in the room

---

#### 1. Roots Automation / **Bevaya** — *THREAT: HIGH*
- **URL:** https://www.roots.ai → **301-redirects to https://www.bevaya.ai** (site returned HTTP 503 on direct fetch during research — **hero copy UNVERIFIED**)
- **One-liner:** Insurance-specific AI agent platform whose flagship claims agent classifies and indexes inbound claims documents directly into Guidewire ClaimCenter.
- **Funding/stage:** $22.2M Series B, Sept 2024, led by Harbert Growth Partners with MissionOG, **Liberty Mutual Strategic Ventures**, Vestigo Ventures. Rebranded Roots → **Bevaya in May 2026**; Bevaya replaces the Roots platform as the go-forward brand. ([PRNewswire Series B](https://www.prnewswire.com/news-releases/roots-automation-raises-22-2-million-to-unlock-the-value-held-within-unstructured-data-across-insurance-with-ai-302250212.html), [PRNewswire Bevaya launch](https://www.prnewswire.com/news-releases/roots-automation-inc-launches-bevaya-its-new-flagship-ai-agent-platform-for-insurance-302783940.html))
- **ICP:** P&C carriers, brokers, TPAs. Claims: *"over 115 production AI deployments... including 3 of the Top 5 P&C carriers, 3 of the Top 10 brokers, and 3 of the Top 20 TPAs"* ([roots.ai](https://www.roots.ai/why-choose-roots)).
- **Claims document intake/triage:** **YES — purest match on this list.** InsurGPT is *"an ensemble of specialized AI models trained on 300M+ insurance documents"*; the agent *"can classify more than 70 document types with 98%+ accuracy and extract data directly into ClaimCenter"* and automate *"up to 90% of document processing."*
- **The killer fact:** **Ready-for-Guidewire validated Document Indexing Accelerator, live on Guidewire Marketplace for ClaimCenter on Guidewire Cloud as of January 7, 2026.** ([PRNewswire](https://www.prnewswire.com/news-releases/roots-ai-powered-document-indexing-accelerator-validated-by-guidewire-transforming-claims-processing-with-automation-302654825.html), [beinsure](https://beinsure.com/news/insurtech-roots-launches-ai-claims-accelerator/))
- **Named carriers:** anonymized ("3 of Top 5 P&C") — no logos. Liberty Mutual is an investor, not a disclosed customer.
- **Why HIGH:** At a ClaimCenter-since-2007 shop, Bevaya is the only vendor here whose product is *literally the deal* — document indexing into ClaimCenter — and whose integration risk has already been retired by Guidewire's own validation program. This is the single most dangerous name on the list for Notch.

---

#### 2. Indico Data — *THREAT: HIGH*
- **URL:** https://indicodata.ai
- **Verbatim hero:** *"Keep insurance work in motion"* / *"Indico modernizes insurance operations by automating the ingestion and orchestration of underwriting, claims and servicing work, delivering downstream-ready data."*
- **Funding/stage:** ~$72.7M total over 14 rounds; Series B Oct 28, 2025 with **Guidewire** and **Aviva Ventures** as strategic investors; Guidewire had already put in $19M in 2024. Boston, founded 2014 (co-founder Alec Radford). ([Insurance Journal](https://www.insurancejournal.com/news/east/2025/10/29/845534.htm), [Tracxn](https://tracxn.com/d/companies/indicodata/__5SAeiRLbllVBLX__tqdOs-kjUg-WAoE7UCM293bEXcA))
- **ICP:** Large and mid-size carriers, specialty/London Market.
- **Claims document intake/triage:** **YES.** Site explicitly covers "FNOL process improvement", "Claims material ingestion and enrichment", "Unstructured claims document orchestration", "System-ready work routing from FNOL through resolution."
- **Named customers (on homepage):** **Allstate, Aspen, Convex Insurance, Everest, Markel, Aviva, BHSI.**
- **Verbatim customer quote (claims):** *"Indico is helping us improve the quality and speed of our FNOL process, but more importantly, it's giving our adjusters better data to make faster, more informed claims decisions."* — SR. Director Claims Transformation, F500 insurance carrier.
- **Metrics claimed:** "<30 seconds" SOV & loss run processing, "90% faster cycle time", "4x increase in processing capacity", "85% reduction in submission processing time."
- **Why HIGH:** Guidewire is a shareholder *and* they have named tier-1 carrier logos plus a claims-specific reference quote. Indico is the "established platform" slot on any credible shortlist.

---

#### 3. Hyperscience — *THREAT: HIGH*
- **URL:** https://www.hyperscience.ai
- **Verbatim hero (insurance page):** *"Transform insurance operations to drive growth, loyalty and competitive edge"* / *"Boost operational efficiency, enhance compliance, and deliver faster, more accurate outcomes for your customers with Hyperscience."*
- **Funding/stage:** ~$439M total; $100M Series E, Dec 2021. Late-stage, enterprise-scale. ([idp-software.com](https://idp-software.com/vendors/hyperscience/))
- **ICP:** Large enterprise, heavy in insurance, financial services, government (FedRAMP High).
- **Claims document intake:** **YES.** Named artifacts: claims forms, claims documentation, claims submission forms, damage assessment reports. Spring 2026 release added an open VLM framework and 99.5% accuracy.
- **Named insurance customers:** **Mercury Insurance, Great American Insurance Group, Federated Insurance, Mutual of Omaha, QBE, Canada Life, Irish Life Health.**
- **Verbatim customer quote:** *"It's allowed us to start processing documents like claim forms and invoices in 20% of the time that it took to do manually."* (QBE)
- **Analyst position:** Leader and Customer Favorite, **Forrester Wave for Document Mining and Analytics Platforms, Q2 2026**; Leaders placement, IDC MarketScape Worldwide IDP 2025-2026.
- **Why HIGH:** The "nobody got fired" pick. Mercury and Great American are exactly The Hanover's peer set. Procurement and IT will insist on at least one analyst-quadrant IDP vendor, and this is it. Hyperscience's weakness is that it is IDP, not claims-workflow-native — that is Notch's wedge.

---

#### 4. CLARA Analytics — *THREAT: HIGH*
- **URL:** https://claraanalytics.com
- **Verbatim hero:** *"Actionable Insights, Optimal Claims Outcomes"* / *"CLARA Analytics puts the AI in claims! CLARAty.ai by CLARA Analytics is the leading casualty Claims Intelligence Platform..."*
- **Funding/stage:** $61M total; last round Feb 2024. ([Crunchbase via search](https://www.crunchbase.com/organization/clara-analytics))
- **Products:** CLARA Claims DocIntel Pro (formerly CLARA Optics), CLARAty.ai, CLARA Triage, Treatment, Litigation, Fraud.
- **Claims document intake/triage:** **YES — and uniquely, both halves.** In **July 2026** CLARA announced an *"Industry-First Integration Unifying Claim-level Document Intelligence and Predictive Claims Triage"* ([Las Vegas Sun](https://lasvegassun.com/news/2026/jul/27/clara-analytics-introduces-industry-first-integrat/), [AOL](https://www.aol.com/articles/clara-analytics-introduces-industry-first-140800000.html)). Claims DocIntel Pro does *"deeper contextual analysis of legal demands and medical records"*, identifies *"bad faith doctrines, time-sensitive conditions, and key medical issues"*, and generates summaries, treatment timelines and next-best-action alerts.
- **Named carriers:** logos shown as placeholders only — **no named carrier customers verifiable on site.**
- **Metrics:** 8–12 week implementation; CLARA Triage *"lower indemnity days paid by more than a week."*
- **Why HIGH:** They shipped *exactly* the pitch — document intelligence *unified with* triage — one month before this evaluation, and they aim it at the legal-demand-package problem (see Section C). If the VP's real pain is casualty/BI, CLARA is the most on-message vendor in the market.

---

#### 5. Wisedocs — *THREAT: HIGH*
- **URL:** https://www.wisedocs.ai
- **Verbatim hero:** *"AI medical records summary & claims platform - with expert human oversight"* / *"Wisedocs is the AI medical record review & AI medical summary platform purpose-built for claims, medical records and insurance files, trained on 100 million+ documents."*
- **Funding/stage:** US$9.5M Series A, Jan 2024, led by Information Venture Partners; plus $4.5M growth capital from CIBC Innovation Banking. Toronto. **No Series B found — smallest balance sheet in Tier 1.** ([Axios Pro](https://www.axios.com/pro/fintech-deals/2024/01/30/document-processing-insurtech-wisedocs-9-million), [Insurtech Insights](https://www.insurtechinsights.com/wisedocs-raises-9-5-million-in-series-a-funding-to-expand-ai-driven-insurtech-solutions/))
- **ICP:** US P&C and disability carriers, TPAs, IME firms, legal teams. 2026 analyzers for Auto, Liability, Workers' Comp, Malpractice, Disability.
- **Claims document intake/triage:** **YES**, specialized in the highest-pain document class (medical records).
- **Named customers:** **WCF Insurance, Island Insurance, HRSA, MEDconfirm, Rising, UHG.** Also *"one of the largest state workers' compensation insurers in the United States."*
- **Metrics:** automates *"70% of the medical record review workflow"*, *"60–80% faster first touch"*, *"cost of manual claim review by up to 3×"*, *"1,500+ medical document types"*. Customer-cited: cost from **60 cents to 20 cents a page**, turnaround **14 days to 2 days**; *"$1.2M+ annual cost savings (Regional Carrier)"*; *"150% increase in processing capacity."* ([Claims Journal sponsored](https://www.claimsjournal.com/sponsored/wisedocs/2026/06/22/338344.htm))
- **Why HIGH:** WCF and Island Insurance are peer-sized regional carriers — this is the most *credible mid-size-carrier reference set* on the whole list. They will win on the medical-records slice even if they lose the platform.

---

### TIER 2 — Plausibly in the room

---

#### 6. Pace — *THREAT: HIGH (rising fastest)*
- **URL:** https://withpace.com
- **Verbatim hero:** *"The AI operations platform for insurance"* / *"Turn operating procedures into agentic systems that execute work across documents, workflows, and customer channels at enterprise scale."*
- **Funding/stage:** $10M Series A Jan 27, 2026; **$46M Series B May 2026 co-led by Sequoia and Thrive Capital**, with Emergence and PruVen. Founded 2024, NY, CEO Jamie Cuffe. ([Fortune](https://fortune.com/2026/01/27/exclusive-pace-raises-10-million-sequoia-enterprise-ai-collides-with-insurance), [TechStartups](https://techstartups.com/2026/05/27/pace-raises-46m-from-sequoia-and-thrive-to-bring-ai-agents-to-the-insurance-industry/))
- **ICP:** Carriers, brokers, TPAs — explicitly attacking the *"$70 billion insurance BPO market."*
- **Claims document intake:** **YES.** Verbatim: *"Process First Notice of Loss emails 24/7. Agents validate policy coverage, detect intent, and set up claim files in your CMS immediately."* and *"Ingest broker emails, Loss Runs, and ACORD forms."*
- **Named customers:** **Prudential, Palomar, Convex US, RYZE Claim Solutions, WTW, The Mutual Group, Newfront.**
- **Metrics:** *"250,000+ insurance workflows"*, *"Resolves more than 90% of cases without a human touch"* (Palomar), *"Pilot to production in < 6 weeks"*, 30% reduction in claim cycle times (RYZE).
- **Why HIGH:** Same shape as Notch (agentic, document-heavy, regulated), but with 2026 capital, Sequoia/Thrive brand cover, a named P&C carrier (Palomar), a claims-services customer (RYZE), and a sharper economic frame ("replace the BPO"). This is Notch's closest structural analogue and the most likely *unexpected* name on the shortlist.

---

#### 7. CCC Intelligent Solutions (incl. EvolutionIQ) — *THREAT: MEDIUM-HIGH*
- **URL:** https://www.cccis.com
- **One-liner:** Public (NASDAQ: CCCS) auto-claims network that bought its way into casualty AI and now sells medical-record synthesis aimed squarely at demand packages.
- **Funding/stage:** Public. Acquired **EvolutionIQ for $730M** (~40% stock / 60% cash + $225M term loan); completed **Jan 6, 2025**. ([CCC IR](https://ir.cccis.com/news-releases/news-release-details/ccc-intelligent-solutions-completes-acquisition-evolutioniq), [MobiHealthNews](https://www.mobihealthnews.com/news/ccc-intelligent-solutions-acquires-evolutioniq-730m))
- **Claims document intake:** **PARTIAL → strong in one lane.** **Medhub for Casualty** *"adapts EvolutionIQ's leading AI-based medical synthesis and insights technologies to the specific needs of auto casualty claims teams tasked with handling complex demand packages"*, with *"particular emphasis on workflows supporting the evaluation of demand packages"* and *"direct citations to primary sources"* ([CCCIS](https://www.cccis.com/news-and-insights/posts/cccis-expand-third-party-auto-casualty-offering-with-evolutioniq)). It is not general claims-mail triage.
- **Named carriers:** not disclosed in these releases, but CCC's auto network already touches most US carriers — **EvolutionIQ standalone was ~$36.2M revenue pre-acquisition** ([Startup Intros](https://startupintros.com/orgs/evolutioniq)).
- **Why MEDIUM-HIGH:** With ~80% of Hanover's auto physical damage already settled via virtual appraisal, CCC is almost certainly already a vendor. "Add Medhub to your existing CCC contract" is a procurement-free path that can kill a startup deal without ever being a formal bid.

---

#### 8. Verisk — *THREAT: MEDIUM-HIGH*
- **URL:** https://www.verisk.com
- **One-liner:** Incumbent P&C data/analytics utility now shipping its own document AI.
- **Funding/stage:** Public (NASDAQ: VRSK).
- **Claims document intake:** **YES.** **Verisk Document Reader** *"transforms unstructured claims data into actionable insights, automating, summarizing, and classifying key information"*, *"processes thousands of documents at scale"*, with *"in-built automated fraud checks"* ([Verisk](https://www.verisk.com/en-gb/products/verisk-document-reader/)). Separately, **XactAI** launched Sept 2025 in the Xactware property suite, using genAI to *"summariz[e] complex data and organiz[e] associated documentation"* ([Verisk newsroom](https://www.verisk.com/company/newsroom/verisk-introduces-new-ai-tools-to-streamline-the-property-claims-experience/)).
- **Caveat:** the Document Reader page resolves on Verisk's **en-gb** path — **US commercial availability/packaging UNVERIFIED.**
- **Why MEDIUM-HIGH:** Already under contract at essentially every US P&C carrier. Zero new-vendor friction. Weakest on workflow depth.

---

#### 9. Five Sigma — *THREAT: MEDIUM*
- **URL:** https://fivesigmalabs.com
- **One-liner:** AI-native claims management platform with a multi-agent "Clive" layer.
- **Funding/stage:** ~$16–20M (83NORTH, F2 Capital, Pipeline Capital). Founded 2017, Tel Aviv. ([Tracxn](https://tracxn.com/d/companies/five-sigma-labs/__7y110yli68WJg_kZ0YeV359fiaY4pjE0SnArS5xfSro))
- **ICP:** P&C carriers, MGAs, TPAs, reinsurers.
- **Claims doc intake:** **PARTIAL** — document handling is inside a full claims platform, not sold standalone.
- **Named carriers:** **Starr** (Jan 2026) selected the platform + Clive for its digital claims transformation ([fintech.global](https://fintech.global/2026/01/28/starr-adopts-five-sigma-ai-to-transform-claims-operations/), [Five Sigma](https://fivesigmalabs.com/news/starr-modernizes-pc-and-specialty-claims-with-five-sigmas-ai-claims-platform-and-clive/)).
- **Why MEDIUM:** Real, current, and a fresh 2026 carrier logo — but they sell a *claims system*, which a ClaimCenter shop will not replace. They lose on scope mismatch, not capability.

---

#### 10. Owl.co (OwlVision) — *THREAT: MEDIUM*
- **URL:** https://owl.co/owlvision
- **Verbatim hero:** *"It reads what no one has time to read."* / *"OwlVision is the document-AI layer under modern claims. It reads every file that lands, from medical records to police reports to handwritten notes, and turns it into one connected, cited evidence graph."*
- **Funding/stage:** Series B, $30M+; Deloitte Technology Fast 50 winner 2025. ([PRNewswire](https://www.prnewswire.com/news-releases/owlco-announced-as-a-technology-fast-50-program-winner-for-2025-302595592.html))
- **Claims doc intake:** **YES.** 220+ document types across 7 categories; PDF, TIFF, DOCX, MP3, MP4, JPG, EML; handwriting + recorded audio. Claims **1.5 billion claims documents processed, 4M+ claims reviewed**.
- **Named customers:** **none disclosed** — only *"Tier-1 Disability Insurance"* case study. Site lists P&C, Life & Health, and government among served lines but the proof is disability-weighted.
- **Why MEDIUM:** The best *messaging* on the list — "document-AI layer under modern claims" and "cited evidence graph" is precisely Notch's positioning, said better. Downgraded only because the reference base skews disability, not US P&C.

---

#### 11. Shift Technology — *THREAT: MEDIUM*
- **URL:** https://www.shift-technology.com
- **One-liner:** Fraud-first insurance AI now extended into claims intake, document extraction and subrogation.
- **Funding/stage:** $320M total over 6 rounds; last Series D Nov 2021, extended by a **strategic investment from Guidewire**. ([Tracxn](https://tracxn.com/d/companies/shifttechnology/__rCT5ZcjmPWEpoSfaOTJLRHfKHZbipme3KypbMRCXI78), [StockTitan/GWRE](https://www.stocktitan.net/news/GWRE/shift-technology-secures-investment-from-as06hix41ao1.html))
- **Claims doc intake:** **PARTIAL.** Pipeline described as *"FNOL intake, document extraction, coverage verification, and payout recommendation"*; also markets claims document analysis. Core identity remains fraud/payment integrity.
- **Named carriers:** Allianz, Aviva, GEICO cited as running agents in production ([decerto](https://www.decerto.com/us/post/ai-claims-processing-the-complete-2026-guide-for-us-carriers)).
- **Why MEDIUM:** Guidewire-blessed and enterprise-credible, but they will be evaluated as the fraud vendor. Real risk is scope-creep during the bake-off.

---

#### 12. Kyber — *THREAT: MEDIUM (adjacent, and the likely "cheap win")*
- **URL:** https://www.askkyber.com
- **Verbatim hero:** *"Instantly draft, review and send claims forms & correspondence"* / *"Ensure every notice is compliant, consistent, and personalized. Kyber automates the process so your adjusters can focus on providing the best policyholder experience."*
- **Funding/stage:** Y Combinator-backed, founded 2022. **Round sizes not publicly disclosed — UNVERIFIED.** Named to PropertyCasualty360 Insurance Luminaries Class of 2026 in three categories ([Coverager](https://coverager.com/kyber-recognized-with-three-propertycasualty360-2026-insurance-luminaries-wins/)).
- **Claims doc intake:** **NO — outbound only.** Site describes drafting/review/delivery of notices; no inbound intake or triage.
- **Named carriers:** **Branch, Kingstone, Aspire General, Openly, Loggerhead, Ember, Forreston Mutual, Canal Insurance** — a deep mid-size/regional bench.
- **Metrics:** "85% less time spent drafting", "60% less time reviewing", "3x faster outreach", "Aspire automates 44% of all correspondence"; Loggerhead went live in **43 business days** ([Coverager](https://coverager.com/kyber-and-loggerhead-insurance-set-new-go-live-benchmark-launching-in-just-43-business-days-to-power-next-generation-claims-correspondence/)).
- **Why MEDIUM:** Different half of the workflow, but competes for the same budget, sponsor and "first AI win in claims" slot — and their 43-day go-live is a brutal comparison point in a room worried about implementation risk.

---

### Also-verified, lower probability

| Vendor | Doc intake? | Status | Threat | Why |
|---|---|---|---|---|
| **Sprout.ai** ([sprout.ai](https://sprout.ai/)) — hero: *"Changing insurance, for good"* | Yes | £5.4M (2023), Amadeus/Praetura; **no funding since** ([Tech.eu](https://tech.eu/2023/10/31/sprout-bags-ps54m-funding-boosts-ai-in-insurance-claims-automation/)). Customers MetLife, AXA, Zurich, Scottish Widows, AdvanceCare. **On Guidewire Marketplace.** | LOW-MED | Real, Guidewire-integrated, but UK/EU and health/life-weighted; thin capitalization for a $6.3B US carrier |
| **Snapsheet** ([snapsheetclaims.com](https://www.snapsheetclaims.com/)) | Partial | **Luminary in Celent's 2026 North America P&C Claims Systems Report** (June 30, 2026); launched Snapsheet AI; *"trusted by 170+ customers & investors, including 16 of the top 20 P&C carriers"* ([PRNewswire](http://www.prnewswire.com/news-releases/snapsheet-named-a-luminary-in-celents-2026-north-america-pc-claims-systems-report-302819057.html)) | LOW-MED | Sells a claims *system*; wrong scope for a ClaimCenter shop. Partners with Kyber and Charlee.ai |
| **Instabase** ([instabase.com](https://instabase.com/solutions/insurance/)) — hero: *"AI Hub for Insurance"* | Yes | $322M total, unicorn since 2019 ([Tracxn](https://tracxn.com/d/companies/instabase/__Ejmst0iD15QNDlTKh5GokuQUh4tjjgysJKOdpQduAzk)). Insurance logos: AXA. Rest are banks (NatWest, Rocket Mortgage, IsBank) | LOW-MED | Insurance is a secondary vertical; no US P&C claims reference; no metrics on the page |
| **Charlee.ai** ([charlee.ai](https://charlee.ai/product/seecharlee)) | Partial | Pre-trained on 60M+ claims; predicts litigation 90-120 days out and attorney engagement ~6 weeks before notice of representation; embedded in PCMS core ([PCMS](https://www.pcmstech.com/news/pcms-announces-charlee-ai-into-strategic-ecosystem-to-transform-p-c-insurance-claims-and-underwriting-efficiency)) | LOW-MED | Predictive scoring + summarization, not intake. Complements rather than replaces |
| **Assured** ([assured.com](https://www.assured.com/)) — hero: *"Frontier AI for claims. Proven at scale."* / *"Your agentic partner for the end-to-end claims lifecycle."* | No/Partial | **$1B valuation as of Apr 3, 2025**; 199 employees as of Jun 30, 2026 ([Tracxn](https://tracxn.com/d/companies/assured-insurance-technologies/__iDb1wUZyPNvXT9_-KxRcoK6_-92koK9yUlkXckTIjHY)). Claims *"the most widely deployed AI in P&C"*. No customers named on site | LOW-MED | FNOL capture/voice/CAT, not inbound document triage. Same "channel not documents" problem as Liberate — but far better funded |
| **Gradient AI** ([gradient.ai](https://www.gradient.ai/)) | No | $56.1M Series C (Centana, 2024) + **CIBC Innovation Banking growth debt, Mar 3, 2026** ([AI News](https://www.artificialintelligence-news.com/news/gradient-ai-cibc-ai-insurance-underwriting-growth-capital/)) | LOW | Risk scoring on structured data; needs large clean history |
| **Tractable** | No | ~$119M raised 2014–2022; **no 2026 funding or status news found — current standing UNVERIFIED.** Cited for 60%+ STP on motor claims under a severity threshold | LOW | Computer vision on damage photos, not documents |
| **Convr** | No | $18M total, 64 employees as of Jun 30, 2026, still independent ([Tracxn](https://tracxn.com/d/companies/convr/__o5-kbdb9vPUFANph_CqAX2Hbw5k5Ib8rtz1GqSrZV38)) | LOW | Commercial underwriting workbench |

### Verified rule-outs — do not put these on the board

- **Sixfold** — hero: *"The AI Brain Behind Better Underwriting."* Site is **underwriting-only; claims appears nowhere.** $30M Series B early 2026 led by Brewer Lane with **Guidewire** strategic; total >$50M; AI Underwriter GA'd to P&C insurers June 2026. Customers Mosaic, Skyward Specialty, Guardian, Zurich NA, AXIS, Generali GC&C. ([ffnews](https://ffnews.com/newsarticle/insurtech/sixfold-raises-us30-million-series-b-to-build-the-ai-underwriter/), [fintech.global](https://fintech.global/2026/06/17/sixfold-launches-ai-underwriter-for-pc-insurers/))
- **Cytora** — **acquired by Applied Systems, Sept 2025** ($41.5M raised pre-deal). Now agency-side; underwriting anyway. ([Cambridge Enterprise](https://www.enterprise.cam.ac.uk/news/cytora-acquired-by-applied-systems/))
- **Rossum** — **acquired by Coupa**; $104M raised. Finance/supply-chain document processing. ([Tracxn](https://tracxn.com/d/companies/rossum/__LR4tK61DiWYYDrPnMYR7TlPkYzCabI8GoQ4OTGWgXPs))
- **Alkymi** — **pivoted entirely to private markets / investment documents.** Site now reads "The Enterprise AI Platform for Private Markets Data." Not an insurance vendor in 2026. ([alkymi.io](https://www.alkymi.io/))
- **Ocrolus** — bank statements / pay stubs for fintech lending. Not claims.
- **Docsumo** — generic IDP, positioned for *"mid-market brokers, MGAs, and lean operations"* — below this buyer.
- **Docugami** — general document AI; June 2026 open-sourced DGML with Inveniam; expanded to Canada and France. No insurance claims motion. ([GlobeNewswire](https://www.globenewswire.com/news-release/2026/06/17/3313610/0/en/docugami-open-sources-dgml-a-document-technology-built-so-ai-agents-can-trust-the-data-they-extract-in-partnership-with-inveniam.html))
- **Federato** — $180M total, $100M Series D led by Goldman Sachs Alternatives. **Underwriting RiskOps.** ([Tracxn](https://tracxn.com/d/companies/federato-ai/__nEuwQIYXC7KV9OYwU47dyqWkk07DKgBpQSNBrxSHsYU))
- **Akur8, Kalepa, Qantev, Zelros, hyperexponential** — underwriting/pricing/actuarial. Akur8 and Kalepa confirmed in the underwriting funding cohort ([WIR Innovation](https://wirinnovation.ai/insights/melhores-plataformas-ia-subscricao-seguros-en/)); Qantev confirmed in the claims-automation cohort but health-claims oriented. **Zelros: no 2026 status found — UNVERIFIED.**
- **Norm Ai, Greenlite, Salient, Marble, Nomad Data, Sensible** — **UNVERIFIED for this use case.** Searches surfaced no evidence any of them sells claims document ingestion to US P&C carriers. Norm Ai/Greenlite are regulatory-compliance/AML; Salient is auto-loan servicing; Marble is consumer-side. Do not include without further verification.

---

## A) The most likely identities of "the other two vendors" on The Hanover's list

**The shape of the shortlist.** A $6.3B-NPW carrier with a 1,400-person claims org, Guidewire ClaimCenter since 2007, an in-production "enterprise ingestion foundation," and an AI governance function ([Investor Presentation p.21](https://s205.q4cdn.com/822170610/files/doc_presentations/2026/May/22/May-2026-Investor-Presentation-vFinal.pdf)) does not run a three-startup bake-off. The classic composition is **one insurance-native startup (Notch's slot), one established/analyst-validated platform, and one ecosystem-native option that IT already trusts.** Ranked:

**1. Roots Automation / Bevaya — ~40% likely.** The single strongest candidate. Their Guidewire-validated Document Indexing Accelerator went live on Guidewire Marketplace for ClaimCenter on **January 7, 2026** — precisely the window in which a 2026 evaluation list would be assembled ([PRNewswire](https://www.prnewswire.com/news-releases/roots-ai-powered-document-indexing-accelerator-validated-by-guidewire-transforming-claims-processing-with-automation-302654825.html)). For a ClaimCenter shop, the Guidewire Marketplace *is* the discovery channel. Their claim of "3 of the Top 5 P&C carriers" clears the reference bar, and "classify 70+ document types at 98%+ and extract directly into ClaimCenter" is the literal statement of work. Complication for them: the Roots→Bevaya rebrand in May 2026 ([PRNewswire](https://www.prnewswire.com/news-releases/roots-automation-inc-launches-bevaya-its-new-flagship-ai-agent-platform-for-insurance-302783940.html)) creates naming confusion, and bevaya.ai returned **HTTP 503** during this research — worth probing as a stability question.

**2. Indico Data — ~35% likely.** The "established platform" slot. **Guidewire is an investor** (post-$19M in 2024, plus the Oct 2025 Series B) ([Insurance Journal](https://www.insurancejournal.com/news/east/2025/10/29/845534.htm)) — Guidewire account teams have every reason to socialize them into ClaimCenter accounts. They carry Allstate, Markel, Everest, BHSI logos plus an on-point claims-transformation testimonial, and their homepage sentence — *"automating the ingestion and orchestration of underwriting, claims and servicing work"* — maps one-to-one onto Hanover's own slide language ("INTAKE / TRIAGE" across "CUSTOMER SERVICE & CLAIMS MANAGEMENT," p.22).

**3. Hyperscience — ~25% likely.** The procurement/IT-mandated safe pick. Forrester Wave Leader Q2 2026, IDC MarketScape Leader, FedRAMP High, and **Mercury Insurance / Great American / Federated / Mutual of Omaha** as logos — a peer set The Hanover's CIO recognizes. If The Hanover's ingestion foundation was built on an IDP substrate, the natural question "should we just extend the incumbent IDP?" pulls Hyperscience in by default.

**4. Wisedocs or CLARA Analytics — ~20% combined.** Only if the driving pain is **casualty/BI/workers' comp**, which The Hanover's 50-person medical management team and rising-severity exposure make plausible. Wisedocs has the better mid-size regional references (WCF, Island Insurance); CLARA has the better narrative (document intelligence *unified with* predictive triage, announced July 2026) and the demand-package framing. If the RFP mentions medical records or attorney demands, one of these two is on it and Notch is at a domain disadvantage.

**5. Guidewire itself, or Hyland — ~15%.** Not a "vendor on the list" so much as the option IT raises in the room. Guidewire's own page reads *"Run AI on Guidewire — The platform P&C insurers use to build, deploy, and govern AI,"* with ProNavigator embedded in ClaimCenter, Guidewire Predict scores in-app, and an agentic framework for third-party agents ([Guidewire](https://www.guidewire.com/products/technology/insurance-ai-from-guidewire)). Hyland is the sleeper: *"OnBase integrates easily with the insurer's claims management system, Guidewire ClaimCenter,"* and in **February 2026** Hyland added AI-driven document classification to OnBase, followed by **agentic document processing with generative AI in June 2026** ([Hyland](https://www.hyland.com/en/solutions/industries/insurance/property-casualty), [idp-software](https://idp-software.com/vendors/hyland/)). If The Hanover already owns OnBase, that is a licensed, integrated, zero-procurement competitor.

**Lower probability but non-zero:** **Pace** (Sequoia/Thrive halo + Palomar/RYZE references + "replace the BPO" economics is exactly the pitch a claims-ops VP responds to) and **Verisk** (already under contract; Document Reader is a line item, not a project).

**Explicitly unlikely:** FurtherAI (MGA/broker ICP), Sixfold (underwriting only), Liberate (voice, not documents), Snapsheet or Five Sigma (claims-system scope), Federato/Cytora/Convr/Kalepa/Akur8 (underwriting).

---

## B) Status quo and non-startup alternatives that actually win these deals

This is where the deal is most likely lost. Ranked by real-world win probability at this account.

**1. "Extend what we already built" — the internal AI platform. ⚠️ The single biggest threat.**
The CEO said it on the record: *"Built on an enterprise ingestion foundation, now used across many underwriting, customer service, and claims operations, these capabilities continue to scale"* and *"We are intentionally building reusable AI capabilities for the most common enterprise tasks to reduce complexity, strengthen execution, and enable scale"* ([Q1 2026 transcript](https://www.fool.com/earnings/call-transcripts/2026/04/30/hanover-thg-q1-2026-earnings-transcript/)). The strategy slide reinforces it: *"Reusable and repeatable AI capabilities to enable scale"* (p.22), with "Document Summarization" and "AI-Enabled Triage" already listed as **executed or in progress** (p.21).
**Why it wins:** sunk cost, an AI governance function already stood up ("AI Governance and Model Oversight," p.21), no procurement, no vendor risk, and a CEO who has publicly committed to *reducing* complexity — which is exactly the argument against adding a vendor. Any new tool must survive the question "why isn't this a use case on our existing platform?"

**2. Microsoft Copilot + Power Platform — the "we have an enterprise agreement" answer.**
Copilot is named on The Hanover's own technology strategy slide, and Microsoft documents that *"Microsoft Power Platform, especially Microsoft Power Automate, is The Hanover's go-to solution when it needs to rapidly scale reliable solutions,"* delivered through a two-year-old Enterprise Automation Practice CoE ([Microsoft](https://www.microsoft.com/en/customers/story/1508140281036678253-hanover-insurance)).
**Why it wins:** marginal cost near zero, security review already done, and an internal CoE with a mandate to prove its own value. It will lose on accuracy for messy claims mail — that is the wedge — but it wins the pilot budget by default.

**3. Guidewire native AI + Guidewire Marketplace.**
ProNavigator embedded in ClaimCenter, Guidewire Predict scoring in-app, and an agentic framework with *"audit tracing, evaluations, and data protection built in"* ([Guidewire](https://www.guidewire.com/products/technology/insurance-ai-from-guidewire)).
**Why it wins:** 19 years of ClaimCenter tenure means the Guidewire account team has the CIO's ear, the roadmap conversation is free, and "it's coming in a release" defers any third-party purchase by two quarters. This is the most common silent killer of insurtech claims deals.

**4. Incumbent ECM/IDP already licensed — Hyland OnBase, IBM/Datacap, ABBYY, expert.ai.**
Hyland ships ready-to-deploy integrations to ClaimCenter, PolicyCenter and BillingCenter, added AI document classification to OnBase in Feb 2026, and launched agentic document processing in June 2026 with *"configurable human oversight... allowing insurers to set confidence thresholds for straight-through processing versus human review"* ([Hyland](https://www.hyland.com/en/solutions/industries/insurance/property-casualty), [idp-software](https://idp-software.com/vendors/hyland/)). expert.ai and Ushur likewise hold Ready-for-Guidewire validated ClaimCenter accelerators ([Guidewire](https://www.guidewire.com/about/press-center/press-releases/20220928/optimize-claims-processing-with-expert-ais-new-guidewire-marketplace-app), [Guidewire](https://guidewire.com/about-us/news-and-events/press-releases/20230726/enhance-claimants-experiences-with-ushurs-new-guidewire-marketplace-apps)).
**Why it wins:** the documents are *already in* the repository. "Turn on the AI module in the system of record for content" is an amendment, not an RFP. Where it loses: classification-only, weak on reasoning over unstructured medical/legal narrative.

**5. Offshore BPO / outsourced mailroom — Genpact, EXL, WNS, Cognizant, Infosys McCamish, Sedgwick.**
Genpact reports a global insurer cutting claims processing time by **more than 50%** with 4–5% accuracy improvement ([Amazon Business/Genpact case study](https://business.amazon.com/en/blog/genpact-case-study)); EXL and WNS both now bundle genAI into claims BPM ([Strada](https://www.getstrada.com/blog/insurance-bpo-providers), [Neowork](https://www.neowork.com/insights/insurance-claims-processing-outsourcing-companies)).
**Why it wins:** it is an **opex line with an SLA and a throat to choke, not a technology risk**. A VP of Claims Ops under LAE pressure can sign a BPO contract with a guaranteed unit cost this quarter; an AI pilot has an uncertain accuracy curve and a 2-4 quarter payback. Note Pace is explicitly attacking this $70B pool ([TechStartups](https://techstartups.com/2026/05/27/pace-raises-46m-from-sequoia-and-thrive-to-bring-ai-agents-to-the-insurance-industry/)) — meaning the BPO incumbents are now defending with their own AI pricing.

**6. Systems integrators — Accenture, Deloitte, PwC, Cognizant, EY.**
PwC and others run dedicated Guidewire practices ([PwC](https://www.pwc.com/gx/en/services/consulting/technology/alliances/guidewire-business-solutions.html)).
**Why it wins:** an SI will happily build the ingestion layer on Azure OpenAI inside the existing Guidewire program, billed against a budget that already exists. No new vendor, no new security review, and the CIO gets an accountable partner. This is often how "we evaluated three vendors and chose none" ends.

**7. Duck Creek's module — relevant here because The Hanover runs Duck Creek Policy.**
On **April 28, 2026** Duck Creek launched an insurance-native **Agentic AI Platform** with **Agentic FNOL**, built with Google Cloud on Gemini: coordinated agents *"capturing, validating, and routing claims across digital, voice, and mobile channels,"* adding coverage verification and early fraud detection at intake ([Duck Creek](https://www.duckcreek.com/resource/press-releases/launch-agentic-ai-platform-underwriting-claims/), [Reinsurance News](https://www.reinsurancene.ws/duck-creek-introduces-insurance-focused-agentic-ai-platform-with-new-underwriting-and-claims-tools/)).
**Why it wins:** existing commercial relationship and a bundling conversation.

**8. "Do nothing" — always the front-runner.**
Two forces make it strong here. The CFO affirmed full-year **expense ratio guidance of 30.3%** and said *"we continue to take a diligent approach to expenses, aligning costs with strategic priorities"* ([Q1 2026 transcript](https://www.fool.com/earnings/call-transcripts/2026/04/30/hanover-thg-q1-2026-earnings-transcript/)) — new spend must displace existing spend. And the claims org is *already performing*: 71% NPS, ~80% virtual appraisal on auto physical damage, combined ratio improved 2.4 points YoY to 91.7%. **A well-run claims shop delaying a year is the rational default.** Notch's counter has to be the volume/severity shock in Section C, not efficiency.

---

## C) EvenUp and the plaintiff-side AI arms race

### What it is

**EvenUp** ([evenuplaw.com](https://www.evenuplaw.com/)) is an AI platform for plaintiff personal-injury firms. Verbatim hero: **"Proactive AI for Personal Injury Firms."** Its Claims Intelligence Platform is *"trained on hundreds of thousands of injury cases and millions of medical records"* and covers Intake → Treatment → **Demands** → Negotiation → Discovery → Trial, plus MedChrons™ (medical chronologies), PLAAS™ (Pre-Litigation as a Service), AI Drafting, Companion™, a Settlement Repository, and Executive Analytics.

The mechanism that matters to a carrier: it **industrializes the production of the demand package** — the medical chronology, the itemized specials, the cross-referenced exhibits, the liability narrative — and it does so at a marginal cost approaching zero.

### Funding and scale

| Metric | Value | Source |
|---|---|---|
| Series E | **$150M, Oct 2025**, led by Bessemer (REV/RELX, B Capital, SignalFire, Adams Street, Premji, Bain Capital, HarbourVest, Lightspeed, Broadlight) | [LawSites](https://www.lawnext.com/2025/10/evenup-ai-platform-for-personal-injury-lawyers-raises-150m-at-2b-valuation.html) |
| Valuation | **>$2B** — more than doubled in under a year (from >$1B at the $135M Series D) | [EvenUp](https://www.evenuplaw.com/blog/evenup-2b-valuation/) |
| Total raised | **~$385M** | [LawSites](https://www.lawnext.com/2025/10/evenup-ai-platform-for-personal-injury-lawyers-raises-150m-at-2b-valuation.html) |
| Cases resolved | **200,000+**, **$10B+ damages claimed** | [EvenUp](https://www.evenuplaw.com/) |
| Throughput | **"10,000 Cases Processed Weekly"** — nearly doubled in six months | [EvenUp](https://www.evenuplaw.com/) |
| Firms | **2,000+ personal injury firms** | [aivortex](https://www.aivortex.io/legal/ai-tools/evenup/) |

### What it does to carriers — the two verbatim numbers that matter

From EvenUp's own homepage:
> **"+69% Likelihood of Hitting Policy Limit"**

and, as an attorney testimonial:
> **"Settlement outcomes improved by 300%"** — John K. Zaid

Read that first number literally: this is a vendor selling, as its headline value proposition, a **69% increase in the probability that a claim exhausts the policy limit.** That is not a workflow tool. That is a severity-transfer machine pointed at the carrier's balance sheet.

### It is a category, not a company

| Company | Funding / valuation | Scale | Source |
|---|---|---|---|
| **EvenUp** | $385M total, >$2B valuation | 200k cases, 10k/week, 2,000+ firms | [LawSites](https://www.lawnext.com/2025/10/evenup-ai-platform-for-personal-injury-lawyers-raises-150m-at-2b-valuation.html) |
| **Supio** | **$91M total**; $60M Series B Apr 2025 led by Sapphire, with Mayfield and **Thomson Reuters Ventures**; Thomson Reuters partnership expanded 2026; launched **Supio Agent**, "industry's first end-to-end agentic AI platform," H1 2026 | 4x ARR growth | [Supio](https://www.supio.com/press/supio-announces-60m-series-b-to-accelerate-adoption-of-legal-ai-in-plaintiff-law), [Thomson Reuters](https://legal.thomsonreuters.com/blog/thomson-reuters-and-supio-ai-partnership-improves-personal-injury-case-outcomes/) |
| **Eve** | **$164M total**; $103M Series B at **>$1B valuation**, led by Spark with a16z, Lightspeed, Menlo; launched **EveOS** June 2026 | **1,400+ plaintiff firms, 200,000+ active matters, $3.5B+ recovered** | [PRNewswire](https://www.prnewswire.com/news-releases/eve-raises-103-million-at-1-billion-valuation-to-help-plaintiff-firms-deliver-justice-through-ai-transformation-302570807.html), [LawSites](https://www.lawnext.com/2026/06/eve-builds-on-ai-workforce-launch-with-eveos-an-ai-native-operational-platform-for-plaintiff-firms.html) |

**Combined: roughly $640M of venture capital and ~$4B of enterprise value is deployed specifically to increase the volume, polish and severity of what lands in a claims adjuster's inbox.** Supio reports *"initial settlement offers—over 30% higher in some cases"* and a mediation example where an AI-generated medical chronology moved a defense offer **from $95,000 to $400,000** ([Supio](https://www.supio.com/products/ai-demand-letter)).

### The volume and severity data

**Document volume per file (defense side):**
- *"A medical record can be 5,000 pages of co-mingled provider notes, billing codes, and faxes scanned sideways."*
- *"A claims adjuster opens a 3,000-page file at 9 a.m."*
- Manual chronology on a 3,000-page workers' comp file: **8 to 14 hours**; AI-assisted with human QA: **2 to 3 hours**
- Review economics: **60 cents → 20 cents per page**; turnaround **14 days → 2 days**
- *"The volume floor where AI medical record review pays back is roughly 500 claims per month"*
([Wisedocs / Claims Journal, June 2026](https://www.claimsjournal.com/sponsored/wisedocs/2026/06/22/338344.htm))

**Carrier-reported pressure — Gallagher Bassett *Carrier Perspective* 2026, n=250 insurance leaders across North America, UK and Australia** ([Claims Pages, Mar 2, 2026](https://www.claimspages.com/news/2026-claims-insights-carrier-strategies-on-social-inflation-ai-fraud-and-workforce-risk-20260302/)):
- *"Nearly two-thirds report increased claims complexity over the past year, particularly in general liability, property and auto liability."*
- *"Rising claim-related costs are hitting underwriting and pricing functions hardest at 74 percent, with 66 percent citing direct impact on claims handling and adjusting."*
- *"Around half of North American carriers report a rise in fraudulent or suspicious claims linked to AI-generated documentation. Adjusters are now navigating increasingly sophisticated forged invoices, repair estimates and medical records."*
- *"Generative AI adoption in fraud detection has climbed to 67 percent in North America, a 16-point increase from 2025."*
- *"Talent attraction and retention now ranks as the top global business challenge, with acute shortages in claims management."*

**The severity backdrop** ([actuary.info, sourcing ILR / Swiss Re / Milliman / Marathon Strategies / CAS-Triple-I / Westfleet](https://actuary.info/insights/social-inflation-litigation-trends-2026)):
- US tort system cost **$529B in 2022**, growing **7.1%/yr** — 2.1% of GDP, $4,207 per household *(US Chamber Institute for Legal Reform)*
- **135 nuclear verdicts totaling $31.3B in 2024** — count +52%, dollar value +116%; **49 "thermonuclear" verdicts ($100M+)**, +81.5% YoY, five above $1B; **median verdict $51M**, up from $44M *(Marathon Strategies 2025)*
- Commercial auto liability severity **+78% (2014–2023)**, 6.6% CAGR vs 2.8% CPI *(CAS/Triple-I)*
- Commercial liability **$62B of adverse reserve development, 2015–2024** *(Swiss Re)*; **$15.8B adverse casualty development in 2024 alone**, a record *(Milliman)*
- Litigation funding: **$16.1B in assets** across 42 capital providers *(Westfleet Advisors 2024)*; projected **$67B annually by 2037**
- Social inflation index peaked at **7% annually in 2023**, highest in two decades; **+57% cumulative claims growth** attributable to social inflation over the decade *(Swiss Re Institute)*
- Attorney advertising spend **>$2.4B/yr**

**Causal caveat, stated plainly:** these severity trends predate EvenUp and are driven by tort dynamics, litigation funding and medical inflation. **No source found isolates plaintiff-side AI as a quantified driver of severity — that specific causal link is UNVERIFIED.** The defensible framing is narrower and still devastating: plaintiff-side AI collapses the *cost and cycle time* of producing a high-quality demand, which raises the **volume** of well-built demands and compresses the **response window** on each. Carriers are being asked to evaluate more, better-constructed, more page-dense packages, faster, with a shrinking adjuster bench.

### Why this is the pitch, not the efficiency story

The defense side has already begun arming. **CLARA's Claims DocIntel Pro** does *"deeper contextual analysis of legal demands and medical records"* and flags *"bad faith doctrines, time-sensitive conditions"* ([CLARA](https://claraanalytics.com/news/clara-intensifies-focus-on-actionable-claims-document-intelligence/)). **CCC's Medhub for Casualty** is built for teams *"tasked with handling complex demand packages"* with *"particular emphasis on workflows supporting the evaluation of demand packages"* and full source citation ([CCCIS](https://www.cccis.com/news-and-insights/posts/cccis-expand-third-party-auto-casualty-offering-with-evolutioniq)). **Wisedocs** frames its 2026 message as *"AI Medical Record Review: The Defensibility Standard for 2026."*

Two consequences for Notch:

1. **The winning frame is asymmetry, not efficiency.** "Save 28% of processing time" competes against Copilot, an SI, and a BPO — all of which are cheaper and already approved (Section B). "The plaintiff bar has $640M of AI capital pointed at your inbox and a vendor advertising a 69% higher chance of hitting your policy limit; your 1,400 adjusters are reading 3,000-page files by hand under a shrinking response window" competes against nothing, because doing nothing is the loss.

2. **The bad-faith clock is the urgency mechanism.** The risk is not slow processing. It is a time-sensitive demand buried in a 5,000-page package that nobody opened in time — which converts a limits claim into an extracontractual one. That is the only argument in this whole landscape that a CFO holding a 30.3% expense-ratio guidance will fund out of the *loss* budget rather than the *expense* budget.

---

## Gaps and unverified items

- **bevaya.ai returned HTTP 503** during research; hero copy and current customer claims for the rebranded Roots platform are **UNVERIFIED**. Worth re-checking before the call.
- **The Hanover's "CMX"** (named as their claims system on the investor slide) could not be resolved to a known product. Separately, an undated report says The Hanover selected **360Globalnet's 360SiteView** digital claims platform, settling a claim 27 minutes from FNOL ([InsurTech World](https://www.insurtechworld.org/post/102fkov/the-hanover-insurance-group-choses-new-digital-claims-platform)) — **date and current status UNVERIFIED.**
- **Verisk Document Reader** resolves on an en-gb path; **US availability and packaging UNVERIFIED.**
- **Kyber, Charlee.ai, Owl.co** — exact round sizes/dates not publicly disclosed in sources found.
- **Tractable** — no 2026 news of any kind found; current standing **UNVERIFIED.**
- **Zelros, Norm Ai, Greenlite, Salient, Marble, Sensible, Nomad Data** — no evidence found of a claims-document-ingestion offering sold to US P&C carriers. Treated as out of category; **not verified as absent, only as unfound.**
- **FurtherAI total funding** conflicts between press (~$30M) and Tracxn ($40.6M).
- **Causal link between plaintiff-side AI and claim severity** — asserted widely in vendor and trade content, **not established by any primary source located.** Do not present it as measured.
- **No source confirms that The Hanover is running this evaluation, or who is on it.** Section A is inference from verified account facts and market structure, not from knowledge of the RFP.