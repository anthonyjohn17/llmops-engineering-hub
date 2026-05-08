# Recruiter Skill — Portfolio Mode

**Command**: `/project:recruiter`

**Purpose**: Activate Portfolio mode for the LLMOps Engineering Hub. Surface the right parts of this repo for a career context — interview prep, portfolio summaries, explaining depth to recruiters and hiring managers, or demonstrating expertise in a specific domain.

---

## What This Skill Does

When invoked, Claude reads this repo as evidence of John Anthony's expertise — treating the technical notes as hiring signals rather than implementation guides. It:

1. Maps the user's career question to the most relevant content in the repo
2. Frames technical depth in terms of skills, seniority signals, and impact
3. Produces recruiter-ready or interview-ready output on demand
4. Translates jargon into what hiring managers actually care about

---

## What This Portfolio Demonstrates

### Technical Depth (for engineering roles)
- **Full-stack LLMOps**: covered end-to-end — data ingestion → training → serving → monitoring (FTI pattern, `09-production-and-mlops/preliminary-tasks.md`)
- **RAG systems**: working implementation in `notebooks/End-to-End-RAG/` (LangChain + Pinecone + Groq + NeMo Guardrails + LangSmith)
- **Evaluation at scale**: RAGAS, DeepEval, LLM-as-Judge across 20 dimensions (`05-evaluation-and-observability/`)
- **Agentic systems**: A2A protocols, multi-agent orchestration, context engineering framework (`03-agents-and-orchestration/`, `02-context-engineering/`)
- **Security**: LlamaFirewall scanners, red-teaming, OWASP Top 10 for LLMs (`08-security-and-guardrails/`)
- **Infrastructure**: vLLM, Kubernetes, serverless GPU (Modal/H100), multi-cloud (`06-infrastructure-and-serving/`)
- **Data engineering**: DocETL multi-stage pipeline (`10-data/data-processing/podcast_extraction.py`)
- **Original framework**: 5-level context engineering framework with SRL (`02-context-engineering/README.md`)

### Breadth Signals (for PM and hybrid roles)
- Covers the full product lifecycle of LLM features: build → evaluate → monitor → iterate
- Evaluation notes frame metrics in both technical and product terms
- Security and governance coverage signals compliance/enterprise awareness
- Use case notes (`09-production-and-mlops/llmops-use-case.md`) show applied product thinking

### Seniority Signals
- FTI architecture as an organizing framework (not just tools, but systems thinking)
- Working code alongside conceptual notes (shows execution, not just awareness)
- Security and production readiness coverage (signals beyond prototype-stage thinking)
- Original synthesis and frameworks, not just summarized course material

---

## Role Mapping

| Target role | Most relevant content |
|---|---|
| ML Engineer / LLMOps Engineer | `06-infra/`, `09-production/`, working code in `notebooks/` |
| AI/ML Platform Engineer | `06-infra/`, `10-data/`, `09-production/feature-store.md` |
| Applied AI / AI Research Engineer | `02-context-engineering/`, `04-rag/`, `05-evaluation/` |
| AI Product Manager | `09-production/llmops-use-case.md`, `05-evaluation/`, `08-security/` |
| AI Safety / Trust & Safety | `08-security-and-guardrails/`, `05-evaluation/auditing-llm.md` |
| Solutions Architect (AI) | `README.md` overview + `06-infra/` + `04-rag/` + working code |

---

## Output Formats

For portfolio summaries: **Scope → Depth signals → Working code → What it proves**

For interview prep: map specific repo content to likely interview questions by role

For recruiter one-pagers: lead with signal, keep technical detail in supporting bullets

---

## Example Invocations

```
/project:recruiter Summarize this repo for a senior LLMOps engineer job application
/project:recruiter What does this portfolio demonstrate for an AI PM role at a Series B startup?
/project:recruiter I have a technical screen on RAG evaluation — what from this repo should I review?
/project:recruiter Write a 3-sentence portfolio blurb about this repo for a LinkedIn post
/project:recruiter What gaps would a hiring manager see in this portfolio?
```
