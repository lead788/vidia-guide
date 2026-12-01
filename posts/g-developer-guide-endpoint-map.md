---
id: vidia-20261130-g-developer-guide-endpoint-map
title: 영상 제작 API 엔드포인트, 비디아 개발자 가이드를 용도별로 정리 #비디아 #영상제작API #개발자가이드
labels: [영상 제작 API 엔드포인트, 비디아 개발자 가이드, MCP 영상 제작, 비디아, 영상 API 키 권한, AI 영상 웹훅, OAuth MCP 연결, 시험용 API 키, 에이전트 영상 제작, vidia]
status: ready
---
영상 제작 API 엔드포인트가 몇 개이고 어떤 순서로 쓰이는지, 어느 호출이 포인트를 쓰는지 한 번에 보고 싶다면 비디아 도움말의 개발자 가이드가 가장 압축된 문서입니다. 이 글은 그 가이드를 호출 순서가 아니라 용도별 지도로 다시 정리한 설명서입니다. 기본 호출 순서(패키지 → 견적 → 제작 → 진행 → 결과)는 별도 글에서 다루었으므로 여기서는 가이드가 짧게 언급한 보조 호출, 키 권한과 안전장치, 시험용 키, 웹훅, 로그인 연결(OAuth)과 MCP 도구 이름까지 문서 구조 중심으로 살펴봅니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다. 직접 호출해 본 결과가 아니라 가이드 문장을 정리한 글입니다.

![영상 제작 API 엔드포인트를 안내하는 비디아 개발자 가이드 화면](images/g-developer-guide-endpoint-map/01.png)

*개발자 가이드 상단에 제목과 소개, API 키 항목 첫머리가 보입니다.*

## 개발자 가이드의 구조

가이드는 두 개의 큰 항목으로 나뉩니다. '1. API·MCP로 연동하기'는 API 키 만들기, REST 호출 순서, 멈춘 제작 풀기, 시험용 키, 웹훅, 편의 기능, MCP 연결, 코드(npm 패키지)를 한 덩어리로 설명합니다. '2. 로그인으로 AI 앱 연결하기'는 API 키를 붙여 넣지 않고 OAuth를 지원하는 AI 앱(원격 MCP 커넥터)에 연결하는 동의 화면을 설명합니다. 문서의 요약 문장은 공개 검색부터 상담·견적·설계도·대표 장면 승인, 초안·정산·알림 설정까지 이어 쓰는 방법을 안내한다고 적습니다.

가이드는 호출마다 파라미터 표를 주지 않고 문장 안에 주소와 핵심 필드 이름을 섞어 적습니다. 전체 경로와 입력 모양은 GET /api/v1/openapi.json(OpenAPI 명세)에 있다고 가이드가 직접 안내하고, 새 기능의 입력 이름은 공개 OpenAPI 명세와 MCP 도구 목록에서 확인하라고 적습니다. 따라서 이 글의 표는 가이드에 이름이 나오는 것만 옮겼으며 나머지 필드는 문서에 적혀 있지 않습니다.

## 영상 제작 API 엔드포인트 용도별 지도

가이드에 주소가 나오는 호출을 용도별로 모았습니다. 모든 요청에는 Authorization: Bearer <API 키> 헤더를 붙이라고 적혀 있습니다.

| 용도 | 호출 | 가이드 설명 |
|---|---|---|
| 탐색 | GET /api/v1/packages | 패키지 찾기 |
| 탐색 | GET /api/v1/packages/<slug> | 입력 칸 확인 |
| 탐색 | GET /api/v1/packages/<slug>/topic-idea | 그 패키지에 맞는 추천 주제 |
| 탐색 | GET /api/v1/packages/<slug>/results | 그 패키지로 만든 공개 결과물 미리 보기 |
| 탐색 | /api/v1/search, /api/v1/status | 공개 자료만 검색, 서비스 상태 |
| 견적 | POST /api/v1/quotes | 견적(무료) |
| 견적 | POST /api/v1/batch/quotes | 견적 묶음(한 번에 10건까지) |
| 견적 | POST /api/v1/member-briefs/check | 견적 전 필수 확인 |
| 견적 | POST /api/v1/runs/<번호>/remake-quote | 실패·취소한 제작의 새 견적 |
| 제작 | POST /api/v1/runs | quote_id·budget·idempotency_key·confirm: true로 시작 |
| 제작 | POST /api/v1/batch/runs | 묶음 시작(한 번에 10건까지) |
| 제작 | POST /api/v1/runs/quote-and-start | 견적 후 max_budget 안이면 바로 시작 |
| 제작 | POST /api/v1/runs/<번호>/actions | 멈춘 제작 풀기 |

![영상 제작 API 엔드포인트 용도별 묶음](images/g-developer-guide-endpoint-map/02.png)

*탐색, 견적, 제작, 결과 네 묶음을 짧게 적었습니다.*

| 용도 | 호출 | 가이드 설명 |
|---|---|---|
| 진행 | GET /api/v1/runs/<번호> | 진행 확인(wait 최대 50초) |
| 진행 | GET /api/v1/runs?completed=true&format=shorts&q=<제목>&sort=completed | 완성된 것만 골라 보기 |
| 진행 | GET /api/v1/runs/status?ids=101,102,103 | 여러 제작 상태를 한 번에 |
| 진행 | GET /api/v1/runs/<번호>/input | 넣었던 입력값 받기 |
| 결과 | GET /api/v1/runs/<번호>/files | 결과물과 1시간짜리 다운로드 링크 |
| 결과 | POST /api/v1/batch/files | 여러 편 다운로드 링크(10편까지) |
| 결과 | GET /api/v1/runs/<번호>/upload-kit | 업로드 키트만 받기 |
| 결과 | POST /api/v1/runs/<번호>/thumbnail, /showcase | 대표 썸네일 바꾸기, 쇼케이스 공개 |
| 자료 | POST·GET /api/v1/assets | 자료실 파일 올리기와 목록 |
| 자료 | POST /api/v1/assets/upload-link | 15분짜리 업로드 주소(주소 하나에 파일 하나) |
| 계정 | GET /api/v1/usage, GET /api/v1/points/history | 저장공간·진행 수·오늘 더 시작할 수 있는 수, 포인트 내역 |
| 계정 | /api/v1/run-drafts, /runs/<번호>/settlement, /notifications/run-complete | 초안, 정산, 제작 완료 알림 설정 |

표에서 search·status와 계정 행의 마지막 세 주소는 가이드가 메서드를 적지 않았습니다. 메서드와 필드는 OpenAPI 명세에서 확인해야 합니다.

## 키 권한과 안전장치

API 키는 왼쪽 메뉴 맨 아래 '더 보기'의 'API 키'에서 만들며 최대 10개이고, 키는 만들 때 한 번만 보이니 바로 복사해 두라고 안내합니다. 권한은 세 가지입니다.

| 권한 | 포인트 | 가이드 설명 |
|---|---|---|
| 조회·견적만 | 쓰지 않음 | 조회와 견적 |
| 제작 시작 허용 | 예산만큼 먼저 잡아 둠 | 견적대로 제작 시작·취소 |
| 시험용 | 쓰지 않음 | 연동만 시험 |

'제작 시작 허용' 키에는 하루 제작 상한(최근 24시간 편수)을 정해 두고, 프로그램이 잘못 반복 호출해도 그 이상은 제작하지 않는다고 설명합니다. '안전장치(선택)'를 펼치면 한 편 예산 상한, 하루 예산 상한(포인트), 이 키를 쓸 수 있는 IP를 더 정할 수 있습니다. 한 편·하루 예산 상한은 API와 MCP에도 적용된다고 팁에 적혀 있습니다. 쓰지 않는 키나 새어 나간 것 같은 키는 바로 '폐기'하라고 하며, 이미 시작한 제작은 그대로 진행된다고 안내합니다. 요청이 너무 많거나 하루 상한에 닿으면 429 응답과 함께 Retry-After(기다릴 초)가 온다고 적혀 있습니다.

## 시험용 키와 웹훅

처음 연동할 때는 시험용 키(vd_test_로 시작)를 쓰라고 가이드는 권합니다. 같은 요청을 그대로 보내면 실제 영상은 만들지 않고 약 40초 뒤 견본 결과가 오며, 제작 시작에 "test_scenario"에 "fail"(오류)·"budget"(예산 부족)·"review"(품질 미달)를 넣으면 멈춘 상황과 그 뒤 처리까지 시험할 수 있습니다. 시험용 키는 실제 설계도·초안·알림 설정을 바꾸거나 상담을 실행하지 않습니다.

웹훅은 같은 화면의 '새 웹훅'에 https 주소를 등록하면 제작이 완성·실패·취소되거나 확인이 필요할 때 그 주소로 알려 줍니다. 만들 때 한 번 보이는 비밀값으로 Vidia-Signature 헤더를 확인하고, '시험 전송'으로 주소가 잘 받는지 볼 수 있습니다. 서명 계산 방식은 가이드에 적혀 있지 않습니다.

![영상 제작 API 엔드포인트 호출에 쓰는 키 권한 비교](images/g-developer-guide-endpoint-map/03.png)

*권한마다 포인트 사용 여부가 다릅니다.*

## 멈춘 제작 풀기와 호출 예시

제작이 멈추면(예산 부족·선택 대기·오류) 진행 확인 응답의 pending(멈춘 사정)과 actions(지금 보낼 수 있는 동작)를 보고 POST /api/v1/runs/<번호>/actions로 풀라고 가이드는 설명합니다. 아래는 가이드가 적은 동작 예와 문서의 문장으로 만든 호출 예시이며, 비디아가 제공한 코드가 아닙니다. 키는 YOUR_API_KEY로 표기했습니다.

```bash
export VIDIA_API_KEY="YOUR_API_KEY"

# 멈춘 제작에 예산 추가 (가이드의 예시 본문)
curl -X POST "https://vidia.kr/api/v1/runs/<번호>/actions" \
  -H "Authorization: Bearer $VIDIA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"action":"add_budget","add":2000,"idempotency_key":"...","confirm":true}'

# 다시 시도 / 지금까지 만든 것으로 마치기
#   {"action":"retry"}  /  {"action":"finish"}

# 진행 확인: 끝나거나 멈출 때까지 최대 50초 대기
curl "https://vidia.kr/api/v1/runs/<번호>?wait=50" \
  -H "Authorization: Bearer $VIDIA_API_KEY"

# 결과 파일 받기 (가이드의 curl 예)
curl -H "Authorization: Bearer $VIDIA_API_KEY" -o video.mp4 "<링크>"
```

다운로드 링크는 같은 키를 Authorization 헤더로 함께 보내야 합니다. 가이드는 지금은 유예 기간이라 키 없이도 받아지지만 Vidia-Deprecation 경고가 붙고, 유예 기간이 끝나면 키 없는 요청은 거절된다고 적습니다. 다른 회원의 키로는 받을 수 없고 SDK vidia-api는 1.2.1부터 키를 함께 보냅니다. 완성되면 files 응답의 upload에 유튜브에 올릴 제목 후보·설명란·태그·고정 댓글·업로드 판정이 함께 온다고 합니다.

## MCP 도구와 로그인 연결

MCP는 Claude·Cursor·Codex 같은 AI 에이전트에 원격 주소 https://vidia.kr/mcp와 같은 헤더를 넣거나, npx -y vidia-mcp를 VIDIA_API_KEY 환경변수와 함께 등록하는 방식입니다. 가이드의 예는 claude mcp add vidia -e VIDIA_API_KEY=<API 키> -- npx -y vidia-mcp 입니다. 도구 이름은 일부만 문서에 나옵니다.

| 용도 | 도구 이름(가이드에 적힌 것) |
|---|---|
| 견적 전 필수 확인 | vidia_check_counsel (COUNSEL_REQUIRED 응답 시 설정을 고치거나 member_brief.counsel에 사용자가 직접 고른 확인 기록 넣기) |
| 설계도 | vidia_get_blueprint → vidia_edit_blueprint 또는 vidia_refine_blueprint → vidia_quote_blueprint → vidia_approve_blueprint |
| AI 다듬기 금액 | vidia_quote_blueprint_refine |
| 대표 장면 | vidia_quote_sample_review → vidia_approve_sample_review |

OAuth를 지원하는 AI 앱에는 API 키를 붙여 넣지 않아도 되고, MCP 서버 주소 칸에 https://vidia.kr/mcp만 넣으면 비디아 로그인 화면이 열립니다. 로그인하면 동의 화면이 나오며 앱 이름은 앱이 스스로 적은 것이라 '확인되지 않은 앱'으로 표시됩니다. 강조된 돌아갈 주소가 지금 쓰는 앱의 주소인지 확인하고 '조회·견적만' 또는 '제작 시작 허용'(하루 제작 상한을 함께 설정)을 고릅니다. 직접 시작한 연결이 아니면 '거절'을 누르라고 합니다. 연결한 앱은 API 키 화면의 '연결한 앱'에 나오고 '연결 끊기'로 바로 쓸 수 없게 할 수 있습니다.

![영상 제작 API 엔드포인트 멈춘 제작 풀기와 웹훅 안내 화면](images/g-developer-guide-endpoint-map/04.png)

*스크롤한 화면에 멈춘 제작 풀기 예시, 시험용 키, 웹훅, 추천 주제 호출 안내 문장이 보입니다.*

## 확인되지 않은 부분과 주의

- 대부분의 호출에서 요청 본문 필드와 응답 필드는 가이드에 적혀 있지 않습니다. OpenAPI 명세에서 확인해야 합니다.
- 요금 숫자는 이 가이드에 없습니다. 제작 시작·AI 다듬기·대표 장면 수정·본편 제작은 비용이 들 수 있으니 새 견적 금액을 보여 주고 동의를 받은 뒤에만 실행하라는 팁만 있습니다.
- quote-and-start의 요청 본문은 max_budget과 confirm: true만 문서에 나옵니다.
- 서명 검증 방법, 웹훅 재시도 정책, 요청 한도 숫자는 적혀 있지 않습니다.

![영상 제작 API 엔드포인트와 MCP 설계도 도구 순서](images/g-developer-guide-endpoint-map/05.png)

*AI 다듬기는 먼저 금액을 확인한다고 가이드가 안내합니다.*

## 자주 묻는 질문

**Q. 처음에는 어떤 키로 시작하나요?**
가이드는 처음 연동할 때 시험용 키를 쓰라고 권합니다. 실제 영상을 만들지 않고 약 40초 뒤 견본 결과가 옵니다.

**Q. 키 하나가 새어 나가면 어떻게 하나요?**
바로 '폐기'하라고 하며 이미 시작한 제작은 그대로 진행됩니다.

**Q. 상태를 계속 물어봐야 하나요?**
웹훅을 등록하면 완성·실패·취소·확인 필요 때 알려 주고, 진행 확인에 wait(최대 50초)를 붙이는 방법도 있습니다.

**Q. AI 앱에 키를 붙여 넣어야 하나요?**
OAuth를 지원하는 앱은 MCP 서버 주소만 넣으면 로그인 화면이 열려 키가 필요 없다고 안내합니다.

## 마무리: 키 권한부터 정하기

개발자 가이드는 짧지만 용도별로 보면 탐색·견적·제작·진행·결과·자료·계정의 일곱 묶음이 보입니다. 오늘 해 볼 첫 단계는 '조회·견적만' 권한이나 시험용 키를 만들어 패키지 목록과 견적까지만 호출해 보는 일입니다. 원문은 [개발자 가이드](https://vidia.kr/help/guide/developer)이고 개요 화면은 [영상 생성 API·MCP](https://vidia.kr/developers), 서비스는 [비디아 바로가기](https://vidia.kr)입니다. 가격·기능은 2026-11-30 공개 화면 기준이므로 이용 전에 다시 확인해 주세요.

#영상제작API엔드포인트 #비디아개발자가이드 #영상API키권한 #MCP영상제작 #AI영상웹훅 #OAuthMCP연결 #비디아 #vidia
