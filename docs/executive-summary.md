
# Executive Context and System Architecture

Author: Bergson C. Laguerre

## Executive Context

The integration of large language models into
enterprise SaaS platforms introduces complex
regulatory, legal, and operational responsibilities.

This case study establishes a proposed compliance
and governance framework for an enterprise SaaS
platform deploying general-purpose AI capabilities
across recruitment and customer interaction workflows.

The objective is to translate the requirements of
Regulation (EU) 2024/1689 into actionable technical,
organizational, and operational controls.

## System Architecture

The platform uses a hybrid architecture in which
a high-capacity conversational LLM serves as the
underlying foundation model.

API endpoints connect the model to a proprietary
enterprise orchestration layer that routes data
through separate operational pipelines.

### HR Recruitment and Candidate Screening

The recruitment engine processes:

- Applicant resumes.
- Cover letters.
- Structured assessment responses.

Retrieval-augmented generation and structured
prompt-based evaluations support the generation of:

- Candidate summaries.
- Job-fit scores.
- Shortlisting recommendations.

Human hiring managers retain responsibility for
consequential recruitment decisions.

### Customer Sentiment and Interaction

The customer interaction module uses a real-time
conversational chatbot to provide end-user support
and classify sentiment.

The system analyzes the tone and primary intent
of user queries to support automated assistance.

## Governance Objectives

The proposed governance framework addresses:

- Regulatory classification and applicability.
- Algorithmic bias and discrimination.
- Data protection and copyright compliance.
- LLM security vulnerabilities.
- Human oversight and accountability.
- AI interaction transparency.
- Automated logging and auditability.
- Post-market monitoring.

## Supporting Frameworks

- EU Artificial Intelligence Act.
- NIST AI Risk Management Framework.
- OECD AI Principles.
- OWASP GenAI Security Project.
- OWASP AI Exchange.
- NVIDIA NeMo Guardrails.

These frameworks support regulatory compliance
activities but do not independently establish
legal conformity.

## Source

[Complete Regulatory Compliance Dossier](../source/eu-ai-act-compliance-dossier.pdf)

Executive Context and System Architecture Overview,
page 1.
