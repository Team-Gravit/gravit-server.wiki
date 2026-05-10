<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Prod 배포 버전 관리 Wiki</h1>
<h2>개요</h2>
<p>Gravit Server의 프로덕션 배포는 <strong>GitHub Release 기반 버전 관리</strong> 체계를 따릅니다.
Release를 생성하면 자동으로 <strong>빌드 → Docker Hub 푸시 → 서버 배포</strong>가 수행되며, 각 배포는 명확한 버전 태그(<code>vX.Y.Z</code>)와 <code>latest</code> 태그를 통해 추적됩니다.</p>
<h3>도입 목적</h3>

목적 | 효과
-- | --
버전 추적 용이성 | Release 단위로 무엇이 언제 배포되었는지 한눈에 확인
안정성 보장 | 검증된 코드만 main 머지 → Release 생성 → prod 반영
명확한 배포 단위 | 빌드 산출물(Docker 이미지)과 Release 버전이 1:1 대응
롤백 용이성 | 문제 발생 시 이전 버전 이미지로 즉시 복구 가능
변경 이력 관리 | Release Notes를 통해 버전별 변경 사항을 영구 기록


<hr>
<h2>배포 체크리스트</h2>
<h3>Release 생성 전</h3>
<ul>
<li>[ ] dev 환경에서 충분히 검증되었는가?</li>
<li>[ ] <code>main</code> 브랜치에 머지가 완료되었는가?</li>
<li>[ ] 버전 번호가 SemVer 규칙에 맞게 결정되었는가?</li>
<li>[ ] Breaking Change가 있다면 Migration Guide가 준비되었는가?</li>
<li>[ ] Release Notes 초안이 작성되었는가?</li>
</ul>
<h3>Release 생성 시</h3>
<ul>
<li>[ ] Tag가 <code>main</code> 브랜치를 가리키는가?</li>
<li>[ ] Tag 형식이 <code>vX.Y.Z</code>인가? (대소문자, <code>v</code> 접두사 확인)</li>
<li>[ ] Release Notes가 템플릿에 맞게 작성되었는가?</li>
</ul>
<h3>배포 후</h3>
<ul>
<li>[ ] <code>cd-prod.yml</code> 워크플로우가 성공했는가?</li>
<li>[ ] Docker Hub에 <code>vX.Y.Z</code>와 <code>latest</code> 태그가 모두 푸시되었는가?</li>
<li>[ ] 서버 헬스체크가 정상인가?</li>
<li>[ ] 핵심 기능 동작이 확인되었는가? (로그인, 주요 API 등)</li>
<li>[ ] 에러율 / 응답 시간 모니터링 지표가 정상 범위인가?</li>
</ul>
<hr>
<h2>FAQ</h2>
<p><strong>Q. 핫픽스를 급하게 배포해야 하는데 절차를 단축할 수 있나요?</strong>
A. 절차 자체는 단축할 수 없지만, <code>main</code>에 직접 hotfix 브랜치를 머지하고 PATCH 버전 Release를 즉시 생성하면 빠르게 반영됩니다. 단, dev 검증을 건너뛰는 만큼 변경 범위를 최소화하고 사후 회귀 테스트를 수행해야 합니다.</p>
<p><strong>Q. Release를 잘못된 브랜치/커밋으로 만들었습니다.</strong>
A. 즉시 Release를 <strong>삭제(또는 draft 전환)</strong> 하고, 정상 버전으로 새 Release를 생성하세요. 이미 prod에 배포가 완료되었다면 <code>rollback-prod.yml</code>로 직전 정상 버전으로 롤백한 뒤 재배포합니다.</p>
<p><strong>Q. 이미 사용 중인 버전 태그(<code>v1.1.0</code>)에 다시 푸시하면 어떻게 되나요?</strong>
A. <strong>금지합니다.</strong> 동일 버전 태그를 재사용하면 "어떤 코드가 배포되었는지"의 단일 진실이 깨져 롤백/디버깅이 불가능해집니다. 수정이 필요하면 PATCH 버전(<code>v1.1.1</code>)을 새로 발행하세요.</p>
<p><strong>Q. dev 환경에서도 SemVer 버전을 붙이나요?</strong>
A. 아닙니다. dev는 <code>dev</code> 고정 태그를 사용하며, 매 push마다 덮어씁니다. SemVer는 prod 전용입니다.</p>
<hr>
<h2>향후 개선 항목</h2>
<ul>
<li>[ ] 이미지 장기 보존 정책 자동화 (예: 직전 N개 버전은 자동 보존)</li>
<li>[ ] Release Notes 자동 생성 (PR 라벨 기반 changelog 도구 도입 검토)</li>
<li>[ ] 배포 알림 채널 정비 (Slack 등으로 Release 발행 / 배포 결과 통보)</li>
<li>[ ] Canary / Blue-Green 등 점진 배포 전략 도입 검토</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Prod 배포 버전 관리 Wiki

## 개요

Gravit Server의 프로덕션 배포는 **GitHub Release 기반 버전 관리** 체계를 따릅니다.
Release를 생성하면 자동으로 **빌드 → Docker Hub 푸시 → 서버 배포**가 수행되며, 각 배포는 명확한 버전 태그(`vX.Y.Z`)와 `latest` 태그를 통해 추적됩니다.

### 도입 목적

| 목적 | 효과 |
|------|------|
| **버전 추적 용이성** | Release 단위로 무엇이 언제 배포되었는지 한눈에 확인 |
| **안정성 보장** | 검증된 코드만 main 머지 → Release 생성 → prod 반영 |
| **명확한 배포 단위** | 빌드 산출물(Docker 이미지)과 Release 버전이 1:1 대응 |
| **롤백 용이성** | 문제 발생 시 이전 버전 이미지로 즉시 복구 가능 |
| **변경 이력 관리** | Release Notes를 통해 버전별 변경 사항을 영구 기록 |

---

## 버전 체계 (Semantic Versioning)

```
v{MAJOR}.{MINOR}.{PATCH}
예: v1.0.0  →  v1.1.0  →  v1.1.1  →  v2.0.0
```

| 구분 | 변경 시점 | 예시 |
|------|-----------|------|
| **MAJOR** | 하위 호환이 깨지는 큰 변경 | API 응답 스키마 변경, 인증 방식 교체, DB 스키마 breaking change |
| **MINOR** | 하위 호환되는 새 기능 추가 | 새 엔드포인트 추가, 신규 도메인 기능, 기존 응답에 필드 추가 |
| **PATCH** | 버그 수정, 핫픽스 | 버그 패치, 성능 개선, 보안 패치, 문구 수정 |

### 버전 결정 가이드

판단이 애매할 때는 다음 질문을 순서대로 확인합니다.

1. **클라이언트 코드를 수정하지 않으면 동작이 깨지는가?** → **MAJOR**
2. **새로운 기능이 추가되었는가? (기존 동작은 그대로)** → **MINOR**
3. **위 두 가지 모두 아니고 기존 동작의 수정/개선인가?** → **PATCH**

> 의심될 때는 한 단계 높은 버전을 선택합니다. (PATCH인지 MINOR인지 애매하면 MINOR)

---

## 환경별 배포 방식

| 환경 | 트리거 | 이미지 태그 | 배포 방식 |
|------|--------|-------------|-----------|
| **dev** | `dev` 브랜치 push | `dev` (고정) | 자동 |
| **prod** | GitHub Release 생성 (`published`) | `vX.Y.Z` + `latest` | 자동 |

---

## Prod 배포 전체 흐름

```
feature 브랜치 작업
     ↓
dev 브랜치 PR → CI 자동 테스트 (ci-common.yml)
     ↓
dev merge → dev 서버 자동 배포 (cd-dev.yml)
     ↓
dev 서버 검증 완료
     ↓
main 브랜치 merge (PR)
     ↓
GitHub Release 생성 (tag: vX.Y.Z)  ← Prod 배포 시작 지점
     ↓
cd-prod.yml 자동 실행
  1. JAR 빌드 (spring.profiles.active=prod)
  2. Docker 이미지 빌드 → Hub 푸시 (vX.Y.Z + latest)
  3. 서버에 docker-compose-prod.yml 전송
  4. docker-compose pull → down → up -d --force-recreate
  5. 구버전 이미지 자동 정리 (현재 버전 + latest 제외)
```

---

## GitHub Release 생성 방법

### 절차

1. GitHub 레포지토리 → **Releases** → **Draft a new release**
2. **Tag** 입력: `vX.Y.Z` 형식 (예: `v1.1.0`)
   - **반드시 `main` 브랜치를 대상으로 생성**
3. **Release title**: 버전명과 동일 (예: `v1.1.0`)
4. **Release notes** 작성 (아래 템플릿 참고)
5. **Publish release** 클릭 → `cd-prod.yml` 자동 트리거

> ⚠️ **주의**: Release를 `main` 브랜치 기준으로 생성하지 않으면, dev 코드가 prod에 배포될 수 있습니다.

### Release Notes 작성 규칙

Release Notes는 **운영자와 개발자 모두가 읽는 변경 이력**입니다. 아래 템플릿을 따릅니다.

```markdown
## v1.1.0 (2026-05-10)

### ✨ Added (새 기능)
- [GRAV-123] 사용자 알림 설정 API 추가
- [GRAV-145] OAuth 카카오 로그인 지원

### 🔧 Changed (변경)
- [GRAV-130] /users 응답에 `lastLoginAt` 필드 추가 (하위 호환)

### 🐛 Fixed (버그 수정)
- [GRAV-128] 결제 취소 시 중복 환불되는 버그 수정
- [GRAV-140] 토큰 만료 시 401 대신 500 반환되던 문제 해결

### 🔒 Security
- Spring Boot 3.2.4 → 3.2.5 업데이트 (CVE-2025-XXXX)

### ⚠️ Breaking Changes (있을 경우만)
- 없음

### 📝 Migration Guide (Breaking Changes 있을 때만)
- 없음
```

**작성 원칙**
- 이슈/PR 번호를 함께 기재하여 추적성 확보
- 사용자 관점에서 "무엇이 달라졌는지" 기술 (구현 디테일 X)
- Breaking Change는 별도 섹션으로 분리하여 강조
- MAJOR 버전 업그레이드 시 Migration Guide 필수

---

## Docker 이미지 태그 전략

Release `v1.1.0` 기준 예시:

```
{DOCKER_HUB_USERNAME}/gravit-server:v1.1.0   ← 해당 버전 고정 태그
{DOCKER_HUB_USERNAME}/gravit-server:latest   ← 항상 최신 prod
```

| 태그 | 용도 | 갱신 시점 |
|------|------|-----------|
| `vX.Y.Z` | 특정 버전 고정, 롤백 대상 | Release 생성 시 1회 |
| `latest` | 최신 prod 버전 포인터 | 매 prod 배포마다 덮어씀 |

> 매 prod 배포 후 서버에서는 **현재 버전 태그**와 **`latest` 태그**를 제외한 구버전 이미지가 자동 삭제됩니다.

---

## 롤백 방법

### 실행 절차

1. GitHub → **Actions** → **프로덕션 서버 롤백**
2. **Run workflow** 클릭
3. `version` 입력란에 롤백 대상 버전 입력 (예: `v1.0.0`)
4. **Run workflow** 클릭

### 롤백 동작 순서

1. 입력 버전 형식 검증 (`v숫자.숫자.숫자` 패턴)
2. Docker Hub에 해당 버전 이미지 존재 여부 확인
3. 서버에 `docker-compose-prod.yml` 전송
4. `IMAGE_TAG={version}` 환경변수 설정 후 컨테이너 재시작

### 롤백 판단 기준

다음 중 하나라도 해당하면 즉시 롤백을 검토합니다.

- 5xx 에러율이 평소 대비 급증 (예: > 1%)
- 핵심 기능(로그인, 결제 등) 동작 불가
- DB 데이터 정합성 이슈가 의심되는 상황
- 모니터링 알람 다수 발생

> ⚠️ Docker Hub에 이미지가 존재하는 버전만 롤백 가능합니다.
> 장애 대응용으로 보존이 필요한 버전은 [[이미지 보존 정책](https://claude.ai/chat/66706d90-44ab-4dfb-9b52-162d587f02c4#%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B3%B4%EC%A1%B4-%EC%A0%95%EC%B1%85)](#이미지-보존-정책)을 참고하세요.

---

## 이미지 보존 정책

### 현재 정책 (자동)

| 대상 | 보존 여부 |
|------|-----------|
| 현재 배포 중인 버전 (`vX.Y.Z`) | ✅ 보존 |
| `latest` | ✅ 보존 |
| 그 외 구버전 이미지 | ❌ 자동 삭제 |

### 권장 보존 정책 (수동)

자동 정리만으로는 롤백 가능한 버전이 사실상 1개로 제한되므로, 다음 버전들은 **Docker Hub에서 수동 보존**하는 것을 권장합니다.

- **직전 stable 버전 1~2개** (즉시 롤백용)
- **각 MAJOR 버전의 마지막 패치 버전** (장기 호환성 검증용)
- **장애 대응 시 안정성이 검증된 버전** (긴급 백업용)

> Docker Hub에서 해당 태그에 immutable / protected 설정을 적용하면 자동 삭제 대상에서 제외할 수 있습니다.

---

## CI/CD 파이프라인 파일

| 파일 | 트리거 | 역할 |
|------|--------|------|
| `ci-common.yml` | PR → `dev` | 테스트 자동 실행 |
| `cd-dev.yml` | push → `dev` | dev 환경 자동 배포 |
| `cd-prod.yml` | GitHub Release published | prod 환경 자동 배포 |
| `rollback-prod.yml` | 수동 (`workflow_dispatch`) | prod 특정 버전으로 롤백 |

---

## 배포 체크리스트

### Release 생성 전

- [ ] dev 환경에서 충분히 검증되었는가?
- [ ] `main` 브랜치에 머지가 완료되었는가?
- [ ] 버전 번호가 SemVer 규칙에 맞게 결정되었는가?
- [ ] Breaking Change가 있다면 Migration Guide가 준비되었는가?
- [ ] Release Notes 초안이 작성되었는가?

### Release 생성 시

- [ ] Tag가 `main` 브랜치를 가리키는가?
- [ ] Tag 형식이 `vX.Y.Z`인가? (대소문자, `v` 접두사 확인)
- [ ] Release Notes가 템플릿에 맞게 작성되었는가?

### 배포 후

- [ ] `cd-prod.yml` 워크플로우가 성공했는가?
- [ ] Docker Hub에 `vX.Y.Z`와 `latest` 태그가 모두 푸시되었는가?
- [ ] 서버 헬스체크가 정상인가?
- [ ] 핵심 기능 동작이 확인되었는가? (로그인, 주요 API 등)
- [ ] 에러율 / 응답 시간 모니터링 지표가 정상 범위인가?

---

## FAQ

**Q. 핫픽스를 급하게 배포해야 하는데 절차를 단축할 수 있나요?**
A. 절차 자체는 단축할 수 없지만, `main`에 직접 hotfix 브랜치를 머지하고 PATCH 버전 Release를 즉시 생성하면 빠르게 반영됩니다. 단, dev 검증을 건너뛰는 만큼 변경 범위를 최소화하고 사후 회귀 테스트를 수행해야 합니다.

**Q. Release를 잘못된 브랜치/커밋으로 만들었습니다.**
A. 즉시 Release를 **삭제(또는 draft 전환)** 하고, 정상 버전으로 새 Release를 생성하세요. 이미 prod에 배포가 완료되었다면 `rollback-prod.yml`로 직전 정상 버전으로 롤백한 뒤 재배포합니다.

**Q. 이미 사용 중인 버전 태그(`v1.1.0`)에 다시 푸시하면 어떻게 되나요?**
A. **금지합니다.** 동일 버전 태그를 재사용하면 "어떤 코드가 배포되었는지"의 단일 진실이 깨져 롤백/디버깅이 불가능해집니다. 수정이 필요하면 PATCH 버전(`v1.1.1`)을 새로 발행하세요.

**Q. dev 환경에서도 SemVer 버전을 붙이나요?**
A. 아닙니다. dev는 `dev` 고정 태그를 사용하며, 매 push마다 덮어씁니다. SemVer는 prod 전용입니다.

---

## 향후 개선 항목

- [ ] 이미지 장기 보존 정책 자동화 (예: 직전 N개 버전은 자동 보존)
- [ ] Release Notes 자동 생성 (PR 라벨 기반 changelog 도구 도입 검토)
- [ ] 배포 알림 채널 정비 (Slack 등으로 Release 발행 / 배포 결과 통보)
- [ ] Canary / Blue-Green 등 점진 배포 전략 도입 검토``