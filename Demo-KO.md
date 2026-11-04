# 챗봇 PoC·평가·관측 데모

[홈](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo) · [개요](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Overview-KO) · [평가](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)

**실제 화면을 녹화한 96.1초 영상**입니다. 도입부(0~4초), FastAPI + Next.js 챗봇(4~48.7초), L1 평가 대시보드(48.7~68.2초), 별도 Jaeger 평가 trace(68.2~96.1초)를 차례로 보여 줍니다. 무음 영상이며 질문 준비·결과 확인은 1.5배속, 응답 대기는 2배속입니다. [MP4 열기·다운로드](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/rag-demo.mp4)

<video controls width="960" src="https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/rag-demo.mp4"></video>

위키에서 플레이어가 보이지 않으면 위의 MP4 링크로 영상을 여세요.

## 1. 챗봇 PoC

사용자가 “65세 이상 인구 비율”을 선택하면 앱은 조건 분석, 하이브리드 검색, 1차 리랭킹, 답 없음 판정, 표 안내 문장, KOSIS 출처 카드를 표시합니다. 실제 결과는 고령자 가구 표 `DT_1JC1723`을 추천합니다. **이 표는 요청한 고령 인구 비율을 직접 측정하지 않습니다.** 영상은 질문부터 출처까지 이어지는 동작의 증거이며 이 질문의 정답 사례는 아닙니다. 화면의 답을 꾸미거나 바꾸지 않았습니다.

![챗봇 질문과 추천 결과·출처 카드](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/chatbot-result.png)

## 2. L1 통계표 검색 평가

영상의 별도 test 실행 대시보드는 Hit@1 **33.3%**, Hit@5 **48.3%**, MRR **0.389**, SlotRecall@5 **47.2%**를 보여 줍니다. 질문 유형별 차트에서 답 있는 문항은 `n=60`입니다. 이 숫자를 별도의 89문항 미세조정 실험 결과와 혼용하지 않습니다. [평가 방식](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)

![L1 평가 지표와 유형별 차트](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/evaluation-dashboard.png)

## 3. OpenTelemetry + Jaeger

영상에서는 `kosis-evals` 검색 후 trace 하나를 열고 `retrieve` span을 선택해 Tags를 펼칩니다. 이 trace는 **span 6개**, 소요 **213.58ms**입니다. 앞의 L1 HTML 리포트를 생성한 trace가 **아닌 별도 평가 실행**입니다. trace는 처리 경로·지연을 보여 주고, 정답 점수는 평가기가 계산합니다. [관측 상세](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)

![Jaeger retrieve span과 Tags](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/jaeger-trace.png)

## 발표 자료

[실전 2 발표 자료 27장 다운로드](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf). 발표 자료는 2026-11-03 기준 프로젝트를 요약합니다. 주요 숫자를 읽을 때 필요한 측정 조건·한계는 [평가 페이지](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO)에 적었습니다.
