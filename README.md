# LLMOps Engineering Hub

> **John Anthony** · [github.com/anthonyjohn17](https://github.com/anthonyjohn17)

A comprehensive knowledge base and working reference for building, deploying, and operating Large Language Models in production. Built as a personal study system alongside the DeepLearning.AI LLMOps course and extended continuously with production engineering notes, curated research, working code, and architecture patterns across the full LLM lifecycle.

---

## What This Repo Is

This is not a single project — it is a structured knowledge system for LLM engineering. It contains:

- **~80 topic-specific markdown notes** covering every layer of the LLMOps stack
- **Working Python scripts and notebooks** for RAG, data processing, and automation
- **Architecture diagrams and references** drawn from production ML systems
- **Curated external links** to frameworks, papers, benchmarks, and tooling

The organizing principle is the **Feature–Training–Inference (FTI) architecture**: a production pattern where the ML system is split into three decoupled pipelines — each with clear inputs, outputs, and ownership.

---

## Repository Structure

```
llmops-engineering-hub/
├── 01-foundations/              # Core LLM concepts, stack, OS, course notes
├── 02-context-engineering/      # Context windows, rot, memory, agent drift
│   └── README.md                # 5-level framework, SRL, context chaining + code
├── 03-agents-and-orchestration/ # Agentic patterns, A2A, multi-agent, planners
├── 04-rag/                      # RAG pipelines, multimodal RAG, custom steps
├── 05-evaluation-and-observability/  # Benchmarking, judges, tracing tools
│   └── README.md                # RAGAS, DeepEval, LangSmith, custom metrics
├── 06-infrastructure-and-serving/   # GPUs, Kubernetes, cloud, model serving
│   └── model-serving/           # vLLM, Triton, TorchServe, multi-model
├── 07-frameworks-and-tools/     # LangChain, LlamaIndex, CLI tools, templates
├── 08-security-and-guardrails/  # Safety, red-teaming, hallucination, governance
├── 09-production-and-mlops/     # Prod design, testing, scaling, drift, use cases
├── 10-data/                     # Data prep, cleaning, flow, datasets
│   └── data-processing/         # DocETL podcast pipeline (podcast_extraction.py)
├── 11-integrations/             # Azure, Chrome ext, third-party tools/UIs
├── 12-reference/                # Articles, examples, Linux notes, reusability
├── notebooks/                   # Working code (kept together for Jupyter workflow)
│   ├── End-to-End-RAG/          # Full RAG app (LangChain + Pinecone + NeMo Guardrails)
│   │   ├── rag.py               # RAG class with Groq LLM + Pinecone + guardrails
│   │   ├── app.py               # Streamlit interface
│   │   ├── config/              # NeMo Guardrails config and prompts
│   │   └── requirements.txt
│   ├── context-engineering/     # SRL visualization, context chaining experiments
│   ├── automation.ipynb
│   ├── data_prep.ipynb
│   ├── llama_agents_with_ollama.ipynb
│   └── prediction.ipynb
└── docs/                        # Repo-level meta docs
```

---

## Core Architecture: FTI Pipelines

The repo is organized around a three-pipeline production ML architecture:

### Feature Pipeline
Ingests raw data (articles, posts, code, transcripts), cleans and chunks it, generates embeddings, and stores artifacts in a feature store and vector database. Handles training-serving skew by versioning features at the point of creation.

### Training Pipeline
Consumes instruction datasets from the feature store, fine-tunes LLMs (7B–70B parameters across Mistral, LLaMA, GPT families), tracks experiments, and stores model candidates in a model registry. Supports continuous training triggered by new dataset availability.

### Inference Pipeline
Loads fine-tuned models from the model registry, performs real-time vector search for RAG, exposes a REST API, and routes all interactions through a prompt monitoring system for observability and feedback loops.

```
Data Sources → Feature Pipeline → Feature Store → Training Pipeline → Model Registry
                                       ↓                                    ↓
                                  Vector DB ──────────────────── Inference Pipeline → REST API
                                                                        ↓
                                                            Prompt Monitoring / Alerting
```

---

## Topic Coverage

### 01 — Foundations

| File | Contents |
|---|---|
| `01-foundations/ingredients-llm.md` | Pre-training data, tokenization, learning objectives, Transformer architectures (encoder-only, encoder-decoder, decoder-only), RLHF, instruction fine-tuning |
| `01-foundations/llm-stack.md` | Full LLM technology stack overview |
| `01-foundations/llm-os.md` | LLM OS concept and architecture |
| `01-foundations/llm-course.md` | Course resources and structured learning paths |
| `01-foundations/chips-to-apps.md` | Hardware-to-application stack overview |
| `01-foundations/llm-develops.md` | LLM development patterns |
| `01-foundations/automl.md` | AutoML patterns for LLM workflows |

### 02 — Context Engineering

| File | Contents |
|---|---|
| `02-context-engineering/README.md` | 5-level context framework (zero → semantic blueprint), Semantic Role Labeling, context chaining with full working code using OpenAI GPT-5 |
| `02-context-engineering/context-rot.md` | Context decay and drift in long-running agent loops |
| `02-context-engineering/memory-usage.md` | Memory management patterns for conversational LLMs |
| `02-context-engineering/agent-context-drift.md` | Context drift in long-running agentic loops |
| `02-context-engineering/articles.md` | Curated context engineering reading list |
| `02-context-engineering/useful-repos.md` | Reference implementations |

### 03 — Agents & Orchestration

| File | Contents |
|---|---|
| `03-agents-and-orchestration/agentic-orchestration.md` | Agent loop architecture: goal intake → dynamic action selection → progress monitoring |
| `03-agents-and-orchestration/ai-orchestration.md` | VectorDB architectures, memory systems, prompt engineering, plug-in patterns |
| `03-agents-and-orchestration/a2a-prot.md` | Agent-to-Agent (A2A) communication protocol |
| `03-agents-and-orchestration/app-agent.md` | Agent application patterns |
| `03-agents-and-orchestration/unified-agent-llm.md` | Unified agent framework patterns |
| `03-agents-and-orchestration/planner-execute-llm.md` | Planner-executor agent architectures |
| `03-agents-and-orchestration/interactive-llm-chat.md` | Conversational agent design |
| `03-agents-and-orchestration/ai-agent-framework.md` | Framework comparison (LangChain, LlamaIndex, CrewAI, AutoGen) |
| `03-agents-and-orchestration/conversational-modeling.md` | Conversational AI modeling patterns |

### 04 — RAG (Retrieval-Augmented Generation)

| File | Contents |
|---|---|
| `notebooks/End-to-End-RAG/` | Full working RAG: LangChain + OpenAI embeddings + Pinecone + Groq (LLaMA-3-70B) + NeMo Guardrails + LangSmith tracing |
| `04-rag/multimodal-rag.md` | Vision + text retrieval patterns |
| `04-rag/rag-evaluator.md` | RAG-specific evaluation metrics |
| `04-rag/custom-rag-steps.md` | Custom retrieval and reranking pipeline steps |

### 05 — Evaluation & Observability

| File | Contents |
|---|---|
| `05-evaluation-and-observability/README.md` | RAGAS (Faithfulness, Answer Correctness), DeepEval, LangSmith, custom metrics, hallucination index |
| `05-evaluation-and-observability/llm-as-judge.md` | LLM-as-a-Judge taxonomy (20 evaluation dimensions), Mixture-of-Judges (MoJ), CGPO vs PPO/DPO, benchmarks (AlpacaEval, Arena-Hard) |
| `05-evaluation-and-observability/deepeval.md` | DeepEval integration patterns and red-teaming |
| `05-evaluation-and-observability/llm-benchmark.md` | Benchmark datasets and evaluation harnesses |
| `05-evaluation-and-observability/llm-leaderboard.md` | Model comparison resources |
| `05-evaluation-and-observability/auditing-llm.md` | LLM audit frameworks and compliance |
| `05-evaluation-and-observability/diagnose-llm.md` | Debugging and diagnosing LLM failures |
| `05-evaluation-and-observability/llm-debugging.md` | LLM debugging patterns |
| `05-evaluation-and-observability/langfuse.md` | Langfuse tracing: masking, automated evaluation with Cleanlab, multi-turn conversation evaluation |
| `05-evaluation-and-observability/mlflow.md` | MLflow experiment tracking and model registry |
| `05-evaluation-and-observability/arize-llm.md` | Arize Phoenix for LLM observability |
| `05-evaluation-and-observability/portkey-llm.md` | Portkey LLM gateway |

### 06 — Infrastructure & Serving

| File | Contents |
|---|---|
| `06-infrastructure-and-serving/model-serving/README.md` | Model serving fundamentals: deployment, latency, throughput, versioning, cost-to-serve, on-device vs. on-premises vs. cloud |
| `06-infrastructure-and-serving/model-serving/model-runtime.md` | vLLM, TensorRT-LLM, ONNX runtime optimization |
| `06-infrastructure-and-serving/model-serving/multi-model-service.md` | Running multiple models behind a single service layer |
| `06-infrastructure-and-serving/vllm.md` | vLLM deployment guides (OpenShift AI, Ray Data, batch inference) |
| `06-infrastructure-and-serving/llm-cloud.md` | Cloud deployment patterns (AWS SageMaker, Azure, GCP Vertex AI) |
| `06-infrastructure-and-serving/kubernetes-llm.md` | Kubernetes orchestration for LLM serving |
| `06-infrastructure-and-serving/edge-llm.md` | Edge and on-device deployment |
| `06-infrastructure-and-serving/modal.md` | Modal serverless GPU deployment with working code (LTX-2 video model on H100) |
| `06-infrastructure-and-serving/gpu-llm.md` | GPU selection and utilization for LLM workloads |
| `06-infrastructure-and-serving/multi-gpu-training-paradigms.md` | Data parallelism, model parallelism, pipeline parallelism, FSDP, DeepSpeed |
| `06-infrastructure-and-serving/kafka-llm.md` | Kafka + Dapr Agents for streaming LLM applications |
| `06-infrastructure-and-serving/llm-beam.md` | Apache Beam for large-scale LLM data processing |
| `06-infrastructure-and-serving/pipeline-llm.md` | CI/CD preprocessing pipelines, real-time RAG with CocoIndex + S3 + SQS |
| `06-infrastructure-and-serving/fastapi-llm.md` | FastAPI for LLM APIs |
| `06-infrastructure-and-serving/langchain-fastapi.md` | LangChain + FastAPI integration patterns |
| `06-infrastructure-and-serving/llm-microservice.md` | Microservice patterns for LLM APIs |
| `06-infrastructure-and-serving/storage-llm-models.md` | Model storage formats and strategies |

### 07 — Frameworks & Tools

| File | Contents |
|---|---|
| `07-frameworks-and-tools/langchain-examples.md` | LangChain retrieval and chain examples |
| `07-frameworks-and-tools/llamaindex-examples.md` | LlamaIndex retrieval examples |
| `07-frameworks-and-tools/llama-architect.md` | LlamaIndex architecture and retrieval patterns |
| `07-frameworks-and-tools/llm-listeners.md` | Event-driven LLM monitoring patterns |
| `07-frameworks-and-tools/llm-cli.md` | CLI tooling for LLM development |
| `07-frameworks-and-tools/llm-template.md` | Reusable LLM application templates |
| `07-frameworks-and-tools/cookiecutter.md` | Project scaffolding templates |
| `07-frameworks-and-tools/zero-code-llm.md` | No-code LLM deployment options |

### 08 — Security & Guardrails

| File | Contents |
|---|---|
| `08-security-and-guardrails/llm-security.md` | LLM vulnerability taxonomy, guardrails architecture, LlamaFirewall (PromptGuard, AlignmentCheck, CodeShield scanners), OAuth integration, vibe hacking / autonomous red-teaming |
| `08-security-and-guardrails/guard-rails.md` | Guardrails implementation patterns |
| `08-security-and-guardrails/governance-llm.md` | AI governance and policy |
| `08-security-and-guardrails/hallucination-llm.md` | Hallucination sources in RAG, verbatim RAG, multi-agent validation |
| `08-security-and-guardrails/red-team-deepteam.md` | Red-teaming with DeepTeam |

### 09 — Production & MLOps

| File | Contents |
|---|---|
| `09-production-and-mlops/llm-prod.md` | Production readiness checklist |
| `09-production-and-mlops/llm-testing.md` | Testing strategies for LLM applications |
| `09-production-and-mlops/designs-prod.md` | Production system design patterns |
| `09-production-and-mlops/llmops-use-case.md` | Four canonical LLM use cases: legal recommendation system, conversational documentation (RAG), extractive information mining (earnings reports), parliamentary debate summarization |
| `09-production-and-mlops/llm-scaling.md` | LLM gateways (LiteLLM, Portkey), load balancing strategies, autoscaling, horizontal vs. vertical scaling, Triton + TorchServe + Ray Serve |
| `09-production-and-mlops/data-model-drift.md` | Detecting and handling data and model drift |
| `09-production-and-mlops/feature-store.md` | Feast feature store: versioning, online/offline consistency, discoverability |
| `09-production-and-mlops/preliminary-tasks.md` | LLM Twin project architecture: data collection from LinkedIn/Medium/Substack/GitHub, FTI pipelines, fine-tuning (7B–70B), RAG inference, autoscaling, experiment tracking |

### 10 — Data

| File | Contents |
|---|---|
| `10-data/data-processing/podcast_extraction.py` | Full DocETL pipeline: split → gather → parallel map (frameworks/tech/products/stories) → resolve → reduce → output |
| `10-data/data-cleaning.md` | Data preprocessing patterns for LLM training |
| `10-data/data-flow.md` | Data flow architecture patterns |
| `10-data/llm-preprocess.md` | LLM-specific preprocessing steps |
| `10-data/dataset-available.md` | Available training and evaluation datasets |

### 11 — Integrations

| File | Contents |
|---|---|
| `11-integrations/azure-llm.md` | Azure-specific LLM deployment |
| `11-integrations/chrome-extension-llm.md` | Browser extension integration for LLMs |
| `11-integrations/safetensor2medipipe.md` | SafeTensors to MediaPipe conversion |
| `11-integrations/third-party-software.md` | ZenML stacks: orchestrators (SageMaker, Vertex AI), storage (S3, GCS), container registries; artifact versioning with UUID; pipeline/step decorator pattern |
| `11-integrations/third-party-ui.md` | Third-party UI integrations |

### 12 — Reference & Articles

| File | Contents |
|---|---|
| `12-reference/articles.md` | Curated LLMOps article library |
| `12-reference/reusability-llm-articles.md` | Articles on LLM reusability patterns |
| `12-reference/examples.md` | Worked examples index |
| `12-reference/linux.md` | Linux tooling reference for ML infrastructure |

---

## Working Code

### End-to-End RAG Application (`notebooks/End-to-End-RAG/`)
A complete RAG system built with:
- **LangChain** for chain orchestration and document loading
- **OpenAI** `text-embedding-3-small` for embeddings
- **Pinecone** (serverless, AWS us-east-1) as the vector store
- **Groq** with `llama3-70b-8192` as the generation model
- **NeMo Guardrails** for input/output safety rails
- **LangSmith** for full trace observability

```python
rag = RAG("https://lilianweng.github.io/posts/2023-06-23-agent/")
answer, _ = rag.qa("What are the components in an agent system?", False)
```

### Podcast Analysis Pipeline (`10-data/data-processing/podcast_extraction.py`)

A multi-stage document processing pipeline using **DocETL**:
1. **Split** — tokenize transcripts into 2000-token chunks with 25% overlap context
2. **Parallel Map** — extract four insight types simultaneously (frameworks, technologies, products, stories)
3. **Resolve** — deduplicate and canonicalize insights using embedding similarity (threshold: 0.4141)
4. **Reduce** — expand canonical insights into structured bullet summaries
5. **Output** — write structured JSON for downstream consumption

Default model: `gpt-4o-mini`. Comparison/resolution models: `gpt-4o-mini` with `text-embedding-3-small`.

### Notebooks
- `notebooks/automation.ipynb` — Automation workflows for LLM pipelines
- `notebooks/data_prep.ipynb` — Data preparation and preprocessing
- `notebooks/prediction.ipynb` — Inference and prediction workflows
- `notebooks/llama_agents_with_ollama.ipynb` — LLaMA agents running locally with Ollama
- `notebooks/context-engineering/` — Context engineering experiments and SRL visualization

---

## Key Concepts Covered

**Retrieval-Augmented Generation (RAG)** — the dominant pattern for grounding LLM outputs in factual, up-to-date knowledge bases. Covered from architecture through evaluation through guardrails.

**LLM-as-a-Judge** — using LLMs to evaluate LLM outputs at scale. Covers 20 evaluation dimensions, Mixture-of-Judges (MoJ), CGPO, and integration with RAGAS, DeepEval, and LangSmith.

**Context Engineering** — a 5-level framework from zero-context prompts to semantic blueprints using Semantic Role Labeling. Includes a full working example of context chaining applied to meeting analysis.

**FTI Architecture** — the Feature-Training-Inference decomposition that enables production-grade ML systems with dataset versioning, model registry, continuous training, and prompt monitoring.

**Model Serving Optimization** — covering the trade-off space between latency, throughput, cost-to-serve, and scalability. Frameworks: vLLM, NVIDIA Triton, TorchServe, Ray Serve, SGLang.

**Agentic Security** — LlamaFirewall's scanner architecture, autonomous red-teaming (vibe hacking), OWASP Top 10 for LLMs, guardrails as a system design pattern.

---

## External Resources Referenced

- [ZenML LLMOps Guide](https://docs.zenml.io/user-guide/llmops-guide)
- [hands-on-llms](https://github.com/iusztinpaul/hands-on-llms)
- [phidata](https://github.com/phidatahq/phidata)
- [LLM Guard](https://github.com/laiyer-ai/llm-guard)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Hamilton DAGs](https://github.com/DAGWorks-Inc/hamilton)
- [Trulens](https://github.com/truera/trulens)
- [Ray-LLM](https://github.com/ray-project/ray-llm)
- [Microsoft LLMOps Workshop](https://github.com/microsoft/llmops-workshop/tree/main/labs)
- [Agent Squad (AWS)](https://github.com/awslabs/agent-squad)
- [LlamaFirewall](https://github.com/meta-llama/PurpleLlama)
- [OpenManus](https://github.com/mannaandpoem/OpenManus)
- [DocETL](https://github.com/ucbepic/docetl)
- [DREAM Framework](https://mlops.community/dream-distributed-rag-experimentation-framework/)

---

## About

Built and maintained by **John Anthony** as part of a personal AI engineering portfolio.

- GitHub: [github.com/anthonyjohn17](https://github.com/anthonyjohn17)
- Focus areas: LLMOps, RAG systems, agentic architectures, production ML infrastructure

This repo is a living reference — notes and working code are added as new frameworks, papers, and patterns emerge in the LLM engineering space.

---

## Acknowledgements

Course materials and initial structure informed by the [DeepLearning.AI LLMOps course](https://www.deeplearning.ai/) and the [ZenML LLMOps Guide](https://docs.zenml.io/user-guide/llmops-guide). All personal notes, code, and synthesis are original work.

---

## License

MIT — see [LICENSE](./LICENSE)
