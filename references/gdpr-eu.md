# GDPR Reference — European Union (Regulation (EU) 2016/679)

Use this reference when auditing under **GDPR (General Data Protection Regulation)**.

---

## 1. Core Definitions (Art. 4)
- **Personal Data (Art. 4(1)):** Any information relating to an identified or identifiable natural person ('data subject'), including name, ID numbers, location data, online identifiers (IPs, cookies, device fingerprints).
- **Special Categories of Personal Data (Art. 9(1)):** Racial/ethnic origin, political opinions, religious/philosophical beliefs, trade union membership, genetic data, biometric data (for unique identification), health data, or sex life/sexual orientation.
- **Pseudonymisation (Art. 4(5)):** Reversible de-identification; **still subject to GDPR** (unlike true irreversible anonymization, Recital 26).

## 2. Principles (Art. 5)
- **Lawfulness, Fairness & Transparency (Art. 5(1)(a)):** Clear privacy notices and valid lawful basis.
- **Purpose Limitation (Art. 5(1)(b)):** Collected for specified, explicit, and legitimate purposes.
- **Data Minimisation (Art. 5(1)(c)):** Adequate, relevant, and limited to what is strictly necessary.
- **Accuracy (Art. 5(1)(d)):** Kept up to date; inaccurate data erased or rectified without delay.
- **Storage Limitation (Art. 5(1)(e)):** Kept in identifiable form no longer than necessary (requires retention schedules and automated purge/anonymization).
- **Integrity & Confidentiality (Art. 5(1)(f)):** Protection against unauthorized/unlawful processing, accidental loss, destruction, or damage.
- **Accountability (Art. 5(2)):** Controller must be able to demonstrate compliance.

## 3. Lawfulness of Processing & Consent (Arts. 6, 7 & 8)
- **Lawful Bases (Art. 6(1)):** Consent, Contract, Legal Obligation, Vital Interests, Public Task, Legitimate Interests.
- **Conditions for Consent (Art. 7):** Freely given, specific, informed, unambiguous affirmative action (no pre-ticked boxes; as easy to withdraw as to give).
- **Children's Consent (Art. 8):** Parental authorization required for information society services offered directly to a child under 16 (or lower member-state threshold, minimum 13).

## 4. Data Subject Rights (Arts. 15–22)
- **Right of Access (Art. 15):** Obtain confirmation and a copy of personal data undergoing processing.
- **Right to Rectification (Art. 16):** Correct inaccurate personal data.
- **Right to Erasure / "Right to be Forgotten" (Art. 17):** Erase personal data without undue delay when no longer necessary, consent is withdrawn, or processing is unlawful (including cascading deletion in backups/third-party processors where feasible).
- **Right to Restriction (Art. 18) & Data Portability (Art. 20):** Receive data in a structured, commonly used, machine-readable format (JSON/CSV).
- **Right to Object (Art. 21):** Opt-out of direct marketing and legitimate-interest processing.
- **Automated Individual Decision-Making & Profiling / AI (Art. 22):** Right not to be subject to a decision based solely on automated processing (including profiling) producing legal or similarly significant effects, unless explicit exceptions apply with human intervention safeguards.

## 5. Privacy by Design & Security (Arts. 25, 32–34)
- **Data Protection by Design and by Default (Art. 25):** Privacy safeguards (minimisation, pseudonymisation, default private settings, opt-in rather than opt-out) must be embedded into architecture and code.
- **Security of Processing (Art. 32):** Encryption, pseudonymisation, ongoing confidentiality/integrity/availability/resilience, regular testing, and access control.
- **Personal Data Breach Notification (Arts. 33 & 34):** Notify supervisory authority within **72 hours** of becoming aware of a breach (unless unlikely to result in a risk) and notify affected individuals when high risk exists.

## 6. International Transfers (Chapter V, Arts. 44–49)
- Transfers outside the EEA (including third-party APIs, US/non-EU cloud buckets, analytics, or external LLM endpoints) require an **Adequacy Decision (Art. 45)** or **Appropriate Safeguards (Art. 46)** such as Standard Contractual Clauses (SCCs) plus supplementary technical measures (e.g., encryption, PII masking before transfer).
