# LLMOps — Production AI Engineering Reference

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
LLMops-Deeplearning-AI/
├── Context-engineering/         # Prompt engineering, context chaining, SRL
│   ├── README.md                # 5-level context engineering framework with code
│   ├── notebooks/               # Jupyter notebooks for context experiments
│   ├── articles.md              # Curated reading list
│   ├── context_rot.md           # Notes on context drift and decay
│   └── useful_repos.md          # Reference implementations
├── Evaluation/                  # LLM and RAG evaluation frameworks
│   ├── README.md                # RAGAS, DeepEval, LangSmith, custom metrics
│   └── deepeval.md              # DeepEval-specific patterns
├── model-serving/               # Inference infrastructure
│   ├── README.md                # vLLM, Triton, TorchServe, on-device vs. cloud
│   ├── model-runtime.md         # Runtime optimization notes
│   └── Multi-Model-Service.md   # Multi-model deployment patterns
├── data-processing/             # Data pipeline scripts
│   ├── podcast_extraction.py    # DocETL podcast analysis pipeline
│   └── README.md
├── notebooks/                   # Working code
│   ├── End-to-End-RAG/          # Full RAG app (LangChain + Pinecone + NeMo Guardrails)
│   │   ├── rag.py               # RAG class with Groq LLM + Pinecone + guardrails
│   │   ├── app.py               # Streamlit interface
│   │   ├── config/              # NeMo Guardrails config and prompts
│   │   └── requirements.txt
│   ├── llama_agents_with_ollama.ipynb
│   ├── automation.ipynb
│   ├── data_prep.ipynb
│   └── prediction.ipynb
├── peliminary-tasks.md          # LLM Twin architecture deep-dive (FTI pattern)
├── llmops-use-case.md           # Four canonical LLM application patterns
└── [topic].md                   # 60+ individual reference notes (see below)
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

### LLM Foundations
| File | Contents |
|---|---|
| `ingredients-llm.md` | Pre-training data, tokenization, learning objectives, Transformer architectures (encoder-only, encoder-decoder, decoder-only), RLHF, instruction fine-tuning |
| `llm-scaling.md` | LLM gateways (LiteLLM, Portkey), load balancing strategies, autoscaling, horizontal vs. vertical scaling, Triton + TorchServe + Ray Serve |
| `MULTI-GPU-TRAINING-PARADIGMS.md` | Data parallelism, model parallelism, pipeline parallelism, FSDP, DeepSpeed |
| `GPU-llm.md` | GPU selection and utilization for LLM workloads |
| `llm-benchmark.md` | Benchmarking tools and leaderboards |
| `llm-leaderboard.md` | Model comparison resources |

### RAG (Retrieval-Augmented Generation)
| File | Contents |
|---|---|
| `notebooks/End-to-End-RAG/` | Full working RAG: LangChain + OpenAI embeddings + Pinecone + Groq (LLaMA-3-70B) + NeMo Guardrails + LangSmith tracing |
| `Multimodal-RAG.md` | Vision + text retrieval patterns |
| `RAG-evaluator.md` | RAG-specific evaluation metrics |
| `llama-architect.md` | LlamaIndex architecture and retrieval patterns |
| `Hallucination-llm.md` | Hallucination sources in RAG, verbatim RAG, multi-agent validation |
| `custom-rag-steps` | Custom retrieval and reranking pipeline steps |

### Context Engineering
| File | Contents |
|---|---|
| `Context-engineering/README.md` | 5-level context framework (zero → semantic blueprint), Semantic Role Labeling, context chaining with full working code using OpenAI GPT-5 |
| `context-engineering.md` | Supplementary notes and resources |
| `Context-engineering/context_rot.md` | Context decay and drift in long-running agent loops |
| `memory-usage.md` | Memory management patterns for conversational LLMs |

### Evaluation
| File | Contents |
|---|---|
| `Evaluation/README.md` | RAGAS (Faithfulness, Answer Correctness), DeepEval, LangSmith, custom metrics, hallucination index |
| `LLM-as-judge.md` | LLM-as-a-Judge taxonomy (20 evaluation dimensions), Mixture-of-Judges (MoJ), CGPO vs PPO/DPO, benchmarks (AlpacaEval, Arena-Hard) |
| `Evaluation/deepeval.md` | DeepEval integration patterns and red-teaming |
| `RAG-evaluator.md` | RAG-specific metrics and tooling |
| `llm-testing.md` | Testing strategies for LLM applications |
| `llm-benchmark.md` | Benchmark datasets and evaluation harnesses |
| `diagnose-llm.md` | Debugging and diagnosing LLM failures |

### Model Serving & Infrastructure
| File | Contents |
|---|---|
| `model-serving/README.md` | Model serving fundamentals: deployment, latency, throughput, versioning, cost-to-serve, on-device vs. on-premises vs. cloud |
| `model-serving/model-runtime.md` | vLLM, TensorRT-LLM, ONNX runtime optimization |
| `model-serving/Multi-Model-Service.md` | Running multiple models behind a single service layer |
| `vLLM.md` | vLLM deployment guides (OpenShift AI, Ray Data, batch inference) |
| `llm-cloud.md` | Cloud deployment patterns (AWS SageMaker, Azure, GCP Vertex AI) |
| `azure-llm.md` | Azure-specific LLM deployment |
| `kubernetes-llm.md` | Kubernetes orchestration for LLM serving |
| `edge-llm.md` | Edge and on-device deployment |
| `Modal.md` | Modal serverless GPU deployment with working code (LTX-2 video model on H100) |

### Agentic Systems & Orchestration
| File | Contents |
|---|---|
| `Agentic-Orchestration.md` | Agent loop architecture: goal intake → dynamic action selection → progress monitoring |
| `ai-orchestration.md` | VectorDB architectures, memory systems, prompt engineering, plug-in patterns |
| `A2A-prot.md` | Agent-to-Agent (A2A) communication protocol |
| `Agent-Context-Drift.md` | Context drift in long-running agentic loops |
| `app-agent.md` | Agent application patterns |
| `unified-agent-llm.md` | Unified agent framework patterns |
| `planner-execute-llm.md` | Planner-executor agent architectures |
| `interactive-llm-chat.md` | Conversational agent design |
| `Ai-agent-framework.md` | Framework comparison (LangChain, LlamaIndex, CrewAI, AutoGen) |

### Data & Pipelines
| File | Contents |
|---|---|
| `data-processing/podcast_extraction.py` | Full DocETL pipeline: split → gather → parallel map (frameworks/tech/products/stories) → resolve → reduce → output |
| `pipeline-llm.md` | CI/CD preprocessing pipelines, real-time RAG with CocoIndex + S3 + SQS, parallel LLM pipelines |
| `data-cleaning.md` | Data preprocessing patterns for LLM training |
| `data-flow.md` | Data flow architecture patterns |
| `llm_preprocess.md` | LLM-specific preprocessing steps |
| `Feature-Store.md` | Feast feature store: versioning, online/offline consistency, discoverability |
| `dataset_available.md` | Available training and evaluation datasets |
| `data-model-drift.md` | Detecting and handling data and model drift |

### Monitoring & Observability
| File | Contents |
|---|---|
| `langfuse.md` | Langfuse tracing: masking, automated evaluation with Cleanlab, multi-turn conversation evaluation |
| `mlflow.md` | MLflow experiment tracking and model registry |
| `arize-llm.md` | Arize Phoenix for LLM observability |
| `LLM-Listeners.md` | Event-driven LLM monitoring patterns |
| `llm-prod.md` | Production readiness checklist |
| `diagnose-llm.md` | Diagnosing model failures in production |

### Security & Safety
| File | Contents |
|---|---|
| `llm-security.md` | LLM vulnerability taxonomy, guardrails architecture, LlamaFirewall (PromptGuard, AlignmentCheck, CodeShield scanners), OAuth integration, vibe hacking / autonomous red-teaming |
| `guard-rails.md` | Guardrails implementation patterns |
| `Auditing-llm.md` | LLM audit frameworks and compliance |
| `governance-llm.md` | AI governance and policy |
| `red-team-deepteam` | Red-teaming with DeepTeam |

### Infrastructure & DevOps
| File | Contents |
|---|---|
| `third-party-software.md` | ZenML stacks: orchestrators (SageMaker, Vertex AI), storage (S3, GCS), container registries; artifact versioning with UUID; pipeline/step decorator pattern |
| `kafka-llm.md` / `llm-kafka.md` | Kafka for streaming LLM applications |
| `llm-beam.md` | Apache Beam for large-scale LLM data processing |
| `AutoML.md` | AutoML patterns for LLM workflows |
| `cookiecutter.md` | Project scaffolding templates |
| `designs-prod.md` | Production system design patterns |
| `llm-stack.md` | Full LLM technology stack overview |
| `llm-template.md` | Reusable LLM application templates |

### Frameworks & Tools
| File | Contents |
|---|---|
| `langchain-examples.md` / `langchain-fastapi.md` | LangChain + FastAPI integration patterns |
| `llamaindex-examples.md` | LlamaIndex retrieval examples |
| `conversational-modeling.md` | Conversational AI modeling patterns |
| `FastAPi-llm.md` | FastAPI for LLM APIs |
| `llm-cli.md` | CLI tooling for LLM development |
| `llm-course.md` | Course resources and structured learning paths |
| `portkey-llm.md` | Portkey LLM gateway |
| `chrome_extension_llm.md` | Browser extension integration for LLMs |
| `zero-code-llm.md` | No-code LLM deployment options |
| `llm-os.md` | LLM OS concept and architecture |
| `Chips-to-Apps.md` | Hardware-to-application stack overview |
| `Storage-llm-models.md` | Model storage formats and strategies |
| `safetensor2medipipe.md` | SafeTensors to MediaPipe conversion |

### Reference & Articles
| File | Contents |
|---|---|
| `articles.md` | Curated LLMOps article library |
| `Reusability-llm-articles.md` | Articles on LLM reusability patterns |
| `examples.md` | Worked examples index |
| `llmops-use-case.md` | Four canonical LLM use cases: legal recommendation system, conversational documentation (RAG), extractive information mining (earnings reports), parliamentary debate summarization |
| `peliminary-tasks.md` | LLM Twin project architecture: data collection from LinkedIn/Medium/Substack/GitHub, FTI pipelines, fine-tuning (7B–70B), RAG inference, autoscaling, experiment tracking |
| `linux.md` | Linux tooling reference for ML infrastructure |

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

### Podcast Analysis Pipeline (`data-processing/podcast_extraction.py`)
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
- `Context-engineering/notebooks/` — Context engineering experiments and SRL visualization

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
