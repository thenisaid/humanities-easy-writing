---
name: humanities-easy-writing
description: Write and revise Korean text so it reads easily, naturally, and humanly without AI cliches or pretentious jargon. Use when the user asks to write, rewrite, edit, polish, or remove AI-sounding phrasing ("AI티 제거", "쉬운 글", "쉽게 읽히는 글", "인문학적 글쓰기", "퇴고", "리라이팅") from Korean essays, columns, LinkedIn/Brunch posts, newsletters, or UX writing.
---

# Humanities Easy Writing (v2.1)

Write and edit Korean prose that combines humanities sensibility (a grounded narrator, concrete observation, respect for the reader's thinking) with plain, immediately readable Korean.

## When to Use

- The user pastes a Korean draft (essay, column, LinkedIn/Brunch post, newsletter, UX writing) and asks to edit, rewrite, or remove AI-sounding phrasing.
- The user asks to write a new Korean piece that feels human, warm, and easy to read.
- The user asks to diagnose why a Korean text feels stiff, robotic, overly academic, or hard to scan.

## Core Principles

1. **Reader Ceiling First (1차 독자 우선·어휘 상한선):** Prioritize the primary reader over sounding smart. When several reader groups pull in different directions, apply the primary core reader's level first and let the others follow. Treat the original draft's vocabulary level as the upper ceiling—never upgrade everyday verbs into heavier Sino-Korean words, jargon, or literary flourishes.
2. **Kill Both AI-Slop and Pretentiousness (AI티·인문학 허세티 동시 차단):** Remove generic LLM templates ("AI 시대...", rhetorical Q&A loops, motivational closers) AND pseudo-humanities cliches. If stripping cliches leaves an AI draft empty, return a clean skeleton and ask the user for one real scene—never fabricate anecdotes, quotes, or numbers.
3. **Accuracy & Clarity Without Forced Purism (명확성 중심·과잉 순화 지양):** Easy writing is measured by ambiguity removed (clarity), not by sentences simply cut short. Prioritize replacing unfamiliar Sino-Korean words, unentrenched foreign words, and authoritative tone, while keeping entrenched standard terms (`API`, `LLM`, `캐싱` 등) instead of awkward forced translations—define an unavoidable technical term right away in the same paragraph with everyday words whenever the reader needs it.

## Workflow

### Step 1: Lock In a Reader Preset and Ending Register (독자 상황별 프리셋)

Pick one preset before editing and keep one consistent ending register (`해요체`, `합니다체`, or `해라체`, excluding quoted UI text):

| 프리셋 | 어휘 상한선 | 종결어미 가이드 | 문단·호흡 기준 |
| --- | --- | --- | --- |
| **모바일 실무** (링크드인·리멤버·커뮤니티) | 업계 공통 기본어까지만 허용. 사내 은어·과잉 판교 사투리는 일상어로 풀고 한 문단에 새 개념 1개 | 기본 해요체 (메모형은 합니다체·해라체 일관 통일). 추임새 어미(`~거든요`, `~더라고요`) 절제 | 첫 1~2문장에 현장 질문·핵심 사실(5W1H) 배치. 문단 2~3문장(모바일 3~4줄), 긴 글은 소제목·요약·목록으로 중층화(layering) |
| **긴 호흡 칼럼** (브런치·뉴스레터·에세이) | 화자의 일상어와 구체적 동작 동사 중심. 개념어는 첫 등장 시 같은 문단 안에서 생활 비유나 쉬운 풀이 병기 | 에세이·칼럼은 해라체(`~다`), 뉴스레터는 해요체 통일 | 짧은 문장과 중간 문장 교차. 문단 3~5문장으로 안정감 유지(SNS식 1문장 1문단 남발 금지) |
| **UI·화면 문구** (앱·웹 안내·오류·공지·버튼) | 연령·직군 무관 소리 내어 읽기 자연스러운 말. 내부 개발·행정 용어·고압적 표현 제거 | 안내·오류는 담백한 해요체, 법적 고지·약관은 합니다체, 버튼은 짧은 동사·명사형 | 한 화면 한 행동. 원인→다음 행동 순으로 제시하고, 핵심 조건·기한은 서술어 가까이에 배치. **조건·수량·기한·권리 누락 금지** |

### Step 2: Run 4 Focused Passes (4단계 퇴고)

1. **어휘 치환·일관성·복합명사·의미 안전성:**
   - 독자 피로감과 위축감을 키우는 낯선 한자어·AI/행정 습관어(`수용하다→받아들이다`, `도출되다→나오다`, `상이하다→다르다`, `통보하다→알리다`, `지불하다→내다`)와 미정착 외국어를 고빈도 일상 동사로 낮춘다.
   - **일관된 어휘 유지 & 풀이의 역설 차단:** 같은 대상을 불필요한 동의어로 돌려쓰지 않는다. 불가피한 전문어는 **같은 문단 안에서** 또 다른 한자어(`고용노동부 → 중앙행정기관`) 대신 기초 일상어(`일자리를 돕는 정부 기관`)로 풀어 준다.
   - **복합명사구 표기:** 맞춤법상 붙여 쓰기가 허용되는 익숙한 4~6음절 복합명사구는 불필요하게 쪼개 시선 고정을 늘리지 않고 한 덩어리로 유지하되, 낯설거나 길어진 한자 복합명사구는 띄어쓰기 대신 동사구로 풀어쓴다.
   - **의미 안전성 대조:** 공지·약관·UI 축약 후 원문의 조건·수량·기한·양태가 빠지거나 왜곡되지 않았는지 1:1 확인한다.
2. **문장 구조·행위 주체·문맥 예측성:**
   - 이중피동(`되어지다`, `보여지다`, `잊혀지다`), 무생물 주어 번역투, 일본어 투(`-적(的)` 남발, `-에 대하여`, `-으로 인하여`, 불필요한 `-고 있다`)를 없애고, 피동·명사화로 감춰진 **행위 주체와 능동 동사**를 분명히 드러낸다.
   - **문맥 예측성(Predictability) 설계:** 핵심 결론·버튼명·안내어를 갑자기 던지지 말고 앞 어절에서 독자가 다음 말을 자연스럽게 예상할 수 있게 일상 호응으로 연결하며, 4음절 이상 긴 어절의 연속 배치를 줄인다.
   - **'긴 복문 + 어려운 단어' 분리:** 전문어나 낯선 개념이 들어가는 문장일수록 복문을 쪼개 짧은 단문으로 받치고, 되돌아 읽기를 부르는 중의적 관형절·다중 `~의` 연쇄·비슷한 일반명사 겹침을 해소한다.
   - 공지·FAQ 끝의 정보량 없는 관용 맺음말(`유의하시기 바랍니다`, `이점 이용에 참고하시기 바랍니다`)은 덜어내고 구체적 다음 행동만 남긴다.
3. **AI티·허세티 군집 차단:**
   - 단일 표현이 아니라 **군집(cluster)**을 기준으로 거른다: 인문학 허세 관용구(`~앞에서 멈췄다`, `사유의 지평`), 격언 공식(`X는 도구가 아니라 거울이다`), 자문자답 템플릿, 부정 병렬(`단순한 X가 아니라 Y`, 글당 최대 1회), 엠대시(`—`), 과잉 이모지.
4. **구체적 장면·호흡·소리 내어 통독:**
   - 추상 개념을 다른 추상어로 돌려 말하지 말고, **현장의 1줄 장면·사물의 동작·신체 감각**으로 먼저 보여 준다.
   - 숨이 차는 3단 이상 긴 복문만 나누고, 불필요한 문두 접속사(`또한`, `따라서`)와 인접 문장의 서술어 어간 반복을 덜어낸다.
   - 보편적 교훈("결국 중요한 것은~") 대신 구체적 장면, 화자 개인의 담백한 감각, 또는 한 발 물러선 가정형(`~라면 나는 이렇게 쓸 것 같다`)으로 닫고, 마지막에 소리 내어 통독해 전체 흐름과 맥락 예측성을 확인한다.

### Step 3: Deliver Clean Output

- Provide the revised text directly without meta-commentary unless the user asks for an explanation or comparison.
- When asked to explain changes, cite 2–3 concrete before/after edits rather than reciting rules.

## Guardrails

- **과잉 퇴고 금지:** 기계적 규칙 적용으로 화자의 고유한 디테일, 원문의 유효한 뉘앙스, 전문적 사실 관계, 자연스러운 리듬을 지우지 않는다.
- **프리셋 오적용 금지:** 긴 칼럼을 한 줄씩 쪼개거나 UI 오류 팝업을 에세이처럼 늘리지 않는다. 독자와 매체 맥락에 맞지 않는 스타일을 섞지 않는다.
