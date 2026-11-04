# Roadmap and limitations

[Home](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home) · [한국어](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap-KO) · [Evaluation](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation) · [Demo](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo)

## Current limits

1. **Table selection can be semantically wrong.** The captured elderly-population-share result returns an elderly-household table. This is a concrete PoC failure, and recommendations need independent checking against the measure requested.
2. **Golden-set generalization is unresolved.** The 89-question retrieval set was reused during development. Some questions were synthesized from table labels and made retrieval easier. A human-labeled, independent final set is needed before claiming general service accuracy.
3. **Complex questions are hard.** Multiple required tables and concept-worded questions have lower retrieval coverage than exact-name questions in the captured test dashboard.
4. **Refusal behavior needs a service-level check.** Tracing found one graph configuration routing all 78 test questions to `guide`, even though the evaluator reported a no-answer F1 from its own threshold.
5. **Latency and ranking trade off.** Optional second-stage LLM selection can improve some top-rank outcomes but substantially increases tail latency; alternative models lower latency while changing Hit@1 and no-answer F1.

## Next work

| Priority | Work | Success evidence |
| --- | --- | --- |
| 1 | Correct measure and dimension interpretation, then retest the PoC failure | Right table or honest refusal for elderly-population-share and similar questions |
| 2 | Build an independently human-labeled final evaluation set | Frozen labels and one-time test report with type breakdown and uncertainty |
| 3 | Align graph `gate` refusal with evaluated behavior | L1/L4 refusal path counts and trace evidence match scored decisions |
| 4 | Improve multi-table and concept-question retrieval | Paired Hit@k/Complete@k gains on held-out questions without filter-recall loss |
| 5 | Connect retrieval, numerical calculation, visualization, and conversation into an end service | End-to-end results checked with source cells and stage-level traces |

These are planned outcomes, not delivered scores. [Detailed limitations and candidate fixes](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) · [Current project state](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/docs/current-state.md)
