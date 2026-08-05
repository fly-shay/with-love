바디프로필 16주 트래커 — PWA 설치형 앱
==========================================

[폴더 안 파일]
- index.html            앱 본체
- manifest.webmanifest  앱 정보(이름·아이콘)
- sw.js                 오프라인 캐시(서비스워커)
- icon-192/512.png      앱 아이콘

[무료로 올리는 법 — 셋 중 아무거나]

방법 A. Netlify Drop (가장 쉬움, 로그인만)
  1) https://app.netlify.com/drop 접속
  2) 이 폴더(zip 압축 푼 것) 통째로 드래그&드롭
  3) 나오는 주소(https://xxx.netlify.app)를 폰에서 열기
  ※ 배포 1회면 끝. 무료 크레딧으로 충분합니다.

방법 B. Cloudflare Pages (대역폭 무제한, 추천)
  1) dash.cloudflare.com → Workers & Pages → Create → Pages
  2) "Upload assets" 선택 → 이 폴더 업로드
  3) 나온 주소를 폰에서 열기

방법 C. GitHub Pages
  1) GitHub 새 저장소 생성 → 파일 4개 업로드
  2) Settings → Pages → Branch: main / root 저장
  3) 나온 주소를 폰에서 열기

[앱 설치]
- 안드로이드/크롬: 접속하면 상단에 "설치" 버튼이 뜸 → 누르기
- 아이폰/사파리: 하단 [공유] → [홈 화면에 추가]

* 반드시 https:// 주소로 열어야 설치·오프라인이 됩니다 (파일 직접 열기는 불가).
* 기록은 그 브라우저에 저장됩니다. 가끔 [기록]탭 → 내보내기로 백업하세요.
