 # Architecture

  ## 디렉토리 구조

  src/
  ├── components/          # 재사용 컴포넌트
  │   ├── Header.tsx
  │   ├── MovieCard.tsx
  │   └── LoadingSpinner.tsx
  ├── pages/              # 페이지 컴포넌트
  │   ├── Home.tsx
  │   ├── Popular.tsx
  │   ├── Search.tsx
  │   ├── Wishlist.tsx
  │   └── SignIn.tsx
  ├── hooks/              # 커스텀 훅
  │   ├── useAuth.ts
  │   └── useWishlist.ts
  ├── store/              # Redux 스토어
  │   ├── index.ts
  │   └── slices/
  ├── utils/              # 유틸리티
  │   ├── tmdb.ts
  │   ├── auth.ts
  │   └── storage.ts
  └── types/              # TypeScript 타입
      └── index.ts

  ## 데이터 흐름

  User Action → Component → Custom Hook → API/Storage → State Update → Re-render

  ## 상태 관리

  ### LocalStorage 구조

  | Key | Purpose | TTL |
  |-----|---------|-----|
  | `netflix_auth` | 인증 상태 | - |
  | `netflix_wishlist` | 위시리스트 | - |
  | `netflix_cache_*` | API 캐시 | 1시간 |

  ### Redux Store

  - `auth`: 사용자 인증 상태
  - `movies`: 영화 데이터 캐시
  - `ui`: UI 상태 (로딩, 모달 등)