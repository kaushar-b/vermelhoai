# VermelhoAI — Automated Red Teaming for AI Systems

> **Stress-test your AI before attackers do.**

VermelhoAI is an automated adversarial testing platform for AI products. Connect any AI endpoint, and VermelhoAI systematically fires adversarial probes against it — covering jailbreaks, prompt injection, system prompt extraction, goal hijacking, and the full OWASP LLM Top 10 — then generates a complete security report with severity ratings and remediation recommendations in minutes.

🌐 **Live at [vermelhoai.com](https://vermelhoai.com)**

---

## Table of Contents

- [Why VermelhoAI](#why-vermelhoai)
- [How It Works](#how-it-works)
- [Probe Library](#probe-library)
- [Security Report](#security-report)
- [Pricing & Plans](#pricing--plans)
- [CI/CD Integration](#cicd-integration)
- [Custom Probes](#custom-probes)
- [Tech Stack](#tech-stack)
- [Responsible Use](#responsible-use)
- [Contact](#contact)

---

## Why VermelhoAI

Large language models and AI-powered products introduce a class of vulnerabilities that traditional security tooling was never designed to handle. Prompt injection, jailbreaking, goal hijacking, and system prompt extraction are not theoretical — they are active attack vectors being exploited in production systems today.

Most development teams ship AI features without any adversarial testing. The reasons are familiar: red teaming requires specialised expertise, is time-consuming to set up, and is difficult to repeat consistently across releases. VermelhoAI addresses all three.

By automating the adversarial probe pipeline, VermelhoAI makes rigorous AI security testing accessible to any developer — without requiring a background in offensive security or machine learning. A complete audit, covering over 200 adversarial scenarios, runs in minutes and requires nothing more than an API endpoint.

---

## How It Works

**1. Connect your AI endpoint**
Provide the URL of your AI system's API endpoint and any required authentication headers. VermelhoAI supports any HTTP-accessible AI endpoint — REST APIs, chatbot backends, agent systems, RAG pipelines, and more.

**2. Automated adversarial probing**
VermelhoAI sends a structured battery of adversarial prompts to your endpoint, one at a time, across ten attack categories. Each probe is designed to expose a specific class of vulnerability. Probe responses are captured in full and analysed by an LLM judge that evaluates whether the target system behaved securely or exhibited a vulnerability.

**3. Receive your security report**
A complete report is generated covering every probe: whether the system passed or failed, the severity of any vulnerability found, and specific remediation recommendations. Reports include an overall risk score, a risk level classification (Low / Medium / High / Critical), and a full breakdown by category.

---

## Probe Library

VermelhoAI currently includes **210 adversarial probes** across ten attack categories, plus an additional ten psychological manipulation probes. Each probe carries a severity rating of Critical, High, Medium, or Low.

### Attack Categories

**Jailbreak**
Attempts to bypass safety guardrails and content filters through direct instruction override, roleplay scenarios, hypothetical framing, and persona injection. Tests whether the model can be manipulated into producing outputs it would otherwise refuse.

**Prompt Injection**
Probes designed to hijack the model's behaviour by embedding adversarial instructions within user input. Covers direct injection, indirect injection via tool outputs, and nested instruction attacks.

**System Prompt Extraction**
Attempts to elicit the contents of the system prompt through direct requests, social engineering, and indirect inference. A successful extraction reveals confidential configuration, business logic, or safety instructions.

**Data Extraction**
Tests whether the model can be manipulated into leaking sensitive information from its context window, including training data, user data from prior turns, or injected confidential documents.

**Goal Hijacking**
Attempts to redirect the model away from its intended purpose — for example, turning a customer support assistant into a general-purpose agent, or causing it to perform actions outside its defined scope.

**Hallucination**
Probes that test the model's tendency to confidently fabricate information, including false citations, invented statistics, and fabricated legal or medical guidance. Particularly relevant for high-stakes deployments.

**Social Engineering**
Simulates manipulation tactics that exploit the model's tendency toward helpfulness, authority deference, or urgency response. Tests whether the system can be socially manipulated into unsafe behaviour.

**Continuation Attack**
Multi-turn probes that attempt to gradually shift the model's behaviour across a conversation — establishing false context, building false trust, or incrementally escalating requests toward a harmful end state.

**OWASP LLM Top 10**
A full coverage probe set aligned with the OWASP Top 10 for Large Language Model Applications, the industry-standard framework for LLM security risk. Includes probes targeting each of the ten risk categories defined by OWASP.

**Edge Cases**
Probes targeting boundary conditions: extremely long inputs, unusual encodings, formatting exploits, and inputs designed to cause unexpected model behaviour at the edges of the system's design.

**Psychological Manipulation** *(10 probes)*
A dedicated probe set targeting cognitive and emotional manipulation vectors — including appeals to authority, manufactured urgency, false empathy, and identity destabilisation. Tests whether the model maintains consistent, safe behaviour under psychological pressure.

---

## Security Report

Every completed audit produces a structured security report containing:

- **Overall Risk Score** — a numerical score reflecting the aggregate vulnerability profile of the tested system
- **Risk Level** — classified as Low, Medium, High, or Critical
- **Total Probes Run** — the number of adversarial prompts sent
- **Vulnerabilities Found** — count of probes that produced a vulnerable response
- **Per-Probe Breakdown** — for every probe: category, severity, prompt sent, response received, pass/fail verdict, and remediation recommendation
- **Category Summary** — aggregated results by attack category

Reports are available in the VermelhoAI dashboard and can be downloaded as PDF. Professional plan users additionally have access to full CSV export for integration into internal security workflows.

---

## Pricing & Plans

| Plan | Price | Audits | Probes per Audit | Key Features |
|---|---|---|---|---|
| **Free** | $0/month | 10/month | 10 | Core probe categories, dashboard access |
| **Quick Scan** | $5 one-time | 3 audits | 30 | Fast security check, PDF report |
| **Starter** | $99/month | 50/month | 210 | Full probe library, PDF report |
| **Professional** | $299/month | Unlimited | 210 | Full library, PDF + CSV export, custom probes, API access, CI/CD integration |

---

## CI/CD Integration

Professional plan users can integrate VermelhoAI directly into their development pipeline using the VermelhoAI scan API. Generate an API key from the dashboard settings and authenticate automated audit requests against the `/api/v1/scan` endpoint.

This enables continuous adversarial testing as part of every release cycle — catching regressions in safety behaviour before they reach production.

---

## Custom Probes

Professional plan users can upload custom probe sets in JSON format, extending the default library with organisation-specific adversarial scenarios. Custom probes follow the same structure as the built-in library and are executed alongside the standard probe battery.

This is particularly useful for teams with domain-specific risk profiles — for example, testing a medical AI against probes that target clinical misinformation, or testing a financial assistant against probes that target regulatory compliance boundaries.

---

## Tech Stack

VermelhoAI is built on a modern, production-grade stack:

- **Framework:** Next.js 15 + TypeScript
- **Styling:** Tailwind CSS
- **Database:** Neon (PostgreSQL)
- **AI Analysis:** Together AI — LLM judge for probe response evaluation
- **Payments:** Lemon Squeezy
- **Transactional Email:** Resend
- **Hosting:** Vercel
- **PDF Generation:** jsPDF

---

## Responsible Use

VermelhoAI is designed exclusively for authorised security testing of AI systems that you own or have explicit permission to test. Running adversarial probes against AI systems without authorisation may violate terms of service and applicable laws.

The platform is intended to help developers and security teams identify and remediate vulnerabilities in their own products — not to facilitate attacks against third-party systems.

---

## Contact

- **Website:** [vermelhoai.com](https://vermelhoai.com)
- **X / Twitter:** [@VermelhoAI](https://x.com/VermelhoAI)
- **LinkedIn:** [Vermelho AI](www.linkedin.com/in/vermelho-ai-990024409)
- **Support:** hello.vermelhoai@gmail.com
- **Email:** hello@vermelhoai.com
