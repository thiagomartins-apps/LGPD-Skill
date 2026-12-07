# Privacy Compliance Auditor — LGPD, GDPR, CCPA/CPRA & APAC (`privacy-compliance-auditor`) 🛡️🤖

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: Agent Skills](https://img.shields.io/badge/Standard-Agent%20Skills%20(SKILL.md)-10b981.svg)](SKILL.md)

**English** | [Português (Brasil)](#-português-brasil)

---

## 🌍 English

An agent-agnostic, interactive privacy and data protection compliance Skill built on the open **Agent Skills (`SKILL.md`)** standard (compatible with **Agensi.io**, Claude Code, Cursor, Codex, Gemini CLI, and Antigravity).

It audits source code, databases, APIs, frontend consent/GPC/cookies, DevOps/CI-CD configs, and AI/LLM integrations against **Brazil's LGPD**, **EU's GDPR**, **US CCPA/CPRA**, and **APAC & Oceania** frameworks (Australia, Singapore, Japan, India, China).

### ✨ Key Features
- **Multi-LLM & Agent-Agnostic:** Pure `SKILL.md` + `references/` + `assets/` architecture with progressive disclosure and zero vendor lock-in.
- **100% Assisted Workflow (Read-Only by Default):** The agent groups gaps into logical stages and **never edits code or schemas without your explicit approval**.
- **Up-to-Date Regulatory Coverage:**
  - **LGPD (Brazil):** Personal & sensitive data (Art. 5), legal bases (Arts. 7 & 11), data subject rights (Art. 18), retention/deletion (Arts. 15–16), automated decisions/AI (Art. 20), security & **ANPD Res. 15/2024** (3-business-day breach notification) & **ANPD Res. 19/2024** (international transfers).
  - **GDPR (EU):** Arts. 4–9, data subject rights & right to erasure (Arts. 15–22), Privacy by Design (Art. 25), security & 72h breach notification (Arts. 32–34), Chapter V international transfers.
  - **CCPA/CPRA (US):** Personal & Sensitive PI (§ 1798.140), consumer rights (Know/Delete/Correct/Opt-Out/Limit SPI), **Global Privacy Control (`Sec-GPC`)**, AdTech sharing opt-outs, and reasonable security (§ 1798.150).
  - **APAC & Oceania:** Australia (Privacy Act 1988 / APPs & NDB), Singapore (PDPA & 3-day breach notice), Japan (APPI), India (DPDP Act 2023), and China (PIPL & data localization).
- **AI/LLM & DevOps Security:** Detects unmasked PII sent to external LLM APIs, unredacted request logs, missing deletion/portability flows, pre-consent trackers, and hardcoded secrets.
- **Visual HTML Compliance Report:** Generates a standalone HTML report structured by the Data Lifecycle (Collection, Retention, Processing, Sharing, Deletion).

### 📂 Structure
```text
.
├── SKILL.md                          # Main skill definition (YAML frontmatter + instructions)
├── references/
│   ├── lgpd-brazil.md                # LGPD + MCTI + ANPD Res. 15/2024 & 19/2024
│   ├── gdpr-eu.md                    # GDPR (EU 2016/679)
│   ├── us-ccpa-cpra.md               # US CCPA/CPRA (California & US state baseline)
│   ├── apac-oceania.md               # APAC & Oceania (AU APPs, SG PDPA, JP APPI, IN DPDP, CN PIPL)
│   └── technical-checklist.md        # Layer-by-layer technical audit checklist
├── assets/
│   └── report-template.html          # Standalone HTML compliance report template
├── LICENSE                           # MIT License
└── README.md
```

### 📦 Installation & Usage
1. Install via **Agensi.io** or copy this repository folder (`SKILL.md`, `references/`, `assets/`) into your agent's skills directory (e.g., `.claude/skills/privacy-compliance-auditor/`, `.cursor/skills/`, or `~/.gemini/antigravity/skills/`).
2. Ask your agent in natural language:
   - **Interactive selection (recommended for token efficiency):** `"Audit ./src for privacy compliance"` — the agent will ask which region you want (**Brazil / LGPD**, **EU / GDPR**, **US / CCPA-CPRA**, **APAC & Oceania**, or **Global**) and load only the corresponding reference.
   - **Direct regulation:** `"Audit ./src for LGPD compliance"`, `"Run a GDPR privacy audit on ./src"`, `"Audit ./src for CCPA/CPRA"`, or `"Audit ./src for Singapore PDPA / Australia APPs"`.
3. Review each proposed stage and reply **Approve** (`Aprovar`) or **Reject** (`Recusar`).

---

## 🇧🇷 Português (Brasil)

Uma Skill interativa e agnóstica de agente para auditoria de privacidade e proteção de dados, construída no padrão aberto **Agent Skills (`SKILL.md`)** (compatível com **Agensi.io**, Claude Code, Cursor, Codex, Gemini CLI e Antigravity).

Ela audita código-fonte, bancos de dados, APIs, fluxos de consentimento/GPC/cookies no front-end, configurações de DevOps/CI-CD e integrações com IA/LLMs com foco na **LGPD (Brasil)**, **GDPR (UE)**, **CCPA/CPRA (EUA)** e **Ásia-Pacífico & Oceania (Austrália, Singapura, Japão, Índia e China)**.

### ✨ Funcionalidades
- **Compatível com Qualquer LLM:** Estrutura padrão `SKILL.md` + `references/` + `assets/`, com *progressive disclosure* e sem dependência de plataforma específica.
- **Fluxo 100% Assistido (Somente Leitura por Padrão):** O agente agrupa as inconformidades por etapas e **nunca altera arquivos ou schemas sem sua aprovação explícita**.
- **Base Regulatória Atualizada:**
  - **LGPD (Brasil):** Dados pessoais e sensíveis (Art. 5º), bases legais (Arts. 7º e 11), direitos dos titulares (Art. 18), retenção e eliminação (Arts. 15–16), decisões automatizadas/IA (Art. 20), segurança e **Resolução CD/ANPD nº 15/2024** (incidentes em 3 dias úteis) e **Resolução CD/ANPD nº 19/2024** (transferência internacional).
  - **GDPR (UE):** Arts. 4–9, direitos dos titulares e esquecimento (Arts. 15–22), *Privacy by Design* (Art. 25), segurança e notificação em 72h (Arts. 32–34), transferência internacional (Capítulo V).
  - **CCPA/CPRA (EUA):** PI e Sensitive PI (§ 1798.140), direitos do consumidor (acesso, exclusão, correção, opt-out de venda/compartilhamento), suporte a **Global Privacy Control (`Sec-GPC`)** e segurança razoável (§ 1798.150).
  - **Ásia-Pacífico & Oceania:** Austrália (Privacy Act / APPs & NDB), Singapura (PDPA), Japão (APPI), Índia (DPDP Act 2023) e China (PIPL e localização de dados).
- **Segurança em IA/LLMs e DevOps:** Detecta envio de PII sem mascaramento para APIs de LLMs, logs expondo dados brutos, ausência de exclusão/portabilidade, rastreadores disparando antes do consentimento e segredos *hardcoded*.
- **Relatório Visual em HTML:** Gera um relatório HTML autocontido organizado pelo Ciclo de Vida dos Dados (Coleta, Retenção, Processamento, Compartilhamento e Eliminação).

### 🛠️ Como Usar
1. Instale pelo marketplace **Agensi.io** ou copie esta pasta (`SKILL.md`, `references/`, `assets/`) para o diretório de skills do seu agente.
2. Peça ao agente em linguagem natural:
   - **Seleção interativa (economiza tokens):** `"Audite a pasta ./src buscando conformidade de privacidade"` — o agente perguntará a região desejada (**Brasil / LGPD**, **UE / GDPR**, **EUA / CCPA-CPRA**, **APAC & Oceania** ou **Global**) e carregará apenas a referência correspondente.
   - **Direto por legislação:** `"Audite ./src para LGPD"`, `"Faça uma auditoria GDPR em ./src"`, `"Audite ./src para CCPA/CPRA"` ou `"Audite ./src para Singapura PDPA / Austrália APPs"`.
3. Analise cada etapa proposta e responda **Aprovar** ou **Recusar**.

---

## 📝 License & Credits / Licença e Créditos
- **Author / Autor:** Thiago Martins
- **License / Licença:** [MIT License](LICENSE)
- **Official Knowledge Sources / Fontes Oficiais:** Guia de Proteção de Dados Pessoais (MCTI), Lei nº 13.709/2018 (LGPD), Resoluções CD/ANPD nº 15/2024 e nº 19/2024, Regulamento Geral sobre a Proteção de Dados da União Europeia (Regulamento UE 2016/679), California Consumer Privacy Act / Privacy Rights Act (CCPA/CPRA), Australia Privacy Act 1988 (APPs), Singapore PDPA, Japan APPI, India DPDP Act 2023 e China PIPL.
