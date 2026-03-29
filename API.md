## 종류
 | 경로(Path) | 메서드 | 역할(RouteType) | 업스트림 | 용도 |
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


## 상태코드
 | HTTP Status | Code | 설명 |
  | :---: | :--- | :--- |
  | 400 | INVALID_REQUEST | 요청 형식/파라미터가 잘못된 경우 |
  | 401 | UNAUTHORIZED | 인증 토큰이 없거나 유효하지 않은 경우 |
  | 403 | FORBIDDEN | 인증은 되었지만 접근 권한이 없거나 정책에 의해 차단된 경우 |
  | 404 | NOT_FOUND | 요청 경로에 해당하는 라우트를 찾지 못한 경우 |
  | 405 | METHOD_NOT_ALLOWED | 해당 경로에서 허용되지 않은 HTTP 메서드를 사용한 경우 |
  | 413 | PAYLOAD_TOO_LARGE | 요청 본문 크기가 게이트웨이 제한을 초과한 경우 |
  | 429 | TOO_MANY_REQUESTS | 단시간에 과도한 요청이 들어와 rate limit에 걸린 경우 |
  | 502 | UPSTREAM_FAILURE | 업스트림 서비스 호출 자체가 실패한 경우 |
  | 504 | UPSTREAM_TIMEOUT | 업스트림 서비스 응답 시간이 제한을 초과한 경우 |
  | 500 | INTERNAL_ERROR | 게이트웨이 내부 처리 중 예기치 못한 오류가 발생한 경우 |