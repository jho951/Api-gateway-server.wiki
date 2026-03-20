 ## SuccessCode 문서

  ### Source Of Truth

  최종 기준은 [SuccessCode.java](https://github.com/jho951/Api-gateway-server/blob/main/src/main/java/com/gateway/code/SuccessCode.java) 입니다.

  문서와 코드가 다르면 코드를 수정하기 전에 이 문서를 먼저 갱신합니다.

  ### 필드
>   success와 data는 [GlobalResponse](https://github.com/jho951/Api-gateway-server/blob/main/src/main/java/com/gateway/dto/GlobalResponse.java) 에서 관리합니다.

  - httpStatus: HTTP 상태 코드
  - code: 게이트웨이 성공 코드
  - message: 사용자/클라이언트가 해석할 수 있는 메시지
  - success: 성공 응답에서는 항상 true
  - data: 실제 응답 데이터

  ### 응답구조
```json
  {
    "httpStatus": 200,
    "success": true,
    "message": "조회 요청 성공",
    "code": 1000,
    "data": {
      "status": "UP"
    }
  }
```
### 코드체계
  - 1000번대는 gateway가 직접 책임지는 공통 성공 응답 코드 대역입니다.
  - 요청을 수신하고 정책을 적용한 뒤 적절한 downstream으로 전달하는 계층으로 공통적으로 사용하는 성공 의미를 기준으로 코드를 나눕니다.

  ### Fixed Success Codes

  | Enum | HTTP | Code | Message | Meaning |
  |---|---:|---:|---|---|
  | GET_SUCCESS | 200 | 1000 | 조회 요청 성공 | GET 요청 데이터 조회 성공 |
  | CREATE_SUCCESS | 201 | 1001 | 리소스 생성 성공 | POST 요청 데이터 생성 성공 |
  | UPDATE_SUCCESS | 200 | 1002 | 리소스 수정 성공 | PUT, PATCH 요청 데이터 수정 성공 |
  | DELETE_SUCCESS | 200 | 1003 | 리소스 삭제 성공 | DELETE 요청 데이터 삭제 성공 |
  | PROCESS_ACCEPTED | 202 | 1004 | 요청 접수 성공 | 비동기 요청 접수 성공 |

  ### Mapping Rules

  - GET_SUCCESS: 조회성 요청이 정상 처리되고 결과를 반환할 때 사용합니다.
  - CREATE_SUCCESS: 새 리소스를 생성했고 생성 결과를 반환할 때 사용합니다.
  - UPDATE_SUCCESS: 기존 리소스를 수정했고 수정 결과 또는 완료 상태를 반환할 때 사용합니다.
  - DELETE_SUCCESS: 리소스를 삭제했고 삭제 완료를 반환할 때 사용합니다.
  - PROCESS_ACCEPTED: 작업을 즉시 끝내지 않고 비동기 처리 큐나 백그라운드 작업으로 접수만 했을 때 사용합니다.
