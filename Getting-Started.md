 # Getting Started

  ## Prerequisites

  - Node.js 18.0.0 이상
  - npm 9.0.0 이상
  - TMDB API Key ([발급받기](https://www.themoviedb.org/settings/api))

  ## Installation

  ### 1. 저장소 클론

  ```bash
  git clone https://github.com/bigxeung/PB2.git
  cd PB2

  2. 의존성 설치

  npm install

  3. 환경 변수 설정

  프로젝트 루트에 .env 파일 생성:

  VITE_TMDB_API_KEY=your_api_key_here

  4. 개발 서버 실행

  npm run dev

  브라우저에서 http://localhost:5173 접속

  Available Scripts

  | Command         | Description |
  |-----------------|-------------|
  | npm run dev     | 개발 서버 실행    |
  | npm run build   | 프로덕션 빌드     |
  | npm run preview | 빌드 미리보기     |
  | npm run lint    | ESLint 검사   |

