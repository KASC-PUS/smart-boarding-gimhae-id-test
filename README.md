# SMART BOARDING · 김해공항 출발장 신분확인 안내 (항공경비)

## 폴더 구조
```
index.html                 → 접속하면 03_ID_CHECK/ko/ 로 자동 이동
assets/style.css           → 전체 디자인 (색상, 글꼴, 카드 모양)
assets/logo.png            → 하단 로고
03_ID_CHECK/ko/            → 국내선 신분확인 안내 (메인 + 세부 6페이지, 한국어만)
```
세부 페이지: mobile(모바일 신분증) · docs(증명서 발급) · bio(바이오정보) · kids(어린이·청소년) · idlist(인정 신분증) · intl(국제선 출국장)

## 게시 전 채워야 할 곳 (노란 형광펜 표시)
- [ ] docs: 무인민원발급기 위치, 운전경력증명서 발급 가능 여부
- [ ] bio: 셀프·유인 등록대 위치
- [ ] idlist: 최신 기준 재확인
- [ ] intl: 모바일 탑승권 기준, 긴급여권 발급 가능 여부
- [ ] 다 채운 뒤 `<mark class="todo">…</mark>` 태그 삭제

## GitHub Pages로 올리기 (무료)
1. github.com 가입 (가능하면 부서 공용 계정)
2. New repository → 이름 예: `smart-boarding-gimhae-id` → **Public** → Create
3. "uploading an existing file" 클릭 → 이 폴더 안의 파일·폴더를 모두 끌어다 놓기 → Commit
4. Settings → Pages → Branch: `main` / `/(root)` → Save
5. 1~2분 뒤 `https://계정명.github.io/smart-boarding-gimhae-id/` 접속 확인
6. qr.naver.com 에서 위 주소로 QR 생성 → 포스터에 삽입

## 수정하는 법
- 문구 수정: 해당 html 파일을 GitHub에서 열고 연필(✏️) 아이콘 → 고치고 Commit → 1~2분 뒤 반영
- QR은 다시 만들 필요 없음
