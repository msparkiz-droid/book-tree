# 🌳 지남매 책나무

지남매네 가족 독서 기록 웹앱입니다. GitHub Pages로 무료·영구 호스팅됩니다.

## 주소

| 화면 | 주소 |
| --- | --- |
| 엄마(관리자)용 | https://msparkiz-droid.github.io/book-tree/ |
| 아이들용 | https://msparkiz-droid.github.io/book-tree/kids/ |

## 지남매 통합 홈 (6개 앱을 한 화면에서)

| 앱 | 주소 |
| --- | --- |
| **지남매 통합 홈** (6개 탭 + pop-2026 실시간 현황) | https://msparkiz-droid.github.io/book-tree/hub/ |
| 지남매 책벌레 (이 앱) | https://msparkiz-droid.github.io/book-tree/ |
| 지남매 위클리 북 | https://msparkiz-droid.github.io/book-tree/weekly/ |
| 한책 책나무 | https://msparkiz-droid.github.io/book-tree/hanbook/ |
| 영책 책나무(ar) | https://msparkiz-droid.github.io/book-tree/ar-compass/ |
| 내 전자도서관 이북 검색 | https://msparkiz-droid.github.io/book-tree/ebook/ |
| 지남매 기네스 지급표 | https://msparkiz-droid.github.io/book-tree/guinness/ |

- `hub/`는 위 6개 앱을 상단 탭으로 전환하며 `<iframe>`으로 한 화면에서 쓰는 통합 홈입니다. 같은 Firebase `pop-2026` 가족 방의 현황(책벌레 완독 권수·위클리 북 완독·기네스 환/원·영책 책장)을 20초마다 새로 읽어 표시합니다.
- `hanbook/`은 미니앱 「한책 책나무」의 컴퓨터 웹 버전입니다(알라딘·예스24·Open Library 검색, 책소개·분류 기반 6가지 심의 자동 분석).
- `ebook/`은 제주 7개 전자도서관(한라·꿈바당·강남·강진·광주통합·광주서구·대구학생) 검색 바로가기입니다.

## 화면 차이

- **관리자용** (`index.html`) — 프로필 추가·수정, 책 삭제, 내보내기/가져오기 등 모든 관리 기능.
- **아이들용** (`kids/index.html`) — 프로필 선택, 책 등록(검색·바코드·직접 입력), 별점, 읽은 책 목록만.

## 책 검색 (종이책 + 전자책)

- 한 검색창에서 알라딘 **종이책·외국도서·전자책(eBook)**을 함께 찾습니다. 전자책은 `알라딘 eBook` 배지로 구분됩니다.
- 전자책을 고르면 쪽수가 있어도 되고 없어도 저장됩니다.

## 분야별 독서 통계

- 책을 검색해 등록하면 알라딘 분야(예: `국내도서 > 소설/시/희곡 > 한국소설`)와 Open Library·Google Books의 주제에서
  분야(문학·사회·예술·인문·철학·역사·과학·기술·경제·경영·어린이·청소년·학습·언어·기타)를 **자동으로** 담아 둡니다.
- 등록 화면과 책 목록에는 분야가 보이지 않고, **독서 통계** 화면의 `분야별 독서 통계`에서만 한글책·영어책·집듣을 함께 집계해 보여 줍니다.
- 분야 정보가 없는 책(직접 입력 등)은 `미분류`로 셉니다.

## 읽고 있는 중 · 쪽수 기록

- 책을 다 읽지 않아도 **📖 읽고 있는 중**으로 등록할 수 있습니다. 총 페이지와 지금 읽은 쪽수를 넣고 별점도 바로 남길 수 있어요.
- 목록의 `50/287` 배지나 `[✏️ 쪽수 기록]`을 눌러 오늘 읽은 데까지 쪽수를 계속 저장합니다(+10·+20·+50쪽 버튼).
- `[✅ 완독]`을 누르거나 읽은 쪽수가 총 페이지에 닿으면 완독으로 바뀌고 오늘 날짜가 기록됩니다.
- 위쪽 **전체 · 📖 읽는 중 · ✅ 완독**으로 골라 볼 수 있고, 통계·권수 집계는 완독한 책만 셉니다.
- 저장 항목: `status`(reading/done), `totalPages`, `currentPage`, `start_date`, `pageLog` — 기존 기록(status 없음)은 모두 완독으로 읽힙니다.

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
