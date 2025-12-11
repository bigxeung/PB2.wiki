# Contributing Guide

  ## Git Flow 브랜치 전략

  main (production)
    └── develop (development)
          ├── feature/* (새 기능)
          ├── release/* (릴리즈 준비)
          └── hotfix/* (긴급 수정)

  ## 브랜치 네이밍

  feature/기능명     예: feature/user-profile
  hotfix/이슈번호    예: hotfix/issue-42
  release/버전      예: release/v1.1.0

  ## 커밋 메시지 규칙

  :

  Types:
  - feat: 새로운 기능
  - fix: 버그 수정
  - docs: 문서 변경
  - style: 코드 포맷팅
  - refactor: 리팩토링
  - test: 테스트 추가
  - chore: 빌드/설정 변경

  ## PR 프로세스

  1. `develop`에서 feature 브랜치 생성
  2. 작업 후 커밋
  3. PR 생성 (develop으로)
  4. 코드 리뷰
  5. CI 통과 확인
  6. Merge

  ## 코드 스타일

  - ESLint + Prettier 사용
  - TypeScript strict mode
  - 함수형 컴포넌트 + Hooks
