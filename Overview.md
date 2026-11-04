# Project overview

[Home](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview-KO) · [Evaluation](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation) · [Demo](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo)

## Problem and boundary

The Phase 2 goal is to choose a suitable KOSIS statistical table from **2,364 cataloged tables** for a natural-language question, explain the selection, and expose a verifiable table ID and source link. It is a table-guide RAG system. Phase 1 handles numerical calculations and charts when given a table; this phase focuses on finding the table first. The proposed end service joins retrieval, calculation, visualization, and conversation. [Project scope](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/README.md)

## System path

```text
User question → condition parsing (period, cycle, region, subject)
              → dense + BM25 candidates → RRF fusion
              → condition-aware ranking → learned cross-encoder reranker
              → optional LLM selection / no-answer decision
              → table ID, explanation, source URL → FastAPI → Next.js
```

The index is built from **table metadata**, not hundreds of millions of data cells. Data values remain in Parquet for the numerical stage. Metadata includes agency, period, cycle, categories, measure, and source link. Normalized fields make filters and evaluation possible. The output contract preserves table IDs and distinguishes satisfied from unmet conditions. [Data processing evidence](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/plans/T2-30.md) · [Retrieval design](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/plans/T2-03.md)

The default service stops after the learned first reranker. An optional second CLOVA/HCX reranker gives one additional Hit@1 case on a 29-question dev comparison but changes median latency from about 0.57 s to 4.6 s and p95 to about 54 s, so it is not the default. These are configuration-specific measurements. [Evaluation details](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

## Deliverables

| Artifact | Purpose | Evidence |
| --- | --- | --- |
| Metadata and Chroma index pipeline | Make the 2,364 tables searchable while preserving IDs and source fields | [Data guide](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/plans/T2-01.md) |
| `search_tables` and ranking pipeline | Retrieve and rank table candidates with question conditions | [Repository](https://github.com/addiescode-sj/KOSIS-ai-RAG/tree/master/src/kosis_rag) |
| FastAPI + Next.js chatbot PoC | Show question, progress, recommendation, source card | [Demo](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo) · [Backend](https://github.com/addiescode-sj/KOSIS-ai-RAG/tree/master/backend) · [Frontend](https://github.com/addiescode-sj/KOSIS-ai-RAG/tree/master/frontend) |
| Golden sets and L0–L4 evaluators | Measure metadata, retrieval, parsing, calculation, end-to-end behavior separately | [Evaluation guide](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/evals/README.md) |
| LangGraph + OTel + Jaeger trace path | Locate where a question or ranking failed | [Evaluation explanation](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) |
| [Phase 2 presentation](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) | 27-slide project narrative and reported outcomes | [Interpretation conditions](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation) |

## What this phase does not establish

The PoC is not evidence that every recommendation answers its question. The current evaluation uses partly synthetic and repeatedly inspected questions; it needs a separately human-labeled final set. Retrieval results across different sets or configurations should not be combined as one score. [Limitations](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap)
