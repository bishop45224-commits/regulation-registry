---
domain: Platform & Partner Rules (Non-Regulatory, Binding by Contract)
version: 1.2
last_verified: 2026-12-13
next_check_due: 2026-12-20
sources: [support.google.com, developer.android.com, developers.google.com, ai.google.dev, huggingface.co, learn.microsoft.com]
non_regulatory: true
applies_to_projects: [skaisked]
---

# Platform & Partner Rules Reference

> **Scope:** App store, API, and AI-provider rules that are not laws but are binding by contract — violating them means removal from the platform, not a fine. Companion to standards_frameworks.md.
> **Source Note:** ⚠️ These come from platform operators (Google, Apple, AI providers), not government sources, and change on the platforms' own schedules — often faster than law. They are on the approved whitelist only as non-regulatory sources (added 2026-12-03); verify against the platform's own policy pages, not summaries.
> **Why they're in the registry:** For a consumer app, platform rules are usually the first "regulator" encountered — Play Store review happens before any AG ever looks. Several platform rules also operationalize legal obligations (consent, disclosure, data safety).
> **Reminder:** This is a reference, not legal advice. Get qualified review before commercial launch.

---

## Google Play (Android distribution)

### User Data policy — 🔴 extended to third-party AI (July 2026)
Google's User Data requirements now expressly cover **third-party AI integrations** (products, services, code): the developer remains responsible for **limited use, disclosure, and consent** when user data flows to an AI model provider — including via SDKs that route content to one. Announced July 15, 2026 (confirmed on Google's announcement page via the policy-changes watch, 2026-11-30). Practical reading:
- Privacy policy AND the Play **Data safety form** must both say user data leaves the app for a third-party model provider
- Prominent in-app disclosure **before** any consent request; consent via a distinct affirmative action
- Limited use: data sent to the provider is used only for the requesting feature

### Data safety form, privacy policy, account deletion
- Accurate Data safety section required for production tracks (internal test tracks are exempt from the form, not from honesty)
- If the app lets users create accounts, **in-app AND web account deletion** paths are required
- The privacy policy link must work and match actual practice (also an FTC Act §5 issue — see privacy_data.md)

### AI-Generated Content policy
Apps that generate content with AI must provide **in-app reporting** of offensive output and use the reports. Required at Play release.

### Target API level
New apps and updates must target **Android 16 (API 36) since August 31, 2026**. This ratchets annually — check each year's deadline. No API 37 deadline announced as of 2026-12-01.

### 🔴 Policy deadlines (Play policy deadlines table, as of 2026-12-01)
- **January 27, 2027:** Contacts permissions; Location permissions (narrowest access; ACCESS_FINE_LOCATION needs a Play Console declaration); **Foreground service and full-screen intent** (geofencing removed as an approved use) — check this one if reminders use full-screen intents or a foreground service; SMS/call-log groups; subscriptions with eligibility-based discounts.
- **February 1, 2027:** trader / non-trader status declaration (EEA/UK) for every active developer account — missing it may block updates. Personal accounts' address is shown publicly.
- **February 2027 (no exact day):** app quality limits on memory, bitmap memory and DEX optimization (≥25% coverage, e.g. R8); apps that miss them may lose visibility.
- **April 14, 2027:** AppFunctions API — apps must not deceive or manipulate AI agents.
- **August 25, 2027:** Local Network permission (API 37+ needs a declaration); Manage Contacts permission.
- Passed: December 1, 2026 Japan payments authorization (only if selling into/out of Japan).

### 16 KB memory page size
Since November 1, 2025, new apps and updates targeting Android 15+ must support 16 KB page sizes on 64-bit devices — matters for native libraries (llama.cpp, SQLCipher).

### Testing before production (new personal developer accounts)
Personal accounts created after November 13, 2023 must run a closed test with **at least 12 testers opted in for 14 days in a row** before applying for production; testers who drop out before 14 days don't count. Applies to personal accounts — check whether it applies to the developer account that publishes the app (organization accounts are not covered by this rule as written).

---

## Google APIs (Calendar, Workspace)

### Google API Services User Data Policy (incl. Limited Use)
Google user data obtained via APIs may be used only to provide a prominent, user-facing feature with consent; no sale; no ads; no human reading except narrow cases.

### Workspace API + AI rule (Feb 2024)
Google Workspace data (incl. Calendar) may **not** be used to train generalized AI/ML models. Transfers to third-party AI tools only to provide the user-requested feature, with disclosure. The privacy policy must state this. Restricted-scope verification/assessment may apply depending on scopes used.

---

## Apple App Store (if/when iOS ships)
Placeholder — verify at the time: privacy "nutrition labels," account deletion requirement (5.1.1(v)), consent for data collection, and any AI-content rules in force then.

---

## AI provider terms (OpenRouter, Anthropic, OpenAI, Google)
Each provider's usage policy constrains what an app built on it may do (prohibited uses, requirements to disclose AI, minor protections, rate/abuse rules) and what passes through to end users. **Read each provider's current terms before release and at each renewal** — they change frequently and are not tracked item-by-item here.

## Local / bundled model licenses (Llama, Gemma, Qwen, …)
Shipping a model with an app makes its license a distribution term: attribution/notice requirements, acceptable-use policies, and version-scoped terms (e.g., Gemma's terms per version). Credit notices in-app where required.
- **Gemma Terms of Use:** last modified **April 1, 2026** (ai.google.dev/gemma/terms); incorporate the Gemma **Prohibited Use Policy**, last modified **February 21, 2024**. Section 3 covers distribution (pass the use restrictions on), use restrictions and generated output.
- **Qwen3.5-0.8B:** Hugging Face licence field **apache-2.0** (Apache 2.0 LICENSE file in the repo) — keep the licence and NOTICE with the app.

## Microsoft Store (Windows builds)
Store Policies **v7.20** (published Sept 15, 2026, effective Oct 22, 2026): desktop apps always need a privacy policy; .msi/.exe submissions must be signed with a certificate chaining to the Microsoft Trusted Root Program (Store MSIX packages are re-signed free). **Section 11.16:** apps with live generative AI must disclose it in the listing, note it in Partner Center and let users report bad content. Azure Artifact Signing: Basic $9.99/month (Learn page dated Jan 8, 2026); individual developers must be in the US or Canada.

## Linux builds
No central store policy tracked; distribution-specific stores (e.g., Flathub, Snap Store) have their own submission rules — add when a channel is chosen.

---

## Practical Guidance
- Treat the Play Data safety form as a **legal document**: it must match the privacy policy and the code. Mismatches are both a takedown risk and an FTC §5 deception risk.
- When adding any AI feature, re-check three layers in order: platform policy (this file) → provider terms → law (other registry files).
- Platform rules change without a Federal Register notice. Re-verify this file's items against the platforms' own change logs each cycle.

---

*Sources: Google Play, Gemma, Qwen and Microsoft items taken from the policy-changes watch (baseline read 2026-11-30 on support.google.com, developer.android.com, ai.google.dev, huggingface.co, learn.microsoft.com; weekly check 2026-12-01 found no change; urgent check 2026-12-07 again found no change to Play deadlines, the Gemma terms or the Qwen licence). The July 15, 2026 Play announcement that extends User Data rules to third-party AI tools is now confirmed on Google's own page (support.google.com/googleplay/android-developer/answer/17134731). All of these sites were added to the approved whitelist on 2026-12-03 as non-regulatory sources.*
*Next scheduled check: 2026-12-20*
