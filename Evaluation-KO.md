# 평가와 관측

[홈](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation) · [데모](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO) · [로드맵](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap-KO)

## 왜 단계를 나눠 재나?

최종 답이 틀렸다는 사실만으로는 메타데이터, 검색, 질문 해석, 계산, 응답 경로 중 어디가 원인인지 알 수 없습니다. 결정적 평가 코드가 각 단계를 해당 정답과 대조합니다. **OpenTelemetry와 Jaeger는 처리 경로를 기록하고, 정답 점수는 계산하지 않습니다.** 그래프를 parse → retrieve → rerank → gate → guide/refuse로 나누고 노드 span을 관찰합니다. [설계·결과](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) · [평가 사용법](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/evals/README.md)

| 계층 | 확인 대상 | 대표 결과 |
| --- | --- | --- |
| L0 | 메타데이터 채움·매핑·적재 일치 | 기간·분류·세는 대상·ID의 품질 |
| L1 | 표 검색·순위·답 없음 | Hit@k, MRR, 답 없음 F1, 필터 recall |
| L2 | 질문 조건 추출 | 빈 조건도 포함한 필드 정확도·정밀도·재현율 |
| L3 | **정답 표를 주고** 수치 계산 | PASS/PARTIAL/FAIL, 오류 유형 |
| L4 | **검색 1위 표를 쓰는** 전체 경로 | 최종 판정, 실패 단계 |

검색 골든셋은 **117문항**(정답 있음 89, 없음 28), dev/test 39/78, 허용 정답 표 키 240개입니다. 범위와 라벨에는 한계가 있고 반복 사용한 질문의 점수는 맹검 최종 성능이 아닌 참고값입니다. 별도 라우팅 세트와 합성 학습 질문은 용도가 다릅니다. [골든셋 설명](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf)

## 검색 성과: 무엇을 바꿔서 몇 → 몇?

**같은 정답 있는 89문항 검색 세트**(Hit@5는 비율, 95% CI는 보고된 표 단위 부트스트랩):

| 구성 | Hit@1 | Hit@5 | MRR@10 | 직전 대비 Hit@5 |
| --- | ---: | ---: | ---: | --- |
| 학습 전 bge-m3 + BM25 기준선 | 33.7% | **50.6%** | 0.407 | — |
| + 임베딩 미세조정, 평가표 학습 제외 | 41.6% | **60.7%** | 0.505 | +10.1%p [2.3, 18.8] |
| + 조건 슬롯 점수 조정 | 42.7% | **65.2%** | 0.521 | +4.5%p [1.1, 9.2] |
| + 1차 리랭커 미세조정 | 43.8% | **68.5%** | 0.545 | +3.4%p [−1.2, 8.2] |

마지막 구간은 0을 포함하므로 1차 리랭커의 추가 이득을 통계적으로 유의하다고 말할 수 없습니다. 앞의 두 구간은 보고된 값에서 양수입니다. 다만 같은 세트를 개발에 반복 사용했으므로 독립 평가가 필요합니다. 조건 단계는 후보를 삭제하지 않고 점수만 조정해 정답 표 보존에 유리했습니다. [근거와 해석](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf)

**별도 dev 정답 있음 29문항 비교:** BM25 MRR **0.316**(Hit@1 8, Hit@5 13) → KURE-v1 0.401 → 조건 필터 0.534 → 학습 가중치를 쓴 하이브리드·조건·1차 리랭커 **0.656**(Hit@1 17, Hit@5 22)입니다. 마지막 값은 작은 dev 세트의 낙관적 참고값으로, 위 89문항 실험과 합치거나 미사용 test의 확정 개선으로 표현하지 않습니다. 선택적 CLOVA 2차 리랭커는 MRR 0.668, Hit@1 +1문항이었지만 지연 중앙값이 0.57초에서 4.6초, p95는 약 54초가 됐습니다. [측정표](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf)

**답 없음 선택, 별도 test 78문항:** 점수 임계값은 F1 **0.474**, 답 있는 질문 오거절 **40/60**이었습니다. HCX-007 생각 low·프롬프트 v2는 F1 **0.882**, 오거절 **1/60**, 지연 p50/p95 10.9/31.4초였습니다. GPT-4o-mini v3는 test F1 0.774, 오거절 1/60, 지연 1.2/2.1초지만 Hit@1은 24로 HCX의 33보다 낮았습니다. 모델과 프롬프트 설정이 달라 F1 차이를 단일 변수 효과로 보지 않습니다. [모델 비교](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf)

## 관측으로 알게 된 것

평가 실행은 test **78/78문항**의 L1 Jaeger trace를 남겼습니다. 노드 기준으로 검색 실패 50건을 `retrieve` 31건과 `gate` 19건으로 나눴습니다. 한 서비스 그래프 설정에서는 78문항 모두 `guide` 경로를 탔습니다. 그 설정의 답 없음 F1은 그래프의 거절이 아니라 평가기 임계값이 낸 값이었습니다. 서비스 자체의 거절 성능으로 해석하기 전에 경로를 고쳐야 합니다. [trace 발견](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf)

![L1 test 지표와 질문 유형별 차트](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/evaluation-dashboard.png)

*별도 L1 test 실행 대시보드: Hit@1 33.3%, Hit@5 48.3%, MRR 0.389, SlotRecall@5 47.2%. 유형 차트는 정답 있는 60문항을 표시합니다. 위 개선 연쇄를 증명하는 화면은 아닙니다.* [평가 캡처](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO)

![retrieve span의 Tags를 펼친 Jaeger trace](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/jaeger-trace.png)

*별도 Jaeger 평가 trace: span 6개, 213.58ms, `retrieve` Tags 표시. 위 L1 HTML 리포트의 trace가 아닙니다.* [관측 캡처](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO)

## 해석의 한계

과거 실전 1의 90문항 세트에서 정답 표를 준 L3는 **86/90**, 검색 1위 표를 쓴 L4는 **25/90**이었습니다. 그 설정에서 검색이 깎는 몫을 보여 주며 현재 실전 2 전체 서비스 점수는 아닙니다. 오류 분석으로 약 20건을 발견했고 일부는 수정, 일부는 후속 작업으로 남았습니다. 합성 말투, 작은 dev 집합, 골든셋 반복 사용, 서비스 거절 경로가 주요 한계입니다. [상세 설명](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) · [다음 작업](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap-KO)
