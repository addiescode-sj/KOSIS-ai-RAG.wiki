# Chatbot PoC, evaluation, and tracing demo

[Home](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO) · [Overview](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview) · [Evaluation](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

The three captured screens show the FastAPI + Next.js chatbot PoC, an L1 retrieval evaluation dashboard, and a separate Jaeger evaluation trace. The English captions translate the explanatory labels; the underlying application, report, and trace retain their original interface text and values.

## 1. Chatbot PoC

The user selects “share of people aged 65+.” The app shows condition parsing, hybrid search, first reranking, no-answer judgment, generated table guidance, and a source card with a KOSIS URL. The visible result recommends `DT_1JC1723`, an elderly-household table. **That table does not directly measure the requested elderly population share.** The capture documents the result and source display, not answer correctness for this query. The actual output was retained; no answer was fabricated.

![Chatbot question, answer, and source card with English explanatory captions](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/chatbot-result-en.png)

## 2. L1 retrieval evaluation

The captured test-split dashboard reports Hit@1 **33.3%**, Hit@5 **48.3%**, MRR **0.389**, and SlotRecall@5 47.2%. It includes a type-level bar chart; the answerable-question slice shown there has `n=60`. These numbers belong to this dashboard run and should not be substituted for the separate 89-question tuning series. [How evaluation works](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

![L1 evaluation dashboard with English explanatory captions](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/evaluation-dashboard-en.png)

## 3. OpenTelemetry + Jaeger

The capture shows a `kosis-evals` trace with the `retrieve` span's Tags expanded. The trace has **six spans** and a duration of **213.58 ms**. It is a separate evaluation trace, **not the trace behind the L1 HTML dashboard** shown above. Traces explain the path and timing; evaluators compute accuracy scores. [Tracing details](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation)

![Jaeger retrieve span and Tags with English explanatory captions](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/jaeger-trace-en.png)

## Presentation

[Download the 27-slide Phase 2 presentation](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf). The slides summarize the project as of 2026-11-03. The wiki's evaluation page gives the measurement conditions and limitations needed to interpret its headline figures.
