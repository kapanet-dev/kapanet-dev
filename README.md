<!-- SPDX-License-Identifier: AGPL-3.0-only -->

# KAPANET-DEV

> **비공식 프로젝트입니다.** 한국산업인력공단(Q-Net), 국토교통부, 한국감정평가사협회와 무관하며, 이들 기관의 승인·후원을 받지 않았습니다. 공식 정답·법령 해석·감정평가 결과를 보증하지 않으니 중요한 판단은 원문과 공식 자료로 확인하세요.
>
> _Unofficial project — not affiliated with or endorsed by HRDK (Q-Net), the Ministry of Land, Infrastructure and Transport (MOLIT), or the Korea Association of Property Appraisers._

감정평가 공부와 실무를 돕는 열린 자료·도구 모음입니다. 공공 원문(법령·실무기준·기출·공공데이터)을 출처와 판본을 밝혀 정리합니다.

**시작하기:** [kapanet.dev](https://kapanet.dev/)에서 역할별 안내와 저장소별 기능을 확인하세요. 에이전트 작업 도구 준비는 [agent-kit](https://github.com/kapanet-dev/agent-kit)에 있습니다.

법령·실무기준은 [실무 안내](https://kapanet.dev/skills/)에서 확인하세요.

AI 도구 연결은 기본 로컬 MCP `kapa`를 [kapa_mcp 안내](https://kapanet.dev/kapa_mcp/)대로 설치합니다. 아파트 거래 조회 MCP `kapa-data`는 **선택**이며 `kapa`와 별도로 [kapa_runtime 안내](https://github.com/kapanet-dev/kapa_runtime#로컬-데이터-조회-mcp)에 따라 등록합니다. 없어도 `kapa`는 그대로 동작하고, 두 서버는 서로 호출하거나 자격증명을 공유하지 않습니다. 실거래 자료는 전국을 대상으로 수집합니다. 현재 조회 가능한 지역과 계약월은 `get_data_coverage`로 확인하세요.

[현행 구조와 저장소별 구현·제안 기능](https://github.com/kapanet-dev/.github/blob/main/docs/architecture.md)

저장소 바로가기 · [kapa_skills](https://github.com/kapanet-dev/kapa_skills) · [kapa_mcp](https://github.com/kapanet-dev/kapa_mcp) · [kapa_runtime](https://github.com/kapanet-dev/kapa_runtime) · [kapa_knowledge](https://github.com/kapanet-dev/kapa_knowledge) · [kapa_exam](https://github.com/kapanet-dev/kapa_exam)

공개 데이터셋(Hugging Face): [kapa-market-data](https://huggingface.co/datasets/kapanet-dev/kapa-market-data) · [kapa-market-stats](https://huggingface.co/datasets/kapanet-dev/kapa-market-stats) · [rone-stats](https://huggingface.co/datasets/kapanet-dev/rone-stats)

## English summary

KAPANET-DEV provides open resources and tools for appraisal exam candidates and practitioners. Start at [the hub](https://kapanet.dev/). The local `kapa` MCP is the main AI tool. Apartment transaction lookup through `kapa-data` is optional and uses a separate local snapshot. Check available regions and contract months with `get_data_coverage`.
