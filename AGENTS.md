# AGENTS.md — LLMOps Engineering Hub

## What This Repo Is

A structured personal knowledge base for production LLM engineering, built by **John Anthony** (AI engineer · AI PM). ~80+ topic notes organized into 12 numbered folders covering the complete LLMOps stack. This is not a single application — it is a living technical reference system.

---

## Repo Map

| Folder | Contents |
|---|---|
| `01-foundations/` | LLM internals, Transformer architectures, RLHF, scaling, hardware stack |
| `02-context-engineering/` | 5-level context framework, Semantic Role Labeling, memory systems, agent drift |
| `03-agents-and-orchestration/` | Agent loops, A2A protocol, multi-agent systems, planner-executor patterns |
| `04-rag/` | RAG pipelines, multimodal retrieval, custom reranking steps |
| `05-evaluation-and-observability/` | RAGAS, DeepEval, LLM-as-Judge, Langfuse, MLflow, Arize Phoenix |
| `06-infrastructure-and-serving/` | vLLM, GPU selection, Kubernetes, cloud (AWS/Azure/GCP), Kafka, model serving |
| `07-frameworks-and-tools/` | LangChain, LlamaIndex, CLI tooling, project templates |
| `08-security-and-guardrails/` | LlamaFirewall, red-teaming, OWASP Top 10 for LLMs, governance |
| `09-production-and-mlops/` | FTI architecture, drift detection, feature store, prod readiness checklist |
| `10-data/` | Data preprocessing, DocETL multi-stage pipeline, data flow patterns |
| `11-integrations/` | Azure, Chrome extensions, third-party platforms |
| `12-reference/` | Curated articles, worked examples, Linux tooling |
| `notebooks/` | Working code: End-to-End RAG app, context engineering experiments |
| `docs/` | Repo-level planning docs |
| `skills/` | Project skill definitions for Claude Code |

---

## Key Files for Orientation

| File | Why It Matters |
|---|---|
| `README.md` | Full topic index — direct paths to every note with descriptions |
| `02-context-engineering/README.md` | Deepest single file: 5-level context framework with full working code |
| `05-evaluation-and-observability/README.md` | Evaluation stack: RAGAS, DeepEval, LangSmith, custom metrics |
| `09-production-and-mlops/preliminary-tasks.md` | FTI architecture end-to-end with LLM Twin project |
| `notebooks/End-to-End-RAG/` | Only complete runnable application in the repo |
| `10-data/data-processing/podcast_extraction.py` | DocETL multi-stage pipeline (split → map → resolve → reduce) |

---

## Content Conventions

- **Filenames**: `lowercase-kebab-case.md` — no underscores, no CamelCase
- **Front-matter**: Every note has `---\ntags: [<category>]\n---` as its first block
- **Scope**: One topic per file; cross-reference by path, don't inline entire other notes
- **Style**: Concise and link-dense — this is a reference, not a tutorial

---

## Working Code

```
notebooks/End-to-End-RAG/rag.py                 LangChain + Pinecone + Groq + NeMo Guardrails
notebooks/End-to-End-RAG/app.py                 Streamlit UI
10-data/data-processing/podcast_extraction.py   DocETL pipeline (gpt-4o-mini)
notebooks/context-engineering/SLR.ipynb         Semantic Role Labeling visualization
notebooks/context-engineering/Use_Case.ipynb    Context chaining meeting analysis
```

---

## Architecture Backbone — FTI

All content maps to the **Feature–Training–Inference** pipeline pattern:

- **Feature pipeline** (`10-data/`, `09-production-and-mlops/feature-store.md`) — ingest, chunk, embed, store
- **Training pipeline** (`01-foundations/`, `09-production-and-mlops/`) — fine-tune, track, register
- **Inference pipeline** (`04-rag/`, `06-infrastructure-and-serving/`, `08-security-and-guardrails/`) — serve, retrieve, guard, monitor

---

## Agent Guidance

**Reading**: Start with `README.md` for orientation, then navigate directly to numbered folders.

**Writing new notes**:
1. Pick the tightest-fit numbered folder
2. Use `lowercase-kebab-case.md` filename
3. Add front-matter with the folder's tag
4. Update `README.md` topic table

**Moving files**: Always `git mv` — never `mv` — to preserve git history.

**Do not**:
- Create `.md` files at repo root (only `README.md`, `CLAUDE.md`, `AGENTS.md`, `LICENSE` belong there)
- Assume two similarly-named files are duplicates without reading both
- Skip front-matter on new notes
