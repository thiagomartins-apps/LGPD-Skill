# APAC & Oceania Privacy Reference

Use this reference when auditing under **Asia-Pacific & Oceania** privacy frameworks. Identify which target country applies (or audit against the shared regional baseline) and cite the exact law/principle below.

---

## 1. Australia — Privacy Act 1988 & Australian Privacy Principles (APPs)
- **Scope:** APP entities (businesses with > AUD 3M turnover, health service providers, or entities trading in personal information).
- **APP 1 & 5 (Openness & Notification):** Clear, up-to-date privacy policy and collection notices at or before collection.
- **APP 3 & 4 (Collection & Minimisation):** Collect personal information only when reasonably necessary; **Sensitive Information** (health, biometrics, race, religion, criminal record) requires explicit consent.
- **APP 8 (Cross-Border Disclosure):** Before disclosing PI overseas, take reasonable steps to ensure the overseas recipient does not breach the APPs (e.g., check cloud regions, third-party SaaS/LLM endpoints).
- **APP 11 (Security & Destruction):** Protect PI from misuse, interference, loss, and unauthorized access; **destroy or de-identify** PI once no longer needed.
- **Notifiable Data Breaches (NDB) Scheme:** Notify the OAIC and affected individuals when an eligible data breach is likely to result in serious harm.

## 2. Singapore — PDPA (Personal Data Protection Act)
- **Consent & Purpose Limitation (Sections 13–18):** Valid consent (not bundled/deceptive) and clear purpose; easy withdrawal of consent.
- **Access & Correction (Sections 21–22):** Provide data subjects access to their data and ways to correct inaccuracies.
- **Protection & Retention Limitation (Sections 24–25):** Reasonable security arrangements and cease retention / anonymize once business/legal purposes are no longer served.
- **Transfer Limitation (Section 26):** Overseas transfers require comparable protection standards (e.g., binding contracts / ASEAN Model Contractual Clauses).
- **Data Breach Notification (Part 6A):** Notify the PDPC within **3 calendar days** of assessing a breach as notifiable (significant scale or likely to cause significant harm).

## 3. Japan — APPI (Act on the Protection of Personal Information)
- **Purpose Specification & Minimisation (Arts. 17–18):** Specify utilization purpose as explicitly as possible; do not use beyond stated purpose without consent.
- **Special Care-Required Personal Information (Art. 2(3) & Art. 20(2)):** Sensitive data (race, creed, social status, medical history, criminal record) requires **prior opt-in consent**.
- **Cross-Border Transfers (Art. 28):** Requires prior user consent with information about the destination country's regime, or transfer to an adequacy-recognized jurisdiction / certified framework.
- **Leakage Reporting (Art. 26):** Promptly report qualifying data breaches to the PPC and notify affected individuals.

## 4. India — DPDP Act 2023 (Digital Personal Data Protection Act)
- **Notice & Consent (Sections 5–6):** Itemized, plain-language notice before or at consent; consent must be free, specific, informed, unconditional, and unambiguous, with easy withdrawal.
- **Data Principal Rights (Sections 11–13):** Right to access summary of personal data, correction/updating, erasure (unless retention is legally required), and grievance redressal.
- **Children's Data (Section 9):** Verifiable parental/guardian consent required for users under **18 years old**; prohibition on tracking, behavioral monitoring, or targeted advertising aimed at children.
- **Security & Breach Notification (Section 8(5) & 8(6)):** Reasonable security safeguards to prevent personal data breaches; notify the Data Protection Board of India and each affected Data Principal.

## 5. China — PIPL (Personal Information Protection Law)
- **Strict Legal Bases & Separate Consent (Arts. 13, 23, 25, 29):** Separate, explicit consent required for sensitive personal information, sharing with third-party controllers, public disclosure, and cross-border transfers.
- **Data Localization & Cross-Border Transfers (Arts. 38–40):** Critical Information Infrastructure Operators (CIIOs) and high-volume processors must **store personal information locally within mainland China**; outbound transfers (including external APIs/LLMs/analytics) require CAC security assessment, standard contracts, or certification.
- **Automated Decision-Making (Art. 24):** Transparency, fairness, and opt-out rights for automated profiling and price discrimination.
- **Deletion & Incident Notification (Arts. 47 & 57):** Prompt deletion when purpose is achieved or consent is withdrawn; immediate remedial measures and notification to authorities/individuals upon breach.
