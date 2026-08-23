<!-- Header -->
<div align="center">

# Aditya Shah
### AI Engineer · Building Where Failure Has Real Consequences

*Healthcare · Fintech · Regulated Domains*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-adityarshah91-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adityarshah91/)
[![Email](https://img.shields.io/badge/Email-adityarshah91%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:adityarshah91@gmail.com)
[![Location](https://img.shields.io/badge/Location-Ahmedabad%2C%20India-34A853?style=flat-square&logo=googlemaps&logoColor=white)]()

</div>

---

## Who I Am

Most AI projects fail not because the model was wrong — but because nobody planned for what happens when it is.

I've spent **10+ years** building data and AI systems in environments where a wrong prediction means a denied insurance claim, a missed clinical signal, or a compliance violation. That shapes everything — architecture decisions, fallback strategies, audit design, human-in-the-loop placement.

Currently building production-grade **agentic AI systems** for US healthcare and financial services: on-premise LLMs, multimodal RAG over clinical data, prior authorization prediction at 4M+ claim scale — systems that operate under HIPAA, justify their outputs, and keep humans meaningfully in the loop.

**3 Patents · 2 International Publications · M.E. BITS Pilani · Ex-GE Power**

---

## What I Build

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   Clinical & Financial AI that works when stakes are real       │
│                                                                 │
│   On-Prem LLMs  ──►  No PHI leaves the firewall                 │
│   Agentic Workflows ──►  Autonomous + auditable                 │
│   Multimodal RAG  ──►  Text + imaging + structured data         │
│   Scale  ──►  150M+ records, 8TB+ weekly, 4M+ claims            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Featured Projects

### 🏥 [Med-Multimodal-RAG](https://github.com/venom21adi/Med-Multimodal-RAG)
**Clinical RAG that bridges the modality gap**

Standard CLIP-based retrieval returns visually similar X-rays — not clinically correct ones. This system fuses chest radiology (NIH X-ray14) with structured EHR lab data (Synthea) in a shared clinical vector space, ensuring retrieval is grounded in diagnostic truth, not pixel similarity.

- **BiomedCLIP** multimodal embeddings with late fusion strategy
- **LOINC-aware query rewriting** — natural language → clinical terminology → 100% context precision
- **RAGAS evaluation pipeline** — faithfulness, answer relevancy, context precision, context recall
- Full **audit logging** via on-prem vLLM inference. Zero external API calls.
- Scale: 150K+ observations · 3,500+ chest X-rays

`pgvector` `BiomedCLIP` `RAG` `RAGAS` `Mistral` `Llama3` `PostgreSQL` `HIPAA`

---
 
### 🎛️ [Audio LoRA Fine-Tuning](https://github.com/venom21adi/audio-lora-finetuning)
**Parameter-efficient adaptation, stress-tested on 30–60 minutes of data and a single RTX 3090**
 
A methodology project for adapting a 4B-parameter DiT music model (ACE-Step) to a target domain it was never trained on, using the same constraints that show up in production: limited labeled data, one GPU, no room for silent failure. Same skill set as the clinical/fintech work — DoRA-based PEFT, structured annotation to remove label noise, and quantitative evaluation instead of "it sounds fine."
 
- **DoRA (rank 128)** + `min_snr` loss weighting + CFG dropout for stable convergence on a small dataset
- **Structured annotation pipeline** replacing free-form captions with consistent descriptors
- **Quantitative evaluation** — spectral centroid, rolloff, ZCR, RMS energy, and per-component frequency-band energy, not just a loss curve
- Fully reproducible: versioned configs, documented infra (RunPod + UV), before/after audio samples

`DoRA` `LoRA` `PEFT` `Audio ML` `Fine-tuning Infrastructure` `Reproducibility`

---
### 🧭 [Semantic Vision](https://github.com/venom21adi/Semantic_Vision)
**Parses a Python repo and shows what's actually built — structure, dependencies, call graph, execution flow, blast radius of a change, and AI-generated docs — instead of you reverse-engineering it from memory**

A local-first codebase visualizer, built from scratch rather than wrapped around `pyan`/`code2flow`, because owning the parsing layer is the point. All eight planned V1 milestones are shipped.

- **Custom AST-based parser** — recursive discovery, canonical symbol table, and call-site resolution across same-file calls, `self`/`cls`, multi-hop dotted chains, decorators, and star imports
- **Impact analysis** — right-click any function to see every direct/transitive caller and circular call chain, highlighted live on the graph
- **Execution flowcharts** — a function's real control flow rebuilt from its AST: decisions, loops with visible back-edges, I/O, and calls to other functions in the repo, rendered as a conventional flowchart
- **AI-generated documentation** — streamed live via LiteLLM from a local Ollama model, OpenAI, or Anthropic, assembled from real source plus call context rather than the function in isolation
- **React 19 + Vite + TypeScript** frontend using `@xyflow/react` + `dagre` auto-layout, live tree filtering, and a right-click menu for source/docs/impact/flowchart actions
- **FastAPI backend** with atomic, merge-safe on-disk persistence for node positions and generated documentation
- **Docker packaging** — `docker compose up` starts the full stack, with a read-only repo mount plus a separately-writable persistence mount
- 108 backend + 136 frontend tests green, `ruff`/`tsc` clean, every milestone adversarially reviewed before merge
- Architecture is deliberately language-neutral past the parsing layer, so Python is the first target, not the only one

`AST` `Python` `React` `FastAPI` `LiteLLM` `Static Analysis` `Code Visualization`

---
### 📊 [SLM Benchmarks](https://github.com/venom21adi/slm-benchmarks)
**Honest benchmarks for small models on real hardware**

No cherry-picked results. No marketing. Raw latency, token speed, resource usage, and output quality across real-world tasks — story writing, summarization, data extraction, scenario planning — on consumer laptops and edge devices.

Models tested: Gemma 2B · Phi-3 Mini · Mistral 7B Instruct *(growing)*

`SLM` `On-device AI` `Ollama` `Benchmarking` `Edge AI`

---

### 🎙️ [AI Voice — TTS Optimization](https://github.com/venom21adi/AI_Voice)
**59% reduction in TTS inference time via speaker embedding caching**

Production-focused optimization for text-to-speech pipelines — reducing latency without touching audio quality. Part of active R&D into speech intelligence for clinical coordination workflows.

`TTS` `Speaker Embeddings` `Inference Optimization` `Speech AI`

---

## Production Systems (Proprietary — Resume Available)

| Domain | System | Impact |
|--------|---------|--------|
| 🏥 Healthcare | On-prem RAG clinical assistant (Llama 3 / Mistral + pgvector) | 15 min → <30 sec query time |
| 🏥 Healthcare | Agentic prior authorization system (MCP + CPT/ICD reasoning) | 35% reduction in claim delays |
| 🏥 Healthcare | Revenue cycle data platform (500K+ claims/year) | $2.3M collections improvement |
| 🏥 Healthcare | AR claims outcome prediction (multi-class ML, 82% accuracy) | $1.2M+ quarterly cash flow acceleration |
| 💰 Fintech | Mortgage AI QC system (agentic + rule-based validation) | 55% reduction in manual QC workload |
| 💰 Fintech | Loan analytics platform (Databricks, 8TB+ weekly, 25M+ loans) | $15M+ at-risk loan identification monthly |
| ⚡ Industrial | Combustion instability prediction (GE Power gas turbines) | Physics-ML hybrid · 3 patents |

---

## Technical Stack

**AI & LLM**
`Llama 3` `Mistral` `RAG` `LangChain` `RAGAs` `MCP` `vLLM` `UnSloth` `PyTorch` `Agentic Workflows` `LoRA / DoRA`

**Data Engineering**
`Databricks` `Delta Lake` `Apache Spark` `Azure Data Factory` `PostgreSQL` `pgvector` `Redis`

**ML & Analytics**
`Scikit-learn` `XGBoost` `Feature Engineering` `Power BI` `Apache Superset`

**Infrastructure**
`Docker` `Azure` `On-premise deployment` `FastAPI` `Python` `SQL`

**Multimodal**
`BiomedCLIP` `OpenCV` `Chatterbox TTS` `MFCC` `Voice Embeddings`

---

## Areas I'm Actively Exploring

- 🔬 **Agentic AI** — stateful multi-agent orchestration for regulated workflows (LangGraph)
- 🎙️ **Speech Intelligence** — audio feature extraction, voice embeddings, clinical transcription
- 🔒 **Privacy-preserving AI** — on-prem deployment patterns for HIPAA/SOC2 environments
- 📐 **RAG evaluation at scale** — beyond RAGAS, toward domain-calibrated reliability audits

---

## Let's Connect

If you're building AI in **healthcare, fintech, or legal** — and care about systems that hold up under regulatory scrutiny — I'm interested in talking.

Collaboration · Research · Consulting · Open Source

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adityarshah91/)

---

<div align="center">
<sub>Building AI that operates where failure has consequences · Ahmedabad, India</sub>
</div>
