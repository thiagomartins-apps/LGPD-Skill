# LGPD Reference — Brazil (Lei nº 13.709/2018 & ANPD)

Use this reference when auditing under **LGPD (Lei Geral de Proteção de Dados Pessoais)**, grounded in Lei nº 13.709/2018, the MCTI Data Protection Guide, and recent ANPD resolutions.

---

## 1. Core Definitions (Art. 5º)
- **Dado Pessoal (Art. 5º, I):** Information related to an identified or identifiable natural person (e.g., name, CPF, RG, email, phone, IP address, device ID, cookie ID, location data).
- **Dado Pessoal Sensível (Art. 5º, II):** Personal data on racial or ethnic origin, religious belief, political opinion, union/religious/philosophical/political membership, health or sexual life, genetic or biometric data when linked to a natural person. Requires heightened security and stricter legal bases.
- **Dado Anonimizado (Art. 5º, III & Art. 12):** Data relating to a subject who cannot be identified considering reasonable technical means at the time of processing. Pseudonymized data (reversible via key/lookup) is **still** personal data.
- **Encarregado / DPO (Art. 5º, VIII & Art. 41):** Person appointed by the controller/processor to act as communication channel with data subjects and the ANPD.

## 2. Principles (Art. 6º)
- **Finalidade & Adequação (Art. 6º, I & II):** Processing only for legitimate, specific, explicit purposes informed to the data subject.
- **Necessidade / Minimização (Art. 6º, III):** Limit collection to the strict minimum necessary (avoid collecting unused PII fields in forms/APIs/DBs).
- **Transparência & Livre Acesso (Art. 6º, IV & VI):** Clear, accessible privacy notices and easy access to data held.
- **Segurança & Prevenção (Art. 6º, VII & VIII):** Technical and administrative measures to protect data from unauthorized access, leaks, loss, or unlawful alteration.
- **Responsabilização e Prestação de Contas (Art. 6º, X):** Demonstrable evidence of compliance (audit logs, consent records).

## 3. Legal Bases (Arts. 7º, 11 & 14)
- **General Personal Data (Art. 7º):** Processing is only lawful under one of 10 legal bases (most common in software: **Consent** [I], **Legal/Regulatory Obligation** [II], **Contract Execution** [V], **Legitimate Interest** [IX] with LIA/balancing test).
- **Sensitive Personal Data (Art. 11):** Stricter rules — **Legitimate Interest is NOT allowed** for sensitive data. Requires specific, highlighted consent (Art. 11, I) or specific statutory exceptions (Art. 11, II).
- **Children & Adolescents (Art. 14):** Processing must be in their best interest; for children (under 12 per ECA), specific and highlighted consent from at least one parent or legal guardian is required (Art. 14, § 1º).

## 4. Data Subject Rights (Art. 18)
Applications must support mechanisms (endpoints, workflows, or admin/DPO processes) for:
- **Confirmation & Access (Art. 18, I & II):** Confirm processing and export data.
- **Correction (Art. 18, III):** Update incomplete, inaccurate, or outdated data.
- **Anonymization, Blocking, or Deletion (Art. 18, IV & VI):** Delete or irreversibly anonymize unnecessary/excessive data or data processed under revoked consent.
- **Data Portability (Art. 18, V):** Export data in a structured, interoperable format (e.g., JSON/CSV).
- **Information on Sharing & Consent Revocation (Art. 18, VII–IX):** Clear visibility of third parties receiving data and easy opt-out/revocation.

## 5. Automated Decisions & AI (Art. 20)
- Data subjects have the right to request **review of decisions made solely based on automated processing** (including AI/ML scoring, credit, profiling) that affect their interests, plus clear information on criteria and procedures used (Art. 20, § 1º).
- Sending unmasked PII to external LLM/AI APIs violates **Necessidade (Art. 6º, III)**, **Segurança (Art. 6º, VII)**, and potentially **Transferência Internacional (Art. 33)** if no safeguards exist.

## 6. Retention & Termination of Processing (Arts. 15 & 16)
- Personal data must be **eliminated** after the end of processing (purpose achieved, retention period expired, or consent revoked), except for legal/regulatory obligations, study by research body, transfer to third party, or exclusive controller use **if anonymized** (Art. 16).
- `Soft delete` (`deleted_at` flag) that keeps PII intact indefinitely without a purge/anonymization cron violates **Art. 15 & 16**.

## 7. Security, Incidents & ANPD Resolutions
- **Security Measures (Art. 46):** Encryption in transit (TLS) and at rest, access control (RBAC/least privilege), secret management, and log redaction.
- **Security Incident Notification (Art. 48 & Resolução CD/ANPD nº 15/2024):** Controllers must notify the ANPD and affected data subjects within **3 business days** (*3 dias úteis*) of becoming aware of an incident that may create relevant risk or damage. Systems need audit logs and incident detection/alerting to meet this deadline.
- **International Data Transfers (Art. 33 & Resolução CD/ANPD nº 19/2024):** Sending PII to servers, cloud regions, CDNs, analytics, or AI APIs outside Brazil requires valid transfer mechanisms (adequacy decision, Standard Contractual Clauses / *Cláusulas-Padrão Contratuais*, BCRs, or specific Art. 33 exceptions).
