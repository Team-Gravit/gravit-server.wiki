# 기술 스택

## 개요

| 분류 | 기술 | 버전 |
|---|---|---|
| 언어 | Java | 21 |
| 프레임워크 | Spring Boot | 3.5.11 |
| 빌드 | Gradle | — |

---

## 언어 / 프레임워크

- **Java 21** — Record, Pattern Matching 등 최신 언어 기능 활용
- **Spring Boot 3.5.11** — Web, Security, Validation, Mail, Actuator 포함
- **Lombok** — 보일러플레이트 코드 제거 (`@Getter`, `@Builder`, `@RequiredArgsConstructor` 등)
- **Spring Retry** — 외부 API 호출 재시도 처리

---

## 데이터베이스

| 기술 | 버전 | 역할 |
|---|---|---|
| PostgreSQL | — | 메인 RDBMS |
| Spring Data JPA | — | ORM |
| Flyway | 11.7.2 | DB 스키마 마이그레이션 |
| Redis | — | 캐싱, 이메일 인증 코드 저장 |

빌드 시 Flyway 마이그레이션 파일 유효성 검사(`flywayCi`)가 자동 실행된다. 마이그레이션 파일에 오류가 있으면 빌드가 실패한다.

---

## 보안 / 인증

| 기술 | 버전 | 역할 |
|---|---|---|
| Spring Security | — | 인증·인가 필터 체인 |
| Spring OAuth2 Client | — | Google, Kakao, Naver 소셜 로그인 |
| JJWT | 0.12.3 | JWT 발급 및 검증 |

**인증 흐름**

```
소셜 로그인 (OAuth2)
      ↓
  JWT 발급
      ↓
클라이언트: Authorization: Bearer {token} 헤더 전송
      ↓
JwtAuthFilter → AuthTokenProvider → SecurityContextHolder
      ↓
Controller: @AuthenticationPrincipal LoginUser
```

---

## API 문서

- **springdoc-openapi 2.8.9** — Swagger UI 자동 생성 (`/swagger-ui.html`)
- Controller는 `{Domain}Docs` 인터페이스로 API 명세를 분리 작성한다

---

## 테스트

| 기술 | 버전 | 역할 |
|---|---|---|
| JUnit 5 | — | 테스트 프레임워크 |
| Mockito | — | 단위 테스트 Mock |
| AssertJ | 3.24.2 | 유연한 assertion |
| Testcontainers (PostgreSQL) | — | 통합 테스트용 실제 DB |
| H2 | — | 단위 테스트용 인메모리 DB |
| Spring Security Test | — | `@WithMockLoginUser` 등 인증 Mock |

테스트 분류 기준 및 전략은 [[Test-Strategy]] 페이지를 참고한다.

---

## 알림

| 기술 | 버전 | 역할 |
|---|---|---|
| Firebase Admin SDK (FCM) | 9.9.0 | 푸시 알림 |
| Spring Mail | — | 이메일 인증 |

---

## 모니터링

| 기술 | 역할 |
|---|---|
| Spring Actuator + Micrometer Prometheus | 메트릭 수집 및 노출 |
| Grafana | 메트릭 시각화 대시보드 |
| Loki | 로그 수집 |
| datasource-micrometer | DB 쿼리 메트릭 수집 |

모니터링 구성 파일은 `infra/` 디렉토리에 위치한다 (`config.alloy`, `loki-config.yml`, `prometheus.yml`).

---

## CI/CD

| 도구 | 역할 |
|---|---|
| GitHub Actions | CI (테스트, Flyway 검증) / CD (빌드 + 배포) |
| Docker | 컨테이너 이미지 빌드 |
| Docker Hub | 이미지 레지스트리 (`sukangpunch/gravit-server`) |

배포 흐름 및 롤백 방법은 [[Prod-배포-룰]] 페이지를 참고한다.

---

## 로컬 실행

```bash
# PostgreSQL, Redis를 Docker Compose로 먼저 실행
docker-compose -f docker-compose-local.yml up -d

# 빌드 (Flyway 검증 포함)
./gradlew build

# 테스트
./gradlew test

# 로컬 실행
./gradlew bootRun
```
