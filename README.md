
# EU AI Act Compliance & Responsible AI Governance

### A Multi-Tier Regulatory and Technical Compliance Case Study

**Author:** Bergson C. Laguerre

![AI Governance](https://img.shields.io/badge/AI-Governance-174A7E)
![EU AI Act](https://img.shields.io/badge/EU-AI%20Act-003399)
![NIST](https://img.shields.io/badge/NIST-AI%20RMF-276749)
![Security](https://img.shields.io/badge/OWASP-GenAI%20Security-555555)
![Guardrails](https://img.shields.io/badge/NVIDIA-NeMo%20Guardrails-76B900)
![Status](https://img.shields.io/badge/Status-Case%20Study-blue)

## Executive Summary

Integrating large language models into enterprise
applications introduces regulatory, technical, and
operational challenges that extend beyond model
performance.

This portfolio examines how an enterprise SaaS
provider can translate the requirements of the
EU Artificial Intelligence Act into practical
governance controls, technical safeguards, human
oversight mechanisms, and audit documentation.

The case study focuses on two operational modules:

- AI-assisted recruitment, resume parsing,
  candidate scoring, and interview scheduling.
- Customer sentiment evaluation and conversational
  AI-powered customer support.

[Read the complete regulatory compliance dossier](source/eu-ai-act-compliance-dossier.pdf)

## Business and Regulatory Challenge

The integration of a general-purpose foundation
model into enterprise applications creates multiple
layers of regulatory responsibility.

The recruitment module introduces risks associated
with automated candidate evaluation, discrimination,
data protection, and employment-related decisions.

The conversational interface introduces transparency,
security, privacy, and AI interaction disclosure
requirements.

The objective is to address these challenges through
a coordinated legal, technical, and operational
governance framework.

## Regulatory Classification

| System Component | Regulatory Basis | Classification |
|---|---|---|
| Recruitment and candidate screening | Annex III, 4(a) | High-risk AI system |
| Conversational interface | Article 50(1) | Transparency obligations |
| Foundation LLM | Chapter V, Articles 53-55 | Role-dependent GPAI obligations |
| Auditing and monitoring | Articles 12 and 72 | Lifecycle governance requirements |

GPAI obligations depend on the organization's
actual role as a model provider or downstream
system provider. Article 55 applies to GPAI
models presenting systemic risk.

## Proposed System Architecture

The platform uses a hybrid architecture combining
a foundation LLM with an enterprise orchestration
layer, API endpoints, retrieval-augmented generation,
and structured prompt-based evaluations.

```mermaid
flowchart TD
    A[Enterprise SaaS Platform]
    A --> B[HR Recruitment Engine]
    A --> C[Customer Interaction Module]
    B --> D[Enterprise Orchestration]
    C --> D
    D <--> E[Foundation LLM]
    D <--> F[RAG Knowledge Base]
    G[NeMo Guardrails] -.-> D
    G -.-> E
    G -.-> F
    B --> H[Human Hiring Manager]
    D -.-> I[Audit Logging]
    I --> J[Post-Market Monitoring]
```

This diagram represents the proposed architecture
and cross-cutting governance controls.

## Governance and Security Frameworks

| Framework | Application |
|---|---|
| EU AI Act | Regulatory classification and conformity |
| NIST AI RMF | Continuous AI risk management |
| OECD AI Principles | Trustworthiness and accountability |
| OWASP GenAI Security | LLM vulnerability assessment |
| OWASP AI Exchange | Security and governance controls |
| NVIDIA NeMo Guardrails | Programmable runtime safety |
| LF AI & Data Foundation | AI infrastructure governance |

## Five-Layer Guardrails Architecture

The proposed architecture uses NVIDIA NeMo
Guardrails to address risks throughout the AI
interaction lifecycle.

| Guardrail | Purpose |
|---|---|
| Input Rails | Prompt injection detection and PII masking |
| Dialog Rails | Topic restrictions and conversational policy |
| Retrieval Rails | Knowledge validation and tenant isolation |
| Output Rails | Factuality and discriminatory language screening |
| Execution Rails | Validation of tool and API interactions |

These controls are intended to reduce identified
risks. Their effectiveness requires implementation
and verification.

## Human Oversight and Accountability

The governance design retains human responsibility
for consequential recruitment decisions.

Proposed oversight mechanisms include:

- Human review of candidate recommendations.
- Confirmation before final candidate rejection.
- Human intervention and override mechanisms.
- Documentation of hiring manager decisions.
- User-facing transparency and assistance pathways.

## Technical Conformity

The dossier addresses the following regulatory areas:

- Article 9: Risk management.
- Article 10: Data governance and quality.
- Article 11: Technical documentation.
- Article 12: Automated logging.
- Article 13: Transparency and instructions for use.
- Article 14: Human oversight.
- Article 15: Accuracy, robustness and cybersecurity.
- Articles 72-73: Monitoring and incident reporting.

## Governance Implementation Roadmap

### Phase 1: Legal and Architectural Scoping

Determine applicable obligations, establish
regulatory classifications, and address copyright,
training data transparency, and AI disclosures.

### Phase 2: Technical Compliance Integration

Integrate risk management, programmable guardrails,
automated logging, and technical documentation.

### Phase 3: Verification and Conformity Assessment

Conduct security testing, independent bias audits,
and applicable conformity assessment activities.

Finalize monitoring, incident management,
registration, and CE marking requirements
where applicable.

## Explore the Portfolio

| Directory | Description |
|---|---|
| [Documentation](docs/) | Regulatory and technical assessments |
| [Architecture Diagrams](diagrams/) | System and governance visualizations |
| [UX Wireframes](ux-wireframes/) | Article 50 transparency concepts |
| [Governance Templates](templates/) | Reusable assessment artifacts |
| [Source Document](source/) | Complete regulatory compliance dossier |

## My Contribution

- Developed a multi-tier regulatory classification.
- Mapped regulatory obligations to technical controls.
- Designed a proposed five-layer safety architecture.
- Defined technical conformity and audit requirements.
- Developed AI transparency and disclosure concepts.
- Established a phased governance implementation roadmap.

## Project Scope and Limitations

This portfolio is a regulatory and technical
governance case study.

The architecture, controls, and implementation
roadmap are proposed designs. Production deployment,
control effectiveness, and regulatory conformity
have not been independently verified.

Illustrative training data figures require validation
against actual records.

OWASP identifiers follow the 2023-2024 numbering
used in the source dossier.

## Regulatory and Technical References

- [EU Artificial Intelligence Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [OECD AI Principles](https://oecd.ai/en/ai-principles)
- [OWASP GenAI Security Project](https://genai.owasp.org/)
- [OWASP AI Exchange](https://owaspai.org/)
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)
- [LF AI & Data Foundation](https://lfaidata.foundation/)

## About the Author

Bergson C. Laguerre

AI Engineering | Conversational AI | Responsible AI |
AI Governance | Prompt Engineering | Enterprise Automation

This portfolio reflects my approach to connecting
regulatory requirements, technical implementation,
human-centered design, and enterprise AI governance.
