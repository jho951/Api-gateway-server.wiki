## 참조

- [ci.yml](https://github.com/jho951/Api-gateway-server/.github/workflows/ci.yml)
- [cd.yml](https://github.com/jho951/Api-gateway-server/.github/workflows/cd.yml)

## CI
- 코드 변경이 들어왔을 때 기본 빌드 상태를 확인하는 단계입니다.

### 실행 조건

- `main` 브랜치 push
- `develop` 브랜치 push
- `feature/**` 브랜치 push
- `fix/**` 브랜치 push
- `refactor/**` 브랜치 push
- `chore/**` 브랜치 push
- 모든 pull request

### 책임

1. 레포 checkout
2. JDK 17 설정
3. Gradle 실행 권한 부여
4. `compileJava` 수행
5. `installDist` 수행
6. Docker 이미지 빌드 확인

### 목적

- Java 코드가 컴파일되는지 확인
- 배포 산출물이 만들어지는지 확인
- Dockerfile 기준 이미지 빌드가 깨지지 않았는지 확인

## CD

- 빌드된 애플리케이션 이미지를 레지스트리에 publish 하는 단계입니다.

### 실행 조건

- `main` 브랜치 push
- `v*` 태그 push
- 수동 실행 (`workflow_dispatch`)

### 책임

1. 레포 checkout
2. Docker Buildx 설정
3. GHCR 로그인
4. Docker 이미지 메타데이터 생성
5. Docker 이미지 빌드 및 push

### publish 대상

- Registry: `ghcr.io`
- Image name: `${{ github.repository }}`

**예시**

```text
ghcr.io/<owner>/<repo>:latest
ghcr.io/<owner>/<repo>:main
ghcr.io/<owner>/<repo>:v1.0.0
ghcr.io/<owner>/<repo>:sha-...
```

## 적용 X
> 현재 CD는 다음 단계까지는 하지 않습니다.
>
>"이미지 publish" 자동화된 상태입니다.

- EC2, VM, 온프레미스 서버 SSH 배포
- Docker Compose 서버 재기동
- Kubernetes rollout
- ECS/EKS 배포

## 구성 근거
> 안전한 기본형으로 구성 (추후 배포 고려 시 수정)
>
> 배포 환경이 정해졌을 때 CD 뒤에 실제 배포 job만 추가

- CI는 코드/이미지 빌드 검증
- CD는 이미지 publish

## 배포 시 필요 요소
> 다음 중 하나가 필요합니다.

- SSH 접속 가능한 서버 정보
- Docker Compose 기반 운영 서버
- Kubernetes/ECS 같은 배포 플랫폼 정보
- 배포용 secret

예:

- `SSH_HOST`
- `SSH_USER`
- `SSH_PRIVATE_KEY`
- 운영 서버의 `.env`
- 운영용 이미지 태그 전략