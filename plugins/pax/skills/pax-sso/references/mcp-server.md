# MCP 서버 — AI 도구(Claude Code·Cursor)가 pable studio 계정으로 이 앱에 로그인

이 앱에 **MCP 서버**(AI 도구가 부르는 주소 하나 — `https://<앱>/api/mcp`)를 두고, Claude Code·Cursor 같은 AI 도구가
**pable studio 계정으로 로그인해** 그 사람으로서 이 앱을 쓰게 할 때의 레시피다. pable studio 연동 문서의 "OAuth 로그인 — 서비스 MCP 서버용" 절(§14)과 같은 계약이다.

- 로그인·동의·토큰 발급·갱신은 **AI 도구와 pable studio 가 한다.** 앱은 클라이언트 등록·비밀값·갱신 토큰 저장·동의 화면을 만들지 않는다 — 앱이 만드는 것은 셋이다: 보호 자원 정보 주소, 401 응답, 토큰 확인
- 권한은 **그 사람의 웹 로그인과 같다** — 이 앱에서 원래 할 수 없는 일은 AI 도구로도 못 한다. 스코프는 없다
- 앱이 사람마다 API 키·개인 토큰을 만들어 나눠 주지 않는다 — 그 키는 퇴사·권한 회수·로그아웃 뒤에도 계속 통한다
- 사용자는 대개 개발자가 아니다 — 코드·설정값·배포는 AI 가 맡고, 사람이 할 일(pable studio 에서 켜기 · AI 도구에 주소 넣기)은 아래 문구를 그대로 전한다.
  사용자에게 "토큰"·"JWT"·"Bearer" 같은 말을 쓰지 않는다. pable studio 화면은 이 기능을 **'OAuth 로그인'** 이라고 부른다 — 화면 이름은 그대로 쓴다

## 이 레시피를 쓰는 요청

| 요청 | 이 레시피 |
|---|---|
| "MCP 서버 만들어 줘" · "Claude Code·Cursor 에서 이 앱 데이터를 보거나 등록하게 해 줘" · "AI 도구가 회사 계정으로 이 앱에 로그인하게" | 맞다 |
| "Claude Code 에서 쓰게 API 키 만들어 줘" · "개인 접속 토큰 발급 화면 만들어 줘" | 맞다 — 키를 만들지 않고 이 레시피로 한다(규칙 2) |

이 레시피가 아닌 것:

- Claude Code·Codex 로 **이 프로젝트를 이어 개발하기**("Claude Code 로 개발하고 싶어") — MCP 서버가 아니다. 웹 채팅이면 [⋯ 더 보기] › [로컬 AI로 개발하기] 를 안내한다
- 이 앱이 같은 회사의 **다른 pable studio 서비스**를 사람 대신 부르기 — 서비스 연결(`service-connections.md`)이다
- 회사가 PAX 에 등록한 외부 서비스를 AI 가 **지금** 조회하는 일 — 이 스킬 범위가 아니다. PAX 관리 화면의 'MCP 서버' 탭에 서버를 등록하는 일도 회사 관리자의 일이다
- 조직도·구성원·회의실·본인 일정·메일 — pable studio API(`portal-api.md`)다. 이 레시피의 로그인으로는 부를 수 없다(규칙 3)
- 아무도 로그인하지 않은 채 AI 가 자동으로 부르는 것 — 만들 수 없다(AI 도구가 사람 대신 로그인해야 쓴다)

처음 설명할 때(짧게 — 이 말 그대로 써도 된다):

> "Claude Code 같은 AI 도구에서 이 앱을 쓰려면 앱에 AI 도구가 부르는 주소(MCP 서버)를 하나 만들어요. AI 도구는 그 주소에 pable studio 계정으로 로그인해서, 로그인한 사람이 이 앱에서 가진 권한 안에서만 데이터를 보거나 고쳐요. 따로 API 키를 나눠 줄 필요가 없어요. 배포한 주소에서만 로그인할 수 있고, pable studio에서 이 서비스의 'OAuth 로그인'을 켜야 해요."

## 규칙

1. **경로를 정해 둔다** — MCP 주소는 `/api/mcp` 하나(`MCP_PATH`), 보호 자원 정보는 `/.well-known/oauth-protected-resource/api/mcp`. 두 곳은 로그인 세션(쿠키)을 읽지 않고
   로그인 가드에서 **그 두 주소만** 뺀다. 일반 라우트는 MCP 토큰을 받지 않는다 — SSO 레시피의 `verifyAccessToken` 은 `typ: 'JWT'` 만 받아 MCP 토큰(`at+jwt`)을 이미 거절한다. 🚫 그 확인을 바꾸지 마라
2. 🚫 **앱이 API 키·개인 토큰을 만들어 나눠 주지 마라** — "API 키 만들어 줘"도 이 레시피로 한다. 고정 키를 받는 주소도 만들지 않는다
3. 🚫 **받은 토큰을 다른 API 로 넘기지 마라** — 이 토큰으로는 pable studio API(조직도·메일 등)를 부를 수 없다(pable studio 가 받지 않는다). 그런 데이터가 필요한 MCP 도구는 만들지 말고
   "AI 도구 로그인으로는 pable studio 데이터를 불러올 수 없어요. 이 앱에 저장된 데이터만 다룰 수 있어요."로 안내한다. 이 앱 자체 DB 의 데이터는 된다
4. 🚫 **토큰을 저장하지 마라** — DB·설정값·파일·로그·응답 본문에 싣지 않는다. 요청 하나를 처리하는 동안만 쓴다
5. **비교할 주소는 설정값 `MCP_RESOURCE`** — 토큰의 `aud` 가 이 글자 그대로다. 🚫 요청의 Host·`VERCEL_URL` 로 만들지 마라(미리보기 주소·프록시 뒤에서 어긋나고, Host 는 보내는 쪽이 정한다)
6. 🚫 **가짜 로그인(`DEV_BYPASS_SSO`)을 MCP 주소에 넣지 마라** — 미리보기·로컬에는 실제 토큰이 없고, 우회를 두면 배포 설정 실수 하나로 로그인 없는 MCP 서버가 된다. 실제 확인은 배포 주소에서만 한다
7. **권한을 주고받는 쓰기(관리자 임명·역할 변경)는 MCP 도구로 만들지 않는다** — AI 도구가 사람 확인 없이 부를 수 있다. 지우기·외부 발송처럼 되돌리기 어려운 도구는 도구 설명에 그 사실을 적고 `destructiveHint: true` 를 단다
8. **필요한 것만 연다** — AI 가 쓸 동작마다 도구를 하나씩 만들고, 결과에는 필요한 칸만 싣는다. 데이터는 그 사람 회사(`tenantId`) 것만 — 사람마다 다른 데이터는 사용자 키로도 거른다

## 진행 순서

| 순서 | 누가 | 무엇 |
|---|---|---|
| 1. 전제 확인 | AI | 아래 "전제" 표 — 이 프로젝트의 `get_portal_registration` 결과로 본다 |
| 2. 무엇을 열지 | AI(+사용자) | 요청에 없으면 한 번 묻는다: "AI 도구가 이 앱에서 무엇을 할 수 있게 할까요? (예: 내 할 일 보기, 할 일 추가하기)" |
| 3. 코드 | AI | `lib/mcp-auth.ts` · 보호 자원 정보 · `app/api/mcp/route.ts` · 로그인 가드에서 빼기 |
| 4. 설정값·배포 | AI | `MCP_RESOURCE` 를 넣고 재배포(배포 전에 묻는 규칙은 그대로) |
| 5. pable studio 에서 켜기 | 사람 | "사람이 하는 일" 절의 문구 ① 또는 ② |
| 6. AI 도구에 추가·확인 | 사람 + AI | "확인하기" 절 — 끝에 **AI 도구 연결 안내**를 사용자에게 준다 |

## 전제 (코드보다 먼저)

| 확인 | 어떻게 | 안 되면 |
|---|---|---|
| pable studio 로그인 완료 | `ssoProtocol` 이 `'v2'` 이고 키를 받았다(`SSO_CLIENT_ID`·`SSO_CLIENT_SECRET`) · 앱에 SSO 레시피의 `lib/sso.ts` 가 있다 | `null` 이면 SKILL.md "SSO 키 발급" 흐름부터. `'v1'` 이면 만들지 말고 문구 ⑥. 키는 있는데 `lib/sso.ts` 가 없으면(로그인 화면이 없는 앱) `sso-v2.md` 의 `lib/sso.ts` 를 먼저 그대로 넣는다 — 아래 코드가 그 파일의 `CLIENT_ID`·`PORTAL_ORIGIN` 을 쓴다 |
| https 로 배포된 주소 | 앱이 배포돼 있고, 그 주소가 pable studio 등록의 배포 주소와 같다 | 배포부터. 주소가 다르면(회사 도메인을 나중에 연결 등) pable studio 등록의 배포 주소를 고쳐야 한다 — 개발 등록은 사용자가 등록 수정에서, 정식 서비스는 pable studio 관리자가 |
| **정식 서비스로 승격됐으면 정식 서비스 ID 로 로그인** | `approvedServiceId` 가 있으면 `ssoClientIdState` 가 `'approved'` | `'dev'` 면 `SSO_CLIENT_ID` 를 정식 서비스 ID 로 바꾸고 재배포해야 한다 — 승격된 서비스의 MCP 토큰은 정식 서비스 ID 로만 나오므로 이 경우는 권유가 아니라 **필수**다. 문구 ④ 로 알리고 동의를 받은 뒤, `get_portal_registration` 결과 안내(`guidance`)의 바꾸는 법대로 한다. `'not_moved'` 면 바꾸지 말고 그 안내대로 pable studio 관리자 확인 |
| '사내망 전용' 이 아니다 | PAX 가 만든 개발 등록은 해당 없다(사내망 설정이 '판정 결과만 전달' 고정). 정식 서비스는 사용자에게 묻는다 | 문구 ⑤ — AI 도구의 위치를 확인할 수 없어 로그인을 받지 않는다 |

> ④ "AI 도구에서 이 앱을 쓰려면 이 서비스가 로그인할 때 쓰는 서비스 ID를 정식 서비스 ID로 바꾸고 다시 배포해야 해요. 바꿔도 웹 로그인은 그대로 돼요. 바꿀까요?"
>
> ⑤ "사내망에서만 쓰는 서비스는 AI 도구 로그인을 쓸 수 없어요."
>
> ⑥ "이 서비스에는 지금 AI 도구 로그인을 붙일 수 없어요. pable studio 관리자에게 문의해 주세요."

## 사람이 하는 일 (pable studio)

켜는 것은 사람이 한다 — AI 가 대신 켜는 도구는 없다. 아래 문구를 그대로 전한다. 기본은 꺼짐이다.

> ① (아직 개발 중인 서비스) "pable studio '내 서비스' 화면에서 이 서비스 카드의 'SSO 관리'를 눌러 'SSO 키 · 스코프' 창을 열고, 아래쪽 'OAuth 로그인' 스위치를 켜 주세요."
>
> ② (정식 서비스) "pable studio에서 이 서비스 카드의 ⋯ 메뉴 › '서비스 관리'를 열고 'OAuth 로그인' 탭에서 스위치를 켜 주세요. 서비스 소유자만 켤 수 있어요."

- 회사 관리자는 관리자 화면 › 서비스 › 그 서비스의 ⋯ 메뉴 › SSO 설정 › 로그인 연동 카드 아래쪽 'OAuth 로그인' 스위치로도 켠다. 모든 회사가 쓰는 서비스는 시스템 관리자만 바꾼다
- MCP 주소를 넣는 칸은 없다 — pable studio 는 등록된 배포 주소 아래 경로면 그 서비스의 MCP 주소로 본다. 그래서 `localhost` 는 MCP 주소가 될 수 없다
- 끄면 이 서비스의 AI 도구 로그인이 모두 끝난다(웹 로그인은 그대로 · 이미 받아 간 토큰은 최대 5분)
- 로그인한 사람은 pable studio 계정 메뉴의 'OAuth 로그인 기록'에서 보고 끊는다

## 설정값 — `MCP_RESOURCE`

SSO 레시피 규칙 2(새 환경변수를 만들지 마라)의 예외 넷째다.

- 값 = **pable studio 에 등록된 배포 주소의 origin + `/api/mcp`** — 예 `https://myapp.vercel.app/api/mcp`. https · 끝 `/` 없음 · 기본 포트 없음 · 쿼리 없음. 경로가 `MCP_PATH` 와 다르면 아래 코드가 설정 누락으로 다룬다
  - 배포 주소는 로컬 AI 는 `get_vercel_status` 의 배포 주소로, 웹 채팅은 사용자에게 배포한 앱 주소(브라우저 주소창의 https 주소)를 받아 정한다 — 지어내지 않는다
  - **그 주소가 pable studio 에 등록된 배포 주소와 같은지 사용자에게 한 번 확인받는다** — PAX 도구로는 등록된 주소를 볼 수 없다. 특히 회사 도메인을 연결한 앱은
    PAX 가 알려 주는 배포 주소가 회사 도메인이어도 pable studio 등록은 옛 `*.vercel.app` 주소일 수 있다. 등록 주소를 바꾸려면 미리보기 [⋯] › [도메인 연결] 창의
    [pable studio 주소도 바꾸기]를 쓰고, 그 버튼이 없으면 등록한 사람(정식 서비스는 pable studio 관리자)이 바꾼다. 다르면 로그인이 `invalid_target` 으로 끝난다
- 비밀이 아니지만 코드에 적지 않는다(배포마다 다를 수 있다). 서버만 쓰므로 `NEXT_PUBLIC_` 를 붙이지 않는다
  - 웹 채팅: `manage_env` 의 `set` 으로 넣고 `syncToVercel: true`
  - 로컬 AI: `set_vercel_env` 로 넣는다(설정값 원본과 Vercel 에 함께 들어간다). 로컬 설정값 파일(`.env.development.local`)에는 넣지 않아도 된다 — 로컬에서는 실제 로그인을 할 수 없다
  - 넣은 뒤 재배포해야 배포된 앱에 반영된다(`request_vercel_deploy`)
- 배포 주소를 바꾸면(회사 도메인 연결 등) 이 값도 함께 바꾸고, pable studio 등록의 배포 주소도 새 주소여야 한다
- 다른 설정값은 없다 — 토큰 확인은 이미 있는 `PORTAL_URL`·`SSO_CLIENT_ID` 로 한다

## 코드

파일 위치는 SSO 레시피와 같다(`src/` 프로젝트는 `src/lib/…`·`src/app/…`, import 는 `@/lib/…`). MCP 서버 구현에는 `@modelcontextprotocol/sdk`·`zod` 패키지가 필요하다 —
`package.json` 에 없으면 더하기 전에 사용자에게 알린다. 토큰 확인(`lib/mcp-auth.ts`)은 SSO 레시피가 이미 쓰는 `jose` 만 쓴다.

### `lib/mcp-auth.ts` — AI 도구 토큰 확인

```ts
// lib/mcp-auth.ts — AI 도구(MCP)가 pable studio 계정으로 로그인해 보낸 요청을 확인한다. 서버 전용
// 🚫 'use client'·proxy·middleware 에서 import 하지 마라. 로그인 세션(쿠키)과 섞지 않는다 — 이 요청에는 세션이 없다
import { createRemoteJWKSet, jwtVerify } from 'jose'
import { CLIENT_ID, PORTAL_ORIGIN } from '@/lib/sso'

/** MCP 경로 — app/api/mcp/ 와 app/.well-known/oauth-protected-resource/api/mcp/ 폴더가 이 값과 같아야 한다 */
export const MCP_PATH = '/api/mcp'

/** 정규형 MCP 주소 — https · 쿼리·조각 없음 · 끝 '/' 없음 · 경로 = MCP_PATH. 아니면 설정 누락(null) */
function toResource(raw: string | undefined): string | null {
  if (!raw) return null
  try {
    const u = new URL(raw.trim())
    if (u.protocol !== 'https:' || u.search || u.hash || u.username || u.password) return null
    const path = u.pathname.replace(/\/+$/, '')
    return path === MCP_PATH ? `${u.origin}${path}` : null // origin 은 호스트를 소문자로, 기본 포트(443)를 빼 준다
  } catch {
    return null
  }
}

/** 토큰의 aud 와 글자 그대로 비교할 값 — 설정값으로 고정한다(요청 Host 로 만들지 않는다) */
export const MCP_RESOURCE = toResource(process.env.MCP_RESOURCE)
const jwks = PORTAL_ORIGIN ? createRemoteJWKSet(new URL('/api/sso/jwks', PORTAL_ORIGIN)) : null

/** 보호 자원 정보 주소 — MCP 주소의 경로를 붙인 자리 */
export function resourceMetadataUrl(): string | null {
  return MCP_RESOURCE ? `${new URL(MCP_RESOURCE).origin}/.well-known/oauth-protected-resource${MCP_PATH}` : null
}

// 브라우저에서 도는 AI 도구용 허용 설정. 쿠키를 읽지 않고 Bearer 만 받으므로 '*' 로 열어도 된다 — credentials 허용은 넣지 않는다
const CORS_HEADERS: Record<string, string> = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Expose-Headers': 'WWW-Authenticate, Mcp-Session-Id',
}

/** 사전 요청(OPTIONS) 응답 — methods 는 그 라우트가 받는 것 */
export function mcpPreflight(methods: string): Response {
  return new Response(null, {
    status: 204,
    headers: {
      ...CORS_HEADERS,
      'Access-Control-Allow-Methods': methods,
      'Access-Control-Allow-Headers': 'Authorization, Content-Type, Mcp-Session-Id, MCP-Protocol-Version, Last-Event-ID',
      'Access-Control-Max-Age': '600',
    },
  })
}

/** 어떤 응답에든(MCP 전송의 응답 포함) 허용 헤더를 붙인다 */
export function withMcpCors(res: Response): Response {
  const headers = new Headers(res.headers)
  for (const [k, v] of Object.entries(CORS_HEADERS)) headers.set(k, v)
  return new Response(res.body, { status: res.status, statusText: res.statusText, headers })
}

/** AI 도구로 들어온 사람 — 앱 세션이 아니다. 칸 이름·형식 확인은 로그인 콜백과 같다(SSO 레시피 규칙 5) */
export interface McpCaller {
  portalSub: string // 이 서비스 전용 계정 키 — 웹 세션의 portal_sub 와 같은 값
  email: string // 웹 세션의 sub(이메일)와 같은 값
  name: string
  tenantId: string
  role: 'viewer' | 'editor' | 'owner' // 웹 로그인과 같은 판정
  isOwnerTenant: boolean // 정확히 true 일 때만 — 공유받은 회사의 owner 를 운영 관리자로 보지 않게
  borrowingActive: boolean
  via: 'owner' | 'global' | 'grant' | undefined // 감사 전용
  toolClientId: string | null // AI 도구의 client_id — 기록용, 권한 판단에 쓰지 않는다
}

/** 운영 관리자 — 웹의 isServiceAdmin 과 같은 판정 */
export function isMcpServiceAdmin(caller: McpCaller): boolean {
  return caller.isOwnerTenant && caller.role === 'owner'
}

const UUID_RE = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i
const ROLES = ['viewer', 'editor', 'owner'] as const
const VIA_VALUES = ['owner', 'global', 'grant'] as const
function oneOf<T extends string>(v: unknown, allowed: readonly T[]): T | undefined {
  return typeof v === 'string' && (allowed as readonly string[]).includes(v) ? (v as T) : undefined
}

// (선택) 특정 회사만 허용 — 로그인 콜백과 같은 설정값을 그대로 지킨다(AI 도구가 그 제한을 우회하지 않게)
function allowedTenantIds(): Set<string> | null {
  const raw = process.env.ALLOWED_TENANT_IDS ?? process.env.EXPECTED_TENANT_ID
  if (!raw) return null
  const ids = raw.split(',').map((s) => s.trim()).filter(Boolean)
  return ids.length ? new Set(ids) : null
}

function unauthorized(invalid: boolean): Response {
  return withMcpCors(new Response(JSON.stringify({ error: invalid ? 'invalid_token' : 'unauthorized' }), {
    status: 401,
    headers: {
      'Content-Type': 'application/json',
      'Cache-Control': 'no-store',
      // AI 도구는 이 헤더로 pable studio 를 찾아 로그인을 시작한다
      'WWW-Authenticate': `Bearer ${invalid ? 'error="invalid_token", ' : ''}resource_metadata="${resourceMetadataUrl()}"`,
    },
  }))
}

// 이 앱을 쓸 수 없는 사람(허용 회사 밖·공유 끝남) — 다시 로그인해도 같으니 401 이 아니라 403(도구가 로그인을 되풀이하지 않게)
function forbidden(): Response {
  return withMcpCors(Response.json({ error: 'access_denied' }, { status: 403, headers: { 'Cache-Control': 'no-store' } }))
}

/** MCP 요청 확인 — 통과하면 그 사람, 아니면 그대로 돌려줄 응답 */
export async function verifyMcpRequest(req: Request): Promise<{ ok: true; caller: McpCaller } | { ok: false; response: Response }> {
  if (!jwks || !PORTAL_ORIGIN || !CLIENT_ID || !MCP_RESOURCE) {
    // 설정 누락(MCP_RESOURCE 없음·경로가 MCP_PATH 아님 포함)은 로그인으로 풀리지 않는다 — 401 이면 도구가 로그인을 되풀이한다
    return { ok: false, response: withMcpCors(Response.json({ error: 'mcp_not_configured' }, { status: 503 })) }
  }
  const token = /^Bearer ([A-Za-z0-9._~+/-]+=*)$/i.exec(req.headers.get('authorization') ?? '')?.[1]
  if (!token) return { ok: false, response: unauthorized(false) }
  let p: Record<string, unknown>
  try {
    const verified = await jwtVerify(token, jwks, {
      issuer: PORTAL_ORIGIN,
      audience: MCP_RESOURCE, // 설정값으로 고정 — 요청 Host 로 만들지 않는다
      algorithms: ['ES256'],
      typ: 'at+jwt', // 웹 로그인 토큰(JWT)·연결 토큰·서버 토큰은 여기서 떨어진다
      requiredClaims: ['sub', 'exp', 'iat', 'jti'],
      clockTolerance: 5,
    })
    p = verified.payload as Record<string, unknown>
  } catch {
    return { ok: false, response: unauthorized(true) }
  }
  if (p.token_use !== 'mcp') return { ok: false, response: unauthorized(true) }
  // 서명·발급자·주소가 맞는데 서비스 ID 만 다르면 이 앱의 설정 문제다(정식 서비스로 승격됐는데 SSO_CLIENT_ID 가 아직 dev-… 등).
  // 다시 로그인해도 같은 토큰이 오므로 401 이 아니라 503 — 401 이면 도구가 로그인을 되풀이한다
  if (p.service !== CLIENT_ID) {
    return { ok: false, response: withMcpCors(Response.json({ error: 'mcp_service_mismatch' }, { status: 503, headers: { 'Cache-Control': 'no-store' } })) }
  }
  // 계정 키·이메일·회사가 모두 있어야 한다 — 로그인 콜백과 같다
  if (typeof p.sub !== 'string' || !p.sub || typeof p.email !== 'string' || !p.email) return { ok: false, response: unauthorized(true) }
  if (typeof p.tenant_id !== 'string' || !UUID_RE.test(p.tenant_id)) return { ok: false, response: unauthorized(true) }
  const allowed = allowedTenantIds()
  if (allowed && !allowed.has(p.tenant_id)) return { ok: false, response: forbidden() }
  const isOwnerTenant = p.is_owner_tenant === true
  const borrowingActive = p.borrowing_active === true
  const via = oneOf(p.via, VIA_VALUES)
  // 운영 회사·전체 공개가 아니면 공유가 살아 있어야 들인다 — 로그인 콜백과 같은 판정
  if (!isOwnerTenant && !borrowingActive && via !== 'global') return { ok: false, response: forbidden() }
  return {
    ok: true,
    caller: {
      portalSub: p.sub,
      email: p.email,
      name: typeof p.name === 'string' ? p.name : '',
      tenantId: p.tenant_id,
      role: oneOf(p.role, ROLES) ?? 'viewer', // 화이트리스트 밖이면 viewer 강등
      isOwnerTenant,
      borrowingActive,
      via,
      toolClientId: typeof p.client_id === 'string' ? p.client_id.slice(0, 200) : null,
    },
  }
}
```

- `McpCaller` 는 세션이 아니다 — `getSession()`·쿠키를 만들지 않는다. 토큰을 통째로 펼쳐 쓰지 않는다(`...payload` — SSO 레시피 규칙 5)
- 사람·권한은 웹 로그인과 같은 규칙이다 — 편집은 `editor`·`owner`, 운영 관리자는 `isMcpServiceAdmin`(공유받은 회사의 owner 는 아니다). 앱이 자체로 두는 관리자 지정(멀티테넌트 참조 문서의 `service_tenant_admins`)이 있으면
  그 문서의 v2 매칭을 `caller.portalSub`·`caller.email`·`caller.tenantId` 로 그대로 돌린다(그 사람의 웹 권한과 같다 — 서비스 연결의 깎인 역할과 다르다)
- 처음 보는 사람이면 사용자 표에 `portal_sub` + `tenant_id` 로 찾아 없으면 만든다(로그인 콜백이 만드는 것과 같은 키)

### `app/.well-known/oauth-protected-resource/api/mcp/route.ts` — 보호 자원 정보

```ts
// app/.well-known/oauth-protected-resource/api/mcp/route.ts — AI 도구가 로그인할 곳(pable studio)을 찾는 공개 정보
// 로그인 가드 밖이다(비밀이 없다). 폴더 경로 = MCP_PATH
import { MCP_RESOURCE, mcpPreflight, withMcpCors } from '@/lib/mcp-auth'
import { PORTAL_ORIGIN } from '@/lib/sso'

export function GET() {
  if (!MCP_RESOURCE || !PORTAL_ORIGIN) return withMcpCors(Response.json({ error: 'mcp_not_configured' }, { status: 404 }))
  return withMcpCors(Response.json(
    // scopes_supported 는 두지 않는다 — pable studio 는 스코프를 쓰지 않는다
    { resource: MCP_RESOURCE, authorization_servers: [PORTAL_ORIGIN], bearer_methods_supported: ['header'] },
    { headers: { 'Cache-Control': 'public, max-age=300' } },
  ))
}

export function OPTIONS() {
  return mcpPreflight('GET, OPTIONS')
}
```

### `app/api/mcp/route.ts` — MCP 주소

```ts
// app/api/mcp/route.ts — AI 도구가 부르는 MCP 주소. 로그인 가드 밖이다 — 쿠키 대신 lib/mcp-auth.ts 가 Bearer 를 확인한다. 폴더 경로 = MCP_PATH
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
import { WebStandardStreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/webStandardStreamableHttp.js'
import { createClient } from '@supabase/supabase-js'
import { z } from 'zod'
import { mcpPreflight, verifyMcpRequest, withMcpCors, type McpCaller } from '@/lib/mcp-auth'

/** 요청마다 새로 만든다 — 그 사람(caller)이 도구 안에 갇힌다 */
function buildServer(caller: McpCaller): McpServer {
  const server = new McpServer({ name: 'my-app', version: '1.0.0' }) // ← 앱 이름

  // 읽기 도구 (예) — 내 할 일 목록
  server.registerTool(
    'list_my_tasks',
    { description: '내 할 일 목록을 봅니다.', inputSchema: { done: z.boolean().optional() }, annotations: { readOnlyHint: true } },
    async ({ done }) => {
      const db = serverDb()
      if (!db) return { content: [{ type: 'text', text: '지금은 데이터를 읽을 수 없어요.' }], isError: true }
      // 이 요청에는 로그인 세션이 없어 서버 전용 키로 읽는다 — 그래서 회사·사람으로 반드시 거른다(규칙 8). 내보낼 칸만 고른다
      let q = db.from('tasks').select('id, title, done, due_date')
        .eq('tenant_id', caller.tenantId)
        .eq('owner_portal_sub', caller.portalSub) // ← 사용자 표의 키(portal_sub 또는 이메일)
      if (done !== undefined) q = q.eq('done', done)
      const { data, error } = await q.limit(100)
      if (error) return { content: [{ type: 'text', text: '지금은 데이터를 읽을 수 없어요.' }], isError: true }
      return { content: [{ type: 'text', text: JSON.stringify(data) }] }
    },
  )

  // 쓰기 도구는 편집자 이상만 등록한다 — 뷰어에게는 도구 자체가 보이지 않는다
  if (caller.role === 'editor' || caller.role === 'owner') {
    server.registerTool(
      'add_task',
      { description: '내 할 일을 하나 추가합니다.', inputSchema: { title: z.string().min(1).max(200) } },
      async ({ title }) => {
        const db = serverDb()
        if (!db) return { content: [{ type: 'text', text: '지금은 저장할 수 없어요.' }], isError: true }
        const { data, error } = await db.from('tasks')
          .insert({ tenant_id: caller.tenantId, owner_portal_sub: caller.portalSub, title })
          .select('id, title').single()
        if (error) return { content: [{ type: 'text', text: '저장하지 못했어요.' }], isError: true }
        return { content: [{ type: 'text', text: JSON.stringify(data) }] }
      },
    )
  }
  return server
}

function serverDb() {
  const url = process.env.NEXT_PUBLIC_SUPABASE_URL
  const key = process.env.SUPABASE_SERVICE_ROLE_KEY
  return url && key ? createClient(url, key, { auth: { persistSession: false } }) : null
}

async function handle(req: Request): Promise<Response> {
  const auth = await verifyMcpRequest(req)
  if (!auth.ok) return auth.response
  // 요청마다 새 전송·새 서버(상태 없음) — 다른 사람의 요청과 섞이지 않는다
  const transport = new WebStandardStreamableHTTPServerTransport({ sessionIdGenerator: undefined, enableJsonResponse: true })
  const server = buildServer(auth.caller)
  try {
    await server.connect(transport)
    return withMcpCors(await transport.handleRequest(req))
  } finally {
    await transport.close()
    await server.close()
  }
}

export const POST = handle

// GET(대기 스트림)·DELETE(세션 끝내기)는 받지 않는다 — 상태 없는 전송은 GET 에 곧바로 닫히는 스트림을 줘서
// AI 도구가 1초마다 다시 붙는다. 405 면 도구는 스트림 없이 POST 만 쓴다(MCP 규약)
function methodNotAllowed(): Response {
  return withMcpCors(new Response(null, { status: 405, headers: { Allow: 'POST, OPTIONS' } }))
}
export const GET = methodNotAllowed
export const DELETE = methodNotAllowed
export function OPTIONS() {
  return mcpPreflight('POST, OPTIONS')
}
```

- 견본의 `tasks` 표·칸 이름은 앱에 맞게 바꾼다. 한 회사만 쓰는 앱이라 표에 회사 칸이 없으면 `.eq('tenant_id', …)` 대신 `ALLOWED_TENANT_IDS` 로 회사를 막는다(`verifyMcpRequest` 가 지킨다)
- 도구 오류는 던지지 말고 `isError: true` 로 돌려준다. 오류 문구에 DB 오류 원문·내부 주소를 싣지 않는다
- 지우기·외부 발송 도구를 만들면 `annotations: { destructiveHint: true }` 와 설명("되돌릴 수 없어요")을 단다(규칙 7)
- 토큰 확인만 MCP 주소에서 하고, 도구 안에서 `getSession()`·`getAccessToken()`·`requireLiveSession()` 을 부르지 않는다(쿠키가 없다). 토큰은 5분마다 pable studio 가 권한을 다시 판정해 새로 내주므로 확인을 통과한 요청은 살아 있는 로그인이다

### 로그인 가드에서 빼기

앱에 로그인 가드(Next 16 의 `proxy.ts`, 이전 `middleware.ts`)가 있으면 **`/api/mcp` 와 `/.well-known/oauth-protected-resource/api/mcp` 두 주소만 정확히 가드에서 뺀다**(예약 발송의 `/api/cron/`, 서비스 연결의 `/api/connect/` 와 같은 이유).
빼지 않으면 AI 도구가 401 대신 로그인 화면으로 넘기는 응답(307)을 받아 로그인을 시작하지 못한다.

```ts
// proxy.ts(이전 middleware.ts) 의 가드 안 — AI 도구 로그인(MCP) 두 주소는 쿠키 대신 lib/mcp-auth.ts 가 Bearer 를 확인한다.
// 🚫 접두어(startsWith('/api/mcp'))로 빼지 마라 — /api/mcp-settings 같은 이웃 주소까지 로그인 없이 열린다
const MCP_PUBLIC_PATHS = new Set(['/api/mcp', '/.well-known/oauth-protected-resource/api/mcp'])
if (MCP_PUBLIC_PATHS.has(request.nextUrl.pathname)) return NextResponse.next()
```

- 가드가 `config.matcher` 로 주소를 고르는 앱이면, 고친 뒤 두 주소만 빠지고 `/api/mcp-settings` 같은 이웃 주소는 여전히 가드를 타는지 확인한다
- `next.config` 의 `trailingSlash: true` 도 같은 이유로 막는다(308)

## 확인하기

- PAX 미리보기·로컬 실행에서는 AI 도구 로그인을 확인할 수 없다(가짜 로그인이고, `localhost` 는 MCP 주소가 될 수 없다). 배포한 주소에서 확인한다
- 배포 뒤 두 주소부터 본다(로컬 AI 는 `curl` 로) — 보호 자원 정보가 JSON 으로 열리고, MCP 주소가 401 과 `WWW-Authenticate` 헤더를 주면 준비된 것이다:

  ```bash
  curl -s https://<앱>/.well-known/oauth-protected-resource/api/mcp          # → {"resource":"https://<앱>/api/mcp", ...}
  curl -s -i -X POST https://<앱>/api/mcp | grep -i '^www-authenticate'       # → Bearer resource_metadata="…"
  ```

- pable studio 에서 'OAuth 로그인'을 켠 뒤(문구 ① 또는 ②) **AI 도구 연결 안내**를 사용자에게 준다. 비밀값이 없는 내용이라 채팅에 그대로 보여 준다. 실제로 만든 주소·도구만 적는다(지어내지 않는다):

```text
[AI 도구 연결 안내]
MCP 주소: https://myapp.vercel.app/api/mcp
1. Claude Code: 터미널에서 claude mcp add --transport http myapp https://myapp.vercel.app/api/mcp
   (다른 AI 도구는 MCP 서버 추가 화면에 위 주소를 넣는다)
2. Claude Code 에서 /mcp → myapp → 로그인 → 브라우저에 pable studio 화면이 뜨면 앱 이름·돌아갈 곳을 확인하고 [연결]
3. 쓸 수 있는 도구: list_my_tasks(내 할 일 보기) · add_task(할 일 추가 — 편집자 이상)
```

사용자에게:

> "AI 도구에 위 주소를 넣고 로그인해 보세요. 브라우저에 pable studio 화면이 뜨면 앱 이름과 돌아갈 곳을 확인하고 [연결]을 누르면 돼요. 로그인한 앱은 pable studio 계정 메뉴의 'OAuth 로그인 기록'에서 보고 끊을 수 있어요. 하루가 지나거나 그 브라우저에서 pable studio를 로그아웃하면 AI 도구가 다시 로그인을 물어요."

## 체크리스트

- [ ] 앱이 API 키·개인 토큰을 만들지 않았다(규칙 2) · 받은 토큰을 저장하거나 다른 API 로 넘기지 않는다(규칙 3·4)
- [ ] `MCP_RESOURCE` 가 등록된 배포 주소 + `/api/mcp` 이고, 넣은 뒤 재배포했다 · 요청 Host 로 만들지 않았다
- [ ] `verifyMcpRequest` 그대로 — `typ: 'at+jwt'`·`iss`·`aud`·ES256·`token_use: 'mcp'`·`service`·회사·`ALLOWED_TENANT_IDS`·공유 판정 · 웹 로그인의 `verifyAccessToken`(`typ: 'JWT'`)은 바꾸지 않았다
- [ ] 보호 자원 정보와 MCP 주소 **두 주소만** 로그인 가드 밖이다(접두어로 빼지 않았다) · 가짜 로그인을 MCP 주소에 넣지 않았다(규칙 6)
- [ ] MCP 주소의 GET·DELETE 는 405 다(받으면 AI 도구가 1초마다 다시 붙는다)
- [ ] 모든 응답(401·403·503·전송 응답)과 사전 요청에 허용 헤더가 붙는다(`withMcpCors`·`mcpPreflight`)
- [ ] 도구는 회사·사람으로 거르고 필요한 칸만 돌려준다 · 쓰기는 편집자 이상 · 권한을 주고받는 쓰기는 도구로 만들지 않았다 · 되돌리기 어려운 도구에 `destructiveHint`
- [ ] (승격된 서비스) `ssoClientIdState` 가 `'approved'`
- [ ] pable studio 에서 'OAuth 로그인'을 켰고, AI 도구 연결 안내를 사용자에게 줬다

## 증상 → 원인

| 증상 | 원인 | 할 일 |
|---|---|---|
| AI 도구가 로그인을 시작하지 않는다 | MCP 주소가 로그인 가드에 막혀 401 대신 307 · 보호 자원 정보가 404(`MCP_RESOURCE` 없음 · 경로가 `MCP_PATH` 아님 · 재배포 전) · `WWW-Authenticate` 헤더가 없다 · pable studio **전체** 'OAuth 로그인'이 꺼져 있다(pable studio 관리자 몫) | "확인하기" 의 `curl` 두 줄로 어디서 막히는지 본다 |
| MCP 주소가 503 `mcp_not_configured` | `MCP_RESOURCE`·`PORTAL_URL`·`SSO_CLIENT_ID` 가 없거나 `MCP_RESOURCE` 가 https·`/api/mcp` 모양이 아니다 | 설정값을 고치고 재배포 |
| pable studio 화면이 'OAuth 로그인이 꺼져 있어요' | pable studio 전체 'OAuth 로그인'이 꺼져 있다 | 코드 문제가 아니다 — pable studio 관리자 확인 |
| 로그인 뒤 AI 도구가 `invalid_target` 오류를 받는다 | 이 서비스의 'OAuth 로그인'을 켜지 않았다 · MCP 주소가 등록된 https 배포 주소 아래가 아니다(회사 도메인을 나중에 연결 등) · `localhost` | 문구 ① 또는 ② · 배포 주소가 다르면 "전제" 표대로 등록의 배포 주소를 고친다 |
| 로그인은 됐는데 MCP 호출이 계속 401 | `MCP_RESOURCE` 가 토큰의 `aud` 와 글자가 다르다(도메인 · 끝 `/` · 대소문자 · 포트) · `PORTAL_URL` 이 발급자와 다르다 | 설정값 대조 → 재배포 |
| MCP 호출이 503 `mcp_service_mismatch` | pable studio 가 이 주소를 다른 서비스 ID 로 본다 — 대개 정식 서비스로 승격됐는데 `SSO_CLIENT_ID` 가 아직 개발 단계 ID(`dev-…`) | "전제" 표의 문구 ④ 로 정식 서비스 ID 로 바꾸고 재배포 |
| MCP 호출이 403 `access_denied` | 허용 회사(`ALLOWED_TENANT_IDS`) 밖 · 다른 회사의 공유가 끝났다 — 웹 로그인도 같은 사람을 막는다 | 의도한 제한인지 사용자에게 확인 |
| 브라우저에서 도는 도구(MCP Inspector 등)만 연결되지 않는다 | 응답이나 사전 요청에 허용 헤더가 빠졌다 | 모든 응답을 `withMcpCors` 로 감싸고 `OPTIONS` 를 둔다 |
| 도구가 '사내망' 이유로 거절된다 | 이 서비스가 '사내망 전용'이다 | 쓸 수 없다 — 문구 ⑤ |
| 다음 날 다시 로그인을 묻는다 | 정상 — 연결은 그 브라우저의 pable studio 로그인을 따라가고 최대 24시간이다 | 다시 로그인하면 된다(한 번 허락한 앱은 보통 화면 없이 이어진다) |
| 미리보기·로컬에서 시험할 수 없다 | 정상 — 실제 로그인은 배포 주소에서만 된다 | 배포한 주소에서 확인 |
