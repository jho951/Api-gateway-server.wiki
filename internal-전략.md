### `internal`은 사용자 기능 API가 아니라 Gateway와 내부 서비스 사이의 통신 계약입니다.

## internal 이 필요한 이유

- 사용자 API와 내부 검증 API를 분리하기 위해
- 외부 클라이언트가 접근하면 안 되는 경로를 명확히 하기 위해
- Gateway와 내부 서비스 사이의 신뢰 경계를 문서화하기 위해

## 실제 internal 요청 예시

### 세션 검증

- `GET/POST /auth/internal/session/validate`

의미:

- Gateway가 보호 API 요청을 처리하기 전에 Auth Service에 세션 유효성을 확인하는 요청입니다.

참고 코드:

- [InternalServiceApi.java](/Users/jhons/Downloads/BE/Api-gateway-server/src/main/java/com/gateway/api/InternalServiceApi.java#L12)

### 관리자 권한 검증

- `POST /permissions/internal/admin/verify`

의미:

- Gateway가 관리자 API 요청을 처리할 때 Permission Service에 관리자 권한을 확인하는 요청입니다.

참고 코드:

- [InternalServiceApi.java](/Users/jhons/Downloads/BE/Api-gateway-server/src/main/java/com/gateway/api/InternalServiceApi.java#L18)

## internal 경로 분류

현재 코드에 정의된 내부 경로 패턴:

- `/auth/internal/**`
- `/internal/**`

참고 코드:

- [GatewayApiPaths.java](/Users/jhons/Downloads/BE/Api-gateway-server/src/main/java/com/gateway/api/GatewayApiPaths.java#L15)
- [GatewayApiPaths.java](/Users/jhons/Downloads/BE/Api-gateway-server/src/main/java/com/gateway/api/GatewayApiPaths.java#L27)

## 사용자 흐름과의 차이

- `public/protected/admin`: 외부 사용자가 Gateway에 호출하는 API 흐름
- `internal`: Gateway가 내부 서비스에 호출하거나, 내부 시스템끼리만 써야 하는 계약

즉 `internal`은 사용자 관점의 기능 구분이 아니라 시스템 보안 경계 구분입니다.

## 보호 원칙

- 외부 클라이언트에게 공개하지 않습니다.
- Gateway 정책과 네트워크 구조 양쪽에서 함께 보호해야 합니다.
- 내부 서비스는 Gateway가 재주입한 trusted header만 신뢰해야 합니다.

## 관련 문서

- [User API Flows](/Users/jhons/Downloads/BE/Api-gateway-server/docs/User-Flows.md)
- [Routing Policy](/Users/jhons/Downloads/BE/Api-gateway-server/docs/Routing-Policy.md)
- [Authentication Strategy](/Users/jhons/Downloads/BE/Api-gateway-server/docs/Authentication-Strategy.md)
- [Authorization Strategy](/Users/jhons/Downloads/BE/Api-gateway-server/docs/Authorization-Strategy.md)
