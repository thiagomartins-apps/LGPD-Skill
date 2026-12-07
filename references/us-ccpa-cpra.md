# US Privacy Reference — CCPA / CPRA (California & US State Privacy Baseline)

Use this reference when auditing under **US Privacy Laws**, anchored by the **California Consumer Privacy Act (CCPA)** as amended by the **California Privacy Rights Act (CPRA)** (Cal. Civ. Code § 1798.100 et seq.), which serves as the practical baseline across US state privacy laws (e.g., VCDPA, CPA, CTDPA, TDPSA).

---

## 1. Core Definitions (§ 1798.140)
- **Personal Information (PI):** Information that identifies, relates to, describes, is reasonably capable of being associated with, or could reasonably be linked (directly or indirectly) with a particular consumer or household (includes IP addresses, cookie IDs, device fingerprints, browsing history, geolocation, inferences/profiles).
- **Sensitive Personal Information (SPI):** SSN, driver's license/passport, financial account + credentials, precise geolocation, racial/ethnic origin, religious/philosophical beliefs, union membership, contents of mail/email/texts (unless business is intended recipient), genetic data, biometric data for unique identification, health data, and sex life/sexual orientation.
- **Sale vs. Sharing:**
  - **Sale:** Disclosing PI to a third party for monetary or other valuable consideration.
  - **Sharing:** Disclosing PI to a third party for **cross-context behavioral advertising** (even without monetary exchange).

## 2. Consumer Rights (§§ 1798.105–1798.130)
Applications must support mechanisms (endpoints, UI controls, or verified request workflows within **45 days**) for:
- **Right to Know / Access (§ 1798.110 & § 1798.115):** Disclose categories and specific pieces of PI collected, sources, business purposes, and third parties with whom PI is shared/sold.
- **Right to Delete (§ 1798.105):** Delete consumer PI and instruct service providers/contractors/third parties to delete it (subject to statutory exceptions).
- **Right to Correct (§ 1798.106):** Rectify inaccurate PI maintained by the business.
- **Right to Opt-Out of Sale or Sharing (§ 1798.120):** Provide a clear **"Do Not Sell or Share My Personal Information"** link/control (or honor universal opt-out signals).
- **Right to Limit Use of SPI (§ 1798.121):** Provide a **"Limit the Use of My Sensitive Personal Information"** control when SPI is used beyond strictly necessary service delivery.
- **Right to Non-Discrimination (§ 1798.125):** Do not deny goods/services or charge different prices solely for exercising privacy rights.

## 3. Technical & Frontend Requirements
- **Global Privacy Control (GPC) (§ 1798.135 & CPRA Regs § 7025):** Websites and web apps must detect and automatically honor the **GPC signal** (`Sec-GPC: 1` HTTP header and `navigator.globalPrivacyControl === true` in browser JS) as a valid request to opt out of sale/sharing—without forcing the user to click through a banner again.
- **Third-Party Trackers & AdTech:** Pixels/SDKs (Meta Pixel, Google Ads, retargeting tags) that share user identifiers for cross-context behavioral advertising must be blocked or suppressed when the user opts out or sends a GPC signal.
- **Minors (§ 1798.120(c)):** Opt-in authorization is required before selling/sharing PI of consumers under **16 years old** (parental/guardian consent for under 13, aligning with COPPA).

## 4. Data Minimisation, Retention & Security (§ 1798.100)
- **Purpose Limitation & Minimisation (§ 1798.100(c)):** Collection, use, retention, and sharing must be reasonably necessary and proportionate to the disclosed purpose.
- **Retention Disclosure (§ 1798.100(a)(3)):** Businesses must disclose retention periods (or criteria) and avoid retaining PI indefinitely (`soft delete` without purge schedules).
- **Reasonable Security (§ 1798.100(e) & § 1798.150):** Implement reasonable security procedures (encryption, secret management, access control, log redaction). Unencrypted/non-redacted data breaches carry statutory private right of action damages under § 1798.150.
- **AI / Automated Decision-Making Technology (ADMT):** Provide notice and opt-out/access rights where automated profiling or AI makes significant decisions about consumers.
