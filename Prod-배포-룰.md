# 버전 관리 및 롤백 가이드

## 개요

Gravit Server는 **GitHub Release 태그**를 버전의 단일 진실 공급원(source of truth)으로 삼는다.  
Release를 Publish하면 CD가 자동 실행되어 태그명 그대로 Docker 이미지를 빌드하고 Docker Hub에 영구 보존한다.  
문제가 생기면 이 이미지를 그대로 꺼내 서버에 재배포하는 것이 롤백의 전부다.

```
[릴리즈] GitHub Release 태그 (v1.2.0)
             │
             ▼ cd-prod.yml 자동 트리거
[빌드]   JAR → Docker Image
             │
             ▼ Push
[보존]   Docker Hub
         ├── sukangpunch/gravit-server:v1.2.0  ← 영구 보존
         └── sukangpunch/gravit-server:latest  ← 최신 릴리즈로 갱신
             │
             ▼ 서버 배포
[운영]   프로덕션 서버 (gravit-server-prod 컨테이너)
```

---

## 버전 형식

```
v{MAJOR}.{MINOR}.{PATCH}
```

| 구분 | 의미 | 변경 예시 |
|---|---|---|
| MAJOR | 하위 호환이 깨지는 대규모 변경 | API 구조 전면 개편 |
| MINOR | 하위 호환 유지하며 기능 추가 | 새 엔드포인트 추가 |
| PATCH | 버그 수정, 핫픽스 | NPE 수정, 설정 오류 수정 |

> 롤백 워크플로우는 이 형식(`v{숫자}.{숫자}.{숫자}`)만 허용한다.  
> `V1.1.0`, `1.1.0`, `v1.1` 등은 유효성 검사에서 즉시 거부되어 서버에 아무런 영향을 주지 않는다.

---

## 배포 흐름 (cd-prod.yml)

### 트리거 조건

GitHub에서 **Release를 Publish**할 때 자동 실행된다. Draft 상태에서는 실행되지 않는다.

**Release 생성 방법:**
```
① 저장소 메인 페이지 → 우측 사이드바 [Releases] → [Draft a new release]
② [Choose a tag] → 새 태그 입력 (예: v1.2.0) → [Create new tag: v1.2.0 on publish]
③ Target branch: main 확인
④ Release title 입력 (예: v1.2.0 - 로그인 버그 수정)
⑤ [Generate release notes] 버튼 클릭 → 릴리즈 노트 자동 생성 (아래 참고)
⑥ 내용 검토 후 필요 시 수정
⑦ [Publish release] 클릭 → cd-prod.yml 자동 실행
```

### Generate Release Notes 활용

릴리즈 노트 입력란 우측의 **[Generate release notes]** 버튼을 누르면, 이전 Release 이후 main에 머지된 PR 목록을 GitHub이 자동으로 정리해 준다.

**자동 생성되는 내용:**
```markdown
## What's Changed
* feat: 북마크 기능 구현 by @sukangpunch in #42
* fix: 로그인 토큰 만료 버그 수정 by @sukangpunch in #45
* refactor: UserService 레이어 분리 by @sukangpunch in #48

**Full Changelog**: https://github.com/gravit/Gravit-Server/compare/v1.1.0...v1.2.0
```

**활용 팁:**
- 이전 Release 태그가 존재해야 비교 기준이 생긴다. 첫 Release라면 전체 커밋이 포함된다.
- PR 단위로 머지했을 때 가장 깔끔하게 정리된다. 직접 커밋은 커밋 메시지 단위로 나열된다.
- 자동 생성 후 **직접 수정해도 무방**하다. 배포에 영향을 주는 항목(Breaking Change, DB 마이그레이션 포함 여부 등)을 직접 추가하면 롤백 판단 시 유용하다.

**Breaking Change나 마이그레이션이 있는 경우 추가 예시:**
```markdown
## What's Changed
* feat: 북마크 기능 구현 by @sukangpunch in #42
* fix: 로그인 토큰 만료 버그 수정 by @sukangpunch in #45

## ⚠️ Breaking Changes
- `/api/v1/user` → `/api/v2/user` 로 경로 변경

## DB 마이그레이션 포함
- V5__add_bookmark_table.sql (롤백 시 별도 DB 복구 필요)

**Full Changelog**: https://github.com/gravit/Gravit-Server/compare/v1.1.0...v1.2.0
```

> 릴리즈 노트는 배포 내용의 기록인 동시에, **롤백이 필요할 때 해당 버전에 무엇이 포함되어 있었는지 빠르게 파악하는 근거**가 된다.

### 단계별 실행 내용

**[Job 1] build — 빌드 후 Docker Hub 푸시**

```
Step 1. 소스 체크아웃 (서브모듈 포함)
Step 2. application-prod.yml에 GitHub Secrets 주입
        (DB URL/PW, JWT Secret, OAuth 키, 메일 비밀번호 등)
Step 3. ./gradlew clean build -x test (테스트 제외, prod 프로파일)
Step 4. Docker 이미지 빌드
        docker build -t sukangpunch/gravit-server:v1.2.0 \
                     -t sukangpunch/gravit-server:latest .
Step 5. Docker Hub Push
        docker push sukangpunch/gravit-server:v1.2.0   ← 버전 태그
        docker push sukangpunch/gravit-server:latest   ← latest 덮어쓰기
```

**[Job 2] deploy — 서버에 배포** (build 완료 후 실행)

```
Step 6. docker-compose-prod.yml 파일을 서버로 전송 (SCP)
        → /home/serverking/gravit/prod/docker-compose-prod.yml

Step 7. SSH로 서버 접속 후 실행:

        cd /home/serverking/gravit/prod

        # .env 파일 생성 (docker-compose가 IMAGE_TAG 변수를 여기서 읽음)
        echo "DOCKER_HUB_USERNAME=sukangpunch" > .env
        echo "IMAGE_TAG=v1.2.0" >> .env

        # Docker Hub에서 v1.2.0 이미지 pull
        docker-compose -f docker-compose-prod.yml pull

        # 기존 컨테이너 중지 및 제거
        docker-compose -f docker-compose-prod.yml down

        # v1.2.0으로 새 컨테이너 시작
        docker-compose -f docker-compose-prod.yml up -d --force-recreate

        # 서버 로컬 이미지 정리
        # (v1.2.0, latest 제외한 나머지 버전 이미지 삭제)
        docker images ... | grep -v ":latest" | grep -v ":v1.2.0" | xargs docker rmi
```

### 배포 후 서버 상태

```
서버 로컬 Docker 이미지:
├── sukangpunch/gravit-server:v1.2.0  ← 현재 실행 중
└── sukangpunch/gravit-server:latest  ← v1.2.0과 동일 내용 (로컬에 존재하면 보존)

실행 중인 컨테이너:
└── gravit-server-prod  (이미지: sukangpunch/gravit-server:v1.2.0)

Docker Hub:
├── sukangpunch/gravit-server:latest  ← v1.2.0 내용으로 갱신됨
├── sukangpunch/gravit-server:v1.2.0  ← 방금 Push됨
├── sukangpunch/gravit-server:v1.1.0  ← 이전 버전 (보존)
└── sukangpunch/gravit-server:v1.0.0  ← 이전 버전 (보존)
```

---

## 롤백 흐름 (rollback-prod.yml)

### 트리거 조건

GitHub Actions에서 **수동으로 직접 실행**한다 (`workflow_dispatch`).  
자동 트리거 조건이 없으므로, 사람이 명시적으로 버전을 지정해 실행해야 한다.

### GitHub에서 롤백 실행하는 방법 (단계별)

```
① 저장소 상단 탭 [Actions] 클릭

② 좌측 워크플로우 목록에서 [프로덕션 서버 롤백] 클릭

③ 우측 상단 [Run workflow] 버튼 클릭
   → 드롭다운 패널이 열림

④ [Use workflow from] : Branch: main 확인 (기본값)

⑤ 입력 필드 [롤백할 버전 (예: v1.1.0)] 에 버전 입력
   예) v1.1.0

⑥ 초록색 [Run workflow] 버튼 클릭

⑦ 페이지를 새로고침하면 워크플로우 실행 목록에 새 항목 등장
   → 클릭하면 단계별 로그 실시간 확인 가능
```

### 롤백 단계별 실행 내용

**[Step 1] 버전 형식 유효성 검사** — 서버 미접촉

```bash
# 정규식 검사: v 로 시작하고 숫자.숫자.숫자 형식인지 확인
if ! [[ "v1.1.0" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
  echo "오류: 유효하지 않은 버전 형식입니다"
  exit 1
fi
```

| 입력 | 결과 |
|---|---|
| `v1.1.0` | 통과 |
| `1.1.0` | 실패 (v 없음) |
| `v1.1` | 실패 (숫자 2개) |
| `v1.1.0-hotfix` | 실패 (suffix 불가) |

**[Step 2] Docker Hub 이미지 존재 확인** — 서버 미접촉

```bash
# Docker Hub API로 해당 태그가 실제로 존재하는지 HTTP 상태코드로 확인
STATUS=$(curl -s -o /dev/null -w "%{http_code}" \
  -u "sukangpunch:***" \
  "https://hub.docker.com/v2/repositories/sukangpunch/gravit-server/tags/v1.1.0/")

if [ "$STATUS" != "200" ]; then
  echo "오류: Docker Hub에 v1.1.0 태그가 존재하지 않습니다."
  exit 1
fi
```

> Step 1~2가 모두 통과해야만 서버에 SSH 접속이 시작된다.  
> 어느 한 단계라도 실패하면 서버는 현재 상태 그대로 유지된다.

**[Step 3] docker-compose-prod.yml 전송** — SCP로 파일 전송

```
로컬(Actions Runner) → 서버(/home/serverking/gravit/prod/docker-compose-prod.yml)
```

**[Step 4] 서버에서 롤백 배포** — SSH 접속 후 실행

```bash
cd /home/serverking/gravit/prod

# Docker Hub 로그인 (pull 권한 확보)
echo "$DOCKER_HUB_PASSWORD" | docker login -u "$DOCKER_HUB_USERNAME" --password-stdin

# .env 파일 덮어쓰기 (핵심: IMAGE_TAG를 롤백 버전으로 설정)
echo "DOCKER_HUB_USERNAME=sukangpunch" > .env
echo "IMAGE_TAG=v1.1.0" >> .env

# Docker Hub에서 v1.1.0 이미지 pull (실패 시 즉시 중단)
docker-compose -f docker-compose-prod.yml pull \
  || { echo "이미지 pull 실패. 롤백 중단."; exit 1; }

# 현재 실행 중인 컨테이너 중지 및 제거
docker-compose -f docker-compose-prod.yml down

# v1.1.0으로 새 컨테이너 시작
docker-compose -f docker-compose-prod.yml up -d --force-recreate

# 서버 로컬 이미지 정리 (v1.1.0·latest 제외 삭제)
docker images "sukangpunch/gravit-server" \
  --format "{{.Repository}}:{{.Tag}}" | \
  grep -v ":latest" | \
  grep -v ":v1.1.0" | \
  xargs docker rmi 2>/dev/null || true
```

> **pull 실패 시 즉시 중단** 로직이 있어, 이미지를 가져오지 못한 상태에서 `down`이 실행되는 사고를 방지한다.  
> pull이 성공한 경우에만 down → up 순서로 진행된다.

---

## 롤백 전후 상태 비교

아래는 `v1.2.0` 운영 중 `v1.1.0`으로 롤백했을 때 각 레이어의 상태 변화다.

### 서버 실행 컨테이너

| | 롤백 전 | 롤백 후 |
|---|---|---|
| 컨테이너 이름 | `gravit-server-prod` | `gravit-server-prod` |
| 사용 이미지 | `gravit-server:v1.2.0` | `gravit-server:v1.1.0` |
| 포트 | 8520:8080 | 8520:8080 |

### 서버 로컬 Docker 이미지

| 이미지 태그 | 롤백 전 | 롤백 후 |
|---|---|---|
| `gravit-server:v1.2.0` | 존재 (실행 중) | **삭제됨** |
| `gravit-server:v1.1.0` | 없음 | 존재 (실행 중) |
| `gravit-server:latest` | 존재하면 보존 | 존재하면 보존 |

### Docker Hub 이미지 (변화 없음)

| 이미지 태그 | 롤백 전 | 롤백 후 |
|---|---|---|
| `gravit-server:latest` | v1.2.0 내용 | **v1.2.0 내용 (변경 없음)** |
| `gravit-server:v1.2.0` | 존재 | 존재 (삭제되지 않음) |
| `gravit-server:v1.1.0` | 존재 | 존재 |

> **중요:** 롤백은 Docker Hub의 `latest` 태그를 갱신하지 않는다.  
> 롤백 후 Docker Hub `latest`는 여전히 `v1.2.0`이지만, 서버에서 실제로 실행 중인 버전은 `v1.1.0`이다.  
> 이 불일치는 정상 동작이며, 다음 정식 Release(v1.3.0 등)가 배포되면 `latest`가 자동으로 정렬된다.

### .env 파일 (서버 내부)

| | 롤백 전 | 롤백 후 |
|---|---|---|
| `IMAGE_TAG` | `v1.2.0` | `v1.1.0` |

---

## 롤백 이후 시나리오

### 롤백 후 현재 버전(v1.2.0)을 다시 올리고 싶을 때

롤백은 서버와 서버 로컬 이미지에만 영향을 주고, **Docker Hub의 v1.2.0 이미지는 삭제되지 않는다.**  
따라서 다시 v1.2.0으로 돌아가려면 롤백 워크플로우에 v1.2.0을 입력하면 된다.

```
Actions → 프로덕션 서버 롤백 → Run workflow → version: v1.2.0
```

혹은 수정된 코드로 새 Release(v1.2.1, v1.3.0 등)를 만들어 정식 배포하는 방법도 있다.

### 롤백 후 더 이전 버전으로 추가 롤백

연속으로 롤백할 수 있다. Docker Hub에 이미지가 존재하는 한 어느 버전이든 가능하다.

```
v1.2.0 운영 중
  → 롤백: v1.1.0
  → 롤백: v1.0.0   (v1.1.0이 여전히 Docker Hub에 있으므로 가능)
```

---

## 예시 시나리오

### 시나리오 A: 배포 직후 장애 → 즉시 롤백

**상황:** v1.2.0 배포 후 CS 제보 — 로그인이 안 된다.

**롤백 절차:**

```
① GitHub → [Actions] 탭 클릭
② 좌측 목록 [프로덕션 서버 롤백] 클릭
③ [Run workflow] → version: v1.1.0 입력 → [Run workflow] 클릭
④ 워크플로우 클릭해서 로그 모니터링
⑤ "지정한 버전으로 롤백" Job이 초록색(성공)으로 바뀌면 완료
```

**롤백 완료 후 상태:**

```
서버 컨테이너: v1.1.0 실행 중
서버 로컬: v1.1.0 이미지 존재, v1.2.0 이미지 삭제됨
Docker Hub: v1.2.0 이미지 여전히 존재 (나중에 재배포 가능)
latest 태그(Docker Hub): 여전히 v1.2.0 내용 (자동 변경 안 됨)
```

---

### 시나리오 B: 두 단계 이전으로 롤백

**상황:** 배포 이력 v1.0.0 → v1.1.0 → v1.2.0. v1.2.0에서 DB 데이터 오염 발생, v1.1.0에도 같은 문제가 있어 v1.0.0으로 복구해야 함.

```
Actions → 프로덕션 서버 롤백 → Run workflow → version: v1.0.0
```

중간 버전(v1.1.0)을 거칠 필요 없이 바로 원하는 버전으로 이동할 수 있다.

> **주의:** 이 경우 DB 마이그레이션은 자동으로 롤백되지 않는다.  
> Flyway는 순방향 마이그레이션만 관리하며, 코드를 v1.0.0으로 되돌려도 DB 스키마는 v1.2.0 상태로 유지된다.  
> DB 복구가 필요하다면 별도로 처리해야 한다.

---

### 시나리오 C: 잘못된 입력 (안전하게 실패하는 예시)

```
version: 1.1.0        → 실패: v 접두사 없음 (서버 무변경)
version: v1.1         → 실패: PATCH 번호 없음 (서버 무변경)
version: v1.1.0-beta  → 실패: suffix 포함 불가 (서버 무변경)
version: v9.9.9       → 실패: Docker Hub에 이미지 없음 (서버 무변경)
```

Step 1 또는 Step 2에서 막히면 서버에 SSH도 하지 않는다. 실수로 잘못 입력해도 서버는 변화 없이 현재 버전을 계속 실행한다.

---

## Docker Hub 이미지 보존 구조

```
Docker Hub: sukangpunch/gravit-server
│
├── :latest    → 항상 가장 최근 GitHub Release 내용 (롤백으로는 변경 안 됨)
├── :v1.3.0    ← 최신 릴리즈 (롤백 가능)
├── :v1.2.0    ← (롤백 가능)
├── :v1.1.0    ← (롤백 가능)
└── :v1.0.0    ← (롤백 가능)

※ 버전 이미지는 별도 삭제 전까지 영구 보존된다.
```

```
서버 로컬 이미지 (자동 정리로 최소 유지)
│
├── :현재_운영_버전  ← 항상 존재
└── :latest          ← 로컬에 존재하면 보존 (없어도 무방)
```

---

## 체크리스트: 롤백 전 확인사항

```
□ 롤백할 버전 번호를 정확히 확인했는가? (GitHub Releases 페이지에서 확인)
□ 버전 형식이 v{숫자}.{숫자}.{숫자} 인가?
□ DB 마이그레이션이 포함된 버전으로의 롤백인지 확인했는가?
  └─ 포함된 경우, DB 팀과 별도 조율 필요
□ 롤백 후 재검증할 기능 목록을 준비했는가?
□ 롤백이 완료되면 장애 알림 채널에 공유할 준비가 되었는가?
```

---

## 관련 파일

| 파일 | 역할 |
|---|---|
| `.github/workflows/cd-prod.yml` | GitHub Release Publish 시 자동 배포 |
| `.github/workflows/rollback-prod.yml` | 수동 버전 지정 롤백 |
| `docker-compose-prod.yml` | 프로덕션 컨테이너 구성 (`${IMAGE_TAG}` 변수로 버전 결정) |
