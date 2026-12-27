# KS커먼즈 시민 제보 접수 폼 — 미리보기 (비공개 시안)

《KS커먼즈》 「누구나 신고 기사 접수」 폼의 **GitHub Pages 미리보기**입니다.
`kscommons.co.kr` 루트(창간 준비 중 대문)와는 별도 저장소이며, **부산시청 정식 등록 전 비공개 시안**입니다.

- 주소: https://kscommons.co.kr/report-preview/
- `index.html` — 제보 접수 폼 (단일 HTML, 스타일·스크립트 포함)
- `ks-logo.png` · `favicon.png` · `favicon.svg` · `apple-touch-icon.png` — KS커먼즈 최종 확정 마크(v2 벡터) 로고·파비콘
- `og-default.png` — 공유 카드 1200×630 (대문과 같은 최신본, `og:image`·`twitter:image` 가 이 주소 `https://kscommons.co.kr/report-preview/og-default.png` 를 가리킴)
- `fonts.css` · `NotoSansKR-VF-subset.woff2` — Noto Sans KR 자체 호스팅(외부 요청 0)
- `robots.txt` — `Disallow: /` (검색 엔진 수집 차단)
- 페이지 안에도 `<meta name="robots" content="noindex, nofollow">`와 상단 비공개 배지(`사전 제작 시안 · 부산시청 정식 등록 전 비공개`)가 들어 있습니다.
- OG 이미지(`og:image` / `twitter:image`)는 이 저장소의 `og-default.png`(1200×630)를 씁니다(2026-12-27 최종 확정 마크·현행 태그라인 반영).

## 주의

- 정식 등록·공개 전까지 이 주소를 외부에 안내하거나 링크하지 마세요.
- `index.html` 안에는 `kscommons.report@gmail.com` Apps Script `/exec` 주소가 연결되어 있어 「제보하기」를 누르면 실제로 메일이 접수됩니다. 테스트 목적이라면 입력을 넣은 뒤 제보하기를 누르지 않거나, 사전 시안 모드로 확인하세요.
- 이 저장소는 `kscommons/kscommons.github.io`(`kscommons.co.kr` 루트)와 분리되어 있습니다. 루트 저장소·DNS는 건드리지 않습니다.
