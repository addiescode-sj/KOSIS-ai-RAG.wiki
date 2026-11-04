# KOSIS AI Table Discovery (RAG)

**English** · [한국어](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home-KO) · [Repository](https://github.com/addiescode-sj/KOSIS-ai-RAG)

**The problem:** KOSIS has 2,364 tables in this project's catalog. A user may know the question but not the table name, period, category, or ID. Selecting the wrong table can make a plausible numerical answer wrong before calculation begins. Phase 2 builds the table-finding step between [Phase 1's supplied-table calculation](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/wiki) and a future integrated conversation service.

**What we built:** a metadata-backed RAG table guide, a FastAPI + Next.js chatbot proof of concept (PoC), a retrieval golden set, layered L0–L4 evaluation, and LangGraph/OpenTelemetry/Jaeger tracing. The default retrieval path combines dense and BM25 search, condition-aware ranking, and a learned first reranker. A second LLM reranker is optional because its latency is high. [Architecture](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview) · [Measured results](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

## Explore

| Page | What it covers |
| --- | --- |
| [Overview](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview) | Problem, architecture, data, and deliverables |
| [Evaluation and observability](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation) | Golden sets, L0–L4, before/after results, traces, limitations |
| [PoC and demo](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo) | Screenshots of the chatbot result, evaluation dashboard, and Jaeger trace |
| [Changelog](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Changelog) | Evidence-backed project milestones |
| [Roadmap](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap) | Open failures and next work |

## Results at a glance

On the repeatedly used **89 answerable-question retrieval golden set**, Hit@5 progressed **50.6% → 60.7% → 65.2% → 68.5%** through embedding tuning, condition-aware score adjustment, and first-stage reranker tuning. The first two incremental gains had positive reported 95% confidence intervals; the final +3.4 percentage points did **not** clear zero. These figures are not the result of the separate L1 dashboard run shown in the demo captures. [Conditions, sources, and caveats](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

The chatbot demo shows a real limitation: for “share of people aged 65+,” it recommends an **elderly-household** table (`DT_1JC1723`), which does not directly measure that population share. The captured result documents the source display, not a correct answer to that question. [Inspect the PoC](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo)

Documentation snapshot: **2026-11-04**. This wiki publishes aggregate evidence and media, not private item-level evaluation data.

[Download the 27-slide Phase 2 project presentation](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf).
