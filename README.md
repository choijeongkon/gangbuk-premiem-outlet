# 강북 프리미엄 아울렛 – 매장 소개 홈페이지 (초안)

네이버 검색·네이버 서치어드바이저 등록을 염두에 두고 만든 **1페이지 정적 사이트**입니다.
별도 서버나 프로그램 없이 파일만 올리면 동작합니다.

## 파일 구성

| 파일 | 역할 |
|---|---|
| `index.html` | 홈페이지 본문 (HTML + CSS + 최소 스크립트가 한 파일에 들어 있음) |
| `og-image.png` | 카카오톡·밴드 등에서 링크 공유할 때 뜨는 미리보기 이미지 (1200×630) |
| `robots.txt` | 검색 로봇 수집 허용 + 사이트맵 위치 안내 |
| `sitemap.xml` | 검색엔진에 알려 줄 페이지 목록 |
| `README.md` | 이 문서 (배포 전 확인 목록) |

## 페이지 구성

1. **헤더** – 매장명 고정 메뉴(모바일에서는 메뉴 숨김, 히어로 버튼으로 이동)
2. **히어로** – 매장명 / 한 줄 소개 / `스마트스토어 바로가기`·`오시는 길` 버튼 / 핵심 숫자 4개
3. **매장 소개(장점 4장)** – 연회비·회원권 없음 / 매일 새 상품 / 정가 대비 20~70% / 낱개·소분
4. **취급 품목(4분류)** – 가전·디지털 / 생활·주방 / 식음료 / 의류·잡화·캠핑
5. **매장 안내 & 오시는 길** – 주소·영업시간·전화·주차·대중교통 + 지도 자리 + 지도 앱 버튼
6. **온라인 채널** – 스마트스토어 / 밴드·카페 / 당근 동네업체
7. **문의 CTA** – 전화 문의 버튼
8. **푸터** – 상호·대표·사업자등록번호·통신판매업신고·주소·고객센터·이메일
9. **구조화 데이터(JSON-LD, schema.org `Store`)** – 검색엔진이 매장 정보를 이해하도록 추가

## 배포 전에 바꿔야 할 것 (확인 필요 표시)

페이지에서 노란 점선 상자(`[확인 필요: …]`)로 보이는 부분입니다. 모두 한 곳에 모아 두었습니다.

1. **주소** – 도로명 주소, 층·호수 (`index.html` 매장 안내 / 푸터 / JSON-LD `address`)
2. **영업시간·휴무일** – `영업시간` 행과 JSON-LD `openingHoursSpecification` (현재 예시값 월~토 12:00~19:00)
3. **전화번호** – `tel:` 링크 2곳(`href="tel:0000000000"`)과 표시 문구, JSON-LD `telephone`
4. **주차·대중교통 안내**
5. **스마트스토어 주소** – 채널 카드 `href="#"` → 실제 스마트스토어 URL
6. **밴드·카페 주소, 당근 비즈프로필 주소, 카카오톡 채널 주소**
7. **지도 링크** – 네이버 지도 / 카카오맵 버튼 `href="#"` → 매장 검색 URL
8. **사업자 정보** – 대표자명, 사업자등록번호, 통신판매업신고번호, 이메일
9. **상품 상태 등급·교환/환불 규정 문구** (매장 소개 섹션의 안내 상자)
10. **네이버 서치어드바이저 소유확인 코드** – `<!-- NAVER_SITE_VERIFICATION_HERE -->` 자리에
    `<meta name="naver-site-verification" content="발급코드">` 한 줄 추가 후 주석 제거

## 배포 주소

- 실제 서비스 주소: **https://choijeongkon.github.io/gangbuk-premiem-outlet/**
- 저장소: https://github.com/choijeongkon/gangbuk-premiem-outlet (public, `main` 루트, GitHub Pages)

> 저장소 이름이 `gangbuk-premiem-outlet`(premiem)으로 만들어져 있어 실제 주소도 이와 같습니다.
> 저장소 이름을 `gangbuk-premium-outlet`(premium)으로 바꾸면 주소가 `https://choijeongkon.github.io/gangbuk-premium-outlet/` 로 바뀌므로,
> 그때 `index.html`·`robots.txt`·`sitemap.xml` 의 주소 10곳을 함께 바꿔 다시 올려 주세요.

아래 5곳은 위 주소로 맞춰 두었습니다. 나중에 도메인을 바꾸면 이 5곳을 함께 바꿔 주세요.

- `index.html` 의 `<link rel="canonical">`
- `index.html` 의 `og:url`, `og:image`, `twitter:image`
- `index.html` 의 JSON-LD `url`, `image`
- `robots.txt` 의 `Sitemap:` 줄
- `sitemap.xml` 의 `<loc>` 2곳

> GitHub Pages를 쓰면 주소가 `https://아이디.github.io/저장소이름/` 형태라 뒤에 `/저장소이름/` 이 붙습니다. 그때는 위 주소들도 끝까지 맞춰 주세요. 개인 도메인을 붙이면 루트(`/`)로 쓸 수 있습니다.

## 배포 방법 (셋 중 하나)

1. **GitHub Pages (무료)** – 저장소에 이 폴더의 파일을 올리고 Settings → Pages → Branch `main` / root 선택. 몇 분 뒤 `https://아이디.github.io/저장소이름/` 로 열립니다.
2. **Netlify Drop (무료, 가장 쉬움)** – https://app.netlify.com/drop 에 폴더를 끌어다 놓으면 바로 주소가 생깁니다. 개인 도메인 연결도 무료.
3. **Vercel / Cloudflare Pages** – 같은 방식의 무료 정적 호스팅.

## 배포 후 네이버 검색 등록 순서

1. https://searchadvisor.naver.com 접속 → 사이트 추가 → 사이트 주소 입력
2. **소유확인**: `HTML 태그` 방식을 고르고 나온 `<meta name="naver-site-verification" ...>` 를 `index.html` 의 `NAVER_SITE_VERIFICATION_HERE` 자리에 붙여 넣은 뒤 다시 배포
3. 소유확인 완료 → **요청 > 웹 페이지 수집** 에서 대표 주소 수집 요청
4. **검색노출 > 사이트맵 제출** 에서 `sitemap.xml` 제출, `robots.txt` 자동 확인
5. 네이버 **스마트플레이스**(오프라인 매장)에도 상호·주소·전화·홈페이지 주소를 등록하면 지도·플레이스 영역에 함께 노출됩니다.

## 참고

- 폰트는 Pretendard(웹폰트) → Noto Sans KR → 시스템 고딕 순으로 자동 대체됩니다. 인터넷이 없어도 글자가 깨지지 않습니다.
- 아이콘은 이모지와 CSS만 사용해 외부 이미지 파일이 필요 없습니다.
- `href="#"` 로 남은 링크는 클릭 시 "준비 중" 안내창이 뜹니다. 실제 주소를 넣은 뒤에는 `index.html` 맨 아래 스크립트의 `a[href="#"][data-todo]` 부분을 지워도 됩니다.
- 상호에 '아울렛'이 들어가므로, 푸터에 "본 매장은 코스트코와 무관한 독립 운영 매장입니다." 문구를 넣어 두었습니다(상표 오인 방지).
