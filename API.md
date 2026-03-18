[사용자 흐름 전략](https://github.com/jho951/Api-gateway-server/wiki/%EC%82%AC%EC%9A%A9%EC%9E%90-%ED%9D%90%EB%A6%84-%EC%A0%84%EB%9E%B5)
[시스템 흐름 전략](https://github.com/jho951/Api-gateway-server/wiki/%EC%8B%9C%EC%8A%A4%ED%85%9C-%ED%9D%90%EB%A6%84-%EC%A0%84%EB%9E%B5)

## Health Check

| Method | Path | 설명 | 인증 |
|---|---|---|---|
| `GET` | `/health` | liveness 확인 | 필요 없음 |
| `GET` | `/ready` | readiness 확인 | 필요 없음 |

## Public API

| Method | Path | Upstream | 설명 |
|---|---|---|---|
| `GET` | `/auth/login/github` | Auth Service | GitHub 로그인 시작 |
| `GET` | `/auth/oauth/github/callback` | Auth Service | OAuth callback |

## Protected API

| Method | Path Pattern | Upstream | 설명 |
|---|---|---|---|
| `GET` | `/auth/session` | Auth Service | 현재 세션 조회 |
| `GET` | `/users/me` | User Service | 현재 사용자 조회 |
| `*` | `/blocks/**` | Block Service | 차단 도메인 API |
| `*` | `/documents/**` | Document Service | 문서 도메인 API |
| `*` | `/permissions/**` | Permission Service | 권한 도메인 API |

## Admin API

| Method | Path Pattern | Upstream | 설명 |
|---|---|---|---|
| `*` | `/admin/users/**` | User Service | 관리자 사용자 API |
| `*` | `/admin/blocks/**` | Block Service | 관리자 차단 API |
| `*` | `/admin/permissions/**` | Permission Service | 관리자 권한 API |

## Internal API

내부 API는 외부 공개용 기능이 아닙니다.

예:

- `/auth/internal/**`
- `/permissions/internal/**`

즉, 이 경로들은 API 사용자 흐름 문서의 대상이 아니라 내부 계약 문서의 대상입니다.

세부 내용은 [Internal Contracts](/Users/jhons/Downloads/BE/Api-gateway-server/docs/Internal-Contracts.md)에 정리되어 있습니다.

## Downstream 으로 전달하는 주요 헤더

- `X-Original-Method`
- `X-Original-Path`
- `X-User-Id`
- `X-User-Role`
- `X-Session-Id`
- `X-Request-Id`
- `X-Correlation-Id`

Gateway는 외부 요청에 같은 이름의 헤더가 있어도 그대로 믿지 않습니다. 먼저 제거한 뒤 검증된 값으로 다시 넣습니다.
