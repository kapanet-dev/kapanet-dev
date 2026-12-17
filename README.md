<!-- SPDX-License-Identifier: AGPL-3.0-only -->
# KAPANET-DEV

> **비공식 프로젝트입니다.** 한국산업인력공단(Q-Net), 국토교통부, 한국감정평가사협회와 무관하며, 이들 기관의 승인·후원을 받지 않았습니다. 공식 정답·법령 해석·감정평가 결과를 보증하지 않으니 중요한 판단은 원문과 공식 자료로 확인하세요.
>
> *Unofficial project — not affiliated with or endorsed by HRDK (Q-Net), the Ministry of Land, Infrastructure and Transport (MOLIT), or the Korea Association of Property Appraisers.*

감정평가 공부와 실무를 돕는 열린 자료·도구 모음입니다. 공공 원문(법령·실무기준·기출·공공데이터)을 출처와 판본을 밝혀 정리합니다.

**시작하기:** [kapanet-dev.github.io](https://kapanet-dev.github.io/)에서 역할(수험·실무·AI 도구 사용·개발)에 맞는 안내를 고르세요. 에이전트 작업 도구 준비는 [agent-kit](https://github.com/kapanet-dev/agent-kit)에 있습니다.

AI 도구 연결은 기본 로컬 MCP `kapa`를 [kapa_mcp 안내](https://kapanet-dev.github.io/kapa_mcp/)대로 설치합니다. 아파트 거래 조회 MCP `kapa-data`는 **선택**이며 `kapa`와 별도로 [kapa_runtime 안내](https://github.com/kapanet-dev/kapa_runtime#로컬-데이터-조회-mcp)에 따라 등록합니다. 없어도 `kapa`는 그대로 동작하고, 두 서버는 서로 호출하거나 자격증명을 공유하지 않습니다. 실거래 자료는 전국을 대상으로 서울부터 수집했습니다. 부산 등 조회 가능한 지역과 계약월은 `get_data_coverage`로 확인하세요.

[현행 구조와 저장소별 구현·제안 기능](https://github.com/kapanet-dev/.github/blob/main/docs/architecture.md)

| 저장소 | 내용 |
|---|---|
| [kapa_skills](https://github.com/kapanet-dev/kapa_skills) · [사이트](https://kapanet-dev.github.io/kapa_skills/) | 감정평가 실무기준·관계법령 스킬과 실무 안내(거래사례 비교표, 시점수정 계산표 등) |
| [kapa_mcp](https://github.com/kapanet-dev/kapa_mcp) · [문서](https://kapanet-dev.github.io/kapa_mcp/) | 위 자료를 AI 도구에서 읽는 로컬 MCP 어댑터 |
| [kapa_runtime](https://github.com/kapanet-dev/kapa_runtime) | 공공 실거래 데이터 수집·검증·게시 런타임과 비교표·시점수정 명령 |
| [kapa_knowledge](https://github.com/kapanet-dev/kapa_knowledge) | 출처·검토 상태를 구분한 지식 지도 |
| [kapa_exam](https://github.com/kapanet-dev/kapa_exam) | 감정평가사 1차·2차 기출 학습 자료 |

공개 데이터셋(Hugging Face): [kapa-market-data](https://huggingface.co/datasets/kapanet-dev/kapa-market-data) · [kapa-market-stats](https://huggingface.co/datasets/kapanet-dev/kapa-market-stats) · [rone-stats](https://huggingface.co/datasets/kapanet-dev/rone-stats)
