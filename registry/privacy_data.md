---
domain: Privacy & Data
version: 1.4
last_verified: 2026-12-13
next_check_due: 2026-12-20
sources: [ftc.gov, consumerfinance.gov, federalregister.gov]
applies_to_projects: [skaisked]
---

# Privacy & Data Regulation Reference

> **Scope:** Federal privacy and data protection rules plus state laws with broad applicability.  
> **Weight:** High velocity domain. Regulations are actively expanding at both federal and state levels.  
> **Reminder:** This is a reference, not legal advice. Get qualified review before commercial launch.

---

## Federal Framework

### FTC Act — Section 5 (Unfair or Deceptive Practices)
The FTC's primary enforcement tool for privacy. No federal omnibus privacy law exists yet, but the FTC treats deceptive privacy practices as unfair trade practices. Key obligations:
- Privacy policies must accurately describe actual data practices
- Material changes to privacy policies require user notice
- Data collection must be consistent with stated purposes
- "Privacy by default" is increasingly the enforcement standard

**Status:** Active enforcement. FTC has significantly increased enforcement actions in recent years.

**🟡 Subscriptions and cancelling (checked 2026-12-13):** On Dec 10, 2026 the FTC and five states settled with Rocket Money for $27.5M over inflated savings claims, sign-ups that led into paid plans, and a cancel flow of up to 15 screens. The order requires cancelling to be at least as easy as signing up and clear consent before any charge (ftc.gov release). The federal Restore Online Shoppers' Confidence Act (ROSCA) is the law behind such cases. **Applies if** SkaiSked or any product sells a paid plan or free trial: make cancel as easy as sign-up, and get clear consent before charging.

### Gramm-Leach-Bliley Act (GLBA)
Applies to financial institutions. Requires notice of information sharing practices and opt-out rights for non-affiliated third-party sharing (Privacy Rule / Regulation P). Safeguards Rule requires a formal written information security program.

**🔴 Breach reporting amendment (effective May 2024):** Non-banking financial institutions must notify the FTC as soon as possible and no later than **30 days** after discovering a security breach involving unencrypted customer information of **500+ consumers**. This obligation is live and enforced.

**🟡 June 2025:** FTC issued updated Safeguards Rule FAQ guidance clarifying application of the rule (including for auto dealers) — useful compliance reference.

**🟡 Related — SEC Regulation S-P amendments:** For SEC-regulated entities (broker-dealers, RIAs, funds), amended Reg S-P requires incident response programs and 30-day customer breach notification. Compliance dates: December 2025 (larger entities), **June 2026 (smaller entities — now in effect)**.

**Applies if:** Business qualifies as a financial institution (insurance agencies generally qualify).

### HIPAA
Applies to covered entities and business associates handling protected health information (PHI). Requires administrative, physical, and technical safeguards.

**Applies if:** Collecting or processing any health-related data.

### FTC Health Breach Notification Rule (amended 2024) — 🟡 NEW TO REGISTRY
Covers vendors of personal health records **outside HIPAA** — explicitly including health and wellness apps whose records can draw information from multiple sources. An **unauthorized disclosure** (not just a hack) counts as a breach; notice to affected individuals, the FTC, and sometimes media required. A note-taking or scheduling app holding user-typed health notes is generally not a covered PHR, but connecting to fitness/health APIs or devices can bring an app into scope.

**Applies if:** App draws health data from multiple sources (e.g., fitness-tracker or health-app integrations).

### Children's Online Privacy Protection Act (COPPA)
Applies to online services directed to children under 13. Requires verifiable parental consent before collecting personal data.

**🔴 2025 COPPA Rule amendments — compliance deadline April 22, 2026 (PASSED — now fully enforceable):** Final amendments published April 2025 (effective June 23, 2025) expanded operator obligations: data retention limits (cannot retain children's data longer than needed for documented collection purposes; indefinite retention prohibited), enhanced direct-notice content requirements, separate verifiable parental consent for third-party disclosures/targeted advertising, and expanded definitions (biometric identifiers; mobile numbers as online contact info for text-based consent). FTC leadership has flagged COPPA enforcement as a priority.

**Applies if:** Any product that could be used by or directed at minors.

### FTC Safeguards Rule (Updated 2023)
Expanded scope requiring non-banking financial institutions (including insurance) to implement formal cybersecurity programs. Requirements include: designated security officer, risk assessments, encryption, multi-factor authentication, and incident response plans. Breach reporting to FTC required since May 2024 (see GLBA section above).

**Status:** In effect. Compliance required. FTC FAQ guidance issued June 2025.

---

## State Laws — High Priority

### California — CCPA/CPRA
**Enforced by:** California Privacy Protection Agency (CPPA)  
**Effective:** CCPA 2020, CPRA amendments 2023  
Applies to businesses meeting revenue/data volume thresholds. Grants consumers rights to know, delete, correct, opt-out of sale, and limit sensitive data use. Private right of action for data breaches.

**Threshold:** Applies if: >$25M annual revenue, OR processes data of 100K+ consumers/households, OR derives 50%+ revenue from selling data.

**🔴 CPPA regulations on ADMT, risk assessments, and cybersecurity audits — effective January 1, 2026:** Finalized September 2025. Businesses using automated decision-making technology (ADMT) for "significant decisions" (finances, housing, education, employment, healthcare) must provide pre-use notice, opt-out, and access rights — full ADMT compliance required by **April 1, 2027**. Risk assessment obligations began **January 1, 2026** (initial assessments for existing processing due December 31, 2027; first CPPA submissions April 1, 2028). Cybersecurity audit certifications phase in April 2028–2030 by revenue tier.

### Virginia — VCDPA
**Enforced by:** AG's office  
**Effective:** 2023  
Similar to CCPA. Applies to businesses processing data of 100K+ consumers annually or 25K+ consumers where 50%+ revenue from data sales. No private right of action.

### Colorado, Connecticut, Texas, Oregon, Montana, Nebraska, New Hampshire, New Jersey, Delaware, Indiana, Iowa, Kentucky, Maryland, Minnesota, Rhode Island, Tennessee
All have enacted comprehensive consumer privacy laws in the 2023–2025 wave. Most follow the Virginia model with variations on thresholds and enforcement. **~20 state comprehensive privacy laws are now in effect as of 2026.**

**Recent effective dates:**
- **Tennessee (TIPA):** effective July 1, 2025
- **Minnesota (MCDPA):** effective July 31, 2025 — unique consumer right to question profiling results in significant decisions
- **Maryland (MODPA):** effective October 1, 2025 — 🔴 strictest data-minimization requirements of any state law (collection limited to what is reasonably necessary; sensitive data sale broadly prohibited)
- **🔴 Indiana (ICDPA), Kentucky (KCDPA), Rhode Island (RIDTPPA): all effective January 1, 2026.** Indiana and Kentucky track the Virginia model (penalties up to $7,500/violation, 30-day cure). Rhode Island has notably **low applicability thresholds** (35K consumers, or 10K if >20% revenue from data sales), penalties up to $10,000/violation, and **no cure period**.

**🟡 Next wave (passed 2026, not yet effective — verify enacted texts):**
- **Louisiana** (Data Privacy Act, SB 386) and **Oklahoma** (SB 546): effective **January 1, 2027**. Thresholds: LA >$25M revenue, 75,000 consumers or 50% revenue from data sales (must honor browser opt-out signals); OK 100,000 consumers (or 25,000 + >50% revenue from sales).
- **🔴 Delaware HB 380** (amends DPDPA), **January 1, 2027**: threshold drops to **10,000 consumers** (lowest in the US), or 5,000 + >20% revenue from data sales; sensitive data widened. A modest user base could reach it.
- **Connecticut:** 2025 amendments (threshold 35,000; profiling assessments) in effect July 1, 2026; ban on selling precise geolocation Oct 1, 2026; data-broker registration Jan 1, 2027.
- **Alabama** (HB 351): May 1, 2027 — above 25,000 AL consumers; businesses under 500 employees exempt unless they sell data · **Vermont**: January 1, 2028
- (Next-wave details from the policy-changes watch baseline, 2026-11-30, law-firm and tracker sources.)

**Pattern across these states:** Controller/processor framework, consumer rights (access/delete/correct/portability/opt-out of profiling), data protection assessments for high-risk processing, no private right of action (except Delaware for some provisions).

### Ohio — 🟡 NEW TO REGISTRY (no comprehensive privacy law)
Ohio has **not** passed a CCPA-style law. The current bill appears to be **HB 801, the "Ohio Privacy Act"** (136th General Assembly; announced by Rep. Russo March 27, 2026; matching the announcement to HB 801 is inferred) — first hearing Nov 17, 2026 in House Technology and Innovation, nothing since; not passed as of 2026-12-13 (ohiohouse.gov) and will die if not passed this month. Ohio SB 167 and SB 175 (app-store and app age verification): last hearings April and June 2026, no votes. Earlier versions were called the "Ohio Personal Privacy Act" (HB 376, 134th GA; HB 345, 135th GA). What Ohio does have:
- **Breach notification (ORC 1349.19):** "personal information" = name joined to SSN, driver's license/state ID number, or account/card number with access code; notice within **45 days**.
- **Ohio Data Protection Act (ORC 1354):** voluntary **safe harbor** — a written security program conforming to a recognized framework (e.g., NIST CSF) is an affirmative defense to data-breach tort claims. Cheap insurance for any Ohio-based operation holding personal data on a server.

### App-store age-signal laws — 🔴 NEW TO REGISTRY (apply to app developers directly, no size threshold)
- **🔴 Texas App Store Accountability Act (SB 2420, Bus. & Com. Code ch. 121) — in force since January 1, 2026.** District-court block paused by the Fifth Circuit June 4, 2026; Supreme Court left the pause in place July 6, 2026; no Fifth Circuit merits decision found as of 2026-12-13 (argued Aug 4, 2026 per secondary sources). Developers must: give the app (and each in-app purchase) an age rating and send it to each store; tell stores before significant changes to terms or privacy policy; use store data to verify each user's age category and, for minors, parental consent; use that data only for age/safety compliance, then delete it; not enforce terms against a minor who agreed without consent. Safe harbor for good-faith reliance on store data. Enforced as a deceptive trade practice. (Bill text read on capitol.texas.gov.)
- **🔴 California Digital Age Assurance Act (AB 1043, ch. 675 Stats. 2025, plus AB 1856) — January 1, 2027.** At download/launch the developer must request the age-range signal from the OS or app store, treat it as the primary sign of age, and is then treated as **knowing** the user's age range — which can pull in COPPA (under 13) and CCPA consent rules (under 16). Use the signal only for compliance, minimum necessary, no sharing. Apps updated after Jan 1, 2026 and downloaded before Jan 1, 2027 must request a signal by July 1, 2027. "Application" is defined broadly — **desktop builds may be covered**. AG enforcement, $2,500 (negligent) / $7,500 (intentional) per affected child. (Secondary bill-text site and law-firm FAQ; confirm on leginfo.) **Checked 2026-12-13:** AB 1856 is ch. 184 Stats. 2026. "Operating system provider" covers a computer as well as a phone (Assembly Privacy Committee analysis, read), so **Windows builds are in scope**. Per a secondary source, the final AB 1856 excludes OS or apps distributed under licences that let people copy, redistribute and modify them, so **most Linux distributions are not OS providers** and may offer no signal; the law doesn't say what the developer does then. AB 1856 also removed browsers and websites. leginfo still unreachable.
- **🔴 Alabama App Store Accountability Act (HB 161, Act 2026-59) — January 1, 2027:** developers must use store age data, notify the store of material changes, get renewed parental consent for minors. 🟡 Per secondary sources (2026-12-13): the industry suit (CCIA v. Marshall) was stayed Nov 20 at the parties' request, and the AG says no enforcement until the rules take effect (about July 2027; rule comments due Jan 8, 2027).
- **🟡 Utah SB 142 (as amended by HB 498, now Title 13 ch. 76)** developer duties and private right of action (**$1,000 per violation**) start **May 6, 2027**; developers request age data at download, at first launch of a pre-installed app, or after a significant change; good-faith safe harbor (enrolled HB 498 read on le.utah.gov 2026-12-13). **Louisiana HB 977 (Act 185 of 2026)** repeals and replaces HB 570 (Act 481 of 2025); app-store provisions **July 1, 2027** (enrolled text read on legis.la.gov 2026-12-13). **Colorado SB 26-051** (age signal at first launch) January 1, 2028; **Illinois HB 5511** device age signals January 1, 2028.
- **🔴 California AB 2561 — January 1, 2027:** an OS or app may not undo a user's privacy setting without consent; not tied to CCPA size thresholds.
- (AL, UT, LA, CO, IL and AB 2561 items from the policy-changes watch baseline, 2026-11-30, secondary sources.)

### Consumer health data laws — 🟡 NEW TO REGISTRY
- **Washington My Health My Data Act (RCW 19.373) — in force (most businesses March 31, 2024; small businesses June 30, 2024).** "Consumer health data" is any personal information reasonably linkable to a person that identifies past, present or future physical or mental health — including "seeking health care services" and health facts **inferred** from other data (including by machine learning). The AG's FAQ says the test is the data, not whether the app is a health app, so a medical appointment typed into a general app plausibly fits. No small-business exemption (only a later start date). Duties: separate consent to collect and to share (unless necessary for the requested service); a separate consumer health data privacy policy linked from the homepage; access and deletion rights (including backups). **Private right of action** through the Consumer Protection Act. Open question for counsel: whether data that stays on the device, or is synced encrypted so the developer can't read it, is "collected" by the developer. (RCW text, bill report and atg.wa.gov FAQ read 2026-12-03.)
- **Nevada SB 370** (March 31, 2024; no private right of action) and **Connecticut** health-data provisions (July 1, 2023; opt-in before sale) — similar. **New York** S929 vetoed Dec 2025; revised S9269 introduced 2026, not enacted as far as found. Maryland MODPA and Virginia's 2024 reproductive-health change also restrict health data (unverified). (Law-firm sources.)

### State breach-notification laws (beyond Ohio) — 🟡 NEW TO REGISTRY
All 50 states have one; they apply by where the affected **residents** live, not where the business is. Usual trigger: unauthorized acquisition of **unencrypted** personal information (24 states include medical information). Consumer deadlines: **30 days** — CA, CO, FL, NY, WA; 45 days — AL, AZ, IN, NM, OH, OR, RI, TN, VT, WI; 60 days — CT, DE, LA, SD, TX; the rest "without unreasonable delay." 36 states also require a report to the AG or another agency (often above 500 or 1,000 residents). Encryption is a near-universal safe harbor **unless the key was also taken** — so end-to-end encryption of synced data is the main control. (privacyrights.org 2026 survey and foley.com 2026, secondary; per-state chart not read.)

### Encryption export rules (EAR) — 🟢 NEW TO REGISTRY
Shipping an app with encryption to other countries (e.g., via Google Play) is an export. A consumer app using standard AES and TLS that meets the mass-market note is self-classified **5D992.c** — no classification request to BIS and no license except to embargoed or sanctioned destinations (15 CFR Part 746; use Play Console country exclusions). The annual self-classification report (740.17(e)(3), due **February 1**) now covers only mass-market components and certain hardware-derived software, so an ordinary end-user app most likely needs **no report** (confirm with counsel). Publicly available source code using only standard cryptography needs no BIS notice (742.15(b)). No change to 740.17 since April 19, 2024 or 742.15 since April 4, 2024. (15 CFR 740.17 and 742.15 read on ecfr.gov 2026-12-03; report-scope reading from a law-firm source.)

### Illinois — BIPA (Biometric Information Privacy Act)
**Enforced by:** Private right of action (significant litigation risk)  
Applies to any collection or use of biometric identifiers (fingerprints, facial recognition, voiceprints). Requires written notice and consent before collection. Statutory damages: $1,000–$5,000 per violation.

**Risk level:** Extremely high if any biometric data is involved. BIPA litigation is one of the most active privacy enforcement areas in the US.

---

## Emerging / Watch Areas

### Federal Comprehensive Privacy Law
🟡 APRA is dead. The current vehicle is the **SECURE Data Act** (H.R. 8413, House Energy & Commerce, introduced April 21, 2026 — confirmed on govinfo.gov 2026-12-13) — would establish a single federal privacy law and **preempt the state patchwork**. Status 2026-12-03: referred to Energy & Commerce and Judiciary, hearing June 3, 2026, no markup or vote (LegiScan, secondary; no new action found 2026-12-13). Also introduced: **S. 4211**, Consumer Data Privacy and Security Act of 2026 (Sen. Moran, March 25, 2026; Senate Commerce, no action). **No sign of passage**; preemption scope is the key fight. Watch closely — passage would restructure this entire file.

### AI-Specific Privacy Rules
FTC has signaled that automated decision-making using personal data will face heightened scrutiny. Several states are moving on AI-specific rules that overlap with privacy (profiling, discrimination in automated decisions). California's CPPA ADMT regulations (effective Jan 1, 2026 — see CCPA section) are the most concrete. 🟡 Note: the December 2025 federal executive order pushing preemption of state AI laws (see ai_automation.md) creates uncertainty for state ADMT/profiling rules, but state laws remain enforceable unless a court or Congress says otherwise.

### Data Broker Regulation
Several states have passed laws requiring data brokers to register and/or allow consumers to opt out. Vermont, California, Oregon, and Texas have active regimes.

---

## Key Obligations Checklist (General)

- [ ] Privacy policy that accurately reflects all data practices
- [ ] Mechanism for consumer data rights requests (access, delete, correct)
- [ ] Data minimization — only collect what you need
- [ ] Vendor/processor agreements for any third party handling data
- [ ] Incident response plan and breach notification procedures
- [ ] Security safeguards appropriate to data sensitivity
- [ ] Special handling for sensitive categories (health, financial, biometric, children's data)

---

*Last verified 2026-12-13 against: ftc.gov, govinfo.gov, ca5.uscourts.gov, supremecourt.gov, apcp.assembly.ca.gov, legis.delaware.gov, ohiohouse.gov, ohiosenate.gov, le.utah.gov, legis.la.gov; leginfo.legislature.ca.gov and legislature.ohio.gov unreachable.*  
*Earlier: ecfr.gov, ftc.gov, govinfo.gov, capitol.texas.gov, lawfilesext.leg.wa.gov, atg.wa.gov (2026-12-03); federal bills via LegiScan (secondary) and Ohio bill via legislature.ohio.gov; next-wave and app-store items partly from the policy-changes watch baseline (2026-11-30, secondary sources) — verify enacted texts. congress.gov not reached.*  
*Next scheduled check: 2026-12-20*
