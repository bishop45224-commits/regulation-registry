---
domain: AI & Automation
version: 1.5
last_verified: 2026-12-13
next_check_due: 2026-12-20
sources: [nist.gov, ftc.gov, federalregister.gov, congress.gov]
applies_to_projects: [skaisked]
---

# AI & Automation Regulation Reference

> **Scope:** Federal and emerging state rules governing AI systems, automated decision-making, and automation tools used commercially.  
> **Weight:** Highest velocity domain in the registry. Regulations are being drafted and passed rapidly. Check frequently.  
> **Reminder:** This is a reference, not legal advice. Get qualified review before commercial launch.

---

## Federal Framework

### NIST AI Risk Management Framework (AI RMF 1.0)
**Source:** nist.gov  
**Status:** Voluntary framework, but increasingly referenced in enforcement and contracts  
🟡 **Draft successor (2026-12-09):** NIST's initial public draft of "Super Intelligence Risk Management Framework (SI RMF) 2.0" (SP 2400-101), comments due Feb 8, 2027; 1.0 still governs until final. See standards_frameworks.md.  
Provides structure for identifying, assessing, and managing AI risks across four functions: Govern, Map, Measure, Manage. Not legally binding but establishes the standard of care that regulators and courts are beginning to reference.

**Practical impact:** Building against NIST AI RMF reduces risk exposure even where not required.

### FTC Guidance on AI
**Source:** ftc.gov  
The FTC has issued multiple guidance documents asserting authority over AI under Section 5 (unfair/deceptive practices). Key positions:
- AI systems that discriminate or produce biased outputs against protected classes may constitute unfair practices
- Marketing claims about AI capabilities must be truthful and substantiated
- AI used in consumer credit, employment, or housing decisions faces heightened scrutiny
- "Loot box" style monetization in AI products is under review

**Status:** Guidance only — but FTC has brought enforcement actions. Treat as binding in practice.

### Federal Executive Orders on AI — 🔴 Major Reversal
The Oct 2023 Biden AI EO was **rescinded in January 2025** (EO 14179, "Removing Barriers to American Leadership in AI"). Federal posture is now deregulatory.

**🔴 December 11, 2025 EO — "Ensuring a National Policy Framework for Artificial Intelligence":** Directs a whole-of-government effort to **preempt state AI laws**:
- DOJ **AI Litigation Task Force** created to challenge state AI laws in court
- FTC directed to issue a policy statement on when state laws requiring alterations to truthful AI model outputs are preempted by the FTC Act
- Commerce directed to evaluate conditioning federal (e.g., broadband) funding on states not enacting "onerous" AI laws

**🟡 FTC proposed policy statement — "Suppression of Accuracy in Artificial Intelligence Systems" (July 2026):** Published for comment July 7, 2026 (docket FTC-2026-0859; comments closed July 31). Theory: undisclosed ideological steering of AI outputs can be a deceptive omission under Section 5, and state laws that push companies toward such alteration (Colorado's revised AI act named) may be **impliedly preempted**. **Still proposed, not final, as of 2026-12-13** (docket FTC-2026-0859 confirmed in the July 7 Federal Register notice; no final version on ftc.gov); the implied-preemption theory is untested in court and drew substantial pushback in comments.

**Practical status:** An EO cannot itself overturn state law — state AI laws **remain enforceable** unless Congress or the courts act. No DOJ AI Litigation Task Force suit against a state had been found as of 2026-12-13; the xAI v. Colorado case remains stayed with no ruling, and no AI preemption language was found in the December stopgap funding bill (NDAA text not fully checked). 🟡 However, DOJ **intervened on April 24, 2026 in xAI's lawsuit against Colorado's algorithmic-discrimination law** (Equal Protection argument; justice.gov release, which doesn't name the Task Force) — the first federal court move against a state AI law. Continue complying with applicable state laws, but expect litigation and possible federal preemption legislation. Highest-volatility item in this registry.

### Algorithmic Accountability
No federal law yet, but multiple bills introduced. The Algorithmic Accountability Act (various versions) would require impact assessments for automated decision systems. Not passed as of this writing but has significant momentum.

---

## Sector-Specific AI Rules

### Financial Services / Insurance (AI in Underwriting and Pricing)
**Sources:** CFPB, FTC, state insurance regulators  
Using AI/ML in insurance underwriting, pricing, or claims is under active scrutiny:
- AI-based underwriting must comply with Fair Credit Reporting Act (FCRA) if using consumer report data
- AI decisions affecting consumers may trigger Equal Credit Opportunity Act (ECOA) adverse action notice requirements
- NAIC has issued model bulletin on use of AI by insurers — states are adopting versions of this
- Proxy discrimination (using neutral variables that correlate with protected class) is an enforcement risk even without discriminatory intent

### Employment AI
**Sources:** EEOC, DOL  
AI used in hiring, promotion, or workforce management:
- 🟡 EEOC's AI technical assistance documents (Title VII 2023, ADA 2022) were **removed from eeoc.gov in January 2025**. The underlying statutory obligations are unchanged — disparate impact from AI tools can still violate Title VII/ADA, and private plaintiffs and states can still sue.
- NYC Local Law 144: Requires bias audits for automated employment decision tools (model for other jurisdictions)
- Illinois AI Video Interview Act: Requires notice and consent for AI analysis of video interviews
- 🔴 Illinois HB 3773 (amends IL Human Rights Act): **effective January 1, 2026** — prohibits AI use with discriminatory effect in employment decisions and requires notice to employees/applicants when AI is used. IDHR's proposed implementing rules were **withdrawn June 26, 2026**; no new date (secondary sources, checked 2026-12-03).

---

## State AI Laws — Active

### Colorado — 🔴 REPLACED (May 2026)
🟡 **Checked 2026-12-13:** no ruling in xAI v. Colorado (enforcement paused by stipulated order until 14 days after a ruling on xAI's injunction motion; secondary sources); AG adopted ADMT rules Nov 19, 2026 (coag.gov). Original SB 24-205 (high-risk AI, duty of care, impact assessments) **never took effect**. Timeline: delayed from Feb 1, 2026 to June 30, 2026 (SB 25B-004, Aug 2025), then **replaced by SB 26-189 (signed May 14, 2026)** — significantly scaled back. The new framework drops the algorithmic-discrimination duty of care, deployer risk-management programs, and impact assessments, in favor of **disclosure/transparency requirements for automated decision-making technologies (ADMT)**. **Effective January 1, 2027.** Re-verify obligations against SB 26-189, not SB 24-205.

### Texas — 🔴 TRAIGA (effective January 1, 2026)
Texas Responsible AI Governance Act (signed June 2025). Applies to anyone developing/deploying AI in Texas or offering products used by Texas residents. **Intent-based liability** (not risk-tiered): prohibits AI intentionally designed to manipulate behavior, unlawfully discriminate (disparate impact alone is insufficient), infringe constitutional rights, or produce unlawful explicit content. **Safe harbor** for substantial compliance with NIST AI RMF. AG exclusive enforcement (no private right of action); penalties $10K–$200K per violation plus daily penalties; 60-day cure period. Includes regulatory sandbox.

### California
- **🔴 SB 53 — Transparency in Frontier AI Act (effective January 1, 2026):** First state frontier-model safety law. Applies to developers of models trained with >10^26 FLOPs; extra obligations for developers with >$500M revenue. Requires published safety frameworks, transparency reports, and incident reporting.
- **🔴 CPPA ADMT regulations finalized (Sept 2025), effective January 1, 2026:** notice, opt-out, and access rights for ADMT used in significant decisions; full ADMT compliance by April 1, 2027 (see privacy_data.md).
- SB 243 (companion chatbots, ch. 677 Stats. 2025): disclosure and minor-protection requirements for bots that meet social needs and sustain a relationship. **Exclusion confirmed 2026-12-13 (Bus. & Prof. Code 22601(b)(2), text read on LegiScan; leginfo unreachable):** not a companion chatbot if "used only for customer service, a business' operational purposes, productivity and analysis related to source information, internal research, or technical assistance." Note "only": a task assistant is outside the law only while it stays limited to those uses.

### Illinois
- BIPA (biometric data) intersects heavily with AI. Any AI system analyzing faces, voices, or other biometrics triggers BIPA requirements.
- HB 3773 (AI in employment decisions) effective January 1, 2026 — see Employment AI section.
- **🔴 Artificial Intelligence Safety Measures Act (SB 315) — signed July 6, 2026, effective January 1, 2027:** Frontier-model safety law, currently the nation's most stringent. Applies to "large frontier developers" (≥$500M annual revenue). Requires published safety plans addressing "catastrophic risk" (defined to include AI materially contributing to death/serious injury of 50+ people or expert-level assistance creating CBRN weapons), **first-in-nation annual independent third-party audits**, critical-safety-incident reporting to the state within 72 hours (24 hours if imminent risk of death/serious injury), and whistleblower protections. Fines up to $3M per violation. Compare CA SB 53 (transparency-only, no audit mandate). Note: prime target for the federal preemption fight — watch DOJ AI Litigation Task Force response.

### New York — 🔴 RAISE Act (effective January 1, 2027)
Responsible AI Safety and Education Act, signed December 19, 2025 and **amended by chapter amendment signed March 27, 2026** (the operative version). Frontier-model law converging with California's SB 53: large frontier developers must publish a "frontier AI framework" (same term as CA), file a disclosure statement with the regulator, and pay an assessment before developing/deploying a frontier model in New York. Oversight by a new office within the **Department of Financial Services** (rulemaking authority); NY AG has exclusive enforcement. Expect a federal preemption challenge.

### Utah — AI Policy Act (as amended 2025)
Original 2024 act required disclosure that a consumer is interacting with generative AI. **As amended (SB 226/SB 332, 2025):** disclosure on clear request applies to regulated-occupation and consumer-transaction contexts; *prominent upfront* disclosure required only for "high-risk" generative AI interactions (sensitive data + advice for significant decisions). Safe harbor for regulatory mitigation. The Policy Act chapter carries a **July 1, 2027 repeal date** (repeal set by Utah Code 63I-2-213(2), version effective May 7, 2025, read on le.utah.gov 2026-12-03; Chapter 72 sections carry May 6, 2026 versions, so the 2026 session amended them. **Checked 2026-12-13:** the current 63I-2-213 still reads "repealed July 1, 2027"; 2026 HB 320 amended Chapter 72 without touching it, and HB 438 (which would have added a 2029 line) shows no enrolled version (le.utah.gov). Disclosure provisions codified separately in 13-77 may survive). Additional 2026 Utah laws: Digital Content Provenance Standards Act (in force Jan 1, 2027).

### Other 2026-session state AI laws (🟡 verify before relying)
- **California (2026 session):** two dozen+ privacy/AI bills signed, incl. **AB 1883** (bars workplace AI tools inferring employees' emotional states or collecting neural data — effective Jan 1, 2027)
- **Washington E2SHB 1170 (ch. 167, Laws of 2026), effective Feb 1, 2027:** generative AI systems with >1 million monthly users publicly available in WA must embed provenance data in AI-made or altered images, video and audio; AG enforcement (session law read 2026-12-03). Not text.

### Companion-chatbot laws that can reach a general assistant — 🔴 NEW TO REGISTRY (effective January 1, 2027)
- **New York S9051-B (GBL Art. 48, ch. 368 of 2026), signed Oct 28, 2026, effective Jan 1, 2027:** a "covered AI companion" is any generative AI with a natural-language interface giving ongoing, adaptive responses — broad enough to reach an assistant inside a productivity app. Exemptions (customer service only; "efficiency improvements or research or technical assistance" only) count only if the bot **cannot respond on topics outside that purpose**. Bans "unsafe AI companion features" for minors (acting human or emotional, flattery, unprompted emotional questions, using health or personal information from a prior session or more than 12 hours earlier, encouraging secrecy) unless reasonable age assurance (more than one method, one without government ID, not self-declaration, data deleted promptly) shows the user is an adult. AG enforcement, up to $25,000 per violation. Practical reading: keep those features off by default, or add age assurance before turning them on. (Bill text read on nysenate.gov 2026-12-03.) 🟡 **Date likely moving (checked 2026-12-13):** the bill text still says Jan 1, 2027, but the Senate sponsor's Oct 30, 2026 release says the signed version moves the effective date to **June 1, 2027** through a chapter amendment (approval memo 6); no chapter-amendment bill yet. Plan for Jan 1 until the amendment passes.
- **Washington ESHB 2225 (ch. 168, Laws of 2026), effective Jan 1, 2027:** companion chatbots must say they are not human, protect minors and have a suicide-response protocol; private suits via the Consumer Protection Act. Excludes business operational, productivity or customer-service bots **only if** they don't keep a relationship going across sessions and don't produce outputs "likely to elicit emotional responses." (Session law read 2026-12-03.)
- **🔴 Colorado HB 26-1263 (Conversational AI Service Operator Requirements, ch. 208, signed May 29, 2026), duties from January 1, 2027 — NEW TO REGISTRY 2026-12-13:** covers any operator of a publicly available AI service that "primarily simulates human conversation": age estimation, AI disclosure, protections for minors, a self-harm protocol, and an annual report to the Colorado AG from July 1, 2027. Whether a task-focused assistant is excluded is **not yet confirmed** (enacted text not read; bill page and fiscal note read on leg.colorado.gov). The Colorado AG adopted combined ADMT and chatbot rules Nov 19, 2026; final 20 days after publication (coag.gov).
- **California SB 243** (above) and **SB 1119** (ch. 190 Stats. 2026; child-safety duties for companion chatbots from **July 1, 2027**; keeps SB 243's definition and adds exclusions for educational and workplace-only operators); **Oregon SB 1546** (Or. Laws 2026 ch. 85, effective Jan 1, 2027; excludes software for customer service, "business operations, productivity, information analysis, internal research or technical assistance"; $1,000 per violation private suits — law read on oregonlegislature.gov 2026-12-13); **Connecticut SB 5** companion parts Jan 1, 2027 (narrow task-specific tools excluded). Source: policy-changes watch baseline, 2026-11-30 (secondary sources). Other enacted chatbot laws listed by secondary sources and **not yet checked**: GA SB 540, IA SF 2417, ID S1297 (reportedly July 1, 2027), HI SB 3001, ME LD 1727, NE LB 525, NH HB 143, RI SB 2195, UT HB 452.
- **🟡 Ohio HB 524 (pending):** would bar developing or deploying an AI model or app that encourages self-harm or harm to others; AG enforcement, up to $50,000 per violation. 6th committee hearing Dec 8, 2026 (ohiohouse.gov); one secondary source reports an 8-0 committee vote and a possible floor vote in the session's last week. Dies if not passed before the 136th General Assembly ends in December.

### Texas, Virginia, Connecticut, Montana
Privacy laws include provisions on profiling and automated decisions — opt-out rights required.

---

## Automation-Specific Considerations

### Web Scraping
- No federal law explicitly governs web scraping
- Computer Fraud and Abuse Act (CFAA) may apply if scraping violates terms of service
- *hiQ v. LinkedIn* established some protections for scraping public data, but landscape is unsettled
- If scraping produces personal data, state privacy laws apply to that data

### Automated Messaging / Communications
- Telephone Consumer Protection Act (TCPA): Strict rules on automated calls and texts. Requires prior express written consent for marketing. Significant litigation risk.
- CAN-SPAM: Applies to commercial email. Opt-out mechanisms required.
- 🔴 **CORRECTION — one-to-one consent rule is DEAD:** The Eleventh Circuit vacated the FCC's one-to-one consent rule (*Insurance Marketing Coalition v. FCC*, Jan 24, 2025) and the FCC formally repealed the language. Lead-gen consent standard reverts to pre-2023 status quo: prior express written consent, no one-to-one constraint.
- 🟡 **Consent revocation rules:** Most of the FCC's 2024 revocation order took effect April 11, 2025 (honor reasonable opt-out methods, 10-business-day processing window, expanded opt-out keywords). **Changed (checked 2026-12-03):** the "revoke-all" provision was **replaced** by FCC 26-67 (91 FR 67214, Oct 26, 2026), **effective November 25, 2026**: an opt-out from informational calls/texts can be limited to that category, while an opt-out from marketing still covers all of that caller's marketing. A further proposal (91 FR 67239) asks about restoring revoke-all and cutting the honor window to 7 business days; reply comments due **December 28, 2026**. (Read on govinfo.gov, the official GPO copy.)

### Bot Disclosure
California B.O.T. Disclosure Act: Bots communicating with Californians in commerce must disclose they are not human. Several other states have similar or pending laws.

---

## Emerging / Watch Areas

- **🔴 Federal preemption fight** — the Dec 2025 EO, DOJ AI Litigation Task Force, and pending FTC preemption policy statement are the dominant storyline. Congress may attach AI preemption to must-pass legislation. State compliance obligations could shift quickly.
- **Federal AI legislation** — multiple bills active in Congress; preemption-focused proposals now most likely vehicle.
- **🔴 EU AI Act + Digital Omnibus (updated):** Article 50 transparency obligations (tell people they're dealing with AI; label deepfakes) **in force since August 2, 2026** — NOT delayed. The **Digital Omnibus on AI** (Council final approval June 29, 2026) postponed the high-risk obligations: Annex III standalone systems to **December 2, 2027**, Annex I embedded/regulated-product AI to **August 2, 2028**. Art. 50(2) machine-readable marking of AI-generated content for systems already on the market before Aug 2, 2026 **now applies (since December 2, 2026)** — the Omnibus is Regulation (EU) 2026/1744, OJ July 24, 2026, in force July 27, 2026 (checked 2026-12-03 via secondary sources; EUR-Lex not read). Commission Art. 50 guidelines adopted July 20, 2026. Applies to anyone offering AI-enabled products in the EU.
- **Liability for AI outputs** — courts and legislatures actively working on questions of who bears liability for harmful AI-generated content or decisions.
- **AI in insurance** — NAIC model bulletin now adopted by 28 states + DC + Puerto Rico per NAIC's map dated Dec 3, 2026 (unchanged since Nov 13) (see insurance_tech.md).
- **State session wave** — more state AI bills passing despite federal pressure; re-check state list monthly.

---

## Key Obligations Checklist (General)

- [ ] Disclose to users when they are interacting with an AI system
- [ ] Substantiate any capability claims made about AI features
- [ ] Test AI outputs for disparate impact on protected classes before deployment
- [ ] Document the data used to train or inform AI systems
- [ ] Provide human review option for consequential automated decisions
- [ ] TCPA compliance for any automated outreach (calls, texts, emails)
- [ ] Bot disclosure for any automated conversational interfaces

---

*Last verified 2026-12-13 against: nist.gov, ftc.gov, govinfo.gov, justice.gov, nysenate.gov, lawfilesext.leg.wa.gov, le.utah.gov, leg.colorado.gov, coag.gov, oregonlegislature.gov, ohiohouse.gov; SB 243 text via LegiScan (leginfo unreachable); xAI v. Colorado docket via secondary sources.*  
*Earlier: nist.gov, ftc.gov, govinfo.gov (official FR copy), justice.gov, nysenate.gov, lawfilesext.leg.wa.gov, le.utah.gov (2026-12-03); EU and IDHR items via secondary sources; federalregister.gov search refused automated fetch. Companion-chatbot items partly from the policy-changes watch baseline (2026-11-30).*  
*Next scheduled check: 2026-12-20*
