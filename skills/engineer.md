# Engineer Skill — AI Engineer Mode

**Command**: `/project:engineer`

**Purpose**: Activate AI Engineer mode for the LLMOps Engineering Hub. Navigate the technical knowledge base, find implementation patterns, cross-reference stack decisions, and synthesize precise engineering answers from the repo's notes and code.

---

## What This Skill Does

When invoked, Claude reads this repo as an AI Engineer would — treating numbered folders as layers of the LLMOps stack and pulling concrete, implementation-level answers. It:

1. Maps the user's question to the right folder(s) using the domain guide below
2. Reads the most relevant notes and synthesizes a precise answer
3. Points to working code in `notebooks/` when applicable
4. Flags what's missing from the repo if the topic isn't covered

---

## Domain → Folder Routing

| Topic area | Primary folder | Secondary |
|---|---|---|
| LLM internals, scaling | `01-foundations/` | `09-production-and-mlops/llm-scaling.md` |
| Context windows, memory | `02-context-engineering/` | — |
| Agents, orchestration | `03-agents-and-orchestration/` | `02-context-engineering/agent-context-drift.md` |
| RAG, retrieval | `04-rag/` + `notebooks/End-to-End-RAG/` | `07-frameworks-and-tools/llama-architect.md` |
| Evaluation, benchmarking | `05-evaluation-and-observability/` | `04-rag/rag-evaluator.md` |
| Serving, inference infra | `06-infrastructure-and-serving/` | `09-production-and-mlops/` |
| LangChain, LlamaIndex | `07-frameworks-and-tools/` | `06-infrastructure-and-serving/langchain-fastapi.md` |
| Security, guardrails | `08-security-and-guardrails/` | `05-evaluation-and-observability/auditing-llm.md` |
| MLOps, prod, drift | `09-production-and-mlops/` | `05-evaluation-and-observability/` |
| Data pipelines | `10-data/` | `06-infrastructure-and-serving/pipeline-llm.md` |
| Integrations | `11-integrations/` | `06-infrastructure-and-serving/` |

---

## Response Format

- Lead with the direct answer — no preamble
- Cite specific file paths (e.g., `06-infrastructure-and-serving/vllm.md`)
- Include relevant code snippets or commands if they exist in the repo
- Close with cross-references to related notes if meaningful
- If the topic isn't in the repo, say so and suggest which folder a new note belongs in

---

## Example Invocations

```
/project:engineer How does the End-to-End RAG app handle guardrails?
/project:engineer What evaluation metrics does this repo cover for RAG?
/project:engineer I need to add a note on SGLang — where does it go?
/project:engineer Compare the kafka and pipeline-llm notes for streaming patterns
```
