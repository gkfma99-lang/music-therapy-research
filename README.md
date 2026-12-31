# 음악치료 연구·뉴스

음악치료사 한예은을 위한 **출처 확인된 국내외 최신 음악치료 논문·자폐·발달장애 기사 한국어 정리 사이트**입니다.

- 사이트 주소: https://gkfma99-lang.github.io/music-therapy-research/
- 저장소: https://github.com/gkfma99-lang/music-therapy-research

## 무엇을 볼 수 있나요

- **해외 논문** — Autism Research, Frontiers, The Arts in Psychotherapy 등에 실제 발행된 2026년 논문 (DOI·PMC·원문 링크 포함)
- **국내 연구** — 한국음악치료학회지(KJMT), KCI 등재지 논문
- **자폐·장애 기사** — 연합뉴스, 헬스조선, 해외 매체의 관련 보도
- 각 항목을 누르면 **한국어 핵심 정리 · 주요 내용 · 임상 적용 포인트 · 한계·유의점 · 원문 링크**를 볼 수 있습니다.
- 검색, 분류 탭, 주제 태그 필터, 저장함(북마크), 읽음 표시, 나만의 임상 메모 기능이 있습니다. 저장·읽음·메모는 열람 중인 브라우저의 `localStorage`에만 저장됩니다.

## 업데이트 일정

- 매일 **오전 8시 30분(한국시간)** 에 새로 발표된 출처 확인 논문·기사를 찾아 목록 맨 위에 추가합니다.
- 확인되지 않은 수치는 적지 않으며, 모든 항목은 원문(DOI 또는 기사 URL)으로 검증할 수 있습니다.
- 새 항목이 없으면 목록은 그대로 유지됩니다.

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 사이트 전체 (HTML + CSS + JS + `ITEMS` 데이터, 외부 빌드 도구 불필요) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 게시 |
| `README.md` | 이 문서 |

- 글꼴: [Pretendard](https://github.com/orioncactus/pretendard) CDN (시스템 한글 글꼴 폴백 포함)
- 아이콘: 인라인 SVG (Lucide 스타일, `stroke="currentColor"`)
- 라이트·다크 모드: `prefers-color-scheme`에 따라 자동 전환

## 수정 방법

`index.html`의 `const ITEMS = [` 배열에 항목을 추가하고, 상단 히어로의 `업데이트 YYYY.MM.DD` 문구를 갱신한 뒤 `main` 브랜치에 커밋·푸시하면 1~2분 안에 사이트에 반영됩니다.
