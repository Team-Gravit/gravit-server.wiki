# 테스트 전략

## 단위 테스트 vs 통합 테스트

| | 단위 테스트 | 통합 테스트 |
|---|---|---|
| 대상 | Service, Facade의 비즈니스 로직 | DB 연동, Repository 쿼리, 레이어 통합 |
| 조건 | 외부 의존성 없이 검증 가능 | 실제 DB나 외부 시스템 연동 필요 |
| 속도 | 빠름 | 느림 |
| 환경 | Mockito + H2 인메모리 | Testcontainers + PostgreSQL |
| 어노테이션 | `@ExtendWith(MockitoExtension.class)` | `@TCSpringBootTest` |

---

## 유형 판단 기준

```
1. 대상 클래스가 Repository를 직접 호출하고, 쿼리 결과가 핵심인가?
   → YES: 통합 테스트

2. 대상 클래스가 여러 Service를 조합하며 트랜잭션 경계가 중요한가?
   → YES: 통합 테스트

3. Mock으로 의존성을 대체해도 로직 검증이 충분한가?
   → YES: 단위 테스트

4. 확신이 없으면 단위 테스트를 먼저 작성한다
```

---

## 도구별 역할

### 단위 테스트 도구

| 도구 | 역할 |
|---|---|
| Mockito | 의존성을 Mock으로 대체 |
| AssertJ | `assertThat`, `assertSoftly`, `assertThatThrownBy` 등 유연한 검증 |
| H2 인메모리 DB | 간단한 쿼리 검증 시 사용 |

### 통합 테스트 도구

| 도구 | 역할 |
|---|---|
| Testcontainers + PostgreSQL | 실제 PostgreSQL 컨테이너를 띄워 프로덕션과 동일한 환경 제공 |
| `@TCSpringBootTest` | Testcontainers 통합 커스텀 어노테이션 |
| `@WithMockLoginUser` | 인증된 사용자 Mock |
| `@Sql(truncate_all.sql)` | 테스트 간 DB 상태 격리 |

---

## 핵심 원칙

**통합 테스트에서 Mock DB를 사용하지 않는다**

Mock DB는 프로덕션 환경과의 차이로 회귀를 놓칠 수 있다. Testcontainers로 실제 PostgreSQL을 띄워 검증한다.

**예외 검증 시 errorCode까지 확인한다**

타입만 검증하면 다른 errorCode로 회귀해도 테스트가 통과한다. `RestApiException`은 반드시 타입과 errorCode를 함께 검증한다.

```java
assertThatThrownBy(() -> chapterQueryService.getChapterSummary(chapterId))
        .isInstanceOf(RestApiException.class)
        .extracting(e -> ((RestApiException) e).getErrorCode())
        .isEqualTo(CHAPTER_NOT_FOUND);
```

**Fixture 메서드명은 한글 시나리오로 작성한다**

```java
LearningFixture.당일_학습_완료(userId)
BookmarkFixture.북마크_생성(userId, problemId)
```

---

## 테스트 컨벤션

테스트 코드 작성 방법 (파일명, 어노테이션 구성, 메서드명 규칙)은 [[Test-Convention]] 페이지를 참고한다.
