# CLAUDE.md — LLMOps Engineering Hub

## Project Identity

Personal knowledge base and working reference for production LLM engineering. Built and maintained by **John Anthony** (AI engineer · AI PM). ~80+ topic notes across 12 numbered folders covering the full LLMOps stack — foundations through production MLOps.

This is not a single application. It is a structured knowledge system. Treat it like a living technical wiki.

---

## Repository Map

```
01-foundations/              # LLM internals, scaling, stack overview, hardware
02-context-engineering/      # 5-level context framework, SRL, memory, agent drift
03-agents-and-orchestration/ # Agent loops, A2A, multi-agent, planner-executor
04-rag/                      # RAG pipelines, multimodal, custom retrieval steps
05-evaluation-and-observability/ # RAGAS, DeepEval, LLM-as-Judge, Langfuse, MLflow, Arize
06-infrastructure-and-serving/   # vLLM, GPU, Kubernetes, cloud, Kafka, model serving
07-frameworks-and-tools/     # LangChain, LlamaIndex, CLI, project templates
08-security-and-guardrails/  # LlamaFirewall, red-teaming, governance, hallucination
09-production-and-mlops/     # FTI architecture, drift, feature store, scaling, prod readiness
10-data/                     # Preprocessing, DocETL pipeline, data flow
11-integrations/             # Azure, browser ext, third-party platforms
12-reference/                # Articles, worked examples, Linux tooling
notebooks/                   # Working code: End-to-End RAG app, Jupyter experiments
  └── context-engineering/   # SRL visualization + context chaining notebooks
docs/                        # Repo-level planning docs
skills/                      # Skill documentation (mirrored in .claude/commands/)
.claude/commands/            # Active Claude Code project slash commands
```

---

## File Conventions

| Convention | Rule |
|---|---|
| Naming | `lowercase-kebab-case.md` — no underscores, no CamelCase |
| Front-matter | Every `.md` note starts with `---\ntags: [<folder-tag>]\n---` |
| Location | All topic notes live inside a numbered folder — never at repo root |
| Moves | Always use `git mv` — never `mv` — to preserve history |
| New notes | One topic per file; link to related files by path, don't inline dumps |

Front-matter tags by folder:

| Folder | Tag |
|---|---|
| 01-foundations | `foundations` |
| 02-context-engineering | `context-engineering` |
| 03-agents-and-orchestration | `agents-and-orchestration` |
| 04-rag | `rag` |
| 05-evaluation-and-observability | `evaluation-and-observability` |
| 06-infrastructure-and-serving | `infrastructure-and-serving` |
| 07-frameworks-and-tools | `frameworks-and-tools` |
| 08-security-and-guardrails | `security-and-guardrails` |
| 09-production-and-mlops | `production-and-mlops` |
| 10-data | `data` |
| 11-integrations | `integrations` |
| 12-reference | `reference` |

---

## Common Tasks

### Adding a new note

1. Identify the tightest-fit numbered folder
2. Name the file `lowercase-kebab-case.md`
3. Open with front-matter:
   ```yaml
   ---
   tags: [<folder-tag>]
   ---
   ```
4. Write concise, substantive content — links, explanations, code snippets, or architecture notes
5. Update the corresponding table entry in `README.md`

### Finding information

Start with `README.md` — it has direct file paths for every note.

Densest entry points by domain:
- **Evaluation stack** → `05-evaluation-and-observability/README.md`
- **Context engineering** → `02-context-engineering/README.md`
- **FTI architecture end-to-end** → `09-production-and-mlops/preliminary-tasks.md`
- **Working RAG code** → `notebooks/End-to-End-RAG/rag.py`
- **Security/guardrails** → `08-security-and-guardrails/llm-security.md`

### Updating the README

- Keep the directory tree in `## Repository Structure` in sync with actual folders
- The `## Topic Coverage` tables must use exact file paths from the numbered folders
- Section headers follow the `### NN — Name` pattern matching folder numbers

---

## Working Code Locations

| File | What It Does |
|---|---|
| `notebooks/End-to-End-RAG/rag.py` | RAG class: LangChain + Pinecone + Groq (LLaMA-3-70B) + NeMo Guardrails |
| `notebooks/End-to-End-RAG/app.py` | Streamlit UI over the RAG class |
| `10-data/data-processing/podcast_extraction.py` | DocETL: split → parallel map → resolve → reduce → JSON output |
| `notebooks/context-engineering/SLR.ipynb` | Semantic Role Labeling stemma visualization |
| `notebooks/context-engineering/Use_Case.ipynb` | Context chaining meeting analysis use case |

---

## Architecture North Star — FTI

The conceptual backbone is the **Feature–Training–Inference (FTI)** pipeline architecture. When deciding where a topic belongs, map it:

```
Data Sources → [10-data] Feature Pipeline → Feature Store → [09-production] Training Pipeline → Model Registry
                                                ↓                                                      ↓
                                           [04-rag] Vector DB ──────────────────── [06-infra] Inference Pipeline
                                                                                              ↓
                                                              [05-eval] Monitoring / Alerting / Evaluation
```

Security (`08`) wraps the entire inference layer. Agents (`03`) sit above the inference layer.

---

## Available Skills

Invoke in Claude Code with `/project:<name> <your question>`:

| Command | Mode | Use For |
|---|---|---|
| `/project:engineer` | AI Engineer | Technical navigation, implementation patterns, stack decisions |
| `/project:pm` | AI PM | Product specs, tradeoff analysis, LLM feature framing |
| `/project:recruiter` | Portfolio | Portfolio summaries, interview prep, hiring signal extraction |

Skill files: `skills/` (docs) and `.claude/commands/` (active commands).

---

## What Not To Do

- Do not create `.md` files at the repo root (only `README.md`, `CLAUDE.md`, `AGENTS.md`, `LICENSE`)
- Do not use `mv` for file moves — use `git mv`
- Do not add comments explaining *what* a note covers — the filename and front-matter handle that
- Do not merge topic notes unless they are true duplicates (check content before assuming)
