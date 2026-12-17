# 🔎 GenAI Incident Knowledge Assistant (RAG)

> Finds similar historical incidents and summarizes how they were resolved.

**GenAI** · **Highlight:** 50% reduction in incident resolution time

`LLM` · `RAG` · `Enterprise knowledge retrieval`

## Overview

| | |
|---|---|
| **Problem** | Support teams searched disconnected knowledge sources by hand to find relevant past incidents. |
| **Solution** | A retrieval-augmented assistant that pulls relevant incident records, assembles bounded evidence, generates guidance and checks it against that evidence. |
| **Users** | Production-support analysts, incident managers and application operations teams |

## Impact

- Incident resolution time reduced by 50%
- Historical knowledge available at the point of triage

## Architecture

```mermaid
flowchart TB
  U([👤 Support analyst]):::io --> API[Assistant API<br/>validate and normalize]:::app
  subgraph RAG[RAG pipeline]
    API --> RT[🔎 Retrieval]:::ai
    KB[(📚 Approved incident<br/>history)]:::data --> RT
    RT --> CTX[Context assembly<br/>filter and bound]:::app
    CTX --> L[🧠 LLM synthesis]:::ai
    L --> CHK{{🛡️ Grounding check}}:::guard
  end
  CHK --> OUT([📋 Similar incidents and<br/>resolution guidance]):::io
  OUT --> H([✅ Engineer validates]):::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

## End-to-end call flow

```mermaid
sequenceDiagram
  autonumber
  actor U as Support analyst
  participant A as Assistant API
  participant R as Retriever
  participant K as Incident knowledge
  participant L as LLM
  U->>A: Describe symptoms
  A->>R: Normalized query
  R->>K: Search historical incidents
  K-->>R: Relevant records
  R->>A: Bounded evidence context
  A->>L: Question and evidence
  L-->>A: Similar cases and approaches
  A->>A: Check grounding
  A-->>U: Guidance for review
  Note over U: Engineer validates before acting
```

## AI and engineering concepts

| Concept | How it applies |
|---|---|
| **RAG** | Answers draw on approved incident records and not only on model memory. |
| **Context engineering** | Retrieved evidence is filtered and bounded before generation. |
| **Human in the loop** | Guidance supports the engineer, who makes the final decision. |

### Step by step

1. Analyst submits sanitized symptoms and investigation context.
2. Application validates and normalizes the incoming request.
3. Prepare a query that represents the incident symptoms.
4. Retrieve relevant records from approved historical incidents.
5. Select useful historical context for the model request.
6. Identify similar incidents and summarize resolution approaches.
7. Format the findings as readable incident guidance.
8. Support engineer validates the guidance before acting.

## Tech stack

| Layer | Technology |
|---|---|
| AI | LLM, retrieval-augmented generation |
| Data | Approved historical incident records |

## Techniques used

- Retrieval over enterprise knowledge
- Similar-incident identification
- Bounded context assembly
- Grounding check
- Human review

## Hybrid search and reranking (proposed design)

This is a suggested retrieval upgrade, not a documented part of the delivered solution.

```mermaid
flowchart LR
  Q([Query]):::io --> B[BM25 keyword search]:::app
  Q --> V[Vector search]:::ai
  B --> F[Reciprocal rank fusion]:::app
  V --> F
  F --> R[Cross-encoder reranker]:::ai
  R --> C[Top-k context to LLM]:::io
  classDef io fill:#E3F2FD,stroke:#1565C0,color:#0D2B45,stroke-width:2px
  classDef app fill:#E0F7FA,stroke:#00838F,color:#0D2B45
  classDef ai fill:#EDE7F6,stroke:#5E35B1,color:#0D2B45,stroke-width:2px
  classDef data fill:#FFF3E0,stroke:#EF6C00,color:#0D2B45
  classDef guard fill:#FFEBEE,stroke:#C62828,color:#0D2B45,stroke-width:2px
```

- **Hybrid search:** keyword search catches error codes and system messages, while vector search matches meaning across historical incidents.
- **Fusion:** reciprocal rank fusion merges the two rankings without having to compare their raw scores.
- **Reranking:** a cross-encoder rescores a short candidate list so only the most relevant items reach the model.
- **How to prove it helps:** compare recall@k, MRR and latency for vector-only, hybrid, and hybrid with reranking.

## Evals (proposed)

Incident-to-known-incident retrieval recall@k and MRR; resolution relevance judged by support SMEs; answer faithfulness; unsupported recommendation rate; citation coverage; and time-to-triage comparison.

| Metric | What it measures |
|---|---|
| Recall@k, MRR | Right past incidents are retrieved and ranked high |
| Faithfulness | Answer is supported by evidence |
| Resolution relevance | Expert rating |
| Time to triage | Operational effect |

## Observability (proposed)

Useful trace spans: request normalization, retrieval query, retrieved document IDs, ranking, prompt assembly, model generation, and response validation. Log IDs and scores rather than incident text; redact customer and operational identifiers.

| Stage | Signals to capture |
|---|---|
| Retrieval | Document IDs and scores |
| Prompt assembly | Context size |
| Generation | Latency, tokens |
| Review | Engineer feedback |

## Safety and guardrails (recommended)

Use approved knowledge sources, access-aware retrieval, PII/customer-data redaction, prompt-injection screening for retrieved content, evidence-grounded answers, and human approval for operational changes.

## Production hardening (next steps)

- Access-aware retrieval and PII redaction
- Prompt-injection screening of retrieved text

---
*Sanitized case study. No proprietary code, data or internal identifiers are included.*

[← Back to portfolio](../../README.md)
