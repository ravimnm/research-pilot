# ResearchPilot
### Agentic Research Intelligence Platform

**ResearchPilot** is an AI-powered research intelligence platform designed to automate scholarly research through agentic workflows, hybrid retrieval, evidence analysis and grounded synthesis.

It transforms natural-language research objectives into structured investigations, retrieves relevant scholarly literature, evaluates evidence, identifies research gaps and generates citation-grounded research reports.

> From research questions to evidence-backed insights.

---

## Project Vision

Traditional research workflows often require researchers to manually search multiple academic databases, compare publications, extract findings and identify research gaps.

ResearchPilot aims to streamline this process through an intelligent research system that can:

- Understand complex research objectives.
- Break objectives into smaller research questions.
- Dynamically select research tools.
- Retrieve and rank relevant scholarly publications.
- Analyze research methodologies, datasets and findings.
- Verify evidence supporting generated claims.
- Identify conflicting findings and potential research gaps.
- Generate structured research reports with source attribution.

The long-term goal is to build a reliable, observable and cost-efficient agentic research system.

## Core Capabilities

### 1. Agentic Research Orchestration
- Research planning and task decomposition.
- LLM-driven tool selection.
- Stateful multi-step workflows using LangGraph.
- Conditional execution and bounded reflection loops.
- Persistent execution state and research memory.
- Human approval for selected research actions.

### 2. Hybrid Retrieval-Augmented Generation
- Dense vector retrieval using embeddings.
- Sparse retrieval using BM25.
- Reciprocal Rank Fusion (RRF).
- Cross-encoder reranking.
- Metadata-aware retrieval.
- Multi-source scholarly discovery.

### 3. Scholarly Discovery
ResearchPilot integrates academic discovery sources:

- OpenAlex
- arXiv
- Semantic Scholar

The retrieval layer is designed to handle provider failures, rate limits, retries, caching and duplicate publications.

### 4. Evidence Intelligence
- Research methodology extraction.
- Dataset and evaluation analysis.
- Findings and limitations extraction.
- Claim-to-source attribution.
- Citation verification.
- Contradiction identification.
- Research gap discovery.

### 5. Research Memory
- Persistent research history.
- Retrieval of relevant previous findings.
- Context reuse across research sessions.
- Checkpointing and workflow recovery.

### 6. Agent Observability and Evaluation
ResearchPilot is designed to measure both research quality and execution efficiency.

**Agent execution metrics**
- Total execution time.
- Agent steps and tool calls.
- Reflection iterations.
- Tool success and failure rates.
- Workflow completion rate.

**Retrieval metrics**
- Precision@K.
- Recall@K.
- Mean Reciprocal Rank (MRR).
- Normalized Discounted Cumulative Gain (NDCG).

**Research quality metrics**
- Citation correctness.
- Citation coverage.
- Evidence coverage.
- Unsupported claim rate.
- Contradiction detection quality.

**Efficiency metrics**
- Input and output token consumption.
- Token usage per agent.
- Average execution latency.
- Cost per completed research task.

---

## System Architecture

```mermaid
flowchart TD
    A[Research Objective] --> B[Research Planner]
    B --> C[Agentic Orchestrator]

    C --> D[Dynamic Tool Selection]

    D --> E[Scholarly Discovery]
    D --> F[Hybrid RAG Retrieval]
    D --> G[Research Memory]

    E --> H[Evidence Analysis]
    F --> H
    G --> H

    H --> I[Evidence Verification]
    I --> J{Sufficient Evidence?}

    J -->|No| C
    J -->|Yes| K[Research Synthesis]

    K --> L[Research Report]

    C --> M[Execution Tracing]
    H --> M
    I --> M
    L --> N[Evaluation and Analytics]
    M --> N
```

## Technology Stack

| Layer | Technologies |
|---|---|
| AI orchestration | LangGraph, LangChain |
| Programming | Python |
| AI backend | FastAPI |
| Application backend | Java, Spring Boot |
| Frontend | React, TypeScript |
| Database | PostgreSQL |
| Vector search | FAISS |
| Retrieval | Embeddings, BM25, RRF |
| Ranking | Cross-encoder reranking |
| LLM integration | Groq |
| Research sources | OpenAlex, arXiv, Semantic Scholar |
| Development environment | Google Colab |

*The final stack and integration boundaries will be refined during development.*

---

## Research Execution Workflow

A typical research execution follows these stages:

1. **Objective Understanding:** Interpret the research objective and constraints.
2. **Planning:** Generate research questions and investigation subtasks.
3. **Tool Selection:** Select appropriate discovery and retrieval tools.
4. **Information Retrieval:** Search academic sources and retrieve relevant papers.
5. **Evidence Analysis:** Extract methods, datasets, findings and limitations.
6. **Evidence Verification:** Evaluate whether claims are adequately supported.
7. **Reflection:** Identify missing evidence and determine whether another iteration is necessary.
8. **Synthesis:** Generate a structured research report.
9. **Evaluation:** Record quality, reliability, latency and token-consumption metrics.

The workflow will use bounded execution to control retries, iterations and API consumption.

---

## Performance Targets

The following are provisional engineering targets, not measured results.

| Metric | Target |
|---|---:|
| Research task completion | ≥ 90% |
| Tool-call reliability | ≥ 95% |
| Citation correctness | ≥ 85% |
| Recall@10 | ≥ 80% |
| Precision@10 | ≥ 70% |
| NDCG@10 | ≥ 0.80 |
| Evidence faithfulness | ≥ 90% |
| Unsupported claim rate | ≤ 8% |
| Complete execution traces | 100% |

These targets will be evaluated against a manually reviewed benchmark of research questions and relevant scholarly publications.

Actual results will be published only after reproducible evaluation.

---

## Development Roadmap

- [x] Initial research retrieval and RAG foundation.
- [x] Dense retrieval and embedding experiments.
- [x] BM25 and hybrid retrieval.
- [x] Reciprocal Rank Fusion and reranking.
- [ ] Stabilize multi-source scholarly discovery.
- [ ] Implement agentic research planning.
- [ ] Implement LLM-driven tool selection.
- [ ] Add evidence verification and reflection.
- [ ] Implement persistent memory and checkpointing.
- [ ] Develop research evaluation benchmarks.
- [ ] Build agent observability and analytics.
- [ ] Integrate the full-stack research dashboard.
- [ ] Evaluate and document final system performance.

*Roadmap status will be updated as individual capabilities are implemented and tested.*

---

## Project Structure

```text
researchpilot/
│
├── notebooks/
│   └── researchpilot_v2.ipynb
│
├── backend/
│   ├── api/
│   ├── agents/
│   ├── orchestration/
│   ├── retrieval/
│   ├── discovery/
│   ├── evidence/
│   ├── memory/
│   ├── evaluation/
│   └── observability/
│
├── frontend/
│   ├── src/
│   ├── components/
│   └── pages/
│
├── benchmarks/
│   ├── questions/
│   ├── relevance_judgments/
│   └── evaluation_results/
│
├── reports/
│
├── docs/
│   ├── architecture.md
│   └── evaluation.md
│
├── .env.example
├── .gitignore
└── README.md
```

*This is the intended modular structure; directories will be added as the corresponding components are implemented.*

---

## Getting Started

ResearchPilot is currently being developed incrementally, with Google Colab used for AI experimentation and pipeline development.

The complete installation and deployment instructions will be added as the backend and frontend integration stabilizes.

### Prerequisites

- Python 3.10+
- Google Colab or a compatible Python environment
- Groq API key
- Access to scholarly discovery APIs

### Environment Configuration

Create a `.env` file using `.env.example` as a reference.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_supported_model
```

Never commit API keys, credentials or private configuration files.

---

## Engineering Principles

ResearchPilot is being developed around five principles:

1. **Evidence over generation:** Important conclusions must be traceable to supporting sources.
2. **Bounded autonomy:** Agents must operate within explicit execution and resource limits.
3. **Reliability:** Provider failures and interrupted workflows should be handled gracefully.
4. **Observability:** Agent decisions, tool calls and execution costs should be measurable.
5. **Reproducibility:** Research runs should preserve their inputs, sources and execution history.

---

## Current Status

**Active Development — Agentic AI Upgrade**

The existing retrieval and RAG foundation is being consolidated into a stateful agentic research architecture.

The immediate development priorities are reliable scholarly discovery, dynamic tool selection, evidence verification and measurable research quality.

---

## Author

Developed as an independent AI engineering project.

**ResearchPilot — Turning scholarly information into structured research intelligence.**
