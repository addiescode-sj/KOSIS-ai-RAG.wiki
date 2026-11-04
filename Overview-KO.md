# 프로젝트 개요

[홈](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview) · [평가](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO) · [데모](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO)

## 문제와 범위

실전 2의 목표는 자연어 질문에 맞는 KOSIS 통계표를 **2,364개 목록**에서 찾고, 선택 이유·표 ID·원천 링크를 검증 가능한 형태로 안내하는 것입니다. 실전 1은 주어진 표에서 수치를 계산하고 그래프를 만들었습니다. 이번 단계는 그 전에 필요한 표 선택을 다룹니다. 향후 종합 서비스는 검색, 계산, 시각화, 대화를 연결합니다. [프로젝트 범위](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/README.md)

## 처리 경로

```text
질문 → 조건 추출(연도·주기·지역·대상)
     → dense + BM25 후보 검색 → RRF 결합
     → 조건 슬롯 점수 조정 → 학습된 Cross-Encoder 리랭커
     → 선택적 LLM 표 선택/답 없음 판정
     → 표 ID·추천 근거·출처 링크 → FastAPI → Next.js
```

색인 대상은 방대한 통계 **셀 값이 아니라 표 메타데이터**입니다. 실제 수치는 수치 계산 단계의 Parquet에 둡니다. 메타데이터에는 기관, 기간, 주기, 분류, 세는 대상, 출처 링크가 포함됩니다. 정규화된 필드를 필터와 평가에 사용하고, 결과는 표 ID와 충족·미충족 조건을 보존합니다. [데이터 처리 근거](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/plans/T2-30.md) · [검색 설계](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/plans/T2-03.md)

기본 서비스 경로는 학습된 1차 리랭커까지입니다. 선택 가능한 2차 CLOVA/HCX 리랭커는 dev 29문항에서 Hit@1 한 문항을 더 올렸지만 지연 중앙값이 약 0.57초에서 4.6초로, p95는 약 54초로 커져 기본값에서 제외했습니다. 이 수치는 해당 설정에서의 측정입니다. [평가 상세](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)

## 산출물

| 산출물 | 역할 | 근거 |
| --- | --- | --- |
| 메타데이터·Chroma 색인 | 2,364개 표의 ID와 출처를 유지해 검색 | [적재 가이드](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/plans/T2-01.md) |
| `search_tables`와 순위화 경로 | 질문 조건에 맞는 후보 검색·재정렬 | [저장소](https://github.com/addiescode-sj/KOSIS-ai-RAG/tree/master/src/kosis_rag) |
| FastAPI + Next.js 챗봇 PoC | 질문·진행 단계·추천 결과·출처 카드 표시 | [데모](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO) · [백엔드](https://github.com/addiescode-sj/KOSIS-ai-RAG/tree/master/backend) · [프론트엔드](https://github.com/addiescode-sj/KOSIS-ai-RAG/tree/master/frontend) |
| 골든셋과 L0~L4 채점기 | 메타데이터·검색·질의 이해·계산·종단간 동작 분리 측정 | [평가 안내](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/evals/README.md) |
| LangGraph + OTel + Jaeger | 질문 처리와 검색 실패 단계 추적 | [평가·관측 설명](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) |
| [실전 2 발표 자료](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) | 프로젝트 설명과 보고된 성과를 담은 27장 자료 | [해석 조건](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO) |

## 이번 단계에서 확정하지 않은 것

PoC가 모든 질문에 맞는 표를 고른다는 뜻은 아닙니다. 현재 평가는 합성 질문과 반복 검토한 문항을 일부 사용하므로 별도의 사람 라벨 최종 세트가 필요합니다. 평가 집합이나 설정이 다른 수치를 하나의 점수로 합치지 않습니다. [한계](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap-KO)
