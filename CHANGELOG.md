# Registry change log

Each weekly check adds an entry: what changed (🟢 informational · 🟡 advisory · 🔴 material), and which sources could not be reached. Severity uses the README's definitions; 🔴 here also means "due within about 60 days and may apply to an active project."

---

## 2026-12-14 — tidy after merging the 2026-12-13 check (no sources re-checked)

Read every file on main in full after PR #2 merged. All 7 registry files, both project-form files and both source lists are present, parse, and carry the same dates (verified 2026-12-13, next check 2026-12-20). Colorado HB 26-1263, the NY S9051-B date note and Ohio HB 524 landed intact, every "see ….md" points to a file that exists, and every official site the files cite is on the whitelist. No contradictions in substance. Wording fixes only:
- README: noted whitelist v1.2 (44 domains); workflow now says "project form" instead of the old `reg_manifest.json` name.
- `manifest_schema.json`: copy instruction now points to `manifests/projects/<project>.json`, matching the README.
- insurance_tech: main NAIC bulletin paragraph now cites the Dec 3 map, like its watch list and the other files.
- standards_frameworks: the Dec 13 CSF note moved from the AI RMF section into the CSF section.
- employment_tech: contractor-rule date no longer marked approximate (confirmed Jan 22, 2027).
- financial_services: GENIUS Act heading date updated; privacy_data: footer no longer calls legislature.ohio.gov a secondary source.
- `scripts/reg_update.py`: usage line for state activation and the `--project` help text corrected.

---

## 2026-12-13 — weekly check (since 2026-12-03)

### 🔴 Material
- ai_automation: **Colorado HB 26-1263** (conversational AI operators, ch. 208 of 2026) added. Duties from **2027-01-01**: age estimation, AI disclosure, minor protections, self-harm protocol, annual AG report from 2027-07-01. It covers services that "primarily simulate human conversation"; whether a task-focused assistant like SkaiSked's is excluded is **not yet confirmed** (enacted text not read). Enacted in May; missed by earlier checks.
- Still open from 2026-12-03 and still due on time: WA ESHB 2225 (2027-01-01), app-store age laws (TX in force, CA and AL 2027-01-01), Google Play deadlines (2027-01-27), Delaware HB 380 (2027-01-01, confirmed on legis.delaware.gov).

### 🟡 Advisory
- ai_automation: **NY S9051-B** — the sponsor's Oct 30 release says the date moves to **2027-06-01** by chapter amendment; the text still says 2027-01-01 and no amendment bill exists yet.
- ai_automation: **Ohio HB 524** (AI that encourages self-harm or harm to others; AG fines up to $50,000) had its 6th hearing Dec 8; may get a floor vote in the session's last week.
- ai_automation: CA SB 243 exclusion confirmed word for word ("used only for ... productivity ..."); SB 1119 child-safety duties start 2027-07-01; Oregon SB 1546 confirmed (productivity software excluded). Nine more state chatbot laws listed for a later pass.
- privacy_data: CA AB 1043/AB 1856 — Windows builds are in scope; most Linux distributions likely aren't OS providers (secondary). Utah HB 498 developer duties 2027-05-06 and Louisiana HB 977 (Act 185) 2027-07-01 now confirmed on official sites. Alabama: suit stayed, AG says no enforcement until rules (~July 2027).
- privacy_data: FTC and five states settled with **Rocket Money** (Dec 10, $27.5M) over a hard-to-cancel subscription; cancelling must be as easy as signing up. Matters if SkaiSked sells a paid plan.
- financial_services: **FDIC GENIUS Act final rule** published Dec 14, 2026, effective 2027-01-18. FinCEN/OFAC final still at OIRA; Fed, Treasury, OCC window unchanged.
- standards_frameworks / ai_automation: NIST released (Dec 9) an initial public draft of the AI RMF update, renamed **"Super Intelligence Risk Management Framework (SI RMF) 2.0"** (SP 2400-101); comments due 2027-02-08. AI RMF 1.0 still governs until final.
- employment_tech: EEOC approved (Dec 8) rules rescinding the Uniform Guidelines' selection standards and the EEO-1 to EEO-6 reports; effective 30/60 days after publication (not yet published).

### 🟢 Informational
- DOL contractor rule: published Nov 23, 2026 (not Nov 19, the announcement), **effective 2027-01-22** confirmed.
- No change: FTC AI-accuracy policy statement (still proposed; docket FTC-2026-0859 confirmed), FCC TCPA (reply comments 2026-12-28), CFPB 1033 (still at OIRA), CLARITY Act, SECURE Data Act (introduced April 21, corrected), BOI rule, TX SB 2420 (no Fifth Circuit ruling), Utah AI Policy Act repeal (still 2027-07-01), xAI v. Colorado (no ruling), EU AI Act, NIST CSF 2.0, NAIC bulletin map (now dated Dec 3, still 28 states + DC + PR, Ohio not listed), Ohio HB 801 (no action since Nov 17).
- Not added (outside the registry's scope or not relevant to current projects): DOL 401(k) investment-menu rule, DOL H-1B/PERM wage rule, SEC proposals of Dec 7–11, CFPB mortgage-servicing rule.

### Reused, not re-checked
- Google Play deadlines, Gemma terms and Qwen licence: policy-changes watch urgent check of 2026-12-07 (no change). The same check flagged a llama.cpp security flaw; that is a software security matter handled by the policy watch, not a regulation, so it is not logged here.

### Sources list
- `sources/approved_sources.json` v1.2: added the official sites this check newly cites — reginfo.gov, supremecourt.gov, ca5.uscourts.gov, federalreserve.gov, treasury.gov, fdic.gov, and state sites leg.colorado.gov, coag.gov, oregonlegislature.gov, ohiohouse.gov, ohiosenate.gov, legis.delaware.gov, legis.la.gov, assembly.ca.gov, leginfo.legislature.ca.gov. Secondary sources (LegiScan, news, law firms) stay off.

### Could not reach
fdic.gov (press release and board pages; FDIC rule read on federalregister.gov), congress.gov, fcc.gov, leginfo.legislature.ca.gov, app.leg.wa.gov, legislature.ohio.gov, statusreport.lsc.ohio.gov, the federalregister.gov pages for two documents (govinfo.gov copies used), EUR-Lex article text (summary only), the xAI v. Colorado docket (secondary sources used), the policy-changes channel's memory (its baseline file was readable). Not tried: regulations.gov, cftc.gov.

---

## 2026-12-03 — first weekly upkeep pass (catch-up; files last checked 2026-11-16)

### Structure and fixes
- Added `manifests/projects/skaisked.json`, the first filled-in project form (domains: privacy_data, ai_automation, platform_rules, standards_frameworks; state OH; proposed risk P:3 V:4, C to be set). Tagged the four files `applies_to_projects: [skaisked]`.
- `manifest_schema.json`: lists all 7 domains; forms live in `manifests/projects/`.
- `scripts/reg_update.py`: no longer commits or pushes to main (changes go through a pull request); finds the repo from its own folder (or `REG_REGISTRY_ROOT`); doesn't mark a file checked when no source could be read; next check 7 days out; state activation now accepts form names like `privacy_data`.
- README brought up to date (7 files, weekly check by pull request, CHANGELOG, project forms).
- `sources/approved_sources.json` v1.1: added the sites the registry files already cite, on Alvertis's go-ahead. Federal: govinfo.gov, justice.gov; financial: occ.gov; new `state_official` group: nysenate.gov, le.utah.gov, leg.wa.gov, atg.wa.gov, capitol.texas.gov, legislature.ohio.gov; new non-regulatory `platform_rules` group: support.google.com, developer.android.com, developers.google.com, ai.google.dev, huggingface.co, learn.microsoft.com; new non-regulatory `standards_frameworks` group: iso.org, aicpa-cima.com. Left off: secondary summaries (privacyrights.org, foley.com). Footers and README updated to match.
- Mismatches fixed: NAIC AI bulletin count (was 24 or ~25 states in different files); standards_frameworks footer dates (said July 7 / Aug 1) and "other five registry files."

### 🔴 Material
- ai_automation: **NY S9051-B** (AI companions and minors) and **WA ESHB 2225** (companion chatbots) take effect **2027-01-01**; both can reach a general-purpose in-app assistant unless it is limited to its task (NY) or keeps no relationship across sessions and avoids emotional outputs (WA). New section.
- privacy_data: **app-store age-signal laws** — TX SB 2420 in force (no Fifth Circuit ruling yet); CA AB 1043 and AL HB 161 **2027-01-01**; CA AB 2561 privacy settings **2027-01-01**; UT/LA 2027. New section.
- privacy_data: **Delaware HB 380** cuts the privacy-law threshold to 10,000 consumers, **2027-01-01**.
- platform_rules: Google Play deadlines **2027-01-27** (incl. foreground service and full-screen intent), trader status **2027-02-01**, app quality limits Feb 2027, 12-tester rule, 16 KB pages, Gemma/Qwen licences, Microsoft Store 7.20 AI disclosure (from the policy-changes watch).
- financial_services: FinCEN/OFAC and FDIC GENIUS final rules at OIRA (Nov 16/18); OCC rule effective 2027-01-18; Fed may miss it.

### 🟡 Advisory
- employment_tech: **DOL independent-contractor final rule** announced 2026-11-19 (FR Doc. 2026-23777), effective ~2027-01-22.
- ai_automation: FCC TCPA "revoke-all" replaced, effective **2026-11-25**; further proposal, reply comments due 2026-12-28.
- ai_automation: DOJ intervened (2026-04-24) in xAI v. Colorado — first federal court move against a state AI law.
- ai_automation / employment_tech: Illinois IDHR withdrew its HB 3773 rules (2026-06-26).
- ai_automation: EU AI Act Art. 50(2) marking now applies (since 2026-12-02).
- insurance_tech: NAIC AI bulletin now 28 states + DC + PR (NAIC map 2026-11-13); Ohio not adopted.
- privacy_data: Washington My Health My Data Act and similar health-data laws; state breach-notice laws beyond Ohio. New sections.
- financial_services: CLARITY Act dies 2027-01-03 if not revived; CFPB 1033 proposal still at OIRA.
- privacy_data: Ohio bill is now HB 801 "Ohio Privacy Act" (match inferred), still in committee.

### 🟢 Informational / no change
- FTC AI-accuracy policy statement still proposed; SECURE Data Act and S. 4211 no action; NIST AI RMF still 1.0 (revision announced, no draft); no CSF 2.1; Utah AI Policy Act repeal 2027-07-01 (2025 text); SEC Reg S-P dates confirmed; FTC non-compete removal confirmed; no Safeguards Rule change; no new COPPA action found.
- FinCEN BOI exemption made final 2026-08-14 (registry had the interim rule).
- privacy_data: encryption export rules added (EAR 5D992.c self-classification; most likely no annual report for an end-user app).

### Reused, not re-checked
- Google Play, Gemma, Qwen, Microsoft Store and several state-law items come from the policy-changes watch (baseline 2026-11-30; weekly check 2026-12-01 found no change).

### Could not reach
- Direct fetches of every approved site are blocked from the checking environment; pages were read through a web reader instead.
- federalregister.gov document/search pages (official copies read on govinfo.gov and public-inspection.federalregister.gov instead); congress.gov; regulations.gov dockets (FTC-2026-0859, FINCEN-2026-0100); eCFR Part 910; app.leg.wa.gov; EUR-Lex; Illinois Register / IDHR site; leginfo.legislature.ca.gov (AB 1043 read on a secondary bill-text site).
- Open: CA SB 243 — this registry says productivity bots are excluded; the policy-changes watch says not expressly excluded. Read the statute next run.
