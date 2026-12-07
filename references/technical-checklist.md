# Technical Privacy & Security Audit Checklist

Use this checklist across all layers of the target codebase. Adapt search patterns to the project's language and stack.

---

## 1. Code, APIs & Logging (Processing & Sharing)
- **Unredacted Logs:** Search for `console.log`, `logger.*`, `print(`, `Debug.Log`, `System.out.println` logging full request objects (`req.body`, `request.json`, `ctx.request`), user objects, tokens, or stack traces containing PII.
- **PII / Sensitive Keys in Code:** Search for patterns like `cpf`, `cnpj`, `rg`, `ssn`, `passport`, `email`, `phone`, `telefone`, `address`, `endereco`, `birth_date`, `data_nascimento`, `password`, `senha`, `biometri`, `health`, `saude`, `cid`, `race`, `religion`.
- **Over-fetching / Over-sharing in APIs:** Check DTOs, GraphQL resolvers, and REST responses returning full database entities (`SELECT *`, returning `passwordHash`, internal IDs, or unnecessary PII to the frontend).
- **Missing Data Subject Rights Flows:** Check if endpoints/jobs exist for **data export** (portability), **account/data deletion** (hard delete or irreversible anonymization), and **consent withdrawal**.

## 2. Database & Retention (Collection, Retention & Deletion)
- **Unencrypted PII/Sensitive Columns:** Inspect SQL migrations, Prisma/TypeORM/Sequelize/SQLAlchemy/Mongoose schemas for sensitive data stored in plaintext without application-level encryption or hashing (for passwords, use `argon2`/`bcrypt`, never `MD5`/`SHA1`).
- **Indefinite Retention / Soft Delete Trap:** Check for `deleted_at` or `is_deleted` flags without scheduled anonymization/purge jobs (`cron`, TTL indexes, lifecycle policies).
- **Excessive Collection:** Check signup/onboarding forms and schemas collecting sensitive or unnecessary fields without clear purpose.
- **Missing Audit Trails:** Verify if access/changes to sensitive data and consent changes (timestamp, version, IP/origin) are logged for accountability.

## 3. Frontend, Cookies & Consent (Collection)
- **Trackers Firing Before Consent:** Check `<script>` tags, Google Analytics/GTM, Meta Pixel, Hotjar, Mixpanel, or Sentry initialized before explicit user consent.
- **Consent UX & US Opt-Out Anti-patterns:** Check for pre-checked checkboxes (`checked={true}` / `defaultChecked`), missing granular cookie categories, missing "Reject All" / withdrawal options, or missing **"Do Not Sell or Share My Personal Information"** / **"Limit the Use of My Sensitive Personal Information"** controls (CCPA/CPRA).
- **Global Privacy Control (GPC):** Check if frontend/middleware detects and honors `navigator.globalPrivacyControl` and the `Sec-GPC: 1` HTTP header to automatically suppress AdTech/cross-context sharing (CCPA/CPRA Regs § 7025).
- **Client-Side Storage Exposure:** Check `localStorage` / `sessionStorage` storing unencrypted PII, JWTs with PII payloads, or sensitive tokens (prefer `HttpOnly`, `Secure`, `SameSite` cookies for session tokens).

## 4. DevOps, CI/CD & Secrets (Security)
- **Hardcoded Secrets:** Inspect `Dockerfile`, `docker-compose.yml`, `.env*`, `.github/workflows/*`, `gitlab-ci.yml`, Terraform/K8s manifests, and config files for literal `POSTGRES_PASSWORD`, `DATABASE_URL`, `JWT_SECRET`, `API_KEY`, `AWS_SECRET_ACCESS_KEY`, private keys (`BEGIN PRIVATE KEY`), or bearer tokens.
- **Insecure Infrastructure Defaults:** Check for public cloud buckets (`ACL: public-read`), unencrypted database volumes, exposed DB ports (`0.0.0.0:5432`), or missing TLS/HTTPS enforcement.
- **Sensitive Files Tracked in Git:** Check `.gitignore` to ensure `.env`, `.env.production`, `*.pem`, `*.key`, and database dumps (`*.sql`, `*.dump`) are ignored.

## 5. AI / LLM Integrations & Cross-Border Transfers (Sharing & Automated Decisions)
- **Unmasked PII Sent to External LLMs/APIs:** Inspect calls to OpenAI, Anthropic, Gemini, third-party analytics, or webhook integrations to see if raw PII (`cpf`, `email`, `name`, health/financial records) is sent in prompts without anonymization/pseudonymization.
- **Cross-Border Region & Data Localization:** Check cloud provider regions (`us-east-1`, `eu-west-1`, `sa-east-1`, `ap-southeast-1`, `cn-north-1`), bucket locations, and third-party SaaS endpoints against **ANPD Res. 19/2024** (LGPD), **GDPR Chapter V**, **Australia APP 8 / Singapore PDPA s.26 / Japan APPI Art. 28**, or **China PIPL Arts. 38–40** (mandatory mainland China storage for qualifying entities).
- **Automated Decision Transparency:** If ML/AI models make automated decisions affecting users (credit, hiring, pricing, moderation), check for human-review/appeal mechanisms (LGPD Art. 20 / GDPR Art. 22).
