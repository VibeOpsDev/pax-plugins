# pable studio API 호출 (Bearer)

SSO 로그인 후 만든 앱이 **pable studio 데이터(조직·사용자·회의실·캘린더·연락처·메일·프레즌스)를 조회/발송**하거나 **알림**(pable studio 알림함·Teams)을 보내야 할 때 참조. 출처: VibeWare `external-api-reference.md` — 전 엔드포인트를 여기 요약했다(Microsoft Graph 프록시 포함).

> 이 엔드포인트들은 **생성된 앱의 런타임 서버 코드**가 호출한다 — 네가 작성하는 라우트 코드의 일부이지, 에이전트(너)가 직접 호출하는 게 아니다. **`web_fetch`로 pable studio를 치지 마라**: 작성 시점엔 유효한 60초 토큰이 없고, `web_fetch`는 `Authorization` 헤더를 떼므로 401만 돌아온다.

## 인증 모델

- Bearer = **서버 라우트에서 `getAccessToken()`**(`sso-v2.md` 의 `lib/portal-token.ts`)으로 받은 **pable studio 접근 토큰**. 60초짜리라 `getAccessToken()` 이 로그인 유지(refresh)로 알아서 새로 받는다.
  앱 세션 JWT(자체 서명)를 Bearer 로 보내면 401 이다 — 세션에는 Bearer 토큰이 없다.
- **호출 주소는 `access.portalOrigin`**(= `PORTAL_URL`, 토큰 발급자와 같은 주소). 쿼리·요청 값으로 주소를 만들지 마라.
- **Bearer 호출 자격** = 비밀값(client secret) 클라이언트 + 승인 스코프 1개 이상 + 토큰 `tenant_id` 가 **등록 회사**. 스코프 0개면 본인 조회까지 401, 다른 회사 계정(운영자 직권 진입 포함)으로 로그인한 세션도 사내 데이터를 부르지 못한다.
- 토큰은 응답 본문·로그·클라이언트 컴포넌트에 싣지 않는다(서버 라우트 안에서만 쓴다).
- **사람 없이 부르는 호출(크론·예약 작업·정기 발송)은 이 방식으로 하지 않는다** — 접근 토큰은 로그인한 사람이 있을 때만 받는다. 로그인 유지(refresh)·접근 토큰을 저장해 두고 나중에 쓰지 마라(SKILL.md "사람 없이 자동으로 부르는 기능").
  사람 없이 할 수 있는 것은 **시스템 메일 발송(`send-as`)뿐**이고, 그때 Bearer 는 **자동 발송용 키(`SSO_SERVER_SECRET`)로 받은 서버 토큰**이다(`sso-v2.md` "자동 발송" 절). 서버 토큰으로 다른 엔드포인트를 부르지 마라(이 스킬은 서버 토큰을 시스템 메일에만 쓴다 — 알림 보내기도 로그인한 사람의 접근 토큰으로만).
- (기존 v1 앱의 Bearer 는 `sso-v1.md` §6 — 새 앱에 쓰지 마라.)

```ts
// 서버 라우트 안에서 — 토큰은 응답에 싣지 않는다
import { getSession } from '@/lib/sso'
import { getAccessToken } from '@/lib/portal-token'

const session = await getSession()
if (!session) return Response.json({ code: 'sso_required' }, { status: 401 })
const access = await getAccessToken()
if (!access.ok) {
  if (access.reason === 'dev_bypass') return Response.json({ user: null }) // mock — 예시 데이터·빈 상태로 대신한다
  return access.reason === 'login_required'
    ? Response.json({ code: 'sso_required' }, { status: 401 }) // 화면은 /auth/sso 링크로 안내(자동 반복 이동 금지)
    : Response.json({ code: 'unavailable' }, { status: 503 })
}
const res = await fetch(`${access.portalOrigin}/api/org/users/${encodeURIComponent(email)}`, {
  headers: { Authorization: `Bearer ${access.token}` },
  cache: 'no-store',
})
```

> **DEV_BYPASS 함정** — mock 세션에는 pable studio 접근 토큰이 없어(`getAccessToken()` 이 `reason: 'dev_bypass'`) pable studio API 를 부를 수 없다. 로컬 mock 으로는 pable studio 데이터 화면을 확인할 수 없으니, 픽스처나 빈 상태로 폴백하고 **실제 데이터는 실제 SSO 왕복으로** 확인한다.

## 엔드포인트 카탈로그

| 메서드 | 경로 | 요구 스코프 | 용도 |
|---|---|---|---|
| GET | `/api/org/users` | `graph.User.Read.All` (또는 `.app`) | 조직 구성원 전체 |
| GET | `/api/org/users/{email}` | 동일 (**본인 조회는 scope 면제**) | 특정 사용자 + 프로필 사진 |
| GET | `/api/graph/places` | `graph.Place.Read.All` (위임) | 조직 회의실 목록 |
| GET | `/api/graph/places/availability` | `graph.Calendars.Read` **AND** `graph.Place.Read.All` (둘 다, 위임) | 회의실 free/busy + 예약 상세 |
| GET | `/api/graph/me/calendar` | `graph.Calendars.Read` (위임) | 호출자 본인 캘린더 |
| GET | `/api/graph/me/contacts` | `graph.Contacts.Read` (위임) | 본인 Outlook 개인 연락처 |
| GET | `/api/graph/me/messages` | `graph.Mail.Read` (위임·민감) | 본인 받은편지함 위젯 |
| GET | `/api/graph/presence/{email}` | `graph.Presence.Read.All` (**본인 면제**) | 프레즌스 단건 |
| POST | `/api/graph/presence` | `graph.Presence.Read.All` (면제 없음) | 프레즌스 배치 (최대 650명) |
| POST | `/api/graph/mail/send` | `graph.Mail.Send` (위임·민감) | 본인 명의 메일 발송 |
| POST | `/api/graph/mail/send-as` | `graph.Mail.Send.app` (앱·민감) | 시스템 계정 메일 발송 (사용자 로그인 무관 — 사람 접근 토큰 또는 서버 토큰) |
| POST | `/api/notifications/send` | `portal.Notifications.Send` (민감) | 알림만 보내기 — 받는 사람의 pable studio 알림함(🔔)·Teams 에 한 줄, 메일 없음 (로그인한 사람의 접근 토큰) |

그 외(개발등록 워크플로우 도구용, 일반 앱에선 드묾): GET `/api/contest/registrations`(`portal.DevRegistrations.Read`), POST `/api/admin/dev-registrations/{id}/approve`·`/reject`(Bearer + portalRole ≥ service_manager).

> ⚠️ **여기 없는 Graph 기능은 pable studio가 프록시하지 않는다** — 그룹/팀 멤버(owners·members)·Teams·OneDrive·SharePoint·타인 캘린더/메일 등. 이 경우 "pable studio에서 아직 지원되지 않아요"라고 안내하고 대안을 순서대로 제시한다: ① 전체 구성원 조회(`/api/org/users`) 후 앱에서 필요한 인원만 선별(`graph.User.Read.All` 필요) ② 명단을 엑셀·CSV 로 받아 반영 ③ pable studio 관리자에게 기능 추가 요청. 브라우저에서 복사한 MS 액세스 토큰을 설정값으로 저장하는 우회는 먼저 제안하지 마라(보통 1시간 만료). 직접 Microsoft(Entra) 연동은 사용자가 명시 요청할 때만 — IT 관리자의 앱 등록·승인이 필요함을 안내하고 진행한다.

`graph.*` **위임** 스코프 공통: 대상 사용자가 **pable studio에 최소 1회 로그인**했어야 하고, `/me/*` 는 JWT `sub` 본인 고정(타인 캘린더·메일 조회 불가). `send-as` 만 앱 권한이라 로그인 무관 — 로그인한 사람의 접근 토큰으로도, 자동 발송용 키로 받은 서버 토큰으로도 부를 수 있다.

## 엔드포인트별 핵심 스펙

### GET /api/graph/places — 회의실 목록

- 파라미터 없음. 응답 `{ places: { id, displayName, emailAddress?, capacity?, building?, floorLabel? }[] }` (Graph `$top=100`, pable studio 5분 캐시)
- `emailAddress` 가 availability 조회의 키.

### GET /api/graph/places/availability — 회의실 free/busy (한 번에)

- 쿼리: `start`·`end`(ISO 8601 필수, 최대 62일) / `interval`(15|30|60분, 기본 30) / `includeSubject`(기본 true — `false` 시 subject·location 제거, privacy 강화)
- 응답 `{ rooms: [{ id, displayName, emailAddress, slotMinutes, availabilityView, scheduleItems: [{ status, subject?, location?, isPrivate?, start, end }] }], errors: [{ chunkIndex, status, message }] }`
  - `availabilityView` = 슬롯 비트맵 문자열(0=Free 1=Tentative 2=Busy 3=OOF 4=WorkingElsewhere), `status` 는 free/tentative/busy/oof/workingElsewhere
  - 개인 일정(`isPrivate`)은 subject 가 `(비공개)` 로 치환. 부분 실패는 `errors[]` 에 누적되고 성공한 회의실은 정상 반환. 캐시 없음(실시간)
- **두 스코프 AND 게이트** — 하나만 승인된 앱은 403 `scope_mismatch`.

### GET /api/graph/me/calendar — 본인 캘린더

- 쿼리: `start`·`end` (ISO 8601 필수, 최대 90일)
- 응답 `{ events: { id, subject, start: {dateTime, timeZone}, end: {…}, location?, organizer?, isAllDay?, isCancelled? }[] }` (시작시각 오름차순, 최대 250건)

### GET /api/graph/me/contacts — 본인 개인 연락처

- 조직 디렉터리가 아니라 사용자가 Outlook 에 직접 저장한 개인 주소록. 파라미터 없음.
- 응답 `{ contacts: { id, displayName, emailAddresses?: {name?, address?}[], businessPhones? }[] }` (최대 100건)

### GET /api/graph/me/messages — 받은편지함 위젯 (민감)

- 쿼리: `folder`(기본 `inbox` — well-known 이름 또는 folder ID) / `top`(1~50, 기본 20) / `unreadOnly` / `search`(allowlist `^[\p{L}\p{N}\s.@_-]{1,128}$` — 한글 가능, 따옴표·콜론·백슬래시 차단)
- `search` 와 `unreadOnly` 는 **동시 사용 불가**(400 `search_filter_conflict`), 검색 모드는 mailbox 전체라 `folder` 무시
- 응답 `{ messages: { id, subject, from, receivedDateTime, bodyPreview, isRead, hasAttachments, importance, webLink }[], nextCursor: null }` — 본문 전체·첨부·읽음 처리는 **불가**(위젯 용도 의도적 제한). `webLink` 로 Outlook 웹 진입
- 위젯 폴링(보통 30초) 시 접근 토큰은 60초 — 호출마다 `getAccessToken()` 을 부르면 로그인 유지(refresh)로 알아서 새로 받는다.

### 프레즌스 — 단건 GET / 배치 POST

- 단건 `GET /api/graph/presence/{email}` — **본인 조회는 scope 면제**(JWT `sub` == email). 응답 `{ presence: { id, availability, activity } }` (`availability`: Available/Busy/DoNotDisturb/Away/BeRightBack/Offline/PresenceUnknown, `activity`: InACall·InAMeeting·OutOfOffice 등). 대상 미존재는 404
- 배치 `POST /api/graph/presence` — body `{ "emails": ["a@x.com", …] }` (1~650, dedupe·lowercase 정규화, 본인 면제 없음) → 응답 `{ presences: Record<email, GraphPresence | null>, errors: [{ email, error: 'not_found' | 'transient' | 'graph_error' }] }` — 부분 실패도 200
- 여러 명이면 **배치 권장** (50명 기준 Graph 호출 100 → 51).

### POST /api/graph/mail/send — 본인 명의 발송 (민감)

- body: `subject`✱·`body`✱·`to`✱(string[]) + `contentType`("Text" 기본|"HTML")·`cc`·`fromName`·`replyTo`·`replyToName`·`attachments`(본문 이미지 — 아래 "메일 본문에 이미지 넣기") 선택. `to+cc` 최대 50명. 응답 `{ ok: true }`
- **메일 하나 크기 상한 3.75MB**(본문 + 본문 이미지 base64, 첨부가 없어도) — 넘으면 보내지 않고 413 `code: mail_too_large`(다시 보내도 같다)
- **발신자는 JWT `sub` 강제** — `body.from` 을 보내도 무시된다(audit 에 `ignored_from` 기록). 표시 이름만 `fromName` 으로 변경 가능
- **발신·수신 도메인 모두 pable studio `mail_allowed_domains` 화이트리스트 통과 필수** — 미등록 도메인은 403(fail-closed, 차단 수신자는 응답 `blocked[]`). 신규 도메인은 pable studio 관리자에게 요청.

### POST /api/graph/mail/send-as — 시스템 계정 발송 (앱 스코프)

- `mail/send` 와 같은 body(`subject`✱·`body`✱·`to`✱ + `contentType`·`cc`·`fromName`·`replyTo`·`replyToName`·`attachments`, `to+cc` 최대 50명 · 크기 상한 3.75MB 도 같다). 응답 `{ ok: true, mailSource: "tenant" | "operator" }`. 사용자 로그인 무관(앱 권한) — 알림·리마인더 등 자동 발송용
- **로그인한 사람 없이 보낼 때**(예약·자동 발송) Bearer 는 자동 발송용 키로 받은 **서버 토큰**이다 — 코드는 `sso-v2.md` "자동 발송" 절(`lib/portal-server-token.ts`·`lib/system-mail.ts`)을 그대로 쓴다. 받는 사람·제목·내용은 앱이 정한다 — **로그인한 사용자가 보내는 메일**(동료에게 보내기·초대 등)은 `send-as` 가 아니라 위 `mail/send`(본인 명의)로 만든다(시스템 메일로 보내면 누가 보냈는지 남지 않는다)
- **`from` 을 보내지 마라.** 발신 계정은 **회사(tenant)별로 pable studio 관리자가 등록**한 시스템 메일 계정으로 고정이고, 주소는 앱에 공개되지 않는다. 어느 회사 계정이 쓰이는지는 **호출에 쓴 토큰의 `tenant_id` 클레임**이 정한다. 회사에 등록된 계정이 없으면 운영회사 주소로 대신 보내고(`mailSource: "operator"`) 이때 `fromName` 은 운영회사 이름으로 바뀐다
- **에러 분기는 아래 세 값으로만 하라.** 기계로 식별 가능한 값은 `error` 의 `system_mail_from_not_registered`·`system_mail_disabled`·`system_mail_unavailable` 뿐이고, 나머지 403 의 `error` 는 한국어 문구(`"허용되지 않은 발신 계정"`·`"허용되지 않은 발신 도메인"`·`"허용되지 않은 replyTo 도메인"`·`"허용되지 않은 수신 도메인"`)라 문자열 비교로 분기하면 문구가 바뀔 때 조용히 깨진다.
  - `system_mail_from_not_registered`(403) → **회사 설정 미비**(코드 문제 아님, 재시도 금지). 응답 `message` 에 사용자에게 그대로 보여줄 한국어 문구가 담겨 오니 그걸 우선 노출하고, 없으면 `reason` 별로 안내하라:
    - `domain_revoked` → 등록은 돼 있는데 그 주소의 도메인이 회사 허용 도메인에서 빠진 상태다(라벨도 '등록'이 아니라 '변경'). "**회사 관리 탭에서 허용 도메인을 확인한 뒤 ⋯ 메뉴 → '시스템 발신 메일 변경'** 으로 허용 도메인에 속한 주소를 다시 지정해 주세요" 라고 관리자에게 요청
    - `not_registered`(예전 pable studio 만 — 지금은 운영회사 주소로 대신 보낸다) → "pable studio 관리자에게 요청하세요: **관리자 화면 → 회사 관리 탭 → 회사 행의 ⋯ 메뉴 → '시스템 발신 메일 등록'**"
  - `system_mail_disabled`(403) → pable studio 전체의 시스템 발신 메일이 설정되지 않았다(회사 발신 계정도 대신 보낼 운영회사 주소도 없다) — **회사 관리자가 아니라 pable studio 운영사**가 고칠 문제다. 재시도하지 말고 응답 `message` 를 보여 주며 운영사에 알리도록 안내한다(회사가 자기 시스템 발신 계정을 등록해도 그 회사는 풀린다)
  - `system_mail_unavailable`(503) → 발신 계정을 잠시 확인하지 못했다 — 잠시 뒤 다시 보낸다(예약 발송이면 다음 실행에서)
  - 그 밖의 403 → **호출 설정 오류**(`from` 을 넣었거나, 발신·`replyTo`·수신 도메인이 화이트리스트 밖 — `"허용되지 않은 발신 계정"` 의 `reason` `from_mismatch`·`fallback_from_not_allowed` 포함). 재시도해도 안 풀리니 자동 재시도하지 말고, 응답 `error`(있으면 `blocked[]`)는 **서버 로그에만** 남기고 사용자에겐 "메일 발송이 거부됐어요" 수준으로 끝내라
- 앱별로 바꿀 수 있는 건 **표시 이름·회신 경로뿐**: `fromName: "가입 알림"` + `replyTo: "support@…"` → 수신자에겐 `"가입 알림" <등록된 발신 계정 주소>` 로 보이고 회신은 replyTo 로 간다. `replyTo` 도메인도 화이트리스트 검사 대상
- ⚠️ **`fromName` 에 최종 사용자 입력을 그대로 넣지 마라.** pable studio는 이 값을 검사 없이 표시 이름으로 쓰므로, 폼 이름란에 `보안팀 <security@회사도메인>` 같은 값이 들어오면 **정상 발신 계정에서 온 사칭 메일**이 만들어진다. 앱이 정한 상수를 쓰고, 굳이 사용자 값을 쓴다면 `<>` 를 제거하고 길이를 제한하라
- 수신 도메인 화이트리스트 동일 적용. 단 활동 로그에 남는 건 **발신 계정 미등록·도메인 회수·`from` 불일치**로 거부된 호출뿐이다(pable studio 활동 로그 → **시스템 메일** 필터) — 형식·수신 도메인 오류는 기록되지 않으니 관리자에게 "로그를 보라"고 안내하지 마라

### 메일 본문에 이미지 넣기 (mail/send · send-as 공통)

HTML 메일(`contentType: "HTML"`) 본문에 이미지를 넣는 길은 둘이다. 한 메일에 섞어 써도 된다.

| 방법 | 쓰는 법 | 언제 |
|---|---|---|
| 공개 이미지 주소 | `<img src="https://…/logo.png" alt="…">` | 이미 공개 주소에 있는 고정 이미지(로고 등). 받는 사람의 메일 프로그램이 그 주소에서 받아 오므로 Outlook 이 "사진 다운로드"를 누르게 할 수 있고, **로그인이 필요한 주소·localhost·PAX 미리보기 주소·사내 주소는 받는 사람에게 안 보인다** |
| **인라인 첨부(CID)** | 본문 `<img src="cid:chart1" alt="…">` + body `attachments` | 앱이 만든 이미지(차트·QR·도장·캡처 등). 메일 안에 들어가 바로 보인다 |

```json
{
  "subject": "주간 리포트", "contentType": "HTML", "to": ["kim@회사도메인"],
  "body": "<p>이번 주 요약</p><img src=\"cid:chart1\" alt=\"매출 차트\" width=\"600\">",
  "attachments": [{ "contentId": "chart1", "isInline": true, "contentBytes": "<PNG 파일의 base64>", "name": "chart.png" }]
}
```

- `contentId`✱ — 본문의 `cid:` 뒤 값과 **대소문자까지 같게**. 영문·숫자와 `. _ @ -`, 1~100자, 한 메일 안에서 겹치지 않게
- `contentBytes`✱ — 이미지 파일의 **순수 base64**(`data:` 접두사·줄바꿈 없이 — Node 는 `buffer.toString('base64')`)
- `isInline` 은 생략하거나 `true`. `name` 은 선택. `contentType` 은 보내도 쓰이지 않는다(파일 내용으로 판정)
- **PNG·JPEG·GIF 만** 받는다 — SVG·WebP 는 PNG 로 바꿔 보낸다(차트 라이브러리가 SVG 를 주면 PNG 로 그려서). 한 메일에 **10개**, 합쳐서 **2.5MB**(디코딩한 크기)까지 — 큰 사진은 줄여서(JPEG·폭 1200px 안팎)
- 본문의 `cid:` 는 모두 첨부가 있어야 하고, **첨부도 모두 본문에서 써야 한다**(안 쓰는 첨부는 거부). 첨부는 HTML 메일에만.
  참조로 세는 자리는 `<img src>`·`background=`·CSS `url()` 뿐이다 — `srcset`·SVG `<image href>` 로 쓰지 말고 `<img src="cid:…">` 로 쓴다. 주석 `<!-- -->` 안의 `cid:` 는 세지 않는다(Outlook 조건부 주석 `<!--[if mso]>` 안은 센다)
- **본문에 `data:` 이미지 주소를 직접 넣지 마라** — Outlook 등에서 안 보이는 일이 많다. 인라인 첨부로 보낸다
- 이미지마다 `alt` 를 넣는다 — 이미지를 막아 둔 메일 프로그램과 pable studio 알림함 사본(512KB 안에 드는 이미지만 넣는다)에서 그 글자가 보인다
- **일반 첨부(PDF·엑셀·문서 등)는 pable studio가 아직 받지 않는다** — 사용자가 원하면 지어내지 말고 "파일 첨부는 아직 안 돼요. 파일은 링크로 넣어 드릴게요"라고 안내한 뒤, 앱의 파일 링크(로그인해서 여는 화면)를 본문에 넣는다
- 이미지 검사는 필드(`subject`·`body`·`to`)·도메인 검사 뒤에 한다. 오류는 `code` 로 가른다(문구 비교 금지): 400 `attachments_invalid` · `too_many_attachments` · `attachments_need_html` · `attachment_not_inline`(일반 첨부) · `attachment_content_id_invalid` · `attachment_content_id_duplicate` · `attachment_bad_base64` · `attachment_not_image` · `attachment_cid_missing` · `attachment_unreferenced`(+ `index`·`contentId`), 413 `attachments_too_large` · `mail_too_large`. **모두 호출 설정 오류라 자동 재시도하지 말고** 서버 로그에 `code` 만 남긴다

### POST /api/notifications/send — 알림만 보내기 (메일 없이)

받는 사람의 pable studio **알림함(🔔)** 에 이 앱의 알림을 한 줄 남긴다. 그 회사가 Teams 를 쓰면 받는 사람 설정에 따라 Teams 활동 알림으로도 간다(알림함의 사본 — Teams 에만 보내는 길은 없다). 누르면 이 앱 첫 화면이 열린다.

| 하려는 것 | 쓰는 것 |
|---|---|
| 내용을 전한다(보고서·안내문·회의록·영수증 — 읽고 끝나는 것) | 메일(`mail/send` · `send-as`) |
| 앱을 쓰던 사람이 일으킨 일을 다른 사람에게 알리고 앱으로 데려온다(결재 요청·반려·댓글·멘션·담당 배정 — 할 일은 앱에서) | **알림** |
| 정해진 시각에 알린다(마감 임박·매일 아침 요약 — 그때 앱을 쓰는 사람이 없다) | 시스템 메일(`send-as` — 자동 발송용 키, `sso-v2.md` "자동 발송" 절) |
| 꼭 받아야 한다 | 알림을 보내고, 결과가 `delivered`·`duplicate` 가 아닌 사람에게만 메일로 |

- "알림 보내 줘"·"알려 줘"는 위 표로 고르고, 어느 쪽인지 애매하면 사용자에게 묻는다. **알림을 메일로 대신 만들지 마라.**
- 메일 API 도 기본으로 알림함에 메일 사본 알림을 남긴다 — 같은 일로 메일과 알림을 둘 다 보내면 한 사람에게 두 번 간다. 둘 다 보낼 때는 메일 body 에 `notify: false`(메일만).
- **로그인한 사람의 요청 처리 중에만 부른다**(그 사람의 접근 토큰). 자동 발송용 키로 받은 서버 토큰으로 부르지 마라 — 개발 중인 앱의 키는 거절되고(401 또는 403 `server_token_not_allowed`), 이 스킬의 서버 토큰은 시스템 메일에만 쓴다.

```ts
// lib/studio-notify.ts — 서버 전용. 로그인한 사람의 요청 처리 중에 부른다(접근 토큰은 그 사람이 로그인해 있을 때만 받는다)
import { getAccessToken } from '@/lib/portal-token'

export type NoticeStatus = 'delivered' | 'duplicate' | 'not_delivered' | 'daily_cap' | 'unavailable'
export type NoticeResult =
  | { ok: true; delivered: number; results: { email: string; status: NoticeStatus }[] }
  // http = pable studio 가 거절(status·code 로 가른다) · 나머지는 getAccessToken() 의 까닭(dev_bypass 면 보내지 않은 것)
  | { ok: false; reason: 'login_required' | 'unavailable' | 'dev_bypass' | 'http'; status?: number; code?: string }

/**
 * title 앞에는 pable studio 가 앱 이름을 붙인다("{앱 이름} · {title}") — title 에 앱 이름을 또 넣지 않는다.
 * dedupeKey 는 알릴 사건마다 하나(레코드 + 사건 종류 + 차수) — 재시도할 때만 같은 값을 다시 쓴다.
 */
export async function sendStudioNotice(to: string[], title: string, dedupeKey: string): Promise<NoticeResult> {
  const access = await getAccessToken()
  if (!access.ok) return { ok: false, reason: access.reason }
  const res = await fetch(`${access.portalOrigin}/api/notifications/send`, {
    method: 'POST',
    headers: { Authorization: `Bearer ${access.token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ to, title, dedupeKey }),
    cache: 'no-store',
  })
  if (!res.ok) {
    const code = ((await res.json().catch(() => null)) as { code?: string } | null)?.code
    return { ok: false, reason: 'http', status: res.status, code } // 400 = 호출 오류 · 401·403 = 권한 · 503 = 잠시 뒤 다시
  }
  const data = (await res.json()) as { delivered: number; results: { email: string; status: NoticeStatus }[] }
  return { ok: true, delivered: data.delivered, results: data.results }
}
```

- body: `to`✱(받는 사람 이메일 1~50개) · `title`✱(한 줄 100자 — Teams 에는 앱 이름 포함 앞 80자) · `dedupeKey`(`[A-Za-z0-9._:-]` 1~64자). **링크·본문은 받지 않는다**(`link`·`body` 를 보내도 버린다) — 누르면 언제나 앱 첫 화면이니, 받은 사람이 할 일을 첫 화면에서 보여 준다.
- `dedupeKey` — 같은 키로 다시 보내면 이미 받은 사람에게 두 번 쌓이지 않는다. pable studio 는 이 키를 **앱마다·받는 사람마다 90일 동안** 기억한다. 그래서 **알릴 사건마다 다른 키**를 만든다 — 레코드 id 만 쓰면(`approval-123`) 같은 건의 다음 알림(반려·재요청)이 `duplicate` 로 조용히 빠진다. 예: `approval-123-requested-2`(레코드 + 사건 종류 + 차수). 재시도할 때는 같은 키를 그대로 쓴다. 빼면 요청마다 새 키라 재시도하면 두 번 간다(그래서 레시피는 필수로 받는다).
- 받는 사람 = 토큰 회사 구성원 중 **pable studio 에 로그인한 적이 있고 이 앱을 쓸 수 있는 사람**(pable studio 로그인과 같은 판정 — 개발 중인 앱이면 같은 회사 구성원, 출품 전 공모전 앱이면 등록자와 회사 관리자만). 보낸 사람 자신도 받을 수 있다.
- 응답 200 `{ ok: true, delivered, results: [{ email, status }] }` — 사람마다 `status` 로 처리한다. `results[].email` 은 pable studio 가 **소문자로 바꾸고 중복을 뺀** 주소다 — 보낸 주소와 맞춰 볼 때는 소문자로 비교한다.

| `status` | 뜻 | 앱이 할 일 |
|---|---|---|
| `delivered` | 알림함에 남겼다 | — |
| `duplicate` | 같은 `dedupeKey` 로 이미 받았다 | — (새 사건인데 이것이 나오면 키가 사건마다 다르지 않은 것이다) |
| `not_delivered` | 남기지 못했다(회사 구성원이 아님·pable studio 에 로그인한 적 없음·이 앱을 쓸 수 없음 — 까닭은 알려 주지 않는다) | 꼭 알려야 하면 그 사람에게 메일로. 같은 요청을 되풀이하지 않는다 |
| `daily_cap` | 이 앱의 24시간 500명 상한 | 나중에 다시 |
| `unavailable` | pable studio 가 잠시 확인하지 못했다 | 같은 `dedupeKey` 로 잠시 뒤 다시 |

- 오류는 `code` 로 가른다(문구 비교 금지): 400 `body_required` · `to_required` · `too_many_recipients` · `invalid_recipient` · `title_required` · `title_too_long` · `invalid_dedupe_key` — 호출 오류라 자동 재시도하지 않는다.
  401 은 **스코프 미승인**(이 API 는 스코프가 없으면 403 이 아니라 401 이다) · 다른 회사 계정으로 로그인한 세션 · 토큰 문제다 — 되풀이해 보내지 말고 서버 로그에 상태만 남긴 뒤 스코프 승인과 로그인한 회사를 확인한다.
  403 `server_token_not_allowed` 는 개발 중인 앱의 자동 발송용 키로 부른 것이다(위 — 부르지 않는다). 503 은 잠시 뒤 다시.
- 상한: 한 요청 50명 · 앱마다 24시간 500명 · Teams 는 받는 사람마다 1시간 10건(모든 앱 합 — 넘으면 알림함에만). 알림함 줄은 90일 남는다.
- 스코프 `portal.Notifications.Send` — 사용자가 pable studio "SSO 키 · 스코프" 창의 권한 목록에서 **"스튜디오 알림 보내기"** 를 골라 신청 → 회사 관리자 승인(민감). 목록 위쪽에 없으면 '시스템 권한' 묶음을 펼친 안에 있다. 키는 바뀌지 않는다. 사용자에게: "앱이 pable studio 알림을 보내려면 'SSO 키 · 스코프' 창에서 '스튜디오 알림 보내기'를 골라 신청해 주세요(목록에 안 보이면 '시스템 권한'을 펼쳐 주세요). 회사 관리자가 승인하면 바로 쓸 수 있어요."

## 스코프 신청

- 스코프 = "이 앱이 pable studio를 통해 호출할 수 있는 리소스 범위". 사용자가 pable studio **"SSO 키 · 스코프"** 창에서 필요한 스코프만 골라 신청 → 관리자 승인. **키는 바뀌지 않는다**(재배선·재배포 불필요, 다음 로그인부터 반영).
- **위임 스코프**(`graph.me.*`, 캘린더·메일·프레즌스 등)는 해당 사용자가 **pable studio에 최소 1회 로그인**했어야 한다(Microsoft refresh_token 저장). 미로그인 시 **403 `portal_login_required`** — 재시도로 안 풀리고 사용자가 pable studio에서 동의해야 함.
- **민감 스코프**(Mail.Read/Send·알림 보내기 등)는 매 호출마다 서버가 DB로 재확인 → 관리자가 회수하면 토큰이 유효해도 즉시 차단.

## 아바타(프로필 사진)

SSO JWT에는 사진이 없다(용량). 두 가지:
1. **이니셜 아바타**(권장): `name`으로 이니셜 생성.
2. **실제 사진**: `GET /api/org/users/{email}` 응답의 `photo`(data URI). **본인 조회는 별도 scope 없이** 가능 → 로그인 사용자 아바타 표시엔 추가 권한 불필요.

## 에러 / 키 회전

- `401` = 인증 실패(토큰 검증 실패·승인 스코프 0·다른 회사 토큰). `403 scope_mismatch` = 앱의 `granted_scopes` 에 요구 스코프 없음(승인 필요). `403 portal_login_required` = 위임 스코프인데 사용자 pable studio 미로그인/동의 회수 — 재시도로 안 풀림. `400 invalid_request` = 쿼리·바디 검증 실패(code 필드로 세분). `502` = pable studio→Microsoft Graph 호출 실패. `503 transient` = 일시 오류, 잠시 후 재시도.
- **키 재발급**: 스코프를 바꿔도 키는 그대로다. 키를 재발급했을 때만 이전 키가 1시간 함께 통과하고(유출 대응이면 즉시 중단) `SSO_CLIENT_SECRET` 을 새 값으로 교체한다(`claim_portal_sso_key` force → 재배포). 재발급은 등록마다 24시간에 3번까지(넘으면 `429 rotate_limit`).
