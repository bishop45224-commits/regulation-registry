# Registry change log

Each weekly check adds an entry: what changed (🟢 informational · 🟡 advisory · 🔴 material), and which sources could not be reached. Severity uses the README's definitions; 🔴 here also means "due within about 60 days and may apply to an active project."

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
