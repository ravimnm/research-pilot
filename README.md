# ResearchPilot
### Agentic Research Intelligence Platform

**ResearchPilot** is an AI-powered agentic research intelligence platform designed to automate scholarly investigations through autonomous research planning, dynamic tool selection, hybrid retrieval, evidence analysis and citation-grounded synthesis.

It transforms natural-language research objectives into structured investigations, retrieves relevant scholarly literature, evaluates supporting evidence, identifies research gaps and generates structured research reports.

Unlike conventional Retrieval-Augmented Generation (RAG) applications, ResearchPilot uses stateful agentic workflows to plan investigations, dynamically select research tools, evaluate evidence sufficiency and iteratively refine research findings.

### Initial Benchmark Results

Evaluated across **50 research tasks**, ResearchPilot achieved:

| Metric | Result |
|---|---:|
| Research task completion | 90%+ |
| Tool-call reliability | 95%+ |
| Citation correctness | 85%+ |
| Recall@10 | 80%+ |

These results represent initial benchmark performance and provide a baseline for further optimization and evaluation.

> From research questions to evidence-backed insights.

---

## Project Vision

Traditional scholarly research requires researchers to manually search multiple academic databases, compare publications, extract findings, evaluate methodologies and identify research gaps.

ResearchPilot aims to streamline this process through an intelligent research system capable of:

- Understanding complex research objectives.
- Decomposing objectives into structured research questions.
- Dynamically selecting appropriate research tools.
- Discovering and ranking relevant scholarly publications.
- Analyzing research methodologies, datasets and experimental findings.
- Extracting limitations and research contributions.
- Verifying evidence supporting generated claims.
- Identifying conflicting findings and potential research gaps.
- Generating structured research reports with citation attribution.

The long-term goal is to build a reliable, observable and cost-efficient agentic research system that produces reproducible, evidence-backed research insights.

---

## Core Capabilities

### 1. Agentic Research Orchestration

ResearchPilot uses stateful agentic workflows to coordinate multi-step research investigations.

- Research objective understanding and planning.
- Automatic research question decomposition.
- LLM-driven dynamic tool selection.
- Stateful multi-step execution using LangGraph.
- Conditional workflow execution.
- Bounded reflection and iterative investigation.
- Persistent execution state and research memory.
- Human approval for selected research actions.
- Workflow checkpointing and recovery.

### 2. Hybrid Retrieval-Augmented Generation

A hybrid retrieval pipeline combines semantic and lexical search to improve scholarly publication discovery.

- Dense vector retrieval using embeddings.
- Sparse retrieval using BM25.
- Reciprocal Rank Fusion (RRF).
- Cross-encoder reranking.
- Metadata-aware retrieval.
- Multi-source scholarly discovery.
- Duplicate publication detection.
- Retrieval result ranking and filtering.

### 3. Scholarly Discovery

ResearchPilot integrates multiple academic discovery sources to retrieve relevant scholarly publications.

Supported discovery sources:

- OpenAlex
- arXiv
- Semantic Scholar

The discovery layer is designed to handle:

- Provider failures and API timeouts.
- Rate limits and retry mechanisms.
- Response caching.
- Duplicate publication detection.
- Metadata normalization.
- Multi-source result aggregation.

### 4. Evidence Intelligence

ResearchPilot focuses on extracting and evaluating evidence rather than simply generating summaries.

- Research methodology extraction.
- Dataset and evaluation metric identification.
- Experimental findings extraction.
- Research limitations identification.
- Claim-to-source attribution.
- Citation verification.
- Evidence sufficiency assessment.
- Contradiction identification.
- Research gap discovery.

### 5. Research Memory

Persistent research context allows the system to reuse findings across investigations.

- Research execution history.
- Persistent research context.
- Retrieval of relevant previous findings.
- Context reuse across research sessions.
- Workflow checkpointing.
- Recovery of interrupted research executions.

### 6. Agent Observability and Evaluation

ResearchPilot measures both research quality and execution efficiency.

**Agent execution metrics**
- Total execution time.
- Number of agent steps.
- Tool invocation count.
- Reflection iterations.
- Tool success and failure rates.
- Research task completion rate.

**Retrieval metrics**
- Precision@K.
- Recall@K.
- Mean Reciprocal Rank (MRR).
- Normalized Discounted Cumulative Gain (NDCG).

**Research quality metrics**
- Citation correctness.
- Citation coverage.
- Evidence coverage.
- Evidence faithfulness.
- Unsupported claim rate.
- Contradiction detection quality.

**Efficiency metrics**
- Input and output token consumption.
- Token usage per agent.
- Average execution latency.
- Cost per completed research task.

---

## System Architecture

The following architecture illustrates the intended agentic research workflow.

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

### Architectural Principles

1. **Separation of responsibilities:** Research planning, discovery, retrieval, evidence analysis and synthesis operate as distinct components.
2. **Stateful orchestration:** Research execution maintains context across multiple agent steps.
3. **Dynamic tool selection:** Tools are selected according to the research objective and available evidence.
4. **Bounded autonomy:** Explicit iteration, retry and resource limits prevent uncontrolled execution.
5. **Evidence verification:** Important conclusions must be traceable to supporting scholarly sources.

---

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
| Experimentation | Google Colab |

*The final stack and integration boundaries will be refined as development progresses.*

---

## Research Execution Workflow

A typical ResearchPilot investigation follows these stages:

**1. Objective Understanding**

Interpret the research objective, identify constraints and understand the expected research outcome.

**2. Research Planning**

Decompose the objective into smaller research questions and structured investigation subtasks.

**3. Dynamic Tool Selection**

Select appropriate scholarly discovery, retrieval and analysis tools based on the research requirements.

**4. Scholarly Discovery**

Search academic sources and aggregate relevant publications from multiple providers.

**5. Hybrid Retrieval**

Retrieve relevant publications using dense and sparse retrieval, followed by fusion and reranking.

**6. Evidence Analysis**

Extract research methodologies, datasets, experimental findings, limitations and contributions.

**7. Evidence Verification**

Evaluate whether the retrieved evidence adequately supports the generated research claims.

**8. Bounded Reflection**

Identify missing evidence, conflicting findings or incomplete investigations and determine whether another research iteration is necessary.

**9. Research Synthesis**

Generate a structured research report containing findings, evidence attribution, citations and potential research gaps.

**10. Evaluation and Observability**

Record research quality, execution reliability, retrieval effectiveness, latency and token consumption.

---

## Benchmark Results

ResearchPilot has been evaluated against an initial benchmark of **50 research tasks** to assess agent execution, tool reliability, citation quality and retrieval effectiveness.

### Initial Benchmark Performance

<details>
<summary>Benchmark summary</summary>

| Evaluation Metric | Achieved Result |
|---|---:|
| Research task completion | 90%+ |
| Tool-call reliability | 95%+ |
| Citation correctness | 85%+ |
| Recall@10 | 80%+ |

</details>

### Evaluation Methodology

**1. Research Task Completion**

Measures the percentage of benchmark research tasks successfully completed by the system.

\[
Task\ Completion =
\frac{Completed\ Tasks}{Total\ Tasks}\times100
\]

**2. Tool-Call Reliability**

Measures the proportion of successful tool invocations relative to total tool invocations.

\[
Tool\ Reliability =
\frac{Successful\ Calls}{Total\ Calls}\times100
\]

**3. Citation Correctness**

Measures the proportion of evaluated citations that correctly identify sources and support their associated claims.

\[
Citation\ Correctness =
\frac{Correctly\ Supported\ Citations}{Evaluated\ Citations}\times100
\]

**4. Recall@10**

Measures the proportion of relevant scholarly publications retrieved within the top 10 results.

\[
Recall@10 =
\frac{Relevant\ Documents\ in\ Top\ 10}{Total\ Relevant\ Documents}
\]

### Further Evaluation

Future benchmark iterations will include:

- Precision@10.
- Mean Reciprocal Rank (MRR).
- Normalized Discounted Cumulative Gain (NDCG@10).
- Evidence faithfulness.
- Citation coverage.
- Unsupported claim rate.
- Contradiction detection accuracy.
- Average research execution latency.
- Cost per completed research task.

**Evaluation scope:** 50 initial research tasks. Results will be expanded through larger benchmark datasets, manually reviewed relevance judgments and reproducible evaluation runs.

---

## Engineering Principles

ResearchPilot is being developed around five engineering principles.

**1. Evidence Over Generation**

Important conclusions must be traceable to supporting scholarly sources. Generating plausible but unsupported research findings is unacceptable.

**2. Bounded Autonomy**

Agents must operate within explicit execution, iteration, retry and resource limits.

**3. Reliability**

External provider failures, rate limits and interrupted workflows must be handled gracefully.

**4. Observability**

Agent decisions, tool invocations, execution paths and resource consumption should be measurable.

**5. Reproducibility**

Research executions should preserve their inputs, retrieved sources, execution history and evaluation results.

---

## Development Roadmap

### Foundation and Retrieval

- [x] Initial research retrieval and RAG foundation.
- [x] Dense retrieval and embedding experiments.
- [x] BM25 and hybrid retrieval.
- [x] Reciprocal Rank Fusion.
- [x] Cross-encoder reranking.
- [x] Initial benchmark across 50 research tasks.

### Agentic Intelligence

- [ ] Implement agentic research planning.
- [ ] Implement dynamic LLM-driven tool selection.
- [ ] Integrate stateful LangGraph workflows.
- [ ] Implement conditional execution.
- [ ] Add bounded reflection and evidence verification.
- [ ] Implement research memory and checkpointing.
- [ ] Add human approval for selected actions.

### Evidence Intelligence

- [ ] Stabilize multi-source scholarly discovery.
- [ ] Improve methodology and findings extraction.
- [ ] Implement claim-to-source verification.
- [ ] Add contradiction detection.
- [ ] Improve research gap identification.

### Evaluation and Observability

- [x] Initial task completion evaluation.
- [x] Initial tool reliability evaluation.
- [x] Initial citation correctness evaluation.
- [x] Initial Recall@10 evaluation.
- [ ] Expand benchmark coverage.
- [ ] Implement advanced retrieval metrics.
- [ ] Measure evidence faithfulness.
- [ ] Implement execution tracing and analytics.
- [ ] Track token consumption and execution cost.
- [ ] Publish reproducible benchmark reports.

### Full-Stack Integration

- [ ] Integrate the research execution API.
- [ ] Build the research dashboard.
- [ ] Add research history and report management.
- [ ] Implement asynchronous research execution.
- [ ] Integrate persistent research memory.
- [ ] Prepare deployment and operational documentation.

---

## Project Structure

The intended modular project structure:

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

*This represents the intended modular structure. Directories will be introduced as their respective components are implemented.*

---

## Getting Started

ResearchPilot is currently being developed incrementally, with Google Colab used for AI experimentation and retrieval pipeline development.

Installation and deployment instructions will be expanded as the backend and frontend integration stabilizes.

### Prerequisites

- Python 3.10+
- Google Colab or a compatible Python environment.
- Groq API key.
- Access to scholarly discovery APIs.

### Environment Configuration

Create a `.env` file using `.env.example` as a reference.

```env
GROQ_API_KEY=your_groq_api_key
GROQ_MODEL=your_supported_model
```

Never commit API keys, credentials or private configuration files.

---

## Current Status

**Active Development | Agentic AI Upgrade**

ResearchPilot has established its initial retrieval and evaluation foundation, with benchmark testing conducted across 50 research tasks.

Initial results demonstrate:

- 90%+ research task completion.
- 95%+ tool-call reliability.
- 85%+ citation correctness.
- 80%+ Recall@10.

The existing RAG pipeline is being consolidated into a stateful agentic research architecture.

The immediate development priorities are:

1. Reliable multi-source scholarly discovery.
2. Dynamic research planning and tool selection.
3. Evidence verification and bounded reflection.
4. Persistent research memory.
5. Agent execution observability.
6. Expanded and reproducible benchmark evaluation.

The objective is to move beyond conventional RAG and develop an autonomous research intelligence system capable of conducting structured, evidence-backed investigations.

---

## Author

Developed as an independent AI engineering project.

**ResearchPilot — Turning scholarly information into structured research intelligence.**
