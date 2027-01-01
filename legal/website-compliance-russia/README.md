**EN** | [RU](README.ru.md) | [Back to Helpers](../../README.md)

# Website legal compliance checklist — Russia

A practical pre-release checklist for developers, QA engineers and website owners. It is organized by feature and legal trigger, rather than assuming every website needs every document.

**Scope:** Russian law; reviewed on 29 December 2026. Other jurisdictions (including the EU/EEA) may impose different obligations. This guide is educational, not a substitute for legal review of your actual business and data flows.

## 1. Baseline requirements and data collection

| Item | When it applies | What to implement/check |
| --- | --- | --- |
| Owner information | Website owner (149-FZ, Art. 10(2)) | Identify the owner, location/address and email for legally relevant notices. Place it in an accessible Contacts or footer section. Check additional seller disclosures if applicable; TIN is not universally required by Art. 10 itself. |
| Personal data policy | When operating as a personal data controller; publish online when collecting data online (152-FZ, Art. 18.1) | Explain actual purposes, data categories, retention/deletion, recipients/processors, rights, contact details and protection measures. Link from collection pages. |
| Legal basis and consent | Whenever processing personal data; consent only when that is the applicable legal basis (152-FZ, Arts. 6, 9) | Map the basis for each purpose. Where consent is needed, obtain a separate, informed, provable affirmative action (e.g. unchecked checkbox with a link to the consent text). Do not combine it with acceptance of terms. |
| Cookies and trackers | If cookies or similar identifiers are used | Audit essential, analytics and advertising tools. If data can identify a person, assess the personal-data rules and lawful basis. Explain actual purposes, lifetimes and third parties; offer appropriate choices and prevent optional tracking until necessary consent is obtained. A particular banner format is not universally mandated by Russian law. |

## 2. Feature-specific requirements

| Feature | Documents / controls | What to include |
| --- | --- | --- |
| Online retail | Offer / contract terms; delivery, returns, guarantees and seller disclosures | Product information, price and payment terms, fulfillment, return procedure, mandatory consumer rights. See remote-selling rules, including Government Resolution No. 2463, para. 17. |
| Online services | Contract / offer as appropriate | Service scope, price, payment, acceptance, cancellation and consumer rights. Not every informational landing page is a public offer. |
| Accounts or user-generated content | Terms of use (recommended; specific legal obligations depend on the service) | Registration, moderation, acceptable use, intellectual property, account closure and support. |
| Marketing email/SMS | Separate advertising opt-in and withdrawal mechanism | Record prior permission to receive advertising, distinguish transactional communications, honor opt-outs. See 38-FZ, Art. 18, and 152-FZ, Art. 15. |
| Personalized feeds / recommendations | Notification and rules of recommendation technologies where Art. 10.2-2 of 149-FZ applies | Disclose use, describe the data categories, methods and processes, and provide required identification and email details. |
| Third-party services / foreign infrastructure | Data-flow and vendor review | Evaluate processor agreements, security, localization of Russian citizens' personal data and cross-border transfer requirements under 152-FZ, including Arts. 12, 18 and 19. |

## 3. Operational obligations outside the UI

- Determine whether notification to Roskomnadzor is required **before** processing (152-FZ, Art. 22; check statutory exceptions).
- Inventory forms, analytics, backend logs, CRM, payment providers and integrations. Record each purpose, basis, retention and access.
- Establish data-subject request, consent withdrawal, deletion, incident response and security processes.
- Check whether sector-specific requirements apply (e.g. children, health, education, finance or online advertising). Review obligations after feature or vendor changes.

## 4. QA acceptance checklist

- [ ] Owner/contact details are accessible without signing in.
- [ ] Links to policies and relevant contract terms work on desktop and mobile.
- [ ] Personal data collection matches the policy and each declared purpose.
- [ ] Required consent is affirmative, separate, not pre-selected, and recorded with timestamp, purpose and document version.
- [ ] Optional marketing permission can be refused without blocking unrelated functionality.
- [ ] When optional analytics or advertising tracking requires consent, rejecting it prevents the relevant scripts/cookies; withdrawal works.
- [ ] A user can request access, correction or deletion as applicable; retention and deletion are tested.
- [ ] When applicable, checkout shows the full price, offer, delivery and return terms before purchase.
- [ ] Recommendation disclosures are visible when the feature is subject to Art. 10.2-2.
- [ ] Applicable regulator notifications, data localization and cross-border requirements are checked before deployment.

### Example: a service booking form

- Show the provider and contacts, service details, price, cancellation/refund terms and relevant contract terms.
- Link the data policy at the form. Collect only necessary fields.
- If consent is the selected legal basis, show an independent unchecked consent control; keep advertising opt-in optional and separate.
- Keep a server-side record of relevant consent and accepted document versions; restrict access and configure retention.
- Test submission without marketing permission, invalid input, withdrawal and deletion.

## 5. Commercial website: 14-point launch audit

Use this compact release gate for a SaaS, online store, paid course, booking service or AI-generated website. Mark each item **Pass / Fail / Not applicable** and attach evidence; do not treat every document as mandatory for every business.

- [ ] **Data policy:** publish the applicable policy and verify its content against actual processing.
- [ ] **Personal data consent:** where consent is the legal basis, keep it separate from other accepted documents; verify evidence and any mandatory written form.
- [ ] **Cookies:** inventory tracking, explain it, and obtain consent where required; test rejection and withdrawal.
- [ ] **Terms of use:** define account and service rules where appropriate.
- [ ] **Contract:** provide the relevant offer or other contract terms before acceptance.
- [ ] **Seller/provider details:** disclose applicable business and contact details, including required registration information.
- [ ] **Payments/refunds:** communicate the total price, payment, delivery/service and cancellation/refund rules.
- [ ] **Advertising:** obtain prior, separate permission when required and provide opt-out.
- [ ] **Data-subject requests:** implement access, correction, consent withdrawal, blocking and deletion as applicable. Withdrawal does not automatically erase data that must lawfully be retained.
- [ ] **Localization:** verify database locations for collection of Russian citizens' personal data under Art. 18(5).
- [ ] **Regulator notification:** submit to Roskomnadzor before processing unless a statutory exception applies (Art. 22).
- [ ] **Foreign vendors and AI:** evaluate transfers, recipients, legal bases, processor arrangements and the separate advance cross-border notification under Art. 12.
- [ ] **Security:** apply suitable organizational and technical safeguards under Arts. 18.1 and 19; test access isolation, secrets handling and data exposure.
- [ ] **Incident response:** assign an owner, prepare containment, investigation and regulator notification procedures; rehearse a qualifying breach.

### Data localization, AI and incident response

- Since 1 July 2025, Art. 18(5) (as amended by 23-FZ of 28 February 2025) prohibits the listed database operations outside Russia when collecting Russian citizens' personal data, subject to statutory exceptions. A Russian front-end or first copy alone is not proof of compliance. Check databases, backups, logs, analytics, CRM, forms and vendor infrastructure; assess subsequent cross-border transfers separately.
- Before enabling a foreign AI API, identify exactly what is sent in prompts, attachments, telemetry and traces. Prefer synthetic or properly anonymized data; do not send real customer data without a documented lawful basis, applicable localization/transfer checks and appropriate safeguards. Verify vendor retention and processing terms; never embed an API key in browser code.
- For an incident involving unlawful or accidental disclosure/access that infringes data subjects' rights, Art. 21(3.1) requires notification to Roskomnadzor within **24 hours** of detection (initial incident information), and within **72 hours** of detection (internal investigation findings). Prepare a runbook with incident timestamps, responsible contacts, containment, preserved evidence, scope assessment and notification records. Check other applicable reporting duties as well.

## 6. Administrative fines: what the viral post leaves out

Selected RUB ranges for **legal entities** under [Code of Administrative Offences, Art. 13.11](https://www.consultant.ru/document/cons_doc_LAW_34661/1f421640c6775ff67079ebde06a7d2f6d17b96db/). The 420-FZ amendments entered into force on 30 May 2025. Actual liability depends on the applicable provision, offender category, facts and prior administrative penalties. These are not an automatic invoice for having a website.

| Part | Violation (summary) | Legal-entity fine |
| --- | --- | ---: |
| 1 | Unlawful processing or incompatible purpose, subject to the provision's exceptions | RUB 150,000–300,000 |
| 2 | Missing legally mandatory written consent, or deficient written consent | RUB 300,000–700,000 |
| 2.1 | Repeat violation of Part 2 | RUB 1–1.5 million |
| 3 | Failure to provide required public access to policy/protection information | RUB 30,000–60,000 |
| 5 | Failure to comply in time with a valid correction, blocking or destruction request | RUB 50,000–90,000 |
| 8 | Localization violation | RUB 1–6 million |
| 9 | Repeat localization violation | RUB 6–18 million |
| 10 | Missing or late mandatory processing notification | RUB 100,000–300,000 |
| 11 | Missing or late mandatory incident notification | RUB 1–3 million |
| 12 | Unlawful disclosure/access affecting 1,000–10,000 data subjects and/or 10,000–100,000 identifiers | RUB 3–5 million |
| 13 | Unlawful disclosure/access affecting 10,000–100,000 subjects and/or 100,000–1 million identifiers | RUB 5–10 million |
| 14 | Unlawful disclosure/access affecting over 100,000 subjects and/or over 1 million identifiers | RUB 10–15 million |
| 16 | Unlawful disclosure/access involving special-category personal data | RUB 10–15 million |
| 17 | Unlawful disclosure/access involving biometric personal data, subject to the Art. 13.11.3 exception | RUB 15–20 million |
| 15, 18 | Statutorily defined repeat disclosure/access offences | 1–3% of the statutory revenue base (or bank capital); Part 15: RUB 20–500 million bounds; Part 18: RUB 25–500 million bounds |

**Important distinctions:** Parts 12–14 also use identifier counts, not only registered-user counts. Part 2 specifically concerns legally required written consent, not every missing checkbox. Individual entrepreneurs have their own ranges for some parts (e.g. Part 3: RUB 10,000–20,000; Part 2.1: RUB 500,000–1 million) and are treated as legal entities under Parts 1.1 and 8–18; other rules and exceptions in the article apply. Citizens and officials have separate ranges; the notes also distinguish public/nonprofit operators from other entities for Parts 10–18.

The screenshot's **RUB 70 million** headline is not a generally applicable fixed fine. Do not sum unrelated maxima or assume multiple sanctions apply without examining the facts. Even an AI-built website remains the operator's responsibility.

## 7. Automated screening + manual QA

| Tool | Purpose | Limitations |
| --- | --- | --- |
| [ScanBase](https://scanbase.ru/) | Third-party scanner for public website compliance signals (documents, forms, trackers and related issues); offers a free initial check and paid services according to its website | Vendor claims are not independently validated; this is not Roskomnadzor, a legal opinion, or proof of compliance. It cannot verify all private data flows or internal controls. |
| [Roskomnadzor personal data portal](https://pd.rkn.gov.ru/) | Official notification and privacy resources; use the relevant forms for processing, cross-border transfers and reportable incidents | Not a substitute for assessing whether each legal obligation applies. |
| Browser DevTools / Playwright | Observe network requests, cookies and storage before/after consent, test forms and authorization | Client-side tests do not establish where backend databases or vendor systems store data. |
| Infrastructure and process audit | Check cloud regions, contracts, data flows, logs, access rights, backups, retention jobs and incident procedures | Requires authorized access and evidence from the operator and vendors. |

Suggested QA workflow:

1. Scan only an authorized public URL; never give an external scanner credentials or private staging URLs without approval.
2. In a clean browser context, inspect Network/Application tabs and record requests, cookies and local storage before consent, after rejection, after acceptance and after withdrawal.
3. Exercise registration, checkout and opt-out using synthetic data, verify public documents, consent versions, server-side retention and export/deletion paths.
4. Review whether CRM, analytics or AI requests contain personal data; confirm location and transfer compliance with infrastructure/vendor evidence.
5. Verify object-level authorization, least privilege, encrypted transport, protected backups, log redaction and a simulated incident response; log findings with owner, legal trigger, severity and release decision.

A scanner score is a starting point for investigation, not a release approval. Do not use real customer records in test reports or AI prompts.

## Sources

- [149-FZ, Art. 10 — information distribution and owner details](https://www.consultant.ru/document/cons_doc_LAW_61798/546dcc703c0a1e08647b40a2eeaf9461168c7cb1/)
- [149-FZ, Art. 10.2-2 — recommendation technologies](https://www.consultant.ru/document/cons_doc_LAW_61798/2a69c627d62738291fe0a0fd4c1253385e730784/)
- [152-FZ — personal data, including Arts. 6, 9, 12, 15, 18, 18.1, 19, 22](https://www.consultant.ru/document/cons_doc_LAW_61801/)
- [38-FZ, Art. 18 — advertising via telecommunications](https://www.consultant.ru/document/cons_doc_LAW_58968/f892dec1383709792452f18d36e7043306e2be0a/)
- [Civil Code, Art. 437 — public offer](https://www.consultant.ru/document/cons_doc_LAW_5142/1a77b2ec302d6a384a228dff59e53680ccffaaca/)
- [Consumer Protection Law, Art. 26.1 — distance selling](https://www.consultant.ru/document/cons_doc_LAW_305/1525b1a2f037db240c8e6a749619f86e53857f13/)
- [Government Resolution No. 2463 — retail sales rules](https://www.ib.ru/law/10918)
- [Roskomnadzor personal data portal](https://pd.rkn.gov.ru/)
- [Cookie-notice legal commentary (secondary source)](https://www.ascon-spb.ru/navigator/faq/kakie_trebovaniya_ustanovleni_zakonom_k_soglasiyu_na_obrabotku_personal_nih_dannih_i_uvedomleniyam_o_cookie_na_saitah_/)

- [Code of Administrative Offences, Art. 13.11 — current fine ranges and notes](https://www.consultant.ru/document/cons_doc_LAW_34661/1f421640c6775ff67079ebde06a7d2f6d17b96db/)
- [420-FZ of 30 November 2024 — amendments to administrative liability, in force from 30 May 2025](https://base.garant.ru/411024052/)
- [152-FZ, Art. 9 — separate consent and evidentiary rules](https://www.consultant.ru/document/cons_doc_LAW_61801/6c94959bc017ac80140621762d2ac59f6006b08c/)
- [152-FZ, Art. 18 — collection/localization](https://www.consultant.ru/document/cons_doc_LAW_61801/cbf4e15b7c330f9372e876cdf2bc928bad7950ef/)
- [Ministry of Digital Development guidance on 23-FZ (12 May 2025)](https://www.consultant.ru/document/cons_doc_LAW_511584/)
- [152-FZ, Art. 12 — cross-border transfer](https://base.garant.ru/12148567/b6e02e45ca70d110df0019b9fe339c70/)
- [152-FZ, Art. 21 — incident notification and data-subject requests](https://www.consultant.ru/document/cons_doc_LAW_61801/d3fe43a7c415353b17faab255bc0de92bea127da/)
- [152-FZ, Art. 22 — operator notification](https://www.consultant.ru/document/cons_doc_LAW_61801/d996966e22e1320c9de1ab82d9f6be12c3d9d765/)
- [ScanBase](https://scanbase.ru/) — commercial service's own description, not a regulatory source.

Inspiration: a Threads checklist by @sofikuzn, supplied as a screenshot (direct post URL not supplied). The checklist above is independently organized and qualifies the original generalizations.

Additional inspiration: @kisiametdinov — commercial website checklist posted on 29 November 2026, supplied as screenshots. No exact post URL was provided. Fine ranges were checked against the legal provisions rather than copied as universal amounts.
