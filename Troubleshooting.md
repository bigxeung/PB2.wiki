# Troubleshooting

  ## 자주 발생하는 문제

  ### 1. TMDB API 키 오류

  **증상**: 영화 데이터가 로드되지 않음

  **해결**:
  1. `.env` 파일 확인
  2. API 키 형식: `VITE_TMDB_API_KEY=xxxxx`
  3. 개발 서버 재시작

  ### 2. 빌드 오류

  **증상**: `npm run build` 실패

  **해결**:
  ```bash
  rm -rf node_modules
  npm install
  npm run build

  3. 타입 에러

  증상: TypeScript 컴파일 오류

  해결:
  npx tsc --noEmit
  # 오류 메시지 확인 후 수정

  4. GitHub Pages 404

  증상: 새로고침 시 404

  해결: SPA 라우팅을 위한 404.html 확인

  도움 요청

  - https://github.com/bigxeung/PB2/issues에 이슈 등록
  - Bug Report 템플릿 사용
