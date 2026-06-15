# 테스트 컨벤션

## 테스트 유형

| 유형 | 대상 | 도구 |
|---|---|---|
| 단위 테스트 | Service, Facade의 비즈니스 로직 | Mockito + AssertJ |
| 통합 테스트 | DB 연동, 여러 레이어 통합, Repository 쿼리 | Testcontainers + PostgreSQL |

---

## 파일 네이밍

| 유형 | 파일명 패턴 | 예시 |
|---|---|---|
| 단위 테스트 | `{Class}UnitTest.java` 또는 `{Class}Test.java` | `BookmarkCommandServiceUnitTest.java` |
| 통합 테스트 | `{Class}IntegrationTest.java` | `BookmarkControllerIntegrationTest.java` |

패키지 구조는 `src/main/java`의 도메인 구조를 미러링한다.

```
src/test/java/gravit/code/
└── bookmark/
    ├── fixture/
    │   └── BookmarkFixture.java
    ├── BookmarkCommandServiceUnitTest.java
    └── BookmarkControllerIntegrationTest.java
```

---

## 단위 테스트

| 항목 | 규칙 |
|---|---|
| 클래스 어노테이션 | `@ExtendWith(MockitoExtension.class)` |
| 테스트 대상 | `@InjectMocks` |
| 의존성 | `@Mock` |
| 검증 라이브러리 | AssertJ (`assertThat`, `assertSoftly`, `assertThatThrownBy`) |

```java
@ExtendWith(MockitoExtension.class)
class BookmarkCommandServiceUnitTest {

    @InjectMocks
    private BookmarkCommandService bookmarkCommandService;

    @Mock
    private BookmarkRepository bookmarkRepository;

    @Nested
    @DisplayName("북마크를 추가할 때")
    class AddBookmark {

        @Test
        void 북마크_추가에_성공한다() {
            // given
            Long userId = 1L;
            Long problemId = 10L;
            given(bookmarkRepository.save(any())).willReturn(Bookmark.create(userId, problemId));

            // when & then
            assertThatCode(() -> bookmarkCommandService.addBookmark(userId, problemId))
                    .doesNotThrowAnyException();
        }
    }
}
```

---

## 통합 테스트

| 항목 | 규칙 |
|---|---|
| 클래스 어노테이션 | `@TCSpringBootTest` (Testcontainers + PostgreSQL) |
| 의존성 주입 | `@Autowired` |
| DB 초기화 | `@Sql(scripts = "classpath:sql/truncate_all.sql", executionPhase = BEFORE_TEST_METHOD)` |
| Controller 테스트 | `@AutoConfigureMockMvc` + `@WithMockLoginUser` 추가 |

```java
@TCSpringBootTest
@AutoConfigureMockMvc
@Sql(scripts = "classpath:sql/truncate_all.sql", executionPhase = Sql.ExecutionPhase.BEFORE_TEST_METHOD)
class BookmarkControllerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Autowired
    private ObjectMapper objectMapper;

    @Test
    @WithMockLoginUser
    void 북마크_추가에_성공한다() throws Exception {
        // given
        BookmarkCreateRequest request = new BookmarkCreateRequest(10L);

        // when & then
        mockMvc.perform(post("/api/v1/bookmarks")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(request)))
                .andExpect(status().isOk());
    }
}
```

---

## 테스트 메서드 작성

| 항목 | 규칙 | 예시 |
|---|---|---|
| 메서드명 | 한글 서술형 | `연속학습일수_업데이트에_성공한다()` |
| 그룹화 | `@Nested` + `@DisplayName` | `@DisplayName("북마크를 추가할 때")` |
| 구간 구분 | `// given` / `// when` / `// then` 주석 필수 | — |

---

## 예외 검증

`RestApiException`을 던지는 케이스는 **예외 타입과 errorCode를 모두 검증**한다.  
타입만 검증하면 다른 errorCode로 회귀해도 테스트가 통과해 회귀 감지가 불가능하다.

| 항목 | 규칙 |
|---|---|
| 예외 타입 검증 | `.isInstanceOf(RestApiException.class)` |
| errorCode 검증 | `.extracting(e -> ((RestApiException) e).getErrorCode()).isEqualTo({CODE})` |
| `CustomErrorCode` import | static import로만 사용 |

**올바른 예시**

```java
import static gravit.code.global.exception.domain.CustomErrorCode.CHAPTER_NOT_FOUND;

assertThatThrownBy(() -> chapterQueryService.getChapterSummary(chapterId))
        .isInstanceOf(RestApiException.class)
        .extracting(e -> ((RestApiException) e).getErrorCode())
        .isEqualTo(CHAPTER_NOT_FOUND);
```

**잘못된 예시** — 사용 금지

```java
// errorCode를 검증하지 않아 다른 에러코드로 회귀해도 통과됨
assertThatThrownBy(() -> chapterQueryService.getChapterSummary(chapterId))
        .isInstanceOf(RestApiException.class);
```

---

## Fixture

| 항목 | 규칙 |
|---|---|
| 위치 | `src/test/java/gravit/code/{domain}/fixture/` |
| 메서드명 | 한글 시나리오 형태 |
| 복잡한 Entity | `{Domain}FixtureBuilder` 클래스 사용 (기본값 제공 + 필드 오버라이드) |
| Entity id 설정 | `ReflectionTestUtils.setField(entity, "id", 1L)` |
| VO 타입 명시 | `setField(user, "level", level, UserLevel.class)` |

```java
public class BookmarkFixture {

    public static Bookmark 북마크_생성(Long userId, Long problemId) {
        Bookmark bookmark = Bookmark.create(userId, problemId);
        ReflectionTestUtils.setField(bookmark, "id", 1L);
        return bookmark;
    }
}
```
