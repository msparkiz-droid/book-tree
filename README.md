# 🌳 지남매 책나무

지남매네 가족 독서 기록 웹앱입니다. GitHub Pages로 무료·영구 호스팅됩니다.

## 주소

| 화면 | 주소 |
| --- | --- |
| 엄마(관리자)용 | https://msparkiz-droid.github.io/book-tree/ |
| 아이들용 | https://msparkiz-droid.github.io/book-tree/kids/ |

## 화면 차이

- **관리자용** (`index.html`) — 프로필 추가·수정, 책 삭제, 내보내기/가져오기 등 모든 관리 기능.
- **아이들용** (`kids/index.html`) — 프로필 선택, 책 등록(검색·바코드·직접 입력), 별점, 읽은 책 목록만.

## 기록은 어디에 저장되나요

- 각 기기의 브라우저 저장소(localStorage)에 먼저 저장됩니다.
- 앱 안의 `☁️ 클라우드 실시간 동기화`에 Firebase Realtime Database 주소와 방 코드를 넣으면 기기끼리 실시간으로 연결됩니다.
- 이 저장소에는 앱 화면 코드만 있고, 가족의 독서 기록은 들어 있지 않습니다.

## 고치고 싶을 때

`index.html`(관리자용), `kids/index.html`(아이들용)을 수정해 같은 주소로 올리면 바로 반영됩니다.

## 참고

- 로고: 여름의 풍성한 나무(인라인 SVG, 파비콘·홈 화면 아이콘 포함)
- 외부 라이브러리: html5-qrcode(바코드 스캔), Open Library·Google Books API(책 검색)
