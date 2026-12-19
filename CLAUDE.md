# my_book_recommendation — 개인 책장·추천도서

주간 추천도서, 내 책장(보유), 읽은 책·서평을 한곳에서 관리하는 저장소. 정적 페이지(`index.html`)를 GitHub Pages로 본다.

## 구조
- `books.csv` — 모든 책의 원장 (UTF-8 BOM). 열: title, author, category, status, rating, finished, source, added, note
  - status: 보유 / 추천됨 / 읽는중 / 읽음 / 관심없음
  - category: 투자·경제, AI·기술·산업, 일·조직·사고법, 인문·역사·사회, 소설·SF, 세금·부동산, 어학
- `profile.md` — 취향 프로필·추천 방향. 주간 예약 작업이 "관찰" 절만 갱신
- `weekly/YYYY-Www.html` + `weekly/index.json`([{week,date,headline}] 최신이 앞) — 주간 추천 웹 페이지. `templates/weekly.html` 을 복사해 `<script type="application/json" id="data">` 안의 JSON만 채운다(템플릿 주석에 필드 규칙). 주 5권, 책마다 도서 요약(핵심 한 문장·핵심 내용 3~5개·저자의 결론·한계)+추천 이유. books.csv note 에는 핵심 한 문장. 페이지 주소: https://engla09.github.io/my_book_recommendation/weekly/YYYY-Www.html
- `templates/weekly.html` — 주간 페이지 템플릿. 디자인을 바꿀 때만 고치고, 기존 주간 페이지는 JSON 블록을 그대로 옮겨 다시 만든다
- `categories/<카테고리>.md` — 카테고리별 누적 추천
- `reviews/<제목>.md` — 서평. 파일명은 index.html 의 slug() 규칙(괄호 내용·특수문자 제거)
- `inbox.md` — 사용자 메모, 예약 작업이 books.csv 에 반영 후 비움
- `index.html` — 대시보드. 외부 라이브러리·빌드 없이 한 파일(HTML·CSS·JS). books.csv·weekly/index.json·reviews/*.md 를 같은 출처에서 fetch. "주간 추천" 탭은 weekly/<주차>.html 로 연결
- `.nojekyll` — Pages가 .md 를 변환하지 않도록 (지우지 말 것)

## 원칙
- 외부 CDN·빌드 도구·서버 없음. 정적 파일만.
- 데이터 원본은 저장소 파일. 페이지는 보기 전용, 쓰기는 GitHub 편집 링크(서평 새 파일·inbox 편집)로.
- 주간 예약 작업("주간 추천도서", 매주 토 08:52 KST)이 books.csv·weekly·categories·inbox 를 갱신한다. 열 구성이나 파일명 규칙을 바꾸면 예약 작업 프롬프트도 함께 바꿔야 한다.
- 저장소가 공개 상태라 서평·메모도 공개된다.

## 로컬 확인
`python -m http.server 8000` → http://localhost:8000 (file:// 로 열면 fetch 가 막힘)

## 다음 후보
- 기존에 써 둔 독서 기록(여러 포맷) 가져와 books.csv·reviews 로 변환
- 책장 사진 추가 반영, "확인 필요" 3권 제목 확정
- (완료) 대시보드 "독서 통계" 탭: 연도별 읽은 권수(finished 앞 4자리), 별점 분포, 분야별 읽음 비율
