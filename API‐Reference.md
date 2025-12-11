# API Reference

  ## TMDB API 엔드포인트

  Base URL: `https://api.themoviedb.org/3`

  ### 영화 목록

  | Endpoint | Description |
  |----------|-------------|
  | `/movie/popular` | 인기 영화 |
  | `/movie/now_playing` | 현재 상영작 |
  | `/movie/top_rated` | 높은 평점 |
  | `/movie/upcoming` | 개봉 예정 |

  ### 검색

  GET /search/movie?query={query}&language=ko-KR

  ### 영화 상세

  GET /movie/{movie_id}?language=ko-KR

  ## 사용 예시

  ```typescript
  import { tmdbApi } from '@/utils/tmdb';

  // 인기 영화 가져오기
  const movies = await tmdbApi.getPopular();

  // 영화 검색
  const results = await tmdbApi.search('인셉션');

  Rate Limiting

  - 40 requests per 10 seconds
  - 캐시 시스템으로 요청 최소화
