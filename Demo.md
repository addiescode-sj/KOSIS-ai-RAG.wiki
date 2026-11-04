# Chatbot PoC, evaluation, and tracing demo

[Home](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO) · [Overview](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview) · [Evaluation](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

The **96.1-second real-screen recording** shows a 0–4 s introduction, the FastAPI + Next.js chatbot (4–48.7 s), the L1 evaluation dashboard (48.7–68.2 s), and a separate Jaeger evaluation trace (68.2–96.1 s). The video is silent. Chatbot setup and result viewing play at 1.5×; the response wait plays at 2×. [Open or download the MP4](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/rag-demo.mp4)

<video controls width="960" src="https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/rag-demo.mp4"></video>

If this wiki view does not display the player, use the direct MP4 link above.

## 1. Chatbot PoC

The user selects “share of people aged 65+.” The app shows condition parsing, hybrid search, first reranking, no-answer judgment, generated table guidance, and a source card with a KOSIS URL. The visible result recommends `DT_1JC1723`, an elderly-household table. **That table does not directly measure the requested elderly population share.** The recording proves the interaction and source display, not answer correctness for this query. The actual output was retained; no answer was fabricated.

![Chatbot question, answer, and source card](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/chatbot-result.png)

## 2. L1 retrieval evaluation

The recorded test-split dashboard reports Hit@1 **33.3%**, Hit@5 **48.3%**, MRR **0.389**, and SlotRecall@5 **47.2%**. It includes a type-level bar chart; the answerable-question slice shown there has `n=60`. These numbers belong to this dashboard run and should not be substituted for the separate 89-question tuning series. [How evaluation works](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

![L1 evaluation dashboard](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/evaluation-dashboard.png)

## 3. OpenTelemetry + Jaeger

The recording searches `kosis-evals`, opens one trace, selects `retrieve`, and expands its Tags. The shown trace has **six spans** and a duration of **213.58 ms**. It is a separate evaluation trace, **not the trace behind the L1 HTML report** in the preceding segment. Traces explain the path and timing; evaluators compute accuracy scores. [Tracing details](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

![Jaeger retrieve span and Tags](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/jaeger-trace.png)

## Presentation

[Download the 27-slide Phase 2 presentation](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf). The slides summarize the project as of 2026-11-03. The wiki's evaluation page gives the measurement conditions and limitations needed to interpret its headline figures.
