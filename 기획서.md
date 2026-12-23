# 생태·환경교육 뉴스 자동 수집·요약 및 노션 DB 저장 워크플로우

매일 오전 8시(`Asia/Seoul`)에 구글 뉴스 RSS에서 생태·환경교육 관련 최신 기사를 자동으로 수집하고, Google Gemini API(`gemini-3.8-flash`)로 3줄 요약·분야 분류·수업 아이디어를 생성하여 노션(Notion) 데이터베이스에 저장하는 **노코드(No-Code) 자동화 워크플로우 기획서**입니다.

\---

## 1\. 기획 목적 및 기대 효과

|항목|내용|
|-|-|
|**기획 배경**|생태·환경교육 현장에서 수업에 바로 활용할 수 있는 최신 정책·동향 뉴스를 매일 수동으로 검색·선별·정리하는 데 많은 시간이 소요됨|
|**해결 목표**|① RSS 기반 자동 수집으로 검색 시간 단축<br>② AI 요약·분류·수업 아이디어 자동 생성으로 교육 기획 효율화<br>③ 중복 제거·재시도·오류 분기·알림으로 무인 운영 안정성 확보|
|**대상 사용자**|생태·환경교육 강사 및 환경교육 프로그램 기획·운영 담당자|
|**기대 효과**|매일 아침 선별된 기사 1건이 8개 속성으로 구조화되어 노션 DB에 축적되며, 요약 실패나 수집 없음 상황도 즉시 인지 가능|

\---

## 2\. 사용 도구 및 기술 스택

|구분|사용 도구|세부 역할 및 설정|
|-|-|-|
|**자동화 플랫폼**|n8n|스케줄 트리거, RSS 수집, 필터링, 중복 제거, 조건 분기, 오류 처리 오케스트레이션|
|**데이터 소스**|Google News RSS|검색어: `생태교육 OR 환경교육 OR 생물다양성` (`hl=ko\&gl=KR\&ceid=KR:ko`)|
|**AI 요약 모델**|Google Gemini API|`models/gemini-3.8-flash` (3줄 요약, 7개 분야 분류, 초등 고학년 활동 아이디어 1문장 JSON 생성)|
|**저장소(DB)**|Notion|8개 속성(`제목`, `요약`, `원문링크`, `발행일시`, `Guid`, `분야`, `수업아이디어`, `상태`) 데이터베이스|
|**알림 채널**|Gmail|수집 없음(`If` false 경로) 및 AI 요약 실패(`Error` 경로) 자동 알림 메일 발송|

* **노션 데이터베이스 보기 링크:** https://app.notion.com/p/43c0cf4d26bb809597aee2ed40aec13e?v=43c0cf4d26bb80f7a475000c946af080

\---

## 3\. 워크플로우 아키텍처 및 작업 과정

\[전체 워크플로우 구조]

### 전체 실행 흐름

```text
Schedule Trigger (매일 08:00)
  └─ RSS Read (100 items 수집)
       └─ Filter (정규식 키워드 필터링 → 95 items)
            └─ Remove Duplicates (guid || link 기준 중복 제거)
                 └─ Limit (최신 1건 제한)
                      └─ If (link is not empty)
                           ├─ \[true] Message a model (Gemini 3.8 Flash)
                           │           ├─ \[Success] Create a database page (Notion, 상태: 완료)
                           │           └─ \[Error]   Create a database page1 (Notion, 상태: 요약실패)
                           │                        └─ Send a message1 (Gmail: \[알림] AI 기사 요약 실패)
                           └─ \[false] Send a message (Gmail: 오늘 조건에 맞는 새 기사 없음)
```

### 노드별 주요 설정 요약

|순서|노드명|주요 설정값|설계 의도|
|:-:|-|-|-|
|1|`Schedule Trigger`|`triggerAtHour: 8` (`Asia/Seoul`)|업무 시작 전 매일 아침 1회 자동 실행|
|2|`RSS Read`|구글 뉴스 RSS 검색 URL (`onError: continueErrorOutput`)|원문 크롤링 없이 RSS 요약문(`contentSnippet`)만 수집|
|3|`Filter`|제목 정규식: `생태\|생물다양성\|환경교육\|멸종위기\|서식지\|습지\|외래종\|숲`<br>`Always Output Data: true`|생태교육 강사가 수업에 바로 활용할 소식만 선별해 불필요한 AI 호출 절감|
|4|`Remove Duplicates`|`removeItemsSeenInPreviousExecutions`, 기준: `{{ $json.guid \|\| $json.link }}`<br>`Always Output Data: true`|이미 처리한 기사의 중복 저장 방지|
|5|`Limit`|기본 1건 제한 (`Always Output Data: true`)|일일 1건씩 선별 저장하여 API 할당량·비용 통제|
|6|`If`|`{{ $json.link }}` → `is not empty`|수집된 새 기사가 0건일 때 오류 대신 알림 경로로 분기|
|7|`Message a model`|`models/gemini-3.8-flash`, `retryOnFail: true`, `waitBetweenTries: 5000`, `onError: continueErrorOutput`|JSON 형식으로 `summary`, `category`, `class\_idea` 추출|
|8|`Create a database page`|Notion 8개 속성 매핑, 상태: `완료`, `retryOnFail: true`|정상 요약 결과를 DB에 적재 (마크다운 코드 블록 제거 후 파싱)|
|9|`Create a database page1`|원본 4개 속성(`제목`, `원문링크`, `발행일시`, `Guid`) + 상태: `요약실패`|AI 요약 실패 시에도 원문 링크와 메타데이터 유실 방지|
|10|`Send a message` / `1`|수신: `your-email@example.com` (제출 시 마스킹)|수집 없음 및 요약 실패 상황을 담당자에게 즉시 통보|

### Gemini 프롬프트 설계

```text
너는 생태교육 강사를 돕는 조수다. 아래 기사를 읽고 JSON으로만 답하라.
- summary: 3줄 이내 요약, 줄마다 "- "로 시작
- category: 생물다양성, 기후변화, 습지와 하천, 숲과 도시생태, 해양생태, 자원순환, 생태교육 정책 중 하나
- class\_idea: 초등 고학년 대상 활동 아이디어 1문장
제목: {{ $json.title }}
내용: {{ $json.contentSnippet }}
```

\---

## 4\. 노션 데이터베이스 스키마 (8개 속성)

|속성명|유형|성공 경로 (`완료`) 매핑 값|오류 경로 (`요약실패`) 매핑 값|
|-|-|-|-|
|`제목`|Title|`{{ $('Limit').item.json.title }}`|`{{ $('Limit').item.json.title }}`|
|`요약`|Rich Text|`{{ JSON.parse($('Message a model').item.json.content.parts\[0].text.replace(/```json\|```/g, '').trim()).summary }}`|*(비움)*|
|`원문링크`|URL|`{{ $('Limit').item.json.link }}`|`{{ $('Limit').item.json.link }}`|
|`발행일시`|Date|`{{ $('Limit').item.json.isoDate }}`|`{{ $('Limit').item.json.isoDate }}`|
|`Guid`|Rich Text|`{{ $('Limit').item.json.guid \|\| $('Limit').item.json.link }}`|`{{ $('Limit').item.json.guid \|\| $('Limit').item.json.link }}`|
|`분야`|Select|`{{ JSON.parse($('Message a model').item.json.content.parts\[0].text.replace(/```json\|```/g, '').trim()).category.trim() }}`|*(비움)*|
|`수업아이디어`|Rich Text|`{{ JSON.parse($('Message a model').item.json.content.parts\[0].text.replace(/```json\|```/g, '').trim()).class\_idea }}`|*(비움)*|
|`상태`|Select|`완료`|`요약실패`|

> \*\*분류 카테고리(7종):\*\* `생물다양성`, `기후변화`, `습지와 하천`, `숲과 도시생태`, `해양생태`, `자원순환`, `생태교육 정책`

\---

## 5\. 필터 및 에러 처리 정책과 선택 이유

|정책 항목|적용 방식|선택 이유|
|-|-|-|
|**주제 필터링**|정규식 키워드(`생태\|생물다양성\|환경교육\|멸종위기\|서식지\|습지\|외래종\|숲`)|생태교육 강사가 실제 수업에 바로 활용할 수 있는 관련 소식만 선별해 노이즈를 줄이고 AI 호출 수를 절감하기 위함|
|**빈 데이터 흐름 유지**|`Filter`, `Remove Duplicates`, `Limit`에 `Always Output Data` 활성화|수집된 기사가 0건일 때 워크플로우가 중간에 멈추지 않고 `If`의 `false` 경로(`새 기사 없음` 메일)까지 도달하도록 하기 위함|
|**재시도(Retry)**|`Retry On Fail` 활성화 (`waitBetweenTries: 5000ms`, 최대 3회 권장)|일시적인 API·네트워크 오류는 자동 복구하고, 무한 재시도로 인한 비용·할당량 소모를 방지하기 위함|
|**오류 분기(Error Branch)**|`onError: continueErrorOutput` → Notion `요약실패` 저장 + Gmail 알림|AI 요약이 실패하더라도 원문 링크와 기본 메타데이터를 DB에 남겨 데이터를 잃지 않고, 담당자가 즉시 재확인할 수 있도록 하기 위함|

\---

## 6\. 구현 과정 중 발생한 문제(실패 이유)와 해결 내역

|번호|발생 문제 / 실패 현상|실패 이유 (원인 분석)|해결 방법 및 결과|
|:-:|-|-|-|
|1|**노션 `Select` 속성 경고 표시** (`상태`, `분야`)|노션 DB의 선택지 옵션에 값이 미리 등록되어 있지 않거나, `Expression` 결과값을 n8n이 사전에 목록과 대조하지 못해 경고 표시(⚠️) 발생|노션 DB `상태`에 `완료`, `요약실패` 옵션 및 `분야`에 7개 카테고리 옵션을 정확히 등록하고, 표현식에 `.trim()`을 추가하여 정상 저장 확인|
|2|**JSON 파싱 오류** (`Cannot read properties of undefined (reading 'text')`)|Gemini가 일부 응답 앞뒤에 마크다운 코드 블록(`json ... `)을 포함하여 출력해 순수 JSON만 기대한 `JSON.parse()`가 실패함|`.replace(/```json\|```/g, '').trim()` 전처리를 추가해 코드 블록 기호를 제거한 뒤 파싱하도록 수정하여 어떤 응답 형식에도 안정적으로 동작하도록 개선|
|3|**수집 0건 테스트 시 메일 미발송**|`Filter` 노드에서 매칭 기사가 0건이 되면 다음 노드(`Remove Duplicates`, `Limit`, `If`)가 실행되지 않고 워크플로우가 종료됨|`Filter`, `Remove Duplicates`, `Limit` 3개 노드에 모두 `Always Output Data`를 활성화하여 `If`의 `false` 경로가 정상 실행되도록 수정|
|4|**Gmail 노드 `Message` 필수 값 경고**|오류 경로용 Gmail 노드(`Send a message1`)의 본문(`Message`) 칸이 비어 있어 빨간색 경고(⚠️) 발생|실패 안내 및 노션 `요약실패` 확인 요청 문구를 본문에 추가하여 해결|

\---

## 7\. 테스트 결과 (3종 검증)

### 7-1. 정상 실행 테스트 (`완료`)

!\[노션 DB 저장 결과 - 기본 속성](./노션DB저장결과.png)
!\[노션 DB 저장 결과 - 분류 및 상태](./노션DB저장결과1.png)

|발행일시|기사 제목|분야|수업 아이디어 (일부)|상태|
|-|-|-|-|:-:|
|2026-12-21 15:28|올해 국가자격 환경교육사 22명 배출...|*(비움)*|*(비움)*|`요약실패`|
|2026-12-21 15:10|(사)구리시자원봉사센터, 미래세대와 ...|`자원순환`|가정에서 배출된 재활용 쓰레기를 ...|`완료`|
|2026-12-21 12:10|2026 기업의 생물다양성 증진활동, 어...|`생물다양성`|학생들이 가상의 친환경 기업 대표 ...|`완료`|
|2026-12-20 14:30|수원특례시, ‘2026년 민·관·산·학 ...|`생태교육 정책`|우리 동네의 환경 문제를 해결하기 ...|`완료`|

### 7-2. 오류 발생 테스트 (`요약실패` + 알림 메일)

* **테스트 방법:** Gemini API 키 끝에 임의 문자를 추가해 요약 실패를 유도한 뒤 실행
* **검증 결과:** 노션 DB에 `올해 국가자격 환경교육사 22명 배출...` 기사가 원문 링크·발행일시·`Guid`와 함께 **`요약실패`** 상태로 저장되었으며, 아래와 같이 알림 메일 수신 확인

!\[요약 실패 알림 메일](./요약실패.png)

### 7-3. 수집 없음 테스트 (`새 기사 없음` 알림 메일)

* **테스트 방법:** `Filter` 정규식 키워드를 뉴스에 존재하지 않는 단어로 임시 변경 후 실행
* **검증 결과:** `If` 노드의 `false` 경로로 분기되어 `Send a message` 노드가 실행되었고, 아래와 같이 `오늘 조건에 맞는 새 기사 없음` 메일 수신 확인

!\[조건에 맞는 새 기사 없음 알림 메일](./조건에%20맞는%20기사%20없음.png)

\---

## 8\. 저작권·보안 준수 사항 및 제출 파일 구성

### 저작권 및 보안 준수

* **저작권 준수:** 본 워크플로우는 구글 뉴스 RSS가 제공하는 기본 요약문(`contentSnippet`)과 메타데이터만 활용하며, 원문 기사 페이지를 크롤링하지 않았습니다.
* **보안 조치:**

  * GitHub 업로드용 `워크플로우내보내기.json.json` 파일 내 이메일 주소를 `your-email@example.com`으로 마스킹 처리했습니다.
  * API 키와 노션 토큰은 n8n Credentials에 분리 저장되어 내보내기 JSON에 포함되지 않습니다.
  * *(참고: 알림 메일 캡처 이미지 `요약실패.png`, `조건에 맞는 기사 없음.png`를 공개 저장소에 올릴 경우, 이미지 속 계정 이메일 주소 부분은 모자이크 처리하는 것을 권장합니다.)*

### 

