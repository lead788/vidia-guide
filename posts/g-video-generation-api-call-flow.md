---
id: vidia-20261130-g-video-generation-api-call-flow
title: 영상 생성 API 호출 순서, 견적부터 제작·다운로드까지 비디아 API·MCP 정리 #비디아 #영상생성API #비디아MCP #vidiaapi
labels: [영상 생성 API, 영상 제작 API, 비디아 MCP, 비디아, AI 영상 API, 비디아 API, vidia-api, vidia-mcp, MCP 영상 생성, 영상 자동화 API]
status: ready
---
영상 생성 API를 붙이려는 개발자는 호출이 몇 단계인지, 어느 호출에서 돈이 나가는지, 실패하면 어떻게 처리하는지부터 알고 싶어 합니다. 이 글은 [비디아 개발자 화면](https://vidia.kr/developers)과 [개발자 가이드](https://vidia.kr/help/guide/developer)에 공개된 REST 호출 순서, 키 권한, 요금이 발생하는 지점, MCP 연결 방법을 호출 절차와 요금 계산 중심으로 정리합니다. 이 글은 운영사 (주)코드라인이 2026-11-30 공개 문서를 정리했습니다.

![영상 생성 API 비디아 개발자 API·MCP 화면](images/g-video-generation-api-call-flow/01.png)

*화면 위쪽에는 API 키 하나로 패키지 찾기부터 결과물 다운로드까지 처리한다는 문구가 보인다.*

## 영상 생성 API가 하는 일

화면 맨 위 설명은 "API 키 하나로 패키지 찾기, 견적(무료), 제작 시작, 진행 확인, 결과물 다운로드까지 처리한다"입니다. MCP를 지원하는 AI 에이전트에도 바로 연결된다고 적혀 있습니다. 즉 이 API는 영상 편집 도구가 아니라 "비디아의 패키지를 골라 완성 영상을 주문하고 받아 오는" 주문형 인터페이스입니다. 어떤 장면에 어떤 모델을 쓸지는 패키지에 정해져 있으므로, 호출하는 쪽이 모델을 고르는 구조가 아닙니다.

## 호출 개요: 주소, 인증, 순서

모든 요청에는 `Authorization: Bearer <API 키>` 헤더를 붙입니다. 기본 주소는 `https://vidia.kr`이고 경로는 `/api/v1`로 시작합니다.

| 순서 | 호출 | 하는 일 | 포인트 |
|---|---|---|---|
| 0 | GET /api/v1/packages | 공개 패키지 검색 | 차감 없음 |
| 0 | GET /api/v1/packages/:slug | 넣을 값(입력 칸) 확인 | 차감 없음 |
| 1 | POST /api/v1/quotes | 견적. 최소·권장 예산과 견적 번호 반환 | 차감 없음 |
| 2 | POST /api/v1/runs | 제작 시작 | 승인한 예산 안에서 차감 |
| 3 | GET /api/v1/runs/:id | 진행 위치와 예상 남은 시간 | 차감 없음 |
| 3 | GET /api/v1/runs/:id/files | 결과물 다운로드 링크(1시간) | 차감 없음 |

화면은 "유료 호출은 제작 시작뿐"이라고 요약합니다. 승인한 예산 안에서만 차감하고, 쓰지 않은 포인트는 돌려준다고 합니다.

## 요청 파라미터 표

공개 화면의 예시에서 확인되는 값만 정리했습니다. 문서에 적혀 있지 않은 항목은 "화면에 없음"으로 두었습니다.

| 호출 | 이름 | 위치 | 설명 |
|---|---|---|---|
| packages | format | 쿼리 | 예시 값 shorts |
| packages | q | 쿼리 | 검색어. 예시 값 건강 |
| quotes | package | 본문 | 패키지 slug |
| quotes | input | 본문 | 패키지가 요구하는 입력값 객체 |
| runs | quote_id | 본문 | 견적 번호 |
| runs | budget | 본문 | 예산. 예시 값 8000 |
| runs | confirm | 본문 | true 필수 |
| runs | idempotency_key | 본문 | 같은 키로 다시 보내면 같은 제작을 돌려줌 |
| runs/:id | wait | 쿼리 | 초 단위, 최대 50. 끝나거나 멈출 때까지 대기(개발자 가이드) |

입력값 이름은 패키지마다 다릅니다. 화면 예시를 보면 견적 호출의 예는 `{"title":"..."}`이고 Node.js 예는 `{ topic: '하품은 왜 옮을까?' }`입니다. 그래서 견적을 보내기 전에 `GET /api/v1/packages/:slug`로 그 패키지의 입력 칸을 읽어야 합니다. 전체 경로와 입력 모양은 `GET /api/v1/openapi.json`(OpenAPI 명세)에 있다고 개발자 가이드가 안내합니다.

## 응답에서 읽을 값

화면이 이름을 직접 적은 응답 값은 아래와 같습니다. 견적 응답의 정확한 필드명(견적 번호, 최소·권장 예산을 담는 키)은 이 화면에 적혀 있지 않으므로 OpenAPI 명세에서 확인해야 합니다.

| 값 | 의미 |
|---|---|
| state | 제작 상태. 성공은 COMPLETED, 실패는 FAILED |
| error.code | 실패 시 RUN_FAILED |
| actionNeeded | 사용자 확인이 필요한 상태일 때 웹 주소가 담김 |
| pending | 제작이 멈춘 사정(개발자 가이드) |
| actions | 지금 보낼 수 있는 동작 목록(개발자 가이드) |

실패하면 웹에서 다시 시도, 여기까지로 마치기, 전액 돌려받고 취소 중에서 고를 수 있다고 안내합니다.

![영상 생성 API 호출 순서 도해](images/g-video-generation-api-call-flow/02.png)

*패키지 찾기에서 결과물 받기까지 다섯 호출을 순서대로 나타냈다.*

## 호출 예시: curl과 Node.js

화면의 예시를 그대로 따라 쓰면 아래 순서가 됩니다. 키는 환경 변수로 두고 코드에는 적지 않습니다.

```bash
export VIDIA_API_KEY="YOUR_API_KEY"

# 0. 패키지 찾기
curl "https://vidia.kr/api/v1/packages?format=shorts&q=건강" \
  -H "Authorization: Bearer $VIDIA_API_KEY"

# 1. 견적(무료)
curl -X POST https://vidia.kr/api/v1/quotes \
  -H "Authorization: Bearer $VIDIA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"package":"<패키지 slug>","input":{"title":"..."}}'

# 2. 제작 시작
curl -X POST https://vidia.kr/api/v1/runs \
  -H "Authorization: Bearer $VIDIA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"quote_id":"<견적 번호>","budget":8000,"confirm":true,"idempotency_key":"order-1234"}'

# 3. 결과물 링크
curl https://vidia.kr/api/v1/runs/<제작 번호>/files \
  -H "Authorization: Bearer $VIDIA_API_KEY"
```

Node.js에서는 npm 패키지 `vidia-api`가 같은 흐름을 몇 줄로 감쌉니다.

```javascript
import VidiaClient from 'vidia-api';
const vidia = new VidiaClient();   // VIDIA_API_KEY 환경 변수를 읽음

const { items } = await vidia.listPackages({ format: 'shorts', q: '건강' });
const pkg = await vidia.getPackage(items[0].slug);
const input = { topic: '하품은 왜 옮을까?' };
const quote = await vidia.quote({ package: pkg.slug, input });   // 무료
const run = await vidia.startRun({ package: pkg.slug, input, quote, confirm: true });
const done = await vidia.waitForRun(run.id);
if (done.state === 'COMPLETED') await vidia.downloadVideo(done.id, './video.mp4');
else console.log(done.actionNeeded || done.error);
```

SDK 예시의 `startRun`에는 budget 인자가 보이지 않고 견적 객체를 함께 넘깁니다. SDK가 예산을 어떻게 정하는지는 화면에 적혀 있지 않습니다. 다운로드 링크도 같은 API 키를 헤더로 함께 보내야 하며, 개발자 가이드는 `curl -H "Authorization: Bearer $VIDIA_API_KEY" -o video.mp4 "<링크>"` 형태를 안내합니다. 지금은 유예 기간이라 키 없이도 받을 수 있지만 경고 헤더가 붙고, 유예가 끝나면 키 없는 요청은 거절된다고 합니다. SDK는 1.2.1부터 키를 함께 보낸다고 적혀 있습니다.

## 요금 계산: 예산, 수수료, 부가세를 나눠 보기

API 호출 자체에는 요금이 없고, 제작 시작에서만 포인트가 움직입니다. 숫자를 읽는 순서는 이렇습니다.

1. **단위**: 1P = 1원입니다. 충전할 때 부가세 10%가 따로 붙고, 원화로 표시한 금액은 부가세 포함입니다.
2. **예산**: 제작 시작 허용 키는 예산만큼 포인트를 먼저 잡아 둔다고 개발자 가이드에 적혀 있습니다. 완성되면 쓰지 않은 포인트는 돌려받습니다.
3. **제작 수수료**: 프로젝트마다 비디아 제작 수수료가 포함됩니다. 3분 이하 200P, 10분 이하 500P, 그보다 길면 1,000P입니다(서비스 안내 문구 기준).
4. **예산 초과 방지**: 한 편 예산 상한과 하루 예산 상한(포인트), 하루 제작 상한(최근 24시간 편수), 접속 IP를 키마다 더 정할 수 있습니다.

계산 예시입니다. 화면 예시처럼 예산을 8,000P로 승인하려면 포인트가 그만큼 있어야 합니다. 부족한 만큼 충전한다고 가정하면 8,000P에 부가세 10%를 더한 8,800원이 필요합니다(이 글에서 계산한 값이며 쿠폰·기존 잔액은 반영하지 않았습니다). 또 하루 제작 상한을 5편, 한 편 예산 상한을 3,500P로 정했다고 가정하면 그 키로 하루에 잡힐 수 있는 예산은 최대 17,500P입니다. 하루 예산 상한을 따로 정하면 그 값이 더 낮을 수도 있습니다. 이 수치는 상한 설계를 설명하기 위한 가정이지 서비스 기본값이 아닙니다.

개발자 가이드는 추가 예산과 관련해 `POST /api/v1/runs/<번호>/actions`에 `{ "action": "add_budget", "add": 2000, "idempotency_key": "...", "confirm": true }`를 보내는 예를 보여 줍니다. 제작이 멈추는 경우(예산 부족, 선택 대기, 오류)는 `pending`과 `actions`를 보고 이 호출로 풀며, `retry`(다시 시도)와 `finish`(지금까지 만든 것으로 마치기)도 같은 호출로 보냅니다.

![영상 생성 API curl 호출 예시 화면](images/g-video-generation-api-call-flow/03.png)

*스크롤한 화면에는 Node.js 예시와 견적, 제작 시작, 결과물 받기 curl 예시가 이어진다.*

## 키 권한과 시험용 키

화면과 개발자 가이드를 합치면 키 권한은 세 가지로 읽힙니다. 개발자 화면은 read와 run으로, 개발자 가이드는 한글 이름으로 설명합니다.

| 권한 | 할 수 있는 일 | 포인트 |
|---|---|---|
| 조회·견적만(read) | 패키지 조회, 견적, 결과물 받기 | 사용 안 함 |
| 제작 시작 허용(run) | 견적대로 제작 시작·취소 | 예산만큼 먼저 잡아 둠 |
| 시험용 | 연동만 시험 | 사용 안 함 |

키는 로그인 뒤 설정에서 최대 10개까지 만들고, 원문은 만들 때 한 번만 보입니다. 시험용 키는 `vd_test_`로 시작하며, 같은 요청을 보내면 실제 영상은 만들지 않고 약 40초 뒤 견본 결과가 옵니다. 제작 시작에 `"test_scenario"`로 `fail`(오류), `budget`(예산 부족), `review`(품질 미달)를 넣으면 멈춘 상황과 그 뒤 처리까지 시험할 수 있습니다.

![영상 생성 API 키 권한 비교 도해](images/g-video-generation-api-call-flow/04.png)

*조회·견적만, 제작 시작 허용, 시험용 키의 권한과 포인트 사용을 비교했다.*

## 요청 한도, 대기, 묶음 호출

- **한도**: 한도를 넘거나 하루 상한에 닿으면 429와 `Retry-After`(기다릴 초)가 옵니다. 그 시간만큼 기다린 뒤 다시 보냅니다.
- **대기**: 진행 확인을 반복해서 부르는 대신 `GET /api/v1/runs/<번호>?wait=50`처럼 wait(최대 50초)를 붙이면 끝나거나 멈출 때까지 기다렸다 답합니다.
- **웹훅**: 설정 화면에 https 주소를 등록하면 완성, 실패, 취소, 확인 필요 때 알려 주고, 서명 헤더로 검증합니다.
- **묶음**: `POST /api/v1/batch/quotes`와 `POST /api/v1/batch/runs`로 한 번에 10건까지 견적과 시작을 보냅니다.
- **멱등성**: 제작 시작에 idempotency_key를 넣고, 응답이 유실되면 같은 키로 다시 보내 중복 제작을 막습니다.

![영상 생성 API 숫자 정리 도해](images/g-video-generation-api-call-flow/05.png)

*다운로드 링크, 대기 시간, 묶음 호출, 키 개수의 공개 숫자를 모았다.*

## MCP로 AI 에이전트에 연결하기

MCP 주소는 `https://vidia.kr/mcp`(Streamable HTTP)이며 도구 호출에는 API 키가 필요합니다. 개발자 가이드는 두 가지 연결 방법을 안내합니다.

```bash
claude mcp add vidia -e VIDIA_API_KEY=YOUR_API_KEY -- npx -y vidia-mcp
```

위처럼 npm 패키지 `vidia-mcp`를 환경 변수와 함께 등록하거나, Claude·Cursor·Codex 같은 앱에 원격 주소와 같은 헤더를 넣습니다. OAuth를 지원하는 앱은 API 키를 붙여 넣지 않고 MCP 서버 주소 칸에 주소만 넣으면 비디아 로그인 화면이 열립니다. 동의 화면에서 "조회·견적만" 또는 "제작 시작 허용" 중 허용할 일을 고릅니다. 앱 이름은 앱이 스스로 적은 것이라 "확인되지 않은 앱"으로 표시되므로, 돌아갈 주소가 지금 쓰는 앱의 주소인지 확인하라고 안내합니다. 직접 시작한 연결이 아니면 거절하라는 문구도 있습니다.

MCP에는 설계도 단계 도구도 있습니다. `vidia_get_blueprint`, `vidia_edit_blueprint` 또는 `vidia_refine_blueprint`, `vidia_quote_blueprint`, `vidia_approve_blueprint` 순서이고, 대표 장면은 `vidia_quote_sample_review`와 `vidia_approve_sample_review`로 승인합니다. 개발자 가이드는 제작 시작, AI 다듬기, 대표 장면 수정, 본편 제작에 비용이 들 수 있으니 새 견적 금액을 보여 주고 동의를 받은 뒤에만 실행하라고 권합니다. 앞서 본 "유료 호출은 제작 시작뿐"이라는 요약은 기본 REST 흐름 기준이고, MCP의 설계도 단계에는 별도 견적 호출이 있다는 점을 구분해 읽어야 합니다.

## 확인되지 않은 부분

- 견적 응답의 정확한 필드명과 예산 단위의 공식 정의는 이 화면에 없습니다. 개발자 가이드가 예산을 포인트로 설명하므로 포인트로 보되 OpenAPI 명세로 확인하세요.
- 개발자 화면의 자주 묻는 질문 두 개("패키지 구성이나 모델도 API로 보이나요?", "테스트는 어떻게 하나요?")는 접힌 상태로 수집되어 답변을 확인하지 못했습니다. 테스트는 위 시험용 키 설명을 참고하세요.
- 호출 한도의 구체적인 숫자는 적혀 있지 않습니다. 429 응답과 `Retry-After`로 대응하는 방식만 확인됩니다.

## 활용 장면(기획 예시)

기획 예시입니다. 주제 목록을 시트로 관리하는 콘텐츠 팀이 있다고 해 보겠습니다. 팀은 조회·견적 키로 각 주제의 견적 범위만 먼저 모아 예산표를 만들고, 승인된 주제에 한해서만 제작 시작 키로 호출하는 방식으로 권한을 나눌 수 있습니다. 하루 제작 상한을 걸어 두면 호출 코드에 오류가 생겨도 제작이 무제한으로 이어지지 않는다고 개발자 가이드는 설명합니다. 이 예시는 가정이며 실제 도입 사례나 성과를 뜻하지 않습니다.

![영상 생성 API 연동 전 체크리스트](images/g-video-generation-api-call-flow/06.png)

*입력 칸, 시험용 키, 멱등 키, 예산 상한, 대기 처리를 점검 항목으로 모았다.*

## 자주 묻는 질문

**호출만 해도 돈이 나가나요?**
패키지 조회, 견적, 진행 확인, 결과물 링크 받기는 포인트가 빠지지 않는다고 적혀 있습니다. 제작 시작에서 승인한 예산 안에서만 차감됩니다.

**같은 주문이 두 번 만들어질 수 있나요?**
제작 시작은 idempotency_key를 요구하고, 같은 키로 다시 보내면 같은 제작을 돌려준다고 적혀 있습니다. 응답을 못 받았을 때 새 키를 만들지 말고 같은 키로 재시도하는 방식이 이 설명과 맞습니다.

**다운로드 링크는 얼마나 유효한가요?**
1시간짜리 링크라고 적혀 있습니다. 만료되면 files 호출을 다시 보내 새 링크를 받는 방식으로 읽힙니다.

**시험은 어떻게 하나요?**
`vd_test_`로 시작하는 시험용 키를 쓰면 포인트 없이 약 40초 뒤 견본 결과를 받습니다.

## 마무리와 공식 링크

영상 생성 API의 핵심은 "견적은 무료, 제작 시작만 유료, 승인한 예산이 상한"이라는 세 줄로 요약됩니다. 호출 순서와 요금 단위, 권한을 이해하면 연동 비용 걱정은 크게 줄어듭니다. 공식 문서는 [개발자 화면](https://vidia.kr/developers), [개발자 가이드](https://vidia.kr/help/guide/developer)에서 확인하세요. 주소와 가격, 파라미터는 2026-11-30 공개 화면 기준이며 변경될 수 있으니 연동 전에 OpenAPI 명세로 다시 확인하세요.

#비디아 #영상생성API #영상제작API #AI영상API #비디아API #비디아MCP #vidia #vidiaapi #MCP영상생성 #영상자동화
