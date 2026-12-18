# Hanpan 허브 사이트 (hanpangames.github.io)

- 메인 페이지: `index.html` 한 장, 빌드·JS 없음. 게임마다 `.game` 카드 하나(복사해서 추가). 썸네일은 `img/<게임>.jpg` (16:9, 960×540).
- 게임은 각자 저장소(hanpangames/<게임>)에서 Pages로 배포되고 `/<게임>/` 주소로 열린다. 이 저장소에는 링크만 둔다.
- 공유 미리보기: `img/share.jpg` (1200×630), OG 태그는 전체 주소로.
- 로고: `img/logo.svg` (점 하나 찍힌 황토색 게임 말, 주사위 1처럼: "한 판 = one round"). 사이트는 흰 배경. 프로필용 PNG는 저장소 밖 `F:\claude\media\hanpan\`.
- 한 줄 소개: "Simple games, one round at a time." 계정·홍보 결정은 `F:\claude\notes\PROMOTION.md`.
- 로컬 실행: `powershell -ExecutionPolicy Bypass -File serve.ps1` → http://localhost:8768/ (`/ricesort/` 같은 게임 링크는 로컬에서는 열리지 않음)
- 배포: main에 push하면 https://hanpangames.github.io/ 가 1분쯤 뒤 갱신. 원격은 hanpangames 계정, 커밋 작성자는 Hanpan(이 저장소 git config에 설정됨).
- 방문 통계: Cloudflare Web Analytics, 사이트 hanpangames.github.io 하나로 허브와 모든 게임을 집계(경로로 구분). 각 페이지 `</body>` 앞에 같은 스크립트 한 줄.
