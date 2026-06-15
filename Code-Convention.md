# 코드 컨벤션

## 레이어 구조

```
Controller → Facade → Service → Repository
```

역방향 의존은 금지한다. Service가 Facade를, Repository가 Service를 참조해서는 안 된다.  
Facade는 여러 Service를 조합할 때만 생성한다. 단일 Service 호출이면 Controller에서 직접 주입한다.

---

## 공통 규칙

### 예외 처리

`throw new RestApiException(CustomErrorCode.XXX)` 패턴을 사용한다.

```java
throw new RestApiException(CustomErrorCode.CHAPTER_NOT_FOUND);
```

새 에러코드는 `CustomErrorCode` enum에 추가하되, 카테고리별 주석 그룹을 유지한다.

```java
// CHAPTER
CHAPTER_NOT_FOUND(HttpStatus.NOT_FOUND, "CHAPTER_001", "챕터를 찾을 수 없습니다"),
```

### 포맷팅

파라미터가 2개 이상이면 각 파라미터를 줄바꿈한다.

```java
public ReturnType methodName(
        String param1,
        String param2,
        String param3
) {
}
```

### 네이밍

| 대상 | 규칙 | 예시 |
|---|---|---|
| 패키지 | 도메인 단위 소문자 | `chapter`, `wrongAnsweredNote` |
| 클래스 | PascalCase | `ChapterQueryService`, `BookmarkFacade` |
| 메서드 | camelCase + CRUD 동사 | `findById`, `addBookmark`, `deleteBookmark` |
| API 경로 | kebab-case 복수형 | `/api/v1/chapters`, `/api/v1/bookmarks` |

---

## Controller

- `@RestController` + `@RequiredArgsConstructor`를 사용한다
- 기본 경로는 `@RequestMapping("/api/v1/{도메인복수형}")`으로 설정한다
- 반드시 `{Domain}Docs` 인터페이스를 implements 한다
- 비즈니스 로직을 넣지 않는다. Facade 또는 Service에 위임만 한다
- Facade가 있으면 Facade를, 없으면 Service를 직접 주입한다
- 인증된 사용자는 `@AuthenticationPrincipal LoginUser loginUser`로 주입받는다

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/api/v1/bookmarks")
public class BookmarkController implements BookmarkDocs {

    private final BookmarkFacade bookmarkFacade;

    @PostMapping
    public ResponseEntity<Void> addBookmark(
            @AuthenticationPrincipal LoginUser loginUser,
            @RequestBody @Valid BookmarkCreateRequest request
    ) {
        bookmarkFacade.addBookmark(loginUser.getId(), request);
        return ResponseEntity.ok().build();
    }
}
```

---

## Facade

- 커스텀 어노테이션 `@Facade` + `@RequiredArgsConstructor`를 사용한다 (`gravit.code.global.annotation.Facade`)
- 여러 Service를 조합하는 비즈니스 로직을 담당한다
- 단일 Service 호출만 필요한 경우 Facade를 생성하지 않는다

```java
@Facade
@RequiredArgsConstructor
public class BookmarkFacade {

    private final BookmarkCommandService bookmarkCommandService;
    private final ProblemQueryService problemQueryService;

    public void addBookmark(Long userId, BookmarkCreateRequest request) {
        problemQueryService.validateExists(request.problemId());
        bookmarkCommandService.addBookmark(userId, request.problemId());
    }
}
```

---

## Service

- `@Service` + `@RequiredArgsConstructor`를 사용한다
- 단일 도메인 로직만 담당한다. 다른 도메인 Service를 직접 호출하지 않는다
- Query/Command 분리 시 `{Domain}QueryService` / `{Domain}CommandService`로 네이밍한다
- 조회 메서드에는 `@Transactional(readOnly = true)`를, 변경 메서드에는 `@Transactional`을 붙인다

```java
@Service
@RequiredArgsConstructor
public class BookmarkQueryService {

    private final BookmarkRepository bookmarkRepository;

    @Transactional(readOnly = true)
    public List<BookmarkResponse> getBookmarks(Long userId) {
        return bookmarkRepository.findAllByUserId(userId);
    }
}

@Service
@RequiredArgsConstructor
public class BookmarkCommandService {

    private final BookmarkRepository bookmarkRepository;

    @Transactional
    public void addBookmark(Long userId, Long problemId) {
        Bookmark bookmark = Bookmark.create(userId, problemId);
        bookmarkRepository.save(bookmark);
    }
}
```

---

## Repository

- `{domain}/repository/` 패키지에 위치시킨다
- 복잡한 쿼리는 `repository/custom/` 또는 `repository/sql/`로 분리한다
- Projection은 `dto/response/`의 record로 직접 반환한다

```java
public interface BookmarkRepository extends JpaRepository<Bookmark, Long> {
    List<Bookmark> findAllByUserId(Long userId);
    Optional<Bookmark> findByUserIdAndProblemId(Long userId, Long problemId);
}
```

---

## Entity

- `@Entity` + `@Getter` + `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 사용한다
- Builder는 private 생성자에 `@Builder`를 선언한다
- 객체 생성은 `static create()` 팩토리 메서드를 통해서만 한다
- 공통 필드가 필요하면 `BaseEntity`를 상속한다 (`createdAt`, `updatedAt` 자동 관리)
- 검증 로직은 Entity 내부 private 메서드로 구현한다
- 예외는 `throw new RestApiException(CustomErrorCode.XXX)` 패턴을 사용한다

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class Bookmark extends BaseEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "user_id")
    private Long userId;

    @Column(name = "problem_id")
    private Long problemId;

    @Builder
    private Bookmark(Long userId, Long problemId) {
        this.userId = userId;
        this.problemId = problemId;
    }

    public static Bookmark create(Long userId, Long problemId) {
        return Bookmark.builder()
                .userId(userId)
                .problemId(problemId)
                .build();
    }
}
```

---

## DTO

- `record` 타입으로 선언한다
- Request에는 `@Schema` + validation 어노테이션을 포함한다
- Response에는 validation 어노테이션을 붙이지 않는다
- Response에는 `@Builder(access = AccessLevel.PRIVATE)` + `static of()` 팩토리 메서드를 사용한다
- `@Schema` 속성이 2개 이상이면 속성당 한 줄로 작성하고, record 필드 사이는 빈 줄로 구분한다

**Request**

```java
public record BookmarkCreateRequest(

        @Schema(description = "문제 ID", requiredMode = Schema.RequiredMode.REQUIRED)
        @NotNull
        Long problemId

) {}
```

**Response**

```java
@Builder(access = AccessLevel.PRIVATE)
public record BookmarkResponse(

        @Schema(
                description = "북마크 ID",
                requiredMode = Schema.RequiredMode.REQUIRED
        )
        Long id,

        @Schema(
                description = "문제 ID",
                requiredMode = Schema.RequiredMode.REQUIRED
        )
        Long problemId

) {
    public static BookmarkResponse of(Bookmark bookmark) {
        return BookmarkResponse.builder()
                .id(bookmark.getId())
                .problemId(bookmark.getProblemId())
                .build();
    }
}
```
