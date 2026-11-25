# 서비스 연결 — 다른 pable studio 서비스를 사람 대신 부르기·불리기

이 앱이 **로그인한 사람 대신** 같은 회사의 다른 pable studio 서비스(이하 **B**) API 를 부르거나(조회 · 만들기 · 고치기 · 지우기),
다른 서비스(이하 **A**)가 이 앱을 그렇게 부르게 할 때의 레시피다. pable studio 연동 문서의 "서비스 연결" 절(§13)과 같은 계약이다.

- 스코프를 신청하지 않는다. A 의 소유자가 pable studio 에서 연결을 요청하고, B 의 소유자(요청한 사람 말고)가 승인하면 된다
- 권한은 **그 사람의 B 역할**과 **연결 범위**(읽기만 / 읽기·쓰기) 중 낮은 쪽이다 — 그 사람이 B 에서 원래 할 수 없는 일은 연결로도 못 한다
- 데이터는 두 앱이 직접 주고받는다. pable studio 는 5분짜리 **연결 토큰**만 낸다
- 사용자는 대개 개발자가 아니다 — 코드·설정값·배포는 AI 가 맡고, 사람이 할 일(pable studio 에서 요청·승인)은 아래 문구를 그대로 전한다. 사용자에게 "토큰 교환"·"JWT"·"Bearer" 같은 말을 쓰지 않는다 — "서비스 연결"이라고만 한다

## 이 레시피를 쓰는 요청

| 요청 | 이 앱은 |
|---|---|
| "주문 앱에서 계약 앱 정보 가져와 줘" · "다른 사내 앱(서비스) 데이터 불러와 · 고쳐 줘" · "○○ 서비스 API 연동해 줘" | **A**(부르는 쪽) |
| "이 앱 데이터를 다른 사내 앱에서 쓰게 해 줘" · "다른 서비스가 불러 쓸 주소 만들어 줘" | **B**(불리는 쪽) |

이 레시피가 아닌 것:

- 조직도·구성원·회의실·본인 일정·메일·알림 — pable studio API(`portal-api.md`)다
- 회사가 PAX 에 등록한 외부 서비스를 AI 가 지금 조회하는 일 — 이 스킬 범위가 아니다
- 회사 밖 서비스(결제·지도 등)나 pable studio 에 등록되지 않은 앱의 API — 그 서비스가 주는 키 방식이다
- 아무도 앱을 열지 않았을 때 다른 서비스를 자동으로 부르기 — 만들 수 없다(규칙 2)

A 인지 B 인지 요청으로 알 수 없을 때만 한 번 묻는다: "이 앱이 다른 서비스의 정보를 가져오는 쪽인가요, 다른 서비스가 이 앱의 정보를 가져가게 하는 쪽인가요?" 둘 다일 수 있다(방향마다 연결을 따로 만든다).

처음 설명할 때(짧게 — 이 말 그대로 써도 된다):

> "회사 안의 다른 서비스 데이터는 pable studio의 '서비스 연결'로 불러와요. 서비스끼리 비밀 키를 나누지 않고, 로그인한 사람이 그 서비스에서 가진 권한 안에서만 불러오거나 고쳐요. 두 서비스 모두 정식 서비스여야 하고, 상대 서비스 소유자의 승인이 필요해요."

## 규칙

1. 🚫 **서비스끼리 API 키·공유 비밀값을 만들어 설정값에 넣지 마라** — "B 앱의 API 를 불러와 줘"도 이 레시피로 한다. 고정 키는 그 사람이 퇴사·권한 회수·로그아웃해도 계속 통한다. B 쪽도 고정 키를 받는 주소를 만들지 않는다
2. 🚫 **사람 없이 부르지 마라** — 연결은 로그인한 사람의 권한을 대신 쓰는 것이라, 예약 작업·크론에서 쓰지 않는다(SKILL.md "사람 없이 자동으로 부르는 기능")
3. 🚫 **연결 토큰을 저장하지 마라** — 서버 메모리에만 잠깐 둔다. DB·설정값·파일·쿠키·브라우저·로그·응답 본문에 싣지 않는다. `'use client'` 파일에서 이 파일들을 import 하지 않는다
4. **경로를 정해 둔다** — B 는 연결로 들어오는 요청을 `/api/connect/` 아래에서만 받는다. 그 아래 라우트는 로그인 세션(쿠키)을 읽지 않고, 일반 라우트는 연결 토큰을 받지 않는다(레시피의 `verifyAccessToken` 은 이미 `typ: 'JWT'` 만 받는다)
5. **처음 보는 사람은 그 자리에서 만든다** — pable studio 가 그 사람이 B 를 쓸 수 있는지 확인한 뒤 토큰을 냈다. 사용자 표가 있는 B 만 그렇게 하고, 연결로 깎인 역할(`viewer`·`editor`)을 사용자 행에 저장하지 않는다
6. 🚫 **B 의 연결용 주소·주고받는 값 모양을 지어내지 마라** — A 는 B 가 만들어 둔 **연결 안내**(아래)대로만 부른다. 없으면 B 쪽부터 만든다. B 의 일반 화면·API(`/api/connect/` 밖)는 연결로 열리지 않는다
7. **B 는 필요한 것만 연다** — A 가 쓸 데이터·동작마다 연결용 주소를 하나씩 만들고, 응답에는 필요한 칸만 싣는다(사람 정보·내부 칸을 통째로 내보내지 않는다)

## 진행 순서

| 순서 | 누가 | 무엇 |
|---|---|---|
| 1. 전제 확인 | AI | 아래 "전제" 표 — 이 프로젝트의 `get_portal_registration` 결과로 본다 |
| 2. B 의 연결용 주소 | AI(B 프로젝트) 또는 B 담당자 | "불리는 쪽(B)" 절 — 끝나면 **연결 안내**를 사용자에게 준다 |
| 3. 연결 요청·승인 | 사람(pable studio) | "사람이 하는 일" 절의 문구를 그대로 전한다 |
| 4. A 의 코드·설정값 | AI(A 프로젝트) | "부르는 쪽(A)" 절 — 연결 안내의 서비스 ID·주소·연결용 주소로 만든다 |
| 5. 배포·확인 | AI + 사람 | "확인하기" 절 — 미리보기는 예시 데이터, 실제 연결은 배포한 주소에서 |

- 2·3·4 는 순서가 바뀌어도 된다 — A 화면은 연결 전에도 예시 데이터로 먼저 만들 수 있다. 단 A 가 부를 주소와 값 모양은 2 의 연결 안내가 있어야 정한다(규칙 6)
- AI 는 한 번에 한 프로젝트만 고친다. A 를 만들다 B 쪽 일이 필요하면 사용자에게 이렇게 전하고, A 쪽은 연결 안내가 올 때까지 예시 데이터로 화면을 만든다:

  > (B 도 PAX 로 만든 서비스) "먼저 상대 서비스 쪽에 다른 서비스가 불러 쓸 주소를 만들어야 해요. PAX에서 그 서비스 프로젝트를 열고 '이 서비스의 ○○ 정보를 다른 서비스가 불러 쓸 수 있게 연결용 주소를 만들어 줘'라고 요청해 주세요. 다 만들면 나오는 연결 안내를 여기에 붙여 넣어 주세요."
  >
  > (다른 사람이 만든 서비스) "상대 서비스 담당자에게 pable studio 연동 문서의 '서비스 연결' 절에 맞춰 ○○ 정보를 불러 쓸 주소를 만들어 달라고 요청하고, 주소 목록을 받아 여기에 붙여 넣어 주세요."

## 전제 (코드보다 먼저)

| 확인 | 어떻게 | 안 되면 |
|---|---|---|
| 두 서비스 모두 정식 서비스 | 이 프로젝트의 `get_portal_registration` 에 `approvedServiceId` 가 있다 — 상대 서비스는 그 프로젝트에서 보거나 연결 안내의 서비스 ID 로 본다(`dev-` 로 시작하면 아직 개발 중) | 문구 ① |
| 두 서비스 모두 pable studio 로그인 완료 | `ssoProtocol` 이 `'v2'` 이고 키를 받았다 | SKILL.md "SSO 키 발급" 흐름부터 |
| **B 는 정식 서비스 ID 로 로그인** | B 프로젝트에서 `ssoClientIdState` 가 `'approved'` | `'dev'` 면 B 의 `SSO_CLIENT_ID` 를 정식 서비스 ID 로 바꾸고 재배포해야 한다 — 연결 토큰은 정식 서비스 ID 로만 나오므로 이 경우는 권유가 아니라 **필수**다. 문구 ④ 로 알리고 동의를 받은 뒤, `get_portal_registration` 결과 안내(`guidance`)의 바꾸는 법대로 한다. `'not_moved'` 면 바꾸지 말고 그 안내대로 pable studio 관리자 확인 |
| 같은 회사 | 두 서비스 모두 그 사람 회사의 서비스이거나 전역 서비스 | 다른 회사에서 공유받은 서비스와는 연결할 수 없다 — "다른 회사에서 공유받은 서비스와는 아직 연결할 수 없어요." |
| A 는 로그인 유지가 된다 | 로그인 1분 뒤에도 `getAccessToken()` 이 된다 | 사내망 전용 서비스·Teams 안에서 시작한 로그인은 로그인 유지가 없어 연결이 1분 뒤부터 멈춘다 — SSO 레시피 "pable studio API 부르기" 절의 안내 |
| B 가 '사내망 전용'이 아니다 | 사용자에게 묻는다(pable studio 연결 요청 창에도 '사내망 전용 — 연결 불가'로 보인다) | 문구 ② — 사람 위치를 알 수 없어 연결 토큰이 나가지 않는다 |
| 연결 승인 | A 의 pable studio '서비스 연결' 탭에 '연결됨' | 아래 "사람이 하는 일" |

> ① "개발 중인 서비스는 아직 다른 서비스와 연결할 수 없어요. 두 서비스가 정식 서비스로 승인된 뒤에 연결할 수 있어요."
>
> ② "사내망에서만 쓰는 서비스는 다른 서비스가 대신 부를 수 없어요."
>
> ④ "다른 서비스가 이 서비스를 불러 쓰려면 이 서비스가 로그인할 때 쓰는 서비스 ID를 정식 서비스 ID로 바꾸고 다시 배포해야 해요. 바꿔도 로그인은 그대로 돼요. 바꿀까요?"

## 사람이 하는 일 (pable studio)

연결은 사람이 만든다 — AI 가 대신 요청하거나 승인하는 도구는 없다. 아래 문구를 그대로 전한다.

**요청 — A 의 소유자**

> ③ "pable studio에서 이 서비스 카드의 ⋯ 메뉴 › '서비스 관리'를 열고 '서비스 연결' 탭에서 [연결 요청]을 눌러 주세요. 부를 서비스와 필요한 범위(읽기만 / 읽기·쓰기)를 고르고, 어디에 쓰는지 한 줄 적어 요청하면 돼요. 서비스 소유자만 요청할 수 있어요."

- 쓰기 주소(만들기·고치기·지우기)를 쓸 거면 **읽기·쓰기**로 요청하라고 덧붙인다. 조회만이면 읽기만

**승인 — B 의 소유자(요청한 사람 말고)**

> ⑤ "상대 서비스 소유자(요청한 분 말고)에게 pable studio 알림함에 온 연결 요청을 열어 승인해 달라고 해 주세요. 승인 창에서 범위를 고르고 '이 서비스가 연결 토큰을 로그인 토큰과 구별하도록 만들었어요'에 체크해야 승인돼요. 상대 서비스 소유자가 요청한 분 한 명뿐이면 회사 관리자가 승인해요."

- B 를 이 레시피로 만들었으면(연결용 주소가 `/api/connect/` 아래이고 `verifyConnection` 을 쓴다) 그 확인 칸의 조건을 이미 지켰다. B 프로젝트에서 작업 중이면 이렇게 알린다: "이 서비스는 연결용 주소에서만 다른 서비스의 요청을 받도록 만들어 두었어요. 승인 창의 확인 칸에 체크해도 돼요."
- 승인되면 A 의 '서비스 연결' 탭 그 줄에 '연결됨'과 [서비스 ID]·[서비스 주소] 복사 버튼이 보인다 — 연결 안내에 두 값이 없으면 사용자에게 이 두 값을 받는다
- 범위를 낮추거나 연결을 끊으면 이미 받아 간 연결은 최대 5분 동안 쓰일 수 있다(그 뒤 막힌다)

## 불리는 쪽(B) — 다른 서비스가 부를 주소 만들기

순서:

1. 무엇을 열지 정한다 — 요청에 없으면 한 번 묻는다: "다른 서비스가 이 서비스의 어떤 정보를 가져가거나 고칠 수 있게 할까요? (예: 계약 1건 보기, 계약에 메모 남기기)"
2. `lib/connection-auth.ts` 를 그대로 넣는다(아래)
3. 읽기 주소 — 데이터마다 `app/api/connect/…/route.ts` 하나(아래 "읽기 주소" 견본). 조회는 `viewer` 이상
4. 쓰기 주소 — `connection_writes` 표 + 견본 라우트(`app/api/connect/me` 의 POST)대로. 쓰기는 `editor` 만
5. 로그인 가드(`proxy.ts`·`middleware.ts`)가 있으면 `/api/connect/` 를 뺀다
6. 배포한다(배포 전에 묻는 규칙은 그대로)
7. **연결 안내**를 만들어 사용자에게 준다 — A 프로젝트에 붙여 넣을 내용이다

### 연결 안내 (B 를 만든 AI 가 끝에 사용자에게 준다)

비밀값이 없는 내용이라 채팅에 그대로 보여 준다. 실제로 만든 주소·값만 적는다(지어내지 않는다).

```text
[서비스 연결 안내 — 이 내용을 부르는 서비스의 PAX 채팅에 붙여 넣어 주세요]
불러올 서비스: 계약 관리 (서비스 ID: contracts)
서비스 주소: https://contracts.example.com
필요한 범위: 읽기만 (아래 쓰기 주소를 쓰려면 읽기·쓰기)

GET  /api/connect/me                     연결 확인 → { email, role, callerService }
GET  /api/connect/contracts/{id}         계약 1건 → { id, title, status, amount }
POST /api/connect/me                     메모 남기기 (읽기·쓰기 + 상대 서비스에서 편집자 이상)
     보내는 값 { note: 문자열 } · Idempotency-Key 필수 → 201 { ok: true }
     같은 요청을 처리하는 중이면 409 { code: "in_progress" }
```

- 서비스 ID = 이 프로젝트 `get_portal_registration` 의 `approvedServiceId`. 없으면(개발 중) 연결 안내를 만들지 말고 문구 ① 을 전한다
- 서비스 주소 = 이 서비스의 배포 주소(사람이 여는 주소). 모르면 "승인 뒤 pable studio 연결 줄의 [서비스 주소]"라고 적는다

### `lib/connection-auth.ts` — 연결 토큰 확인

```ts
// lib/connection-auth.ts — 다른 pable studio 서비스가 로그인한 사람 대신 부른 요청(서비스 연결)을 확인한다. 서버 전용
// 🚫 'use client'·proxy·middleware 에서 import 하지 마라. 로그인 세션(쿠키)과 섞지 않는다 — 이 요청에는 세션이 없다
import { createRemoteJWKSet, jwtVerify } from 'jose'
import { CLIENT_ID, PORTAL_ORIGIN } from '@/lib/sso'

const jwks = PORTAL_ORIGIN ? createRemoteJWKSet(new URL('/api/sso/jwks', PORTAL_ORIGIN)) : null

/** 연결로 들어온 사람 — 앱 세션이 아니다. 역할은 연결 범위로 깎인 값(viewer·editor)이라 사용자 행에 저장하지 않는다 */
export interface ConnectionCaller {
  portalSub: string // 이 앱 로그인과 같은 계정 키(세션의 portal_sub 와 같은 값)
  email: string
  name: string
  tenantId: string
  role: 'viewer' | 'editor'
  callerService: string // 부른 서비스의 정식 서비스 ID
}

function allowedTenantIds(): Set<string> | null {
  const raw = process.env.ALLOWED_TENANT_IDS ?? process.env.EXPECTED_TENANT_ID
  if (!raw) return null
  const ids = raw.split(',').map((s) => s.trim()).filter(Boolean)
  return ids.length ? new Set(ids) : null
}

export async function verifyConnection(req: Request): Promise<{ ok: true; caller: ConnectionCaller } | { ok: false; status: 401 | 403 | 503 }> {
  if (!jwks || !PORTAL_ORIGIN || !CLIENT_ID) return { ok: false, status: 503 }
  const header = req.headers.get('authorization') ?? ''
  const token = header.startsWith('Bearer ') ? header.slice(7).trim() : ''
  if (!token) return { ok: false, status: 401 }
  let payload: Record<string, unknown>
  try {
    const verified = await jwtVerify(token, jwks, {
      issuer: PORTAL_ORIGIN,
      audience: CLIENT_ID, // 정식 서비스 ID — 개발 단계 ID(dev-…)로 로그인하는 앱은 먼저 바꾼다
      algorithms: ['ES256'],
      typ: 'connection+jwt', // 로그인 토큰(JWT)·서버 토큰은 여기서 떨어진다
      requiredClaims: ['sub', 'exp', 'iat', 'jti'],
      clockTolerance: 5,
    })
    payload = verified.payload as Record<string, unknown>
  } catch {
    return { ok: false, status: 401 }
  }
  if (payload.token_use !== 'connection' || payload.service !== CLIENT_ID) return { ok: false, status: 401 }
  const act = payload.act as { sub?: unknown; act?: unknown } | undefined
  if (!act || typeof act.sub !== 'string' || !act.sub || act.act !== undefined) return { ok: false, status: 401 } // 한 단계만
  if (!(payload.role === 'viewer' || payload.role === 'editor')) return { ok: false, status: 401 }
  if (typeof payload.sub !== 'string' || typeof payload.tenant_id !== 'string' || typeof payload.email !== 'string') return { ok: false, status: 401 }
  const allowed = allowedTenantIds()
  if (allowed && !allowed.has(payload.tenant_id)) return { ok: false, status: 403 }
  return {
    ok: true,
    caller: {
      portalSub: payload.sub,
      email: payload.email,
      name: typeof payload.name === 'string' ? payload.name : '',
      tenantId: payload.tenant_id,
      role: payload.role,
      callerService: act.sub,
    },
  }
}
```

- `ConnectionCaller` 는 세션이 아니다 — `getSession()`·쿠키를 만들지 않는다. 앱이 자체로 두는 관리자 지정(멀티테넌트 참조 문서의 `service_tenant_admins`)을 연결 요청에 적용하지 않는다(연결 범위로 깎은 역할을 앱 관리자 권한이 다시 넓힌다)
- 데이터는 그 사람 회사(`tenantId`) 것만 돌려준다(멀티테넌트 참조 문서의 데이터 격리 그대로)
- 처음 보는 사람이면 사용자 표에 `portal_sub` + `tenant_id` 로 찾아 없으면 만든다(로그인 콜백이 만드는 것과 같은 키). 역할 칸은 저장하지 않는다

### 읽기 주소 (견본)

```ts
// app/api/connect/contracts/[id]/route.ts (예) — 연결로 계약 1건을 내준다. 조회는 viewer 이상(연결 토큰의 역할은 언제나 viewer 이상이다)
import { createClient } from '@supabase/supabase-js'
import { verifyConnection } from '@/lib/connection-auth'

export async function GET(req: Request, { params }: { params: Promise<{ id: string }> }) {
  const v = await verifyConnection(req)
  if (!v.ok) return Response.json({ code: 'invalid_token' }, { status: v.status })
  const { caller } = v
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL
  const key = process.env.SUPABASE_SERVICE_ROLE_KEY
  if (!url || !key) return Response.json({ code: 'unavailable' }, { status: 503 })
  const { id } = await params
  // 이 요청에는 로그인 세션이 없어 서버 전용 키로 읽는다 — 그래서 회사(caller.tenantId)로 반드시 거른다.
  // 사람마다 다른 데이터(내 할 일 등)면 사용자 키(caller.portalSub 또는 caller.email — 사용자 표의 키)로도 거른다. 내보낼 칸만 고른다(규칙 7)
  const { data, error } = await createClient(url, key, { auth: { persistSession: false } })
    .from('contracts')
    .select('id, title, status, amount')
    .eq('tenant_id', caller.tenantId)
    .eq('id', id)
    .maybeSingle()
  if (error) return Response.json({ code: 'unavailable' }, { status: 503 })
  if (!data) return Response.json({ code: 'not_found' }, { status: 404 })
  return Response.json(data, { headers: { 'Cache-Control': 'no-store' } })
}
```

- 표에 회사 칸(`tenant_id`)이 없는 앱(한 회사만 쓰는 앱)은 `.eq('tenant_id', …)` 대신 `ALLOWED_TENANT_IDS` 로 회사를 막는다 — 연결 토큰도 그 값으로 거른다(`verifyConnection`)
- 브라우저에서 부르는 주소가 아니라 CORS 를 열지 않는다

### 같은 쓰기를 두 번 처리하지 않게 — `connection_writes`

A 는 실패하면 같은 `Idempotency-Key` 로 다시 보낸다. 표식은 앱 DB 에 둔다(서버 메모리는 인스턴스마다 따로라 막지 못한다). 저장 공간이 연결되지 않은 앱이면 먼저 연결한다(supabase-schema 스킬 — `id`·`created_at` 은 서버가 자동으로 붙인다).

```json
{
  "purpose": "다른 서비스가 연결로 보낸 같은 쓰기를 두 번 처리하지 않게 하는 표식",
  "tables": [{ "name": "connection_writes", "serverOnly": true, "columns": [
    { "name": "caller", "type": "text", "nullable": false },
    { "name": "portal_sub", "type": "text", "nullable": false },
    { "name": "idem_key", "type": "text", "nullable": false },
    { "name": "status", "type": "text", "nullable": false, "defaultValue": "'running'" },
    { "name": "result_status", "type": "int4" },
    { "name": "result", "type": "jsonb" }
  ] }],
  "indexes": [{ "table": "connection_writes", "columns": ["caller", "portal_sub", "idem_key"], "unique": true }]
}
```

```ts
// lib/connection-writes.ts — 연결 쓰기 표식. 서버 전용(service_role). 🚫 'use client'·proxy·middleware 에서 import 하지 마라
import { createClient } from '@supabase/supabase-js'
import type { ConnectionCaller } from '@/lib/connection-auth'

function admin() {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL
  const key = process.env.SUPABASE_SERVICE_ROLE_KEY
  if (!url || !key) throw new Error('connection_writes: 저장 공간 설정값 없음')
  return createClient(url, key, { auth: { persistSession: false } })
}

// '처리 중' 표식이 이보다 오래되면 처리하던 서버가 끝내지 못한 것(시간 초과 등)으로 보고 다시 처리한다 — Vercel 함수의 최대 실행 시간보다 길게
const STALE_RUNNING_MS = 15 * 60 * 1000

export type WriteClaim = { kind: 'new' } | { kind: 'done'; status: number; body: unknown } | { kind: 'running' }

/** 처음이면 new(이번 요청이 처리한다), 끝난 같은 요청이면 저장한 결과, 처리 중이면 running. 저장 공간 오류는 throw */
export async function claimWrite(caller: ConnectionCaller, idemKey: string): Promise<WriteClaim> {
  const db = admin()
  // 하루 지난 표식은 지운다(같은 키를 그보다 늦게 다시 보내지 않는다)
  await db.from('connection_writes').delete().lt('created_at', new Date(Date.now() - 24 * 60 * 60 * 1000).toISOString())
  for (let attempt = 0; attempt < 2; attempt++) {
    const { error } = await db.from('connection_writes').insert({ caller: caller.callerService, portal_sub: caller.portalSub, idem_key: idemKey })
    if (!error) return { kind: 'new' }
    if (error.code !== '23505') throw new Error(`connection_writes 기록 실패(${error.code})`)
    const { data, error: readError } = await db
      .from('connection_writes')
      .select('status, result_status, result, created_at')
      .eq('caller', caller.callerService)
      .eq('portal_sub', caller.portalSub)
      .eq('idem_key', idemKey)
      .maybeSingle()
    if (readError) throw new Error(`connection_writes 읽기 실패(${readError.code})`)
    if (!data) continue // 그 사이 지워졌다 — 한 번 더 잡는다
    if (data.status === 'done') return { kind: 'done', status: data.result_status ?? 200, body: data.result ?? {} }
    const staleBeforeMs = Date.now() - STALE_RUNNING_MS
    const startedMs = typeof data.created_at === 'string' ? Date.parse(data.created_at) : NaN
    if (attempt === 1 || !(startedMs < staleBeforeMs)) return { kind: 'running' }
    // 끝내지 못한 오래된 표식만 지우고 다시 잡는다(다른 요청이 방금 잡은 표식은 created_at 이 새것이라 지워지지 않는다).
    // 그 처리가 실제로 쓰고 기록만 못 했다면 한 번 더 쓸 수 있다 — 15분 동안은 두 번 처리하지 않는 쪽을 택한다
    await db
      .from('connection_writes')
      .delete()
      .eq('caller', caller.callerService)
      .eq('portal_sub', caller.portalSub)
      .eq('idem_key', idemKey)
      .eq('status', 'running')
      .lt('created_at', new Date(staleBeforeMs).toISOString())
  }
  return { kind: 'running' }
}

export async function finishWrite(caller: ConnectionCaller, idemKey: string, status: number, body: unknown): Promise<void> {
  for (let attempt = 0; attempt < 2; attempt++) {
    const { error } = await admin()
      .from('connection_writes')
      .update({ status: 'done', result_status: status, result: body })
      .eq('caller', caller.callerService)
      .eq('portal_sub', caller.portalSub)
      .eq('idem_key', idemKey)
    if (!error) return
  }
  // 쓰기는 끝났고 결과 기록만 못 했다 — 같은 키 재시도는 15분 동안 '처리 중'(409)으로 답한다
  console.warn('[connect] 쓰기 결과를 connection_writes 에 남기지 못했다')
}

/** 처리하지 못했을 때만 — 다음 재시도가 다시 처리하게 */
export async function releaseWrite(caller: ConnectionCaller, idemKey: string): Promise<void> {
  await admin().from('connection_writes').delete().eq('caller', caller.callerService).eq('portal_sub', caller.portalSub).eq('idem_key', idemKey)
}
```

### 연결 확인 · 쓰기 주소 (견본)

```ts
// app/api/connect/me/route.ts — 연결 확인용 견본. 연결로 들어온 사람과 부른 서비스를 돌려준다(쓰기는 같은 사람 몫의 메모 하나)
import { verifyConnection } from '@/lib/connection-auth'
import { claimWrite, finishWrite, releaseWrite, type WriteClaim } from '@/lib/connection-writes'

export async function GET(req: Request) {
  const v = await verifyConnection(req)
  if (!v.ok) return Response.json({ code: 'invalid_token' }, { status: v.status })
  const { caller } = v
  return Response.json({ email: caller.email, role: caller.role, callerService: caller.callerService }, { headers: { 'Cache-Control': 'no-store' } })
}

export async function POST(req: Request) {
  const v = await verifyConnection(req)
  if (!v.ok) return Response.json({ code: 'invalid_token' }, { status: v.status })
  const { caller } = v
  if (caller.role !== 'editor') return Response.json({ code: 'insufficient_role' }, { status: 403 }) // 쓰기는 editor 만
  const idemKey = req.headers.get('idempotency-key')?.trim() ?? ''
  if (!idemKey || idemKey.length > 200) return Response.json({ code: 'idempotency_key_required' }, { status: 400 })
  let claim: WriteClaim
  try {
    claim = await claimWrite(caller, idemKey)
  } catch {
    return Response.json({ code: 'unavailable' }, { status: 503 })
  }
  if (claim.kind === 'done') return Response.json(claim.body, { status: claim.status })
  if (claim.kind === 'running') return Response.json({ code: 'in_progress' }, { status: 409 })
  try {
    const { note } = (await req.json()) as { note?: unknown }
    if (typeof note !== 'string' || !note.trim()) {
      await releaseWrite(caller, idemKey)
      return Response.json({ code: 'invalid_request' }, { status: 400 })
    }
    // 실제 쓰기 — 그 사람 회사(caller.tenantId) 데이터에만. 누가(caller.portalSub) 어느 서비스로(caller.callerService) 했는지 함께 남긴다
    console.info(`[connect] ${caller.callerService} 가 ${caller.email} 대신 메모를 남김`)
    const body = { ok: true }
    await finishWrite(caller, idemKey, 201, body)
    return Response.json(body, { status: 201 })
  } catch (e) {
    await releaseWrite(caller, idemKey)
    throw e
  }
}
```

- 앱에 로그인 가드(Next 16 의 `proxy.ts`, 이전 `middleware.ts`)가 있으면 **`/api/connect/` 를 가드에서 뺀다**(예약 발송의 `/api/cron/` 과 같다) — 빼지 않으면 A 의 호출이 로그인 화면으로 돌려져 실패한다
- `/api/connect/` 아래 라우트는 `getSession()`·쿠키·가짜 로그인을 쓰지 않는다. 브라우저에서 부르는 주소가 아니라 CORS 를 열지 않는다
- 쓰기 기록에는 사람(`portalSub`)과 부른 서비스(`callerService`)를 함께 둔다 — 나중에 "누가 어느 서비스로 고쳤나"가 보이게
- 지우기도 쓰기다 — `DELETE` 도 `editor` 확인과 `Idempotency-Key` 를 같은 방식으로

## 부르는 쪽(A) — 다른 서비스 불러오기

순서: 연결 안내 받기(없으면 위 "진행 순서"의 문구로 B 쪽부터) → 설정값 → `lib/connected-services.ts` → `lib/portal-connection.ts` → 서버 라우트 → 화면 → 배포.

### 설정값

SSO 레시피 규칙 2(새 환경변수를 만들지 마라)의 예외 셋째다.

- B 의 **서비스 ID** — 연결 안내(또는 승인 뒤 pable studio 연결 줄의 [서비스 ID])의 값. 바뀌지 않는 값이라 코드 상수로 둔다(비밀 아님). `dev-` 로 시작하면 아직 연결할 수 없다(문구 ①)
- B 의 **주소** — 설정값 `<B 이름>_SERVICE_URL`(예 `CONTRACTS_SERVICE_URL` — 영문 대문자·숫자·`_`). 연결 안내 또는 연결 줄의 [서비스 주소] 값. https 주소만(로컬 시험은 `http://localhost:{포트}`). 비밀이 아니지만 코드에 적지 않는다(배포마다 다를 수 있다). 서버만 쓰므로 `NEXT_PUBLIC_` 를 붙이지 않는다
  - 웹 채팅: `manage_env` 의 `set` 으로 넣고 `syncToVercel: true`
  - 로컬 AI: `set_vercel_env` 로 넣는다(설정값 원본과 Vercel 에 함께 들어간다). 로컬 실행에서도 쓰려면 로컬 설정값 파일(`.env.development.local`)에도 같은 줄을 넣는다
  - 넣은 뒤 재배포해야 배포된 앱에 반영된다(`request_vercel_deploy` — 배포 전에 묻는 규칙은 그대로)
- 다른 설정값은 없다 — 교환은 이미 있는 `SSO_CLIENT_ID`·`SSO_CLIENT_SECRET`·`PORTAL_URL` 로 한다

### `lib/connected-services.ts` — 부를 서비스 목록

```ts
// lib/connected-services.ts — 연결된 서비스. 서비스 ID 는 연결 안내(pable studio 연결 줄)의 값 그대로(바뀌지 않는다). 서버 전용
export type ConnectedService = { serviceId: string; baseUrl: string }

function baseUrlOf(name: string): string {
  const raw = process.env[name]?.trim() ?? ''
  if (!raw) return ''
  try {
    const u = new URL(raw)
    const local = u.hostname === 'localhost' || u.hostname === '127.0.0.1'
    return u.protocol === 'https:' || (local && u.protocol === 'http:') ? u.origin : ''
  } catch {
    return ''
  }
}

export const CONTRACTS: ConnectedService = { serviceId: 'contracts', baseUrl: baseUrlOf('CONTRACTS_SERVICE_URL') }
```

### `lib/portal-connection.ts` — 연결 토큰 받기 · B 부르기

```ts
// lib/portal-connection.ts — 로그인한 사람 대신 연결된 서비스(B)를 부른다. 서버 전용 — 🚫 'use client'·proxy·middleware 에서 import 하지 마라
import { getSession, isDevBypass, portalPost } from '@/lib/sso'
import { getAccessToken } from '@/lib/portal-token'
import type { ConnectedService } from '@/lib/connected-services'

export type ConnectionFailure =
  | 'login_required' // 다시 로그인
  | 'not_connected' // 연결 요청·승인 전 · 끊김 · 상대가 정식 서비스가 아님 · 다른 회사 서비스
  | 'no_permission' // 그 사람이 지금 상대 서비스(또는 이 서비스)를 쓸 수 없다
  | 'office_only' // 상대 서비스가 사내망 전용
  | 'setup_required' // 이 앱에 상대 서비스 주소 설정값이 없다(<이름>_SERVICE_URL)
  | 'admin_required' // pable studio 쪽 설정(연결 기능 꺼짐 등) — 되풀이하지 않는다
  | 'unavailable' // 잠시 뒤 다시
  | 'dev_bypass' // 미리보기·로컬의 가짜 로그인 — 예시 데이터로 대신한다
export type ConnectionCall = { ok: true; res: Response } | { ok: false; reason: ConnectionFailure }

type TokenResult = { ok: true; token: string } | { ok: false; reason: ConnectionFailure }

// (사람, B)마다 — 인스턴스 메모리에만. 만료 1분 전까지 다시 쓴다
const cached = new Map<string, { token: string; expMs: number }>()
const inflight = new Map<string, Promise<TokenResult>>()
const EARLY_MS = 60_000

/** 화면으로 돌려줄 HTTP 상태 — 다시 로그인 401 · 잠시 뒤 503 · 그 밖(연결·권한·설정) 403 */
export function connectionFailureStatus(reason: ConnectionFailure): 401 | 403 | 503 {
  return reason === 'login_required' ? 401 : reason === 'unavailable' ? 503 : 403
}

async function exchange(key: string, subjectToken: string, audience: string): Promise<TokenResult> {
  let result: Awaited<ReturnType<typeof portalPost>>
  try {
    result = await portalPost('/api/sso/token', {
      grant_type: 'urn:ietf:params:oauth:grant-type:token-exchange',
      subject_token: subjectToken,
      subject_token_type: 'urn:ietf:params:oauth:token-type:access_token',
      audience,
    })
  } catch {
    return { ok: false, reason: 'unavailable' }
  }
  const token = result.body.access_token
  const expiresIn = result.body.expires_in
  if (result.status === 200 && typeof token === 'string' && typeof expiresIn === 'number') {
    if (cached.size > 500) cached.clear()
    cached.set(key, { token, expMs: Date.now() + expiresIn * 1000 })
    return { ok: true, token }
  }
  const error = result.body.error
  if (error === 'invalid_target') return { ok: false, reason: 'not_connected' }
  // 상대가 사내망 전용이면 access_denied + network_unverified — 권한 문제가 아니라 사람 위치를 몰라 내주지 않는 것이다
  if (error === 'access_denied') return { ok: false, reason: result.body.error_description === 'network_unverified' ? 'office_only' : 'no_permission' }
  if (error === 'invalid_grant') return { ok: false, reason: 'login_required' }
  if (result.status === 503 || result.status === 429) return { ok: false, reason: 'unavailable' }
  // unauthorized_client(연결 기능 꺼짐·개발 중인 서비스) · invalid_request(pable studio 가 아직 연결을 모른다) · 401(비밀값) — 되풀이하지 않는다
  console.warn(`[connection] 연결 토큰 거절(${result.status} ${String(error)}) — pable studio 관리자에게 서비스 연결 설정 확인`)
  return { ok: false, reason: 'admin_required' }
}

async function connectionToken(target: ConnectedService): Promise<TokenResult> {
  if (isDevBypass()) return { ok: false, reason: 'dev_bypass' }
  if (!target.baseUrl) {
    console.warn(`[connection] ${target.serviceId} 주소 설정값이 없거나 https 가 아니다(<이름>_SERVICE_URL)`)
    return { ok: false, reason: 'setup_required' }
  }
  const session = await getSession()
  if (!session) return { ok: false, reason: 'login_required' }
  // 매번 먼저 — 그 사람이 로그아웃했거나 로그인 유지가 끝났으면 여기서 멈춘다(기억한 연결 토큰을 쓰지 않는다)
  const access = await getAccessToken()
  if (!access.ok) return { ok: false, reason: access.reason === 'unavailable' ? 'unavailable' : access.reason === 'dev_bypass' ? 'dev_bypass' : 'login_required' }
  const key = `${session.portal_sub}:${target.serviceId}`
  const hit = cached.get(key)
  if (hit && hit.expMs - Date.now() > EARLY_MS) return { ok: true, token: hit.token }
  // 사람의 접근 토큰은 60초짜리라 받은 즉시 바꾼다. 같은 사람의 동시 요청은 한 번만 바꾼다
  const pending = inflight.get(key) ?? exchange(key, access.token, target.serviceId)
  inflight.set(key, pending)
  try {
    return await pending
  } finally {
    inflight.delete(key)
  }
}

/**
 * B 의 연결용 주소(`/api/connect/…`)를 부른다. 쓰기(POST·PUT·PATCH·DELETE)는 사용자 동작마다 하나인 idempotencyKey 가 필요하다 —
 * 다시 보내도 B 가 한 번만 처리한다(같은 동작을 재시도할 때는 같은 키).
 */
export async function callConnectedService(
  target: ConnectedService,
  path: `/api/connect/${string}`,
  init: { method?: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE'; body?: unknown; idempotencyKey?: string } = {},
): Promise<ConnectionCall> {
  const method = init.method ?? 'GET'
  if (method !== 'GET' && !init.idempotencyKey) throw new Error('쓰기 호출에는 idempotencyKey 가 필요하다')
  for (let attempt = 0; attempt < 2; attempt++) {
    const t = await connectionToken(target)
    if (!t.ok) return t
    let res: Response
    try {
      res = await fetch(new URL(path, target.baseUrl), {
        method,
        headers: {
          Authorization: `Bearer ${t.token}`,
          ...(init.body !== undefined ? { 'Content-Type': 'application/json' } : {}),
          ...(init.idempotencyKey ? { 'Idempotency-Key': init.idempotencyKey } : {}),
        },
        body: init.body !== undefined ? JSON.stringify(init.body) : undefined,
        cache: 'no-store',
        redirect: 'error', // B 가 로그인 화면으로 돌리면(연결용 주소가 로그인 가드에 걸림) 여기서 실패한다
        signal: AbortSignal.timeout(10_000),
      })
    } catch {
      return { ok: false, reason: 'unavailable' }
    }
    if (res.status !== 401 || attempt === 1) return { ok: true, res }
    // 401 — 기억한 연결 토큰을 버리고 한 번만 다시 받는다
    const session = await getSession()
    if (session) cached.delete(`${session.portal_sub}:${target.serviceId}`)
  }
  return { ok: false, reason: 'unavailable' }
}
```

### 쓰는 곳 — 서버 라우트

화면은 이 앱의 서버 라우트를 부르고, 연결 토큰은 화면으로 가지 않는다. B 의 응답 모양은 연결 안내 그대로 쓴다.

```ts
// app/api/orders/[id]/contract/route.ts (예) — 연결 안내의 'GET /api/connect/contracts/{id}' · 'POST /api/connect/me' 를 부른다
import { getSession } from '@/lib/sso'
import { callConnectedService, connectionFailureStatus } from '@/lib/portal-connection'
import { CONTRACTS } from '@/lib/connected-services'

// 미리보기·로컬의 가짜 로그인에는 pable studio 토큰이 없어 연결할 수 없다 — 화면은 이 예시로 그린다(연결 안내의 응답 모양과 같게)
const SAMPLE_CONTRACT = { id: 'sample-1', title: '예시 계약', status: 'active', amount: 1200000 }

export async function GET(_req: Request, { params }: { params: Promise<{ id: string }> }) {
  const session = await getSession()
  if (!session) return Response.json({ code: 'sso_required' }, { status: 401 })
  const { id } = await params
  const r = await callConnectedService(CONTRACTS, `/api/connect/contracts/${encodeURIComponent(id)}`)
  if (!r.ok) {
    if (r.reason === 'dev_bypass') return Response.json({ ...SAMPLE_CONTRACT, sample: true })
    return Response.json({ code: r.reason }, { status: connectionFailureStatus(r.reason) })
  }
  if (!r.res.ok) return Response.json({ code: 'connected_service_error', status: r.res.status }, { status: 502 })
  return Response.json(await r.res.json())
}

export async function POST(req: Request) {
  const session = await getSession()
  if (!session) return Response.json({ code: 'sso_required' }, { status: 401 })
  // actionId — 화면이 버튼을 누를 때 crypto.randomUUID() 로 한 번 만든 값(다시 시도할 때는 같은 값을 보낸다)
  const input = (await req.json().catch(() => null)) as { actionId?: unknown; note?: unknown } | null
  if (!input || typeof input.actionId !== 'string' || !input.actionId || typeof input.note !== 'string') {
    return Response.json({ code: 'invalid_request' }, { status: 400 })
  }
  const r = await callConnectedService(CONTRACTS, '/api/connect/me', {
    method: 'POST',
    body: { note: input.note },
    idempotencyKey: input.actionId,
  })
  if (!r.ok) {
    if (r.reason === 'dev_bypass') return Response.json({ preview: true }) // 미리보기에서는 상대 서비스에 실제로 쓰지 않는다
    return Response.json({ code: r.reason }, { status: connectionFailureStatus(r.reason) })
  }
  return Response.json(await r.res.json().catch(() => ({})), { status: r.res.status })
}
```

화면 안내(`code` → 문구):

| `code` | 문구 |
|---|---|
| `not_connected` | "아직 연결되지 않은 서비스예요. pable studio에서 이 서비스의 '서비스 연결' 탭을 확인해 주세요." |
| `no_permission` | "이 정보를 볼 권한이 없어요. 필요하면 상대 서비스 담당자에게 요청해 주세요." |
| `office_only` | "사내망에서만 쓰는 서비스라 다른 서비스에서 불러올 수 없어요." |
| `setup_required` | "이 서비스의 연결 설정이 아직 끝나지 않았어요. 앱을 만든 분에게 알려 주세요." |
| `login_required` | "다시 로그인해 주세요." + /auth/sso 링크(자동으로 보내지 않는다) |
| `admin_required` | "서비스 연결 설정을 확인해야 해요. pable studio 관리자에게 문의해 주세요." |
| `unavailable` | "잠시 후 다시 시도해 주세요." |
| `in_progress`(B 의 409) | "앞서 보낸 요청을 처리하고 있어요. 잠시 뒤 결과를 확인해 주세요." |
| `insufficient_role`(B 의 403) | "이 작업을 할 권한이 없어요." — 연결 범위가 읽기만이거나 그 사람이 상대 서비스에서 뷰어다 |
| `sample: true` · `preview: true` | 화면 위에 "미리보기에서는 예시 데이터를 보여 드려요"(가짜 로그인 — 실제 연결은 배포한 주소에서) |

## 확인하기

- 미리보기·로컬(가짜 로그인)에서는 A 가 예시 데이터를 보여 준다 — 그동안 화면을 먼저 다듬는다. 실제 연결은 두 서비스를 배포하고 연결이 승인된 뒤, **A 의 배포 주소에서 로그인해서** 확인한다
- 처음에는 B 의 견본 `GET /api/connect/me` 로 연결부터 확인한다 — 아래 라우트를 화면의 [연결 확인] 버튼에 붙이면 '연결됨 · 읽기만' 처럼 보인다

```ts
// app/api/connection-check/route.ts — 연결 확인(처음 한 번). 상대 서비스가 본 이 사람과 연결 범위를 돌려준다
import { getSession } from '@/lib/sso'
import { callConnectedService, connectionFailureStatus } from '@/lib/portal-connection'
import { CONTRACTS } from '@/lib/connected-services'

export async function GET() {
  const session = await getSession()
  if (!session) return Response.json({ code: 'sso_required' }, { status: 401 })
  const r = await callConnectedService(CONTRACTS, '/api/connect/me')
  if (!r.ok) return Response.json({ code: r.reason }, { status: r.reason === 'dev_bypass' ? 200 : connectionFailureStatus(r.reason) })
  if (!r.res.ok) return Response.json({ code: 'connected_service_error', status: r.res.status }, { status: 502 })
  const me = (await r.res.json().catch(() => ({}))) as { role?: unknown }
  return Response.json({ connected: true, scope: me.role === 'editor' ? '읽기·쓰기' : '읽기만' })
}
```

사용자에게:

> "배포한 주소에서 로그인한 뒤 [연결 확인]을 눌러 보세요. '연결됨'이 보이면 다른 서비스 정보를 불러올 준비가 된 거예요."

## 체크리스트

- [ ] 서비스끼리 고정 API 키·공유 비밀값이 없다(규칙 1)
- [ ] A: 부르는 주소·값 모양이 연결 안내와 같다(지어내지 않았다 — 규칙 6)
- [ ] A: `getAccessToken()` 을 교환마다 먼저 부른다 · 연결 토큰은 (사람, B)마다 서버 메모리에만 · 화면·로그로 내보내지 않는다 · 쓰기에 `Idempotency-Key`
- [ ] A: 오류 코드를 화면 문구로 바꾼다(`not_connected`·`no_permission`·`office_only`·`setup_required`·`login_required`·`admin_required`·`unavailable`) · `admin_required` 를 되풀이해 부르지 않는다 · 가짜 로그인은 예시 데이터
- [ ] A: `<이름>_SERVICE_URL` 을 넣고 재배포했다(로컬은 `.env.development.local` 에도)
- [ ] B: `SSO_CLIENT_ID` 가 정식 서비스 ID 다(`ssoClientIdState` = `'approved'`)
- [ ] B: `/api/connect/` 아래에서만 연결 토큰을 받고, 로그인 가드에서 뺐다 · 일반 라우트는 `typ: 'JWT'` 토큰만 받는다
- [ ] B: `typ`·`iss`·`aud`·`service`·`token_use`·`act` 를 확인하고, 조회는 viewer 이상·쓰기는 editor · `ALLOWED_TENANT_IDS` 를 지킨다 · 회사로 거르고 필요한 칸만 내보낸다
- [ ] B: 같은 쓰기는 한 번만(`connection_writes`) · 사람과 부른 서비스를 함께 기록 · 처음 보는 사람은 만들되 역할은 저장하지 않는다
- [ ] B: 연결 안내를 사용자에게 줬다

## 증상 → 원인

| 증상 | 원인 | 할 일 |
|---|---|---|
| A 가 늘 `not_connected` | 연결 요청·승인 전 · 연결이 끊김 · 상대가 정식 서비스가 아님 · 다른 회사 서비스 | A 의 pable studio '서비스 연결' 탭에서 '연결됨' 인지 본다 |
| A 가 `setup_required` | `<이름>_SERVICE_URL` 이 없거나 https 가 아니다 · 넣은 뒤 재배포하지 않았다 | 설정값을 넣고 재배포 |
| A 가 `office_only` | 상대 서비스가 '사내망 전용' | 연결할 수 없다 — 문구 ② |
| 로그인 1분쯤 뒤부터 `login_required` | 그 세션에 로그인 유지가 없다(사내망 전용 · Teams 안에서 시작한 로그인 · 운영자 스위치) | SSO 레시피 "pable studio API 부르기" 절의 안내대로 다시 로그인 |
| B 가 늘 401 | B 의 `SSO_CLIENT_ID` 가 개발 단계 ID(`aud` 가 다르다) · `PORTAL_URL` 이 발급자와 다르다 · `typ` 을 `JWT` 로 확인 | B 설정값을 정식 서비스 ID 로 바꾸고 재배포 · `verifyConnection` 그대로 |
| A 의 호출이 바로 실패(`unavailable`) | B 의 로그인 가드가 `/api/connect/` 를 로그인 화면으로 돌린다(`redirect: 'error'`) · B 주소가 틀렸다 | B 가드에서 `/api/connect/` 를 뺀다 · 주소 확인 |
| B 가 403 `insufficient_role` | 연결 범위가 읽기만이거나 그 사람이 B 에서 뷰어 | 필요하면 B 소유자에게 범위(읽기·쓰기)·역할 변경 요청 |
| 같은 쓰기가 계속 409 `in_progress` | 처리하던 서버가 끝내지 못했다(15분 뒤 다시 처리된다) · 결과 기록 실패 | 15분 뒤 다시 · B 서버 로그 `[connect]` 확인 |
| A 가 `admin_required` | pable studio 의 서비스 연결이 꺼졌거나 · 이 서비스가 아직 개발 중이거나 · 아직 연결 기능이 없는 pable studio | 서버 로그 `[connection]` 의 상태·코드를 보고 pable studio 관리자 확인 |
| 미리보기에서 늘 예시 데이터 | 정상 — 가짜 로그인에는 pable studio 토큰이 없다 | 배포한 주소에서 로그인해 확인 |
