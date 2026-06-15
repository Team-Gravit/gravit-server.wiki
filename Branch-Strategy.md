# 브랜치 전략

## 브랜치 구조

```
main
 └── dev
      ├── feat/#123-bookmark
      ├── fix/#145-login-bug
      └── refactor/#148-user-service
```

| 브랜치 | 역할 |
|---|---|
| `main` | 프로덕션 배포 기준. GitHub Release를 통해서만 배포된다 |
| `dev` | 개발 통합 브랜치. 모든 PR은 dev를 대상으로 머지한다 |
| `feat/...`, `fix/...` 등 | 기능별 개인 개발 브랜치 |

`main`과 `dev`에 직접 커밋하지 않는다.

---

## 개발 브랜치 네이밍

형식: `{type}/#{이슈번호}-{간단한설명}`

| type | 용도 |
|---|---|
| `feat` | 새로운 기능 |
| `fix` | 버그 수정 |
| `hotfix` | 긴급 수정 |
| `refactor` | 리팩토링 |
| `test` | 테스트 추가/수정 |
| `docs` | 문서 변경 |
| `cicd` | CI/CD 설정 변경 |

**예시**

```
feat/#123-bookmark
fix/#145-login-token-expiry
refactor/#148-user-service
cicd/#160-cd-prod-workflow
```

---

## 작업 흐름

```
① GitHub 이슈 생성
         ↓
② dev에서 개발 브랜치 생성
   git checkout dev
   git checkout -b feat/#123-bookmark
         ↓
③ 개발 및 커밋
   git commit -m "feat: 북마크 기능 구현(#123)"
         ↓
④ dev 브랜치로 PR 생성 → 코드 리뷰 → 머지
         ↓
⑤ dev → main PR 생성 → 머지
         ↓
⑥ GitHub Release 생성 → CD 자동 실행 → 프로덕션 배포
```

프로덕션 배포 방법 및 롤백은 [[Prod-배포-룰]] 페이지를 참고한다.  
커밋 메시지 규칙은 [[Git-Convention]] 페이지를 참고한다.
