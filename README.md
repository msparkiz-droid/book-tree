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

> 배포 방식: 이 저장소에는 `main`과 `gh-pages` 두 브랜치가 같은 내용으로 들어 있고, GitHub Pages는 **`gh-pages` 브랜치**를 배포합니다(`main` 브랜치로 설정을 바꾸려면 저장소 Settings → Pages에서 바꿀 수 있습니다). 파일을 고칠 때는 두 브랜치를 함께 올려 주세요.

## 참고

- 로고: 여름의 풍성한 나무(인라인 SVG, 파비콘·홈 화면 아이콘 포함)
- 외부 라이브러리: barcode-detector(ZBar/ZXing WASM 폴리필 — 아이폰 사파리 실시간 바코드 스캔), Quagga2·html5-qrcode(예비 스캐너), Open Library·Google Books API(책 검색)
