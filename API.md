

• | 경로(Path) | 메서드 | 역할(RouteType) | 업스트림 | 용도 |
  |---|---|---|---|---|
  | /v1/health | ALL (운영상 GET 권장) | GATEWAY_LOCAL | Gateway 직접 응답 | 헬스체크 |
  | /v1/ready | ALL (운영상 GET 권장) | GATEWAY_LOCAL | Gateway 직접 응답 | 레디니스 체크 |
  | /v1/auth/internal/** | ALL | PUBLIC | auth-service | auth 내부 연동 경로(현재 PUBLIC 매핑) |
  | /v1/auth/login | ALL | PUBLIC | auth-service | 로그인 |
  | /v1/auth/login/github | ALL | PUBLIC | auth-service | GitHub 로그인 진입 |
  | /v1/auth/oauth2/authorize/** | ALL | PUBLIC | auth-service | OAuth2 authorize |
  | /v1/auth/oauth/github/callback | ALL | PUBLIC | auth-service | OAuth callback |
  | /v1/auth/sso/start | ALL | PUBLIC | auth-service | SSO 시작 |
  | /v1/auth/exchange | ALL | PUBLIC | auth-service | 토큰/티켓 교환 |
  | /v1/auth/refresh | ALL | PUBLIC | auth-service | 토큰 갱신 |
  | /v1/auth/logout | ALL | PUBLIC | auth-service | 로그아웃 |
  | /v1/oauth2/** | ALL | PUBLIC | auth-service | OAuth2 관련 경로 |
  | /v1/login/oauth2/** | ALL | PUBLIC | auth-service | OAuth2 로그인 콜백 계열 |
  | /v1/.well-known/jwks.json | ALL | PUBLIC | auth-service | JWKS 공개 |
  | /v1/auth/me | ALL | PUBLIC | auth-service | 내 인증정보 조회 |
  | /v1/error | ALL | PUBLIC | auth-service | 에러 처리 경로 |
  | /v1/auth/session | ALL | PROTECTED | auth-service | 세션 조회(인증 필요) |
  | /v1/users/signup | ALL | PUBLIC | user-service | 회원가입 |
  | /v1/users/me | ALL | PUBLIC | user-service | 내 사용자정보 조회 |
  | /v1/internal/users/find-or-create-and-link-social | ALL | INTERNAL | user-service | 내부 사용자 연동 |
  | /v1/internal/users/** | ALL | INTERNAL | user-service | 내부 사용자 API |
  | /v1/internal/** | ALL | INTERNAL | auth-service | 내부 공용 API |
  | /v1/workspaces/** | ALL | PROTECTED | block-service | 워크스페이스 API |
  | /v1/documents/** | ALL | PROTECTED | block-service | 문서 API |
  | /v1/admin/** | ALL | PROTECTED | block-service | 관리자 API(현재 ADMIN 아님) |

  추가 메모:

  - 현재 기본 라우트에 ADMIN 타입으로 등록된 경로는 없습니다.
  - INTERNAL은 X-Internal-Request-Secret 검증이 필요합니다.