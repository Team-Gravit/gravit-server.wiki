# @TransactionalEventListener

| | |
|---|---|
| **검증 환경** | Spring Boot 3.5.11 (spring-tx **6.2.16**), Hibernate **6.6.42**, PostgreSQL(Testcontainers) |
| **근거 코드** | `src/test/java/gravit/code/experiment/txevent/` |
| **관련** | 이슈 #432, PR #433 |

<br>

`@TransactionalEventListener`를 사용할 때, 결정해야 하는 축은 총 세가지다.

- **phase** — `BEFORE_COMMIT` / `AFTER_COMMIT`
- **스레드** — 동기 / 비동기
- **propagation** — `REQUIRED` / `REQUIRES_NEW`

본 문서는 위 조합을 토대로 테스트를 설계하여, 데이터의 잔존과 스레드/트랜잭션의 경계, 그리고 예외 전파까지 네 가지를 관측하였다.

<br>

---

## 1. 언제 어떤 조합을 채택할 것인가?

| 원하는 것 | 조합 |
|---|---|
| 리스너가 실패하면 **원본도 되돌려야** 한다 | ① `BEFORE_COMMIT` + 동기 + `REQUIRED` |
| 원본은 무조건 지키고, 리스너는 **부가 작업**으로 처리한다 | ② `AFTER_COMMIT` + 동기 + `REQUIRES_NEW` |
| ②인데 **응답이 늦어지면 안 된다** (외부 API, 푸시 등) | ③ `AFTER_COMMIT` + 비동기 + `REQUIRES_NEW` |

<br>

**세 줄 요약**

1. **원자성이 필요하면 ①뿐이다.** 리스너 실패로 원본을 되돌릴 수 있는 조합은 ① 하나다.
2. **②와 ③의 차이는 "예외가 응답에 반영되는가"가 아니다.** 둘 다 반영되지 않는다(6.1). 실질적 차이는 **요청 스레드 점유(응답 지연)와 리스너 간 실행 순서 보장**이다.
3. **④, ⑤는 쓰지 마라.** ④는 예외 없이 데이터를 잃고, ⑤는 `BEFORE_COMMIT`을 쓴 의미가 사라진다.

<br>

---

## 2. 조합별 관측 결과

원본 트랜잭션이 ROW를 하나 저장하고 이벤트를 발행한다. 리스너 측에서 또 다른 ROW를 하나 저장한다.

이 두 행이 어떻게 되는지를 중점적으로 관측하였다.

<br>

| # | phase | 스레드 | propagation | 트랜잭션, 스레드 경계 | 정상 | 리스너 예외 시 |
|---|---|---|---|---|---|---|
| ① | BEFORE_COMMIT | 동기 | REQUIRED | 원본 트랜잭션에 **참여** (같은 EntityManager, 같은 스레드) | 둘 다 커밋 | **원본까지 롤백**, 예외가 요청 스레드로 전파 |
| ② | AFTER_COMMIT | 동기 | REQUIRES_NEW | **새 트랜잭션**, 같은 스레드 | 둘 다 커밋 | 원본 유지 / 리스너만 롤백 / **예외 삼켜짐** |
| ③ | AFTER_COMMIT | 비동기 | REQUIRES_NEW | **새 트랜잭션**, 비동기 풀 스레드 | 둘 다 커밋 | 원본 유지 / 리스너만 롤백 / 예외 삼켜짐 |
| ④ | AFTER_COMMIT | 동기 | REQUIRED | **이미 커밋이 끝난 원본 트랜잭션에 참여** | ⚠️ **예외 없이 쓰기 유실** | (구분 불가) |
| ⑤ | BEFORE_COMMIT | 비동기 | REQUIRES_NEW | **새 트랜잭션**, 비동기 풀 스레드 | 원본과 리스너가 각자 커밋 | 원본 롤백 **못 시킴** |

<br>

### 리스너가 원본이 저장한 행을 조회할 수 있는가

| 조합 | 보이는가 | 왜 |
|---|---|---|
| ② AFTER_COMMIT + 동기 | ✅ **true** | 원본이 이미 커밋됐다 |
| ③ AFTER_COMMIT + 비동기 | ✅ **true** | 스레드가 달라도 원본은 이미 커밋됐다 |
| ⑤ BEFORE_COMMIT + 비동기 | ❌ **false** | 커밋 전이지만 **별도 커넥션**이라 READ_COMMITTED에서 안 보인다 |

<br>

②③이 모두 `true`라는 점이 중요하다. **스레드가 갈라져서** 못 보는 게 아니라 **phase 때문에** 못 보는 것임을 ③이 분리해 준다. 같은 `REQUIRES_NEW`인데 phase가 가시성을 가른다.

<br>

---

## 3. AFTER_COMMIT 리스너의 `@Transactional` 제약

**이 문서에서 가장 중요한 부분이다.**

<br>

### 3.1 Spring이 강제하는 제약

Spring 6.1부터 `RestrictedTransactionalEventListenerFactory`가 **AFTER_COMMIT(및 AFTER_ROLLBACK, AFTER_COMPLETION) 리스너 메서드에는 `REQUIRES_NEW`와 `NOT_SUPPORTED` 외의 `@Transactional`을 허용하지 않는다.** 

`REQUIRED`를 붙이면 애플리케이션이 아예 뜨지 않으며, 아래 예외가 발생한다.

```
IllegalStateException: @TransactionalEventListener method must not be annotated with
@Transactional unless when declared as REQUIRES_NEW or NOT_SUPPORTED
  at RestrictedTransactionalEventListenerFactory.createApplicationListener
```

<br>

여기서 알아낸 사실은 두개이다.

- **BEFORE_COMMIT은 이 검증 대상에서 제외된다.** 그래서 조합 ①이 정상 기동한다.
- 뒤집어 말하면, **AFTER_COMMIT에서 ②③은 Spring이 강제하는 유일한 선택지**다.

<br>

```java
if (adapter.getTransactionPhase() != TransactionPhase.BEFORE_COMMIT) { // ← BEFORE_COMMIT 제외
    Transactional txAnn = AnnotatedElementUtils.findMergedAnnotation(method, Transactional.class);
    
    if (txAnn == null) {
        txAnn = AnnotatedElementUtils.findMergedAnnotation(type, Transactional.class);
    }
    
    if (txAnn != null) {
        Propagation propagation = txAnn.propagation();
        
        if (propagation != Propagation.REQUIRES_NEW && propagation != Propagation.NOT_SUPPORTED) {
            throw new IllegalStateException("@TransactionalEventListener method must not be annotated with " + 
                    "@Transactional unless when declared as REQUIRES_NEW or NOT_SUPPORTED: " + method);
        }
    }
}
```

<br>

### 3.2 그런데 이 검증은 우회된다

**검증은 리스너 메서드와 클래스에 붙은 어노테이션만 본다. 리스너가 무엇을 호출하는지는 보지 않는다.**

```java
@TransactionalEventListener(phase = AFTER_COMMIT)   // @Transactional 없음 → 검증 통과
public void handle(SomeEvent event) {
    someCommandService.doSomething();               // 이 안에 @Transactional(REQUIRED) → 조합 ④ 성립
}
```

<br>

이 경우 `REQUIRED`는 새 트랜잭션을 열지 않고 **이미 커밋이 끝난 원본 트랜잭션에 참여한다.** 그 트랜잭션은 다시 커밋되지 않으므로 **리스너의 쓰기는 예외 하나 없이 사라진다.**

**`SimpleJpaRepository`의 메서드에도 `@Transactional`이 붙어 있다.** 즉 리스너에서 **리포지토리를 직접 호출하기만 해도** 똑같은 일이 벌어진다. 서비스를 거치지 않아도 마찬가지다.

<br>

### 3.3 우리 코드가 정확히 이 형태다

`LearningEventListener` → `LearningCommandService`. 리스너에는 `@Transactional`이 없고, 호출하는 서비스에 `REQUIRED`가 있다.

지금은 전부 **BEFORE_COMMIT**이라 안전하지만, **phase만 AFTER_COMMIT으로 바꾸면 컴파일도 기동도 정상인 채로 쓰기가 유실**된다.

<br>

---

## 4. ④의 유실은 왜 일어나는가

### 4.1 롤백이 아니라 "INSERT가 발행조차 되지 않는다"

처음엔 "INSERT는 DB에 도달했다가 커넥션 반납 시 롤백된다"고 예상했다. **틀렸다.**

리스너가 자기 트랜잭션 안에서 방금 저장한 행을 다시 조회하게 해봤더니(`listenerWriteVisibleInSameTx`) **`false`** 였다. 자기 커넥션에서조차 보이지 않는다 — INSERT가 DB에 **도달한 적이 없다.**

<br>

근본 원인은 **AFTER_COMMIT 콜백 구간에서 Spring과 Hibernate가 트랜잭션 상태를 다르게 판단하는 것**이다.

| | 판단 |
|---|---|
| Spring `TransactionSynchronizationManager.isActualTransactionActive()` | **true** ← 그래서 `REQUIRED`가 "기존 트랜잭션 있네" 하고 참여한다 |
| Hibernate `SharedSessionContractImplementor.isTransactionInProgress()` | **false** ← 원본 `EntityTransaction`은 이미 커밋됐다 |

<br>

Hibernate가 "트랜잭션 없음"으로 보면 두 가지가 연달아 일어난다.

1. **identity insert가 지연된다.** 
   
   `AbstractSaveEventListener`가 `EventSource.isTransactionInProgress()`를 확인하고, 거짓이면 INSERT를 즉시 발행하지 않고 `DelayedPostInsertIdentifier`로 `ActionQueue`에 넣어둔다. (JPA에서 `persist()`는 트랜잭션 밖 호출이 합법이라 예외도 나지 않는다.)

2. **auto-flush가 건너뛰어진다.** 

   `SessionImpl.autoFlushIfRequired`의 첫 줄이 `if (!isTransactionInProgress()) return false;` 다. 뒤따르는 조회가 flush를 유발하지 못한다.

그리고 기존(non-new) 트랜잭션이라 **두 번째 커밋도 flush도 없다.** `EntityManager`가 닫히면서 `ActionQueue`에 담긴 INSERT째로 사라진다.

<br>

> 커넥션이 살아 있어 쓰기가 실행됐다가 롤백되는 게 아니다. **쓰기 명령이 메모리 큐에서 나가지도 못하고 폐기된다.** 롤백 로그조차 남지 않는다.

<br>

### 4.2 이 구간이 생기는 이유

`AbstractPlatformTransactionManager.triggerAfterCompletion`이 `invokeAfterCompletion`을 부르기 **직전에** `clearSynchronization()`을 호출하는데, 정작 리소스 언바인드(`cleanupAfterCompletion`)는 콜백이 **끝난 뒤에** 실행된다. 그래서 리스너 진입 시점의 스레드 상태가 이렇게 어중간하다.

| 지표 | 값 |
|---|---|
| `isSynchronizationActive()` | **false** (동기화는 이미 해제) |
| `isActualTransactionActive()` | **true** (트랜잭션은 살아있다고 보고) |
| `getCurrentTransactionName()` | 원본 그대로 (`clearSynchronization`은 이름을 지우지 않는다) |
| `EntityManagerHolder` | **여전히 바인딩됨** |
| Hibernate `isTransactionInProgress()` | **false** |

`REQUIRED`는 바로 이 구간에서 "기존 트랜잭션이 있다"고 판단해 참여한다.

<br>

---

## 5. ⑤가 무의미한 이유

`BEFORE_COMMIT`을 고르는 이유는 둘 중 하나다. `@Async`를 붙이는 순간 **둘 다 사라진다.**

<br>

| `BEFORE_COMMIT`의 장점 | `@Async`가 하는 일 |
|---|---|
| 커밋 전이라 **원본의 미커밋 데이터를 볼 수 있다** | 별도 스레드 = 별도 커넥션 → **못 본다** (`originVisibleToListener == false`) |
| 실패하면 **원본을 롤백시킬 수 있다** | 예외가 원본 스레드에 닿지 못한다 → **원본은 그대로 커밋된다** |

<br>

남는 건 "커밋 직전에 다른 스레드에서 뭔가 돈다"는 사실뿐인데, 그건 ③(`AFTER_COMMIT` + 비동기)을 쓰면 되고 그 편이 원본 가시성까지 얻는다. **⑤를 선택할 이유가 없다.**

<br>

---

## 6. 그 밖에 새로 알아낸 것

### 6.1 AFTER_COMMIT 리스너의 예외는 요청 스레드로 전파되지 않는다

흔한 오해다(우리 이슈 본문도 이렇게 적었다가 정정했다). **동기 AFTER_COMMIT이면 예외가 응답에 반영될 것 같지만, 반영되지 않는다.** 삼켜지고 ERROR 로그만 남는다.

```
ERROR o.s.t.s.TransactionSynchronizationUtils : TransactionSynchronization.afterCompletion threw exception
java.lang.IllegalStateException: listener failed
```

<br>

이유는 두 단계다.

1. `TransactionalApplicationListenerSynchronization`이 구현하는 건 `beforeCommit(boolean)`과 `afterCompletion(int)` **둘뿐**이다. **`afterCommit()`은 구현하지 않는다.**
   → `@TransactionalEventListener(AFTER_COMMIT)`은 `afterCommit()`이 아니라 **`afterCompletion(STATUS_COMMITTED)` 경로**로 실행된다.
2. `TransactionSynchronizationUtils.invokeAfterCommit`에는 catch 블록이 **없다** (예외가 전파된다).
   `TransactionSynchronizationUtils.invokeAfterCompletion`에는 `catch (Throwable)`이 있어 **로깅 후 삼킨다.**

즉 `afterCommit()`에 직접 등록한 `TransactionSynchronization`이라면 전파되지만, `@TransactionalEventListener(AFTER_COMMIT)`은 그 경로를 타지 않는다.

<br>

**따라야 할 결론**

- **후속 작업의 성패를 사용자 응답에 반영하는 것은 AFTER_COMMIT으로 불가능하다.** `BEFORE_COMMIT`을 쓰거나, 리스너가 아니라 원본 트랜잭션 이후의 명시적 호출로 처리해야 한다.
- ②와 ③의 실질적 차이는 예외 전파가 아니라 **요청 스레드 점유(응답 지연)와 리스너 간 실행 순서 보장**이다.
- **`NotificationEventListener`(②형)의 실패는 요청에 드러나지 않고 ERROR 로그로만 남는다.** 알림 유실을 인지하려면 **로그 알람이나 재처리 경로가 필요하다.**

<br>

### 6.2 `@Async` 어드바이저가 `@Transactional`보다 바깥이다

`AsyncAnnotationBeanPostProcessor`가 `setBeforeExistingAdvisors(true)`로 등록되므로 `@Async`가 **바깥**에 걸린다. 따라서 ③⑤에서 **트랜잭션은 요청 스레드가 아니라 비동기 풀 스레드에서 열린다.** (순서가 반대였다면 요청 스레드에서 연 트랜잭션을 다른 스레드로 넘기는 문제가 생겼을 것이다.)

②와 ③은 둘 다 예외가 요청 스레드에 닿지 않지만 **이유가 다르다.** ②는 `invokeAfterCompletion`이 삼키고, ③은 그 전에 이미 스레드가 갈라져 `AsyncUncaughtExceptionHandler`가 처리한다.

<br>

---

## 7. 레포지토리의 현황

| 리스너 | 조합 | 형태 |
|---|---|---|
| `LearningEventListener` | ① | 리스너에 `@Transactional` 없음 → `REQUIRED` 서비스 호출 |
| `UserLeagueEventListener` | ① | 〃 |
| `MissionEventListener` | ① | 〃 |
| `NotificationEventListener` | ② | `AFTER_COMMIT` + `REQUIRES_NEW` (3개 메서드) |
| `SocialFeedEventListener` | ③ | `@Async("socialFeedAsync")` + `AFTER_COMMIT` + `REQUIRES_NEW` |
| `DailyLearningRecordListener` | ③ | 클래스 레벨 `@Async` + `AFTER_COMMIT` + `REQUIRES_NEW` |

<br>

**④, ⑤를 쓰는 리스너는 없다.** 전부 권장 조합 안에 있다.

다만 한 가지는 기억해야 한다.

> ②형(`NotificationEventListener`)의 실패는 **응답에 드러나지 않는다.** 로그 알람이나 재처리가 없으면 알림 유실을 아무도 모른다.

<br>

---

## 8. 재현

```bash
./gradlew experimentTest        # Docker 필요 (Testcontainers)
```

<br>

CI에서는 `experiment` 태그로 제외되어 실행되지 않는다(`build.gradle`). 테스트 코드는 `src/test/java/gravit/code/experiment/txevent/`에 있고, `@AfterEach`가 수집한 `[TRACE]`, `[FLAG]`, `[ERROR]`를 표준출력으로 찍는다.

> **주의**: 실험 테스트 메서드에 `@Transactional`을 붙이면 안 된다. 롤백되어 AFTER_COMMIT이 발화하지 않고, 검증 조회도 같은 트랜잭션 안에서 이뤄져 "실제로 커밋됐는가"를 판별할 수 없다.
