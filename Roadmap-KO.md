# 로드맵과 한계

[홈](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Home-KO) · [English](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Roadmap) · [평가](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Evaluation-KO) · [데모](https://github.com/addiescode-sj/KOSIS-ai-RAG/wiki/Demo-KO)

## 현재 한계

1. **표의 의미를 잘못 맞출 수 있습니다.** 영상의 고령 인구 비율 질문에 고령자 가구 표가 나옵니다. 실제 PoC 실패이며, 추천 표가 질문의 세는 대상과 같은지 독립적으로 확인해야 합니다.
2. **골든셋 밖 성능은 아직 확정되지 않았습니다.** 89문항 검색 세트를 개발 중 반복 사용했습니다. 일부 합성 질문은 표 라벨을 반영해 검색을 쉽게 만들었습니다. 일반 사용자 성능을 말하려면 사람 라벨의 독립 최종 세트가 필요합니다.
3. **복합 질문이 어렵습니다.** 여러 표가 필요한 질문과 개념어 질문은 녹화된 test 화면에서 정확한 표 이름 질문보다 검색 성공률이 낮습니다.
4. **서비스 거절 경로를 검증해야 합니다.** 한 그래프 설정은 test 78문항 모두를 `guide`로 보냈습니다. 평가기의 임계값이 낸 답 없음 F1을 서비스의 거절 성능으로 볼 수 없습니다.
5. **순위 개선에는 지연 비용이 있습니다.** 선택적 2차 LLM 표 선택은 일부 1위 성과를 올리지만 긴 지연이 큽니다. 빠른 대체 모델은 Hit@1·답 없음 F1이 달라집니다.

## 다음 작업

| 우선 | 작업 | 완료를 판단할 근거 |
| --- | --- | --- |
| 1 | 세는 대상·분류 해석을 고치고 PoC 실패를 재검사 | 고령 인구 비율 등에서 맞는 표 또는 정직한 거절 |
| 2 | 사람이 직접 라벨링한 독립 최종 평가 세트 작성 | 고정 라벨과 한 번만 사용한 test 리포트·유형별 불확실성 |
| 3 | 그래프 `gate` 거절과 평가 판정을 일치시킴 | L1/L4 거절 수와 trace가 채점 결과와 일치 |
| 4 | 복수 표·개념어 검색 개선 | 미사용 질문의 짝지은 Hit@k·Complete@k 상승, 필터 recall 보존 |
| 5 | 검색·수치 계산·그래프·대화를 한 서비스로 연결 | 원본 셀 대조와 단계별 trace를 갖춘 종단간 평가 |

위 항목은 계획이며 달성한 점수가 아닙니다. [상세 한계와 개선 후보](https://raw.githubusercontent.com/wiki/addiescode-sj/KOSIS-ai-RAG/assets/project-presentation.pdf) · [현재 상태](https://github.com/addiescode-sj/KOSIS-ai-RAG/blob/master/docs/current-state.md)
