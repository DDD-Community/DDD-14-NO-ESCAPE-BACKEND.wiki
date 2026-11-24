## 1. 브랜치 전략

### 기본 브랜치

- `main`
  - 배포 기준 브랜치
- `develop`
  - 개발 통합 브랜치
  - 모든 기능 PR의 기본 타겟

### 작업 브랜치

- 브랜치 네이밍: `feature/{context}/{story-or-task}`
- 예시: `feature/user/login`

### 브랜치 구조

```text
develop
├── feature/user/login
├── feature/user/login-lock-policy
└── feature/user/token
```