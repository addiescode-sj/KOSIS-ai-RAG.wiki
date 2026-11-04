# KOSIS AI 통계표 탐색 (RAG)

[English](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home) · **한국어** · [저장소](https://github.com/addiescode-sj/KOSIS-ai-RAG)

**문제 정의:** 이 프로젝트가 다루는 KOSIS 통계표는 2,364개입니다. 사용자는 질문은 알지만 표 이름, 기간, 분류, ID는 모를 수 있습니다. 표를 잘못 고르면 이후 수치 계산이 정확해도 답이 틀립니다. 실전 2는 [실전 1의 주어진 표 수치 계산](https://github.com/addiescode-sj/KOSIS-ai-nlp-summary/wiki)과 향후 통합 대화 서비스 사이에 놓일 **통계표 찾기** 단계입니다.

**만든 것:** 메타데이터 기반 RAG 통계표 안내, FastAPI + Next.js 챗봇 PoC, 검색 골든셋, L0–L4 계층 평가, LangGraph/OpenTelemetry/Jaeger 추적입니다. 기본 검색 경로는 dense·BM25 결합, 질문 조건에 따른 순위 조정, 학습된 1차 리랭커를 사용합니다. 2차 LLM 리랭커는 지연이 커서 선택 기능으로 둡니다. [구조](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview-KO) · [측정 결과](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)

## 문서 안내

| 페이지 | 내용 |
| --- | --- |
| [프로젝트 개요](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview-KO) | 문제, 구조, 데이터, 산출물 |
| [평가와 관측](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO) | 골든셋, L0–L4, 전후 성과, trace와 한계 |
| [PoC와 데모](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO) | 영상, 스크린샷, 실제 챗봇 결과, 평가·Jaeger 화면 |
| [변경 이력](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Changelog-KO) | 근거가 있는 프로젝트 진전 |
| [로드맵](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap-KO) | 남은 오류와 후속 작업 |

## 핵심 성과

반복 사용한 **정답 있는 89문항 검색 골든셋**에서 Hit@5는 임베딩 미세조정, 조건 슬롯 점수 조정, 1차 리랭커 미세조정을 거쳐 **50.6% → 60.7% → 65.2% → 68.5%**였습니다. 앞의 두 단계는 보고된 95% 신뢰구간이 0보다 컸고 마지막 +3.4%p의 구간에는 0이 포함됩니다. 이 값은 영상의 별도 L1 대시보드 실행 결과와 다릅니다. [측정 조건과 근거](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)

챗봇 데모에는 실제 한계도 드러납니다. “65세 이상 인구 비율” 질문에 **고령자 가구** 표 `DT_1JC1723`을 추천하지만, 이 표는 요청한 인구 비율을 직접 측정하지 않습니다. 영상은 동작 흐름의 증거이며 이 질문의 정답 사례는 아닙니다. [PoC 보기](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO)

문서 기준일: **2026-11-04**. 공개 자료에는 집계 근거와 미디어만 담고 비공개 문항별 평가 데이터는 넣지 않았습니다.

[실전 2 프로젝트 발표 자료 27장 다운로드](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf).
