# VIVEKA INVEST 홈페이지 v2

## 개편 방향
첨부된 `Viveka_Investment_Proposal_v38.pptx`의 브랜드 언어와 투자전략을 기준으로 기존 홈페이지를 개편했습니다.

- 브랜드 핵심: DISCERN · CONCENTRATE · COMPOUND
- Viveka(विवेक)의 의미: 본질과 소음을 구분하는 분별의 지혜
- 운영 철학: Enter at Dawn. Exit in the Applause.
- 투자전략: Track 1(Trend Following) + Track 2(Bottom-Out)
- 자산배분 제안: Track 1 42% / Track 2 28% / Cash 30%
- 이익배분 제안: 회수 수익 50% 배분 / 50% 재투자
- 성과보수 제안: 운용보수 0%, 트랙별 배분 금액의 20%

## 파일 구성
- `index.html`: 홈페이지 콘텐츠 및 구조
- `style.css`: 디자인, 색상, 반응형 레이아웃
- `script.js`: 모바일 메뉴 및 연도 표시
- `assets/favicon.svg`: 파비콘

## Cloudflare Pages 배포
1. 압축을 해제하고 파일을 GitHub 저장소 루트에 업로드합니다.
2. Cloudflare Dashboard → Workers & Pages → Pages 프로젝트로 이동합니다.
3. GitHub 연동 프로젝트라면 변경사항을 push하면 자동 배포됩니다.
4. 직접 업로드 방식이라면 Cloudflare Pages의 새 배포에서 이 폴더의 파일을 업로드합니다.

## 배포 전 확인 사항
- `index.html`의 `ceo@vivekainvest.com`이 실제 운영 이메일 주소인지 확인하세요.
- 법인명, 사업장 주소, 대표자, 금융 관련 인허가·등록 정보 등은 확인된 사실만 추가하세요.
- 개인정보 수집 기능이나 문의 폼은 포함되어 있지 않습니다.
- 기존 로고 원본 파일은 제공되지 않아 텍스트 기반 V 심볼을 유지했습니다. 원본 로고가 있으면 교체할 수 있습니다.

## 중요
본 홈페이지는 투자 제안서의 철학과 전략을 소개하는 정적 웹사이트입니다. 투자 성과 또는 원금 보전을 보장하지 않으며, 실제 운용과 수수료·배분 조건은 관련 법령 및 개별 계약에 따라 확정되어야 합니다. 게시 전 법률·규제 및 사실관계 검토를 권장합니다.
