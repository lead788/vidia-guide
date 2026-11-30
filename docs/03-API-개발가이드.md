# 비디아 API 개발가이드: 인증·견적·제작 접수·진행 조회·다운로드 (개요와 전체 엔드포인트)

비디아(https://vidia.kr) 공개 REST API로 패키지 찾기 → 견적(무료) → 제작 시작 → 진행 확인 → 결과물 다운로드까지 프로그램에서 처리하는 방법의 개요입니다. 이 문서는 인증과 권한, 키 종류, 공개된 엔드포인트 70개(경로 66개, 메서드 조합 기준)의 전체 목록을 담고, 각 영역의 상세는 03-1~03-5로 나누었습니다. 2026-11-30 공개 OpenAPI 명세(`https://vidia.kr/api/v1/openapi.json`)와 공개 개발자 가이드 기준입니다.

관련 문서: [README](../README.md) · [03-1 견적과 제작 시작](03-1-견적과-제작-시작.md) · [03-2 진행 조회·멈춘 제작·결과물](03-2-진행-조회와-결과물.md) · [03-3 자료실·웹훅·다운로드](03-3-자료실-웹훅-다운로드.md) · [03-4 설계도·상담·초안·기타](03-4-설계도와-회원-기능.md) · [03-5 오류 코드·한도·JSON 샘플](03-5-오류-코드와-한도.md) · [04 연동 가이드](04-연동-가이드.md)

![비디아 AI 영상 제작 흐름 (5)](../images/ai-video-making-service-vidia-guide-05.png)

## 문서 구성

| 문서 | 내용 |
|---|---|
| 03 (이 문서) | 기본 정보, 인증·키·권한, 권장 흐름, 전체 엔드포인트 표 |
| [03-1](03-1-견적과-제작-시작.md) | 패키지 조회, 견적, 제작 시작, 일괄 처리, 견적+시작 |
| [03-2](03-2-진행-조회와-결과물.md) | 진행 조회(`wait`), 멈춘 제작 풀기(`actions`), 취소, 결과물, 업로드 키트 |
| [03-3](03-3-자료실-웹훅-다운로드.md) | 자료실 업로드, 웹훅과 서명 확인, 다운로드 링크 |
| [03-4](03-4-설계도와-회원-기능.md) | 상담, 설계도·대표 장면, 초안, 검색·마켓·알림·정산 등 |
| [03-5](03-5-오류-코드와-한도.md) | 오류 형식·코드, 한도, 응답 JSON 샘플 |

![글로 영상 만들 때 입력 항목 (5)](../images/text-to-video-vidia-input-guide-05.png)

## 기본 정보

| 항목 | 값 |
|---|---|
| 기본 주소 | `https://vidia.kr/api/v1` |
| 명세 | `GET https://vidia.kr/api/v1/openapi.json` (OpenAPI 3.1, 키 없이 조회 가능) |
| 인증 | 모든 요청에 `Authorization: Bearer <API 키>` |
| 본문 | JSON (`Content-Type: application/json`). 파일 업로드만 `multipart/form-data` |
| 메서드 | GET·POST (PUT·PATCH·DELETE 없음. 삭제·수정도 `POST .../delete`, `POST .../update` 형태) |
| 오류 형식 | `{ "error": { "code", "message", "requestId?", "retryAfterSec?" }, "detail?": {...} }` ([03-5](03-5-오류-코드와-한도.md)) |

공개 API는 회원 본인의 자원에만 접근합니다. 다른 회원의 제작·파일은 조회·다운로드할 수 없고, 키 없이 보내면 `AUTH_REQUIRED` 가 옵니다(`/openapi.json` 제외).

## API 키와 권한

키는 로그인한 뒤 왼쪽 메뉴 맨 아래 '더 보기'를 열고 'API 키'에서 만듭니다(`https://vidia.kr/settings/api`). 키는 계정당 최대 10개이고, 키 원문은 만들 때 한 번만 보이므로 바로 복사해 안전한 곳에 둡니다. 쓰지 않는 키나 새어 나간 것 같은 키는 '폐기'하세요. 이미 시작한 제작은 그대로 진행됩니다.

| 키 권한 | 표기 | 할 수 있는 일 | 포인트 |
|---|---|---|---|
| 조회·견적만 | `read` | 패키지 찾기, 견적, 진행 확인, 결과물 받기, 목록·내역 조회 | 쓰지 않음 |
| 제작 시작 허용 | `run` | `read` 의 모든 일 + 제작 시작·취소, 멈춘 제작 풀기, 자료실 업로드, 웹훅 등록 등 | 예산만큼 먼저 잡아 둠(남으면 반환) |
| 시험용 | 키가 `vd_test_` 로 시작 | 같은 요청을 그대로 보내면 실제 영상 대신 약 40초 뒤 견본 결과가 오는 모의 제작 | 쓰지 않음 |

- 실제 키는 `vd_live_…` 로 시작하고, 시험용 키는 `vd_test_…` 로 시작합니다. OAuth 로 연결한 앱의 접근 토큰도 같은 방식으로 `Bearer` 에 넣습니다(OpenAPI `bearerAuth`: "API 키(vd_live_…·vd_test_…) 또는 로그인 연결(OAuth)의 접근 토큰").
- `run` 키에는 **하루 제작 상한**(최근 24시간 편수)을 정합니다. 프로그램이 잘못 반복 호출해도 그 이상 제작하지 않습니다.
- '안전장치(선택)'에서 **한 편 예산 상한**, **하루 예산 상한**(포인트), **이 키를 쓸 수 있는 IP** 를 더 정할 수 있습니다. 이 한도는 MCP에도 적용됩니다.
- 시험용 키는 실제 설계도·초안·알림 설정을 바꾸거나 상담을 실행하지 않습니다.
- 일부 엔드포인트는 명세에 "run(실제 키)" 로 적혀 있어 시험용 키로는 쓸 수 없습니다(썸네일·쇼케이스·휴지통·자료실 관리 등).

키 값은 코드·문서·대화·로그에 적지 말고 환경 변수(`VIDIA_API_KEY`)나 비밀 저장소에 두세요. 자세한 주의점은 [04 연동 가이드](04-연동-가이드.md)에 있습니다.

![비디아 요금 화면 읽는 방법 (4)](../images/review-vidia-pricing-page-reading-04.png)

## 권장 흐름

```text
GET  /packages                     패키지 찾기
GET  /packages/{slug}              입력 칸(inputs) 확인
POST /quotes                       견적(무료) -> quote_id, point.minimum/recommended
POST /runs                         제작 시작(quote_id, budget, idempotency_key, confirm: true)
GET  /runs/{id}?wait=50            진행 확인(끝나거나 멈출 때까지 최대 50초 대기)
POST /runs/{id}/actions            (멈췄을 때) pending·actions 를 보고 풀기
GET  /runs/{id}/files              결과물과 1시간짜리 다운로드 링크, 업로드 키트
GET  <files 응답의 url>            다운로드(받을 때도 Authorization 헤더 필요)
```

- 견적과 시작은 같은 `package`·`input`·설정을 보내야 합니다. 다르면 `QUOTE_CHANGED` 입니다.
- 견적 유효 시간은 공개 문서마다 표기가 다릅니다(OpenAPI 30분, SDK·MCP README 10분). 짧은 쪽 기준으로 견적 직후에 시작하고, `QUOTE_EXPIRED` 를 받으면 다시 견적을 받으세요.
- 제작 시작·AI 다듬기·대표 장면 수정·본편 제작은 비용이 들 수 있으므로 새 견적 금액을 사용자에게 보여 주고 동의를 받은 뒤에만 실행하세요.
- 처음 연동할 때는 시험용 키를 쓰세요. `test_scenario`(`complete`·`fail`·`budget`·`review`)로 멈춘 상황과 그 뒤 처리까지 시험할 수 있습니다.

## 전체 엔드포인트 (70개)

권한 열은 공개 명세와 공개 가이드에 적힌 값입니다. "MCP 도구" 열은 공개 MCP README에 이름이 적힌 것만 채웠고, 빈 칸은 README 표에 이름이 없다는 뜻입니다(서버가 제공하는 전체 도구는 `tools/list` 로 확인). 경로는 모두 `/api/v1` 아래입니다.

| # | 메서드 | 경로 | 하는 일 | 키 권한 | MCP 도구 |
|---|---|---|---|---|---|
| 1 | GET | `/me` | 내 계정(잔액·쿠폰·요금제·지금 쓰는 키) | read | `vidia_account` |
| 2 | GET | `/usage` | 사용량(저장공간·진행 중 제작·시스템 상황·이 키의 남은 제작 수) | read | `vidia_usage` |
| 3 | GET | `/points/history` | 포인트 내역 | read | `vidia_point_history` |
| 4 | GET | `/packages` | 패키지 찾기(발행된 패키지) | read | `vidia_list_packages` |
| 5 | GET | `/packages/{slug}` | 패키지 한 개(설명·입력 칸) | read | `vidia_get_package` |
| 6 | GET | `/packages/{slug}/topic-idea` | 추천 주제 한 개 | read | `vidia_topic_idea` |
| 7 | POST | `/packages/{slug}/topic-idea/skip` | 다른 추천 주제 | read | `vidia_topic_idea (`skip_id`)` |
| 8 | GET | `/packages/{slug}/results` | 이 패키지로 만든 공개 결과물 | read | `vidia_package_results` |
| 9 | POST | `/batch/quotes` | 견적 여러 건 한 번에(최대 10, 건별 결과) | read |  |
| 10 | POST | `/batch/runs` | 제작 여러 건 한 번에 시작(최대 10, 건별 결과 — 하나가 거절돼도 나머지는 시작) | run | `vidia_start_batch` |
| 11 | POST | `/quotes` | 견적 받기(무료, 30분 유효) | read | `vidia_quote` |
| 12 | GET | `/runs` | 내 제작 목록 | read | `vidia_list_runs` |
| 13 | POST | `/runs` | 제작 시작(예산만큼 포인트를 먼저 잡는다) | run | `vidia_start_run` |
| 14 | GET | `/runs/status` | 여러 제작의 상태 한 번에(최대 50) — 없거나 볼 수 없는 번호는 notFound | read |  |
| 15 | POST | `/batch/files` | 여러 제작의 결과물·다운로드 링크 한 번에(최대 10, 건별 결과) | read |  |
| 16 | POST | `/runs/quote-and-start` | 견적을 받아 권장(또는 최소) 예산이 max_budget 이하이면 바로 시작 — 넘거나 외부 전송 동의가 없으면 시작하지 않고 started: false 와 견적 | run |  |
| 17 | GET | `/runs/{id}/upload-kit` | 업로드 키트만(제목 후보·설명란·태그·챕터·고정 댓글·업로드 판정 — 다운로드 링크 없음) | read |  |
| 18 | POST | `/runs/{id}/remake-quote` | 같은 패키지·입력값으로 다시 만들기 견적(바꿀 입력 칸만 input 으로, 무료) | read |  |
| 19 | GET | `/runs/{id}` | 제작 한 건(상태·진행·예상 남은 시간, 멈췄으면 pending·actions, 끝났으면 next) | read | `vidia_get_run` (`wait` 은 `vidia_wait_run`) |
| 20 | POST | `/runs/{id}/cancel` | 제작 취소 | run | `vidia_cancel_run` |
| 21 | GET | `/runs/{id}/blueprint` | 설계도·회원 요구 반영표 조회 | read | `vidia_get_blueprint` |
| 22 | POST | `/runs/{id}/blueprint/quote` | 영상 제작·대표 장면 견적 | read | `vidia_quote_blueprint` |
| 23 | POST | `/runs/{id}/blueprint/approve` | 설계도 영상 제작 승인 | run | `vidia_approve_blueprint` |
| 24 | POST | `/runs/{id}/actions` | 멈춘 제작 풀기·일시정지·진행 방식 바꾸기 | run | `vidia_run_action` |
| 25 | GET | `/runs/{id}/input` | 이 제작에 넣었던 입력값과 패키지 slug(다시 만들 때) | read | `vidia_run_input` |
| 26 | POST | `/runs/{id}/thumbnail` | 대표 썸네일을 자료실 이미지로 바꾸거나 처음 것으로 되돌리기 | run(실제 키) | `vidia_finish_run` |
| 27 | POST | `/runs/{id}/showcase` | 쇼케이스 공개·내리기 | run(실제 키) | `vidia_finish_run` |
| 28 | GET | `/runs/{id}/files` | 결과물(1시간짜리 다운로드 링크)과 업로드 키트 | read | `vidia_get_downloads` |
| 29 | POST | `/runs/{id}/trash` | 휴지통으로 보내기(끝난 제작만) | run(실제 키) | `vidia_trash_run` |
| 30 | POST | `/runs/{id}/restore` | 휴지통에서 복원 | run(실제 키) | `vidia_trash_run` |
| 31 | GET | `/assets` | 내 자료실 파일(asset 입력 칸에 넣을 id) | read | `vidia_list_assets` |
| 32 | POST | `/assets` | 자료실에 파일 올리기 | run(실제 키) |  |
| 33 | POST | `/assets/upload-link` | 15분짜리 업로드 주소 받기(키 헤더 없이 multipart POST, 주소 하나로 파일 하나 — 두 번째 사용은 401 AUTH_INVALID) | run(실제 키) | `vidia_upload_link` |
| 34 | POST | `/assets/{id}/rename` | 자료실 파일 이름 바꾸기 | run(실제 키) |  |
| 35 | POST | `/assets/{id}/delete` | 자료실 파일 삭제(되돌릴 수 없음) | run(실제 키) |  |
| 36 | GET | `/webhooks` | 웹훅 목록 | read |  |
| 37 | POST | `/webhooks` | 웹훅 등록(서명 비밀값은 이 응답에서 한 번만) | run |  |
| 38 | POST | `/webhooks/{id}/delete` | 웹훅 삭제 | run |  |
| 39 | POST | `/webhooks/{id}/enable` | 멈춘 웹훅 다시 켜기 | run |  |
| 40 | POST | `/webhooks/{id}/test` | 시험 전송(ping) | run |  |
| 41 | GET | `/webhooks/{id}/deliveries` | 웹훅 전달 기록 | read |  |
| 42 | GET | `/download/{token}` | 결과물 받기(서명 링크, 1시간 — 받을 때도 API 키를 함께 보낸다) | 발급받은 회원의 키 |  |
| 43 | POST | `/member-briefs/check` | 제작 전 필수 확인 | read | `vidia_check_counsel` |
| 44 | POST | `/member-briefs/consult` | 회원 요구 상담 | run | `vidia_consult` |
| 45 | POST | `/runs/{id}/blueprint/edit` | 설계도 직접 수정 | run | `vidia_edit_blueprint` |
| 46 | POST | `/runs/{id}/blueprint/refine/quote` | 장면 AI 다듬기 견적 | read | `vidia_quote_blueprint_refine` |
| 47 | POST | `/runs/{id}/blueprint/refine` | 장면 AI 다듬기 실행 | run | `vidia_refine_blueprint` |
| 48 | POST | `/runs/{id}/blueprint/agent-answer` | 회원 요구 반영 질문 답변 | run | `vidia_answer_blueprint` |
| 49 | GET | `/runs/{id}/sample-review` | 대표 장면 검토 정보 | read | `vidia_get_sample_review` |
| 50 | POST | `/runs/{id}/blueprint/sample-review/quote` | 본편·대표 장면 수정 견적 | read | `vidia_quote_sample_review` |
| 51 | POST | `/runs/{id}/sample-review/approve` | 대표 장면 확인 후 본편·수정 승인 | run | `vidia_approve_sample_review` |
| 52 | POST | `/runs/{id}/blueprint/finish` | 설계도만 받고 마치기 | run | `vidia_finish_blueprint` |
| 53 | GET | `/runs/{id}/settlement` | 제작 정산서 | read | `vidia_get_settlement` |
| 54 | GET | `/run-drafts/latest` | 계정에 저장한 최근 제작 초안 | read | `vidia_latest_draft` |
| 55 | GET | `/run-drafts/{id}` | 제작 초안 조회 | read | `vidia_get_draft` |
| 56 | POST | `/run-drafts` | 제작 초안 저장 | run | `vidia_create_draft` |
| 57 | POST | `/run-drafts/{id}/update` | 제작 초안 수정 | run | `vidia_update_draft` |
| 58 | POST | `/run-drafts/{id}/discard` | 제작 초안 폐기 | run | `vidia_discard_draft` |
| 59 | GET | `/search` | 공개 패키지·판매 영상·도움말 통합 검색 | read | `vidia_search` |
| 60 | GET | `/status` | 서비스 상태와 갱신 시각 | read | `vidia_service_status` |
| 61 | GET | `/public-estimates` | 공개 패키지 예상 비용·길이 근거 | read | `vidia_public_estimates` |
| 62 | GET | `/market/items` | 판매 영상 검색·부가세 포함 가격 | read | `vidia_list_market` |
| 63 | GET | `/notifications/run-complete` | 제작 완료 알림 설정 조회 | read | `vidia_get_run_notifications` |
| 64 | POST | `/notifications/run-complete` | 제작 완료 알림 설정 저장 | run | `vidia_set_run_notifications` |
| 65 | GET | `/market/items/{slug}` | 판매 영상 상세·공개 추천 패키지 | read | `vidia_get_market_item` |
| 66 | GET | `/wallet/charge-recommendation` | 기존 충전 상품 추천 | read | `vidia_charge_recommendation` |
| 67 | GET | `/payments` | 개별 결제·환불 내역 | read | `vidia_payment_history` |
| 68 | GET | `/runs/counts` | 내 영상 상태별 개수 | read | `vidia_run_counts` |
| 69 | GET | `/runs/{id}/scene-price` | 확인이 필요한 장면 단가 조회 | read | `vidia_get_scene_price` |
| 70 | POST | `/runs/{id}/scene-price/approve` | 변경 장면 단가 승인 | run | `vidia_accept_scene_price` |

![비디아 이용 전 확인 사항 (5)](../images/vidia-review-check-before-use-05.png)

## 영역별 상세

- **패키지·견적·제작 시작·일괄 처리·견적+시작:** [03-1](03-1-견적과-제작-시작.md)
- **진행 조회·멈춘 제작·취소·결과물·업로드 키트·휴지통·썸네일·쇼케이스:** [03-2](03-2-진행-조회와-결과물.md)
- **자료실·웹훅·다운로드:** [03-3](03-3-자료실-웹훅-다운로드.md)
- **상담·설계도·대표 장면·장면 단가·초안·검색·마켓·알림·정산·결제 조회:** [03-4](03-4-설계도와-회원-기능.md)
- **오류 코드·한도·JSON 샘플:** [03-5](03-5-오류-코드와-한도.md)

## 공개되지 않은 것

- 패키지 구성과 사용 모델은 API로 내보내지 않는다고 공개 페이지가 밝힙니다. 응답으로 오는 것은 견적 금액·예상 시간·진행 위치·결과물입니다.
- 영상 마켓의 구매·판매 등록, 결제·충전 실행, 가입·키 발급은 공개 API가 없습니다(마켓 조회, 충전 상품 추천 조회, 결제·환불 내역 조회만 있음).
- 엔드포인트별 성공 응답 본문의 전체 스키마는 `Run` 객체를 제외하면 공개 명세에 정의되어 있지 않습니다(대부분 `type: object` 로만 적혀 있음). 이 문서의 응답 필드는 공개 가이드·SDK·MCP 문서에 적힌 것만 옮겼고, 값은 모두 가짜 예시입니다.

#비디아API #AI영상API #영상제작API #REST #OpenAPI #비디아 #API개발가이드 #영상생성API
