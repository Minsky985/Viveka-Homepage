# Viveka Invest 홈페이지

## 구성
- `index.html`: 단일 페이지 홈페이지
- `style.css`: 반응형 디자인
- `script.js`: 모바일 메뉴 및 연도 표시
- `assets/favicon.svg`: 파비콘

## Cloudflare Pages 배포
1. GitHub에 이 폴더의 파일을 저장소 루트에 업로드합니다.
2. Cloudflare Dashboard → Workers & Pages → Create application → Pages → Connect to Git
3. 저장소를 선택합니다.
4. Framework preset은 `None`, Build command는 비워두고 Build output directory는 `/`(프로젝트 루트)로 설정합니다.
5. 배포 후 Pages 프로젝트의 Custom domains에서 `vivekainvest.com`과 `www.vivekainvest.com`을 추가합니다.
6. Cloudflare가 안내하는 DNS 설정을 적용합니다.

## 배포 전 수정 권장
- `index.html`의 Contact 이메일 `ceo@vivekainvest.com`은 실제 메일 계정 생성 후 운영 주소로 확정하세요.
- 현재 로고는 텍스트 기반 임시 워드마크입니다. 기존 Viveka Invest 로고 파일이 있다면 `assets`에 넣고 헤더/푸터에 반영하세요.
- 회사의 실제 법인명, 주소, 인허가·등록 정보 및 개인정보 처리방침은 사실관계 확인 후 추가하세요.
- Insights 영역은 실제 리서치 콘텐츠가 준비되기 전까지 Coming Soon 상태로 두었습니다.

이 홈페이지는 정적 소개 페이지이며, 투자자문·일임 또는 금융상품 판매 기능을 제공하지 않습니다.
