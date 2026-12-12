# my_book_recommendation

주간 추천도서, 내 책장, 읽은 책 기록을 한곳에 모은 저장소.

## 구조
- `books.csv` — 모든 책의 원장. 한 권에 한 줄, `status`로 상태 관리
  - `추천됨` → 매주 추천받은 책 / `보유` → 책장에 있는 책 / `읽는중` / `읽음` / `관심없음`
  - `rating`(1–5), `finished`(다 읽은 날), `source`(추천 출처), `note`(한 줄 메모)
- `profile.md` — 취향 프로필과 추천 방향. 예약 작업이 읽고 갱신
- `weekly/YYYY-Www.md` — 주간 추천 원문
- `categories/<카테고리>.md` — 카테고리별 누적 추천 목록 (나중에 찾아보기용)
- `reviews/<제목>.md` — 서평
- `index.html` — 대시보드 (GitHub Pages)
- `inbox.md` — 생각날 때 적는 메모 ("○○ 다 읽음 4점", "△△ 관심 없음" 등). 다음 예약 작업이 `books.csv`에 반영하고 비운다
- `sources.md` — 추천 탐색 출처

## 쓰는 법
- 채팅에서 "○○ 다 읽었어, 4점, 메모…"라고 하면 반영·커밋
- 서평은 채팅에서 말로 쓰면 `reviews/`에 정리
- GitHub 앱에서 `inbox.md`에 한 줄 적어 두어도 됨
