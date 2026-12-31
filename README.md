# humanities-easy-writing (v2.1.0)

> **쉽게 읽히면서도 여운이 남는 한국어 글쓰기·퇴고 오픈소스 에이전트 스킬**  
> A research-backed Korean plain-writing & anti-AI-slop Agent Skill (`SKILL.md`) for essays, columns, LinkedIn/Brunch posts, newsletters, and UX/public notices.

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg)](LICENSE)

## 왜 만들었나요?

영어권 휴머나이저(Humanizer) 프롬프트를 그대로 번역해 쓰면 한국어 특유의 부자연스러움을 놓치기 쉽습니다. `humanities-easy-writing`은 한국어 이독성·안구운동 추적 연구(KCI·『한국심리학회지: 인지 및 생물』), 국립국어원 공공언어 지침, 국제표준 ISO 24495-2(Plain Language)를 실무 규칙으로 압축해 다음 문제를 해결합니다.

- **낯선 한자어·이중피동·일본어 투·관청투 제거:** `발생되어지고`, `~에 대하여`, `~로 인하여`, `지급업무가 중지됨을 알려드리오니`
- **AI티와 인문학 허세티 동시 차단:** `AI 시대에`, `단순한 X가 아니라 Y`, `사유의 지평`, `창문 앞에서 멈춰 섰다`
- **문맥 예측성 & 복합명사구 표기 최적화:** 웹·전 연령 독자가 어절마다 끊기지 않고 읽도록 앞뒤 호응을 설계하고, 익숙한 4~6음절 복합명사는 억지로 쪼개지 않음
- **의미 안전성 & 억지 순화어 경계:** 공지·약관·UX 문구의 **조건·수량·기한·권리**를 1:1 보존하고, `API`·`LLM`·`캐싱` 등 정착된 표준어는 어색한 한글로 억지 치환하지 않음
- **독자 상황별 3대 프리셋:** 모바일 실무(링크드인·리멤버) / 긴 호흡 칼럼(브런치·뉴스레터·에세이) / UI·화면 문구별 어휘 상한선과 종결어미 통일

## 설치 방법 (Installation)

### 1) `skills.sh` CLI로 바로 설치 (Claude Code, Cursor, Codex, Windsurf 등)

```bash
npx skills add thenisaid/humanities-easy-writing
```

전역(모든 프로젝트)에 설치하려면 `-g` 옵션을 붙입니다.

```bash
npx skills add thenisaid/humanities-easy-writing -g
```

### 2) 수동 설치

이 저장소를 클론한 뒤 `skills/humanities-easy-writing/` 폴더를 사용 중인 AI 에이전트의 스킬 경로(예: `~/.claude/skills/humanities-easy-writing/`)에 복사합니다.

## Before / After 한눈에 보기

| 구분 | Before | After |
| --- | --- | --- |
| **모바일 실무** | 최근 당사는 고객의 결제 과정에 대하여 체계적인 분석을 진행하고 있습니다. 불필요한 단계의 존재로 인하여 사용자가 지불을 포기하는 현상이 지속적으로 발생되어지고 있기 때문입니다. | 요즘 결제 화면을 처음부터 다시 뜯어보고 있어요. 단계가 너무 많아 결제 직전에 나가는 사용자가 꾸준히 생기기 때문이에요. |
| **공공·UI 안내** | 2026년도 고용보험 기금펌뱅킹 회계마감 관계로 지원금 지급업무가 2026.12.28.(월) 18:00부터 2027.01.05.(화) 14:00까지 중지됨을 알려드리오니 양해하여 주시기 바랍니다. | 연말 회계 마감 때문에 2026년 12월 28일(월) 오후 6시부터 2027년 1월 5일(화) 오후 2시까지 지원금 입금이 잠시 멈춰요. |
| **IT·공지** | 점검 작업으로 인하여 서비스가 일시 중단됨을 안내드립니다. 이용이 불가하오니 참고하시기 바랍니다. | 시스템을 점검하는 동안 서비스를 잠시 멈춰요. 점검 시간에는 이용할 수 없어요. |

더 많은 사례는 [`skills/humanities-easy-writing/examples/before-after-showcase.md`](skills/humanities-easy-writing/examples/before-after-showcase.md)에서 확인할 수 있습니다.

## 저장소 구조 (`skills.sh` 호환)

```text
.
├── LICENSE
├── README.md
├── CHANGELOG.md
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── submit-stiff-korean.md
└── skills/
    └── humanities-easy-writing/
        ├── SKILL.md
        ├── references/
        │   ├── replace-glossary.md
        │   └── research-sources.md
        ├── examples/
        │   └── before-after-showcase.md
        └── evals/
            └── stress-test-cases.md
```

## 기여하기 (Contributing)

공공기관 안내문, 금융 약관, 앱·웹 오류 메시지에서 발견한 딱딱한 한국어나 자주 보이는 AI티 표현을 [이슈 템플릿](.github/ISSUE_TEMPLATE/submit-stiff-korean.md)으로 제보해 주세요.

## 라이선스

[CC BY-NC-ND 4.0 (Attribution-NonCommercial-NoDerivatives 4.0 International)](LICENSE) — © 2026 thenisaid

- **허용:** 출처를 밝히고 원형 그대로 공유, 개인 학습·참고, 비영리 목적의 도구 설치 및 사용
- **금지:** 수정·변경·번역·2차적 저작물 작성 및 배포, 상업적 이용, 재판매·유료 재배포
- 전문: <https://creativecommons.org/licenses/by-nc-nd/4.0/legalcode>
