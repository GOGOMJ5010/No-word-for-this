# meomerch.com 수정 목록: 전 페이지 점검 결과

점검일: 2026-12-10
기준: `meo-strategy-expert-debate-report.md`에서 정한 방향
- 대상: 에이전시와 브랜드를 위한 맞춤 굿즈 스튜디오
- 태그라인: "Designed for one brand. Delivered on the date."
- 첫 프로젝트 최소 금액: $3k

점검 범위:
- 영문 사이트맵 82개 페이지 전부 내려받아 분석: 제목, 설명, H1, 구조화 데이터, 이미지, 단어 수, hreflang
- 데스크톱·모바일 스크린샷 6개 페이지
- 로딩 속도, 404 처리, 리디렉션, 다국어 사이트맵, 견적 폼, llms.txt

---

## 0. 한 줄 진단

**기술 기반은 좋은데, 사이트가 말하는 내용이 새 방향과 정반대입니다.**

지금 사이트는 첫 화면부터 이렇게 말합니다.
- "K-beauty 브랜드용 1달러 이하 사은품 공급업체"
- "AI 이미지"
- "모든 가격은 Quote"

에이전시 바이어가 "보이면 탈락"이라고 한 세 가지(AI 이미지, SNS 없음, 싸 보이는 가격)가 메인에 전부 있습니다.

### 그대로 지켜야 할 것 (잘 되어 있음)
- 82개 페이지 전부 제목·설명·H1 1개·구조화 데이터·OG 이미지가 있습니다.
- 로딩이 빠릅니다. 홈 LCP 0.86초, 510KB, WebP 이미지를 씁니다.
- 브레드크럼, 견적 리스트 담기, WhatsApp 버튼, 쿠키 동의, 스팸 방지 필드가 있습니다.
- `llms.txt`가 있고 AI 크롤러를 허용합니다. 견적 폼에 "AI assistant로 찾음" 항목도 있습니다.
- 원산지를 솔직하게 씁니다. "Partner factories in China", "Do you own the factory? No", 푸터의 "Goods are made in China and designed in Korea".
- 샘플, 품질, 배송, 규제(EU/UK/GCC) 설명 페이지가 꼼꼼합니다.

→ **틀(구조·SEO)은 유지하고, 메시지·이미지·가격 표현·사례·신뢰 요소를 바꾸는 작업입니다.**

---

## 1. 가장 먼저 고칠 것 (P0: 이게 안 되면 콜드메일을 보내면 안 됨)

### P0-1. 메인 포지셔닝이 K-beauty 사은품 업체로 되어 있음

| 위치 | 지금 | 바꿀 것 |
|---|---|---|
| 홈 `<title>` | ME,O \| Custom GWP and merch for K-beauty brands abroad | ME,O \| Custom merch studio for agencies and brands |
| 홈 H1 | Custom gifts for K-beauty brands | **Designed for one brand. Delivered on the date.** |
| 홈 부제 | Gift-with-purchase (GWP) and merch, designed in Korea and checked… | Custom merch for brand activations, events and launches. Designed in Korea, made by vetted partners in China, checked by our own team in Yiwu. |
| 홈 버튼 2 | Browse by budget | See our work |
| 버튼 아래 문구 | Selected items start at 100 pcs. | Projects from $3k · Planned 10–14 weeks · Express from 4 weeks |
| "Short answer" 박스 | "…BIGPIE C&T Co., Ltd., a Korean K-beauty exporter… a canvas pouch costs $2.2 at 100 pcs and $0.7 at 1,000 pcs." | K-beauty exporter 문구와 $0.7 예시를 삭제하고 새 포지셔닝 문장으로 교체 (아래 3장) |
| 홈 메타 설명 | K-beauty 중심 | 에이전시·이벤트·런칭 중심 |
| "Who we work with" 순서 | ① K-beauty distributors ② Creators ③ Companies | **① Agencies (experiential, events, exhibitions) ② Brands (launches, VIP kits) ③ Creators** |
| "How ME,O works" 3번째 | With your K-beauty order: pilot on request (화장품 주문과 같이 배송) | **삭제.** 화장품 수출과 관계없다고 하신 방향과 정면으로 충돌합니다. |
| "Process" 5단계 | "or with your BIGPIE cosmetics order (pilot on request)" | 삭제 |
| 숫자 박스 | 53 projects / 70 item types / **29+ countries reached with cosmetics samples / 430+ cosmetics buyers** | 화장품 수치 2개를 삭제합니다. 대신 "Projects delivered on the agreed date: X/Y", "Countries shipped to: N" 같은 미오 자체 수치를 넣습니다. 실제 데이터가 필요합니다. |

**K-beauty 언급이 많은 페이지 (페이지당 횟수):**

| 페이지 | 언급 수 | 처리 |
|---|---|---|
| gwp-for-k-beauty | 87 | 아래 참고 |
| guides/plan-gwp-for-a-k-beauty-launch | 43 | 아래 참고 |
| home | 26 | 위 표대로 수정 |
| about | 12 | 수정 |
| work, products, price-guide 및 가이드 대부분 | 10 | 공통 문구로 보입니다. 푸터나 사이드 블록을 한 번에 바꾸면 됩니다. |

- `/gwp-for-k-beauty/`
  - 지우지는 않습니다. 실제 뷰티 브랜드 사례(스킨쿨러, 괄사 등)가 있기 때문입니다.
  - 이름을 **"Merch and GWP for beauty brands"**로 바꾸고, 메뉴에서 3순위로 내립니다.
  - "화장품 주문과 같이 배송" 부분은 삭제합니다.
- `/guides/plan-gwp-for-a-k-beauty-launch/`: "Plan merch for a beauty launch"로 일반화합니다.

### P0-2. AI 이미지가 신뢰를 깎음

| 위치 | 지금 | 바꿀 것 |
|---|---|---|
| 홈 히어로 | 핑크 곰 + 모델, "Campaign visual · AI-generated" | **실제 제작물 사진.** 예: 실제 봉제 인형, 키캡 키링, 자수 후디를 한 프레임에 놓은 스튜디오 컷. 가능하면 팝업·행사 현장에서 쓰이는 사진. |
| 홈 카테고리 카드 8개 | "Illustrative · AI" | 각 카테고리의 실제 제작물 사진 |
| 홈·Work "Made for beauty brands" | **"AI re-shot from original photo"** (스킨쿨러, 괄사, 마스크 브러시, 더마롤러) | **원본 사진으로 되돌립니다.** 포트폴리오를 AI로 다시 찍었다는 표시는 "실제 결과물이 아닐 수 있다"로 읽힙니다. 원본 화질이 낮으면 샘플을 재촬영합니다. |
| 홈 중간·하단 "Campaign visual · AI-generated" 2장 | AI | 실제 사진으로 바꾸거나 삭제 |
| OG 이미지 (`/og/hero-campaign.jpg`) | AI 히어로 | 실제 제작물 콜라주. 링크드인과 메일 미리보기에 뜨는 이미지입니다. |
| About 이미지 (`camp-flower-hill`) | AI | 팀, 사무실, 이우 검수 현장 사진 |

**원칙:** AI 이미지는 "컨셉 시안 예시"처럼 AI라는 게 오히려 맞는 자리에서만 씁니다. 제작물과 사례에는 쓰지 않습니다.
**참고:** 국내 사이트 me-o.kr에 원본 사진이 있으면 그걸 먼저 씁니다.

### P0-3. 가격 표현이 "싼 사은품"을 가리킴

| 위치 | 지금 | 바꿀 것 |
|---|---|---|
| 홈 "GWP by budget" | Everyday gifts *Under $1*, VIP kits *$1–2* | **"Typical projects"** 블록으로 교체: VIP launch kit (200 sets, $15–40/set), Event giveaway (500 pcs, $5–12/pc), Character plush run (300 pcs, $8–20/pc). 수치는 실제 원가로 확정해야 합니다. |
| 홈 "Six GWP staples, priced by quantity" 표 | 캔버스 파우치 $0.7, 미러 $0.5 | 홈에서는 삭제합니다. `/price-guide/`에는 남기되 맨 위에 "Projects from $3k" 안내를 넣습니다. |
| 카테고리 카드 | "from $0.5 at 1,000 pcs" | "from 100 pcs · sample in X days"로 바꾸거나 가격 삭제 |
| 메뉴 "Under $1 GWP" 카드, `/guides/under-1-dollar-gwp-ideas/` | 1달러 이하 강조 | 메뉴와 홈에서 뺍니다. 가이드 글은 검색 유입용으로 두되 내부 링크를 줄입니다. |
| 견적 폼 수량 | 100–499 / 500–999… | 수량은 그대로 두고 **예산 항목을 추가**합니다(5장). |

### P0-4. 히어로 카테고리 상품 페이지가 전부 "Quote"

플러시 키링 페이지(봉제는 히어로 카테고리)의 MOQ, 단가, 샘플 기간, 생산 기간이 **8칸 모두 "Quote"**입니다. 바이어 입장에서는 정보가 하나도 없는 페이지입니다.

가격이 공개되지 않은 14개 페이지:
- 봉제 키링, 퍼즐 키링
- 머그, 텀블러, 코스터
- 우산, 담요, 니트 담요
- 후디, 양말, 명찰
- 아크릴 펜, 마우스패드, 스킨쿨러

이 중 상당수가 히어로 품목이거나 미국 관세 중립 품목입니다.

**각 페이지에 넣을 것:**
- **가격 범위:** 예) "Typical: $4–9 per piece at 300 pcs, depending on size and parts"
- **MOQ:** 예) "from 100 pcs per design"
- **샘플 기간:** 예) "15–20 days", 생산 기간 예) "25–35 days"
- **총 리드타임:** 예) "Planned track: 10–14 weeks door to door"
- **"Not available on Express track"** 표시 (봉제·키캡·몰드 제품)
- **실제 제작 사례 2~3개:** 링크와 수량 포함
- **소재·옵션 표:** 원단 종류, 충전재, 자수/프린트, 태그, 포장
- **시험:** 이미 잘 되어 있음. EN 71/UKCA/CPSIA 비용 범위를 추가합니다.

구조화 데이터: 이 14개 페이지는 `Product` 스키마가 없습니다. 가격 범위를 넣을 때 `Product` + `AggregateOffer`(lowPrice/highPrice)를 같이 넣습니다.

### P0-5. 사례 상세 페이지가 없음 (가장 큰 결핍)

`/work/`는 46개 카드가 한 페이지에 있고, 각 카드는 사진 1장과 한 줄 설명뿐입니다. 개별 사례 URL이 하나도 없습니다.

에이전시가 보고 싶은 것은 "이 회사가 우리 같은 프로젝트를 날짜 안에 해냈는가"인데, 그 근거가 없습니다.

**사례 상세 페이지 3~6개를 새로 만듭니다** (`/work/<slug>/`). 템플릿:

1. **한 줄 요약:** 예) "300 character plush keyrings for a creator pop-up in Seoul, delivered 3 days early"
2. **고객:** 브랜드명 또는 익명(예: "A UK skincare brand"). NDA 고객은 익명으로 씁니다.
3. **브리프:** 무엇을, 언제까지, 어떤 제약으로
4. **디자인:** 원본 디자인 파일 → 시안 → 샘플 1차 → 수정 → 최종. 사진 4~6장.
5. **숫자:** 수량, 품목 수, 샘플 라운드, 총 기간(주), 약속일 대비 도착일
6. **검수:** QC 사진, 발견한 불량과 처리 방법. 이게 "ME,O Standard"의 증거가 됩니다.
7. **결과:** 행사 사진, 판매 수량이나 완판 여부, 고객 코멘트
8. **CTA:** "Planning something similar? Send your brief."

`/work/` 목록 페이지는 상단에 "Featured case studies" 3개를 크게 두고, 그 아래에 기존 46개 그리드를 유지합니다.

필터는 지금 제품 유형 기준(Beauty, Bags…)입니다. 여기에 **용도 필터**를 추가합니다: Pop-up / Event & exhibition / VIP & launch kit / Creator merch / Corporate gift.

### P0-6. 사회적 증거가 0

| 항목 | 지금 | 바꿀 것 |
|---|---|---|
| 고객 후기 | 82개 페이지 중 0개 | 사례마다 1~2문장 고객 코멘트. 국내 고객도 괜찮고, 번역하면 됩니다. |
| 고객 로고 | 없음 | 허락받은 고객 로고 줄(6~10개). 사진 속에 이미 Genabelle, dinsee, Miracle Baby 등이 보이므로, 이들에게 사용 허락을 받으면 됩니다. |
| SNS 링크 | **0개** (Instagram, LinkedIn 없음) | 헤더나 푸터에 Instagram과 회사 LinkedIn 페이지를 연결합니다. 최소 9~12개 실물 게시물이 올라간 뒤에 링크합니다. |
| 언론 | About에 한국어 기사 2건 | 유지합니다. 영어 요약 한 줄을 추가합니다. |
| 수치 | 화장품 수출 수치 | 미오 자체 수치(P0-1 참고) |

### P0-7. 리드타임 약속이 없음

지금은 "Samples 5–25 days, bulk 10–45 days"처럼 범위만 있고, **문앞까지 총 몇 주인지**가 어디에도 없습니다.

- **두 트랙을 사이트 전체에 공개합니다:**
  - **Planned:** 맞춤 제작 전 품목, 10–14주 door to door, 해상 운송
  - **Express:** 기존 형태에 인쇄만 하는 5개 품목(캔버스 파우치, 에코백, 타폴린 백, 원목 브러시, 사각 거울), from 4 weeks, 항공, 추가 요금 있음, UK·UAE·SG 한정
- `/process/`와 각 상품 페이지에 총 주 수를 표시합니다.
- 홈에 **"Count back from your event date"** 계산기를 둡니다: 행사일을 입력하면 "브리프 마감일", "샘플 승인 마감일"이 나옵니다. 가이드 `/guides/gwp-timeline-count-back/`이 이미 있으니 그 로직을 위젯으로 만들면 됩니다.
- 춘절 기간 안내 배너를 둡니다(2027년 춘절 2/6 전후). 해당 기간 주문 마감일을 표시합니다.

---

## 2. 새로 만들어야 할 페이지 (P1)

| URL(안) | 목적 | 핵심 내용 |
|---|---|---|
| **/for-agencies/** | 콜드메일 링크의 착지 페이지 | 에이전시가 원하는 것만 담습니다: 48시간 컨셉+개산가, 화이트라벨·NDA, DDP 견적, 주간 업데이트, QC 리포트, 겹치는 업무 시간 WhatsApp, 결제 조건, 사례 3개, 브리프 폼. 지금 `/corporate-gifts-and-event-kits/`와 `/merch-for-creators/`에 나뉜 내용을 모아 재구성합니다. |
| **/studio/** (또는 /design/) | "디자인을 하는 회사"라는 증거 | 디자이너 소개(사진, 이름, 경력, 대표작), 디자인 과정(무드보드 → 시안 2안 → 디테일 도면 → 샘플), 실제 시안 vs 완성품 비교 |
| **/standard/** (ME,O Standard) | 프리미엄을 운영 조항으로 증명 | 샘플 2라운드, 골든 샘플, 소재 사양서, AQL 1.5/2.5, 바늘 검출, 선적 전 QC 리포트, 승인 후 잔금, 카테고리별 공장 2곳, 금형은 ME,O 소유. 기존 `/quality/`와 `/samples/`를 묶는 허브 페이지입니다. |
| **/pricing/** (또는 /price-guide/ 개편) | 가격 투명성 | Studio Pilot $3k~, Studio $5k~, 디자인비와 차감 규칙, 샘플 유료·차감, 수정 2회, 선금 50%·잔금 QC 승인 후, 재주문 조건, 견적 유효 14일과 관세 조항, 예시 프로젝트 3개 |
| **/lead-times/** | 일정 약속 | Planned와 Express 비교표, 행사일 역산 계산기, 춘절 일정 |
| **/work/<slug>/** ×3~6 | 사례 (P0-5) | 위 템플릿 |
| **/material-kit/** | 실물 소재 키트 신청 | 원단 스와치, 자수 샘플, 아크릴·키캡 샘플, 가격대 카드. "브리프를 보내주신 에이전시에 무료 발송" |
| **/white-label/** | 에이전시의 걱정 해결 | 무지 포장, ME,O 로고 미노출, 에이전시 이름으로 납품, NDA 템플릿 다운로드 |
| **/us/** (2차 시장) | 미국 관세 중립 품목 | 봉제, 텀블러, 우산만 DDP. "Tariff-aware sourcing" 설명. 견적 유효기간과 관세 조정 조항. |
| **커스텀 404** | 아래 기술 항목 참고 | |

---

## 3. 페이지별 상세 수정

### 3-1. 홈 (/) 새 섹션 순서

1. **히어로:**
   - H1: "Designed for one brand. Delivered on the date."
   - 부제: 원산지 문장
   - 버튼: [Send a brief] [See our work]
   - 아래 한 줄: "Projects from $3k · Planned 10–14 weeks · Express from 4 weeks"
   - 실제 사진
2. **고객 로고 줄** (허락받은 6~10개)
3. **Featured work 3개:** 사례 상세 페이지로 연결. 숫자(수량·주 수·도착일) 표시.
4. **What we make best:** 히어로 3카테고리(봉제·캐릭터 / 자수·니트 / 아크릴·키캡)만 크게. 나머지는 "All 70 items" 링크.
5. **How a project runs (ME,O Standard):**
   - Brief → 48h concepts + estimate → paid sample (credited) → golden sample → bulk + AQL → QC report → ship DDP
   - 각 단계에 걸리는 일수 표시
6. **Two tracks:** Planned / Express 비교 카드
7. **Typical projects와 가격 범위:** P0-3 참고
8. **Who we work with:** Agencies → Brands → Creators
9. **Honest origin 블록:** "Designed in Korea · Made by vetted partners in China · Checked by our own team in Yiwu". 이우 검수팀의 실제 사진.
10. **FAQ 4개:**
    - Minimum project?
    - How long?
    - Do you own the factory? (지금 답변 유지)
    - Can you work white-label under NDA?
11. **최종 CTA:** "Tell us your event date" + 브리프 폼으로 이동

**"Short answer" 박스** (AI 검색 요약용이라 유지하되 내용 교체, 영문):
> ME,O is a custom merch studio for agencies and brands, run by BIGPIE C&T Co., Ltd. (Bucheon, Korea). We design each project in Korea, produce it with vetted partner factories in China, and our own team in Yiwu checks every bulk order against the approved golden sample before it ships. Projects start from $3k; custom items take 10–14 weeks door to door, and selected print-only items ship in about 4 weeks.

### 3-2. 메뉴 구조

지금:
- Products
- Solutions & work
- How it works
- Learn
- [Request a quote] [WhatsApp] [EN]

바꿀 것:
- **Work** (사례가 맨 앞)
- **For agencies / For brands / For creators**
- **Studio** (디자인·ME,O Standard·Lead times·Pricing)
- **Products**
- **Learn**
- 버튼 문구: **[Send a brief]**, 그리고 [WhatsApp]

"Request a quote"는 단가 견적처럼 들립니다. "Send a brief"는 프로젝트 의뢰로 들립니다.

### 3-3. About (/about/)

| 지금 | 바꿀 것 |
|---|---|
| H1 "Korean-designed merch, checked before it ships" | 유지해도 됩니다. 또는 "A small studio that designs, makes and checks merch for one brand at a time." |
| "Our parent company" 섹션의 화장품 수출 수치 29+ / 430+ | **삭제** 또는 한 줄로 축소: "ME,O is run by BIGPIE C&T Co., Ltd., a Korean trading company founded in 20XX." |
| "Who you talk to": 해외영업 이름만 있음 | **팀 소개:** 대표, 디자이너, 이우 QC 담당. 사진, 이름, 역할, LinkedIn 링크. 시안 담당자와 QC 담당자를 실명으로 보여주는 것이 신뢰 요소입니다. |
| 사진: AI | 사무실, 디자인 작업, 이우 검수 현장 |
| (없음) | **회사 정보 박스:** 사업자등록번호, 설립연도, 주소(부천·이우), 대표자. 해외 바이어가 거래처 등록할 때 필요합니다. |
| (없음) | 언론 2건에 영어 한 줄 요약 추가 |

### 3-4. 솔루션 페이지 3개

| 페이지 | 지금 | 바꿀 것 |
|---|---|---|
| /corporate-gifts-and-event-kits/ | 회사·행사 키트. 내용 좋음 | /for-agencies/로 흡수하거나, "Event & exhibition merch"로 이름을 바꿉니다. 박람회 부스 굿즈, 앰배서더 키트 섹션을 추가합니다. |
| /merch-for-creators/ | "creators and agencies in the UK and EU" | 크리에이터 전용으로 정리하고, 에이전시 내용은 /for-agencies/로 옮깁니다. |
| /gwp-for-k-beauty/ | K-beauty 87회 | "Merch and GWP for beauty brands"로 일반화(P0-1) |

### 3-5. 상품 목록·카테고리 (/products/…)

- 목록 상단에 "Our strongest categories" 3개를 고정합니다.
- 카테고리 카드의 "Illustrative · AI" 이미지를 실물로 바꿉니다.
- 각 상품 카드에 Express 가능 여부 배지를 답니다.
- 70개 중 **"날짜 보장 10개 품목"에 배지**를 답니다(대표님이 품목을 정해야 합니다).
- 나머지 품목은 그대로 두되, 홈과 메일에는 노출하지 않습니다.

### 3-6. 상품 상세 (45개)

공통 추가 사항:
- 총 리드타임(주)과 트랙
- 가격 범위(P0-4)
- 이 품목으로 한 실제 사례 링크
- 소재·옵션 표
- **시장별 시험 비용 범위:** EN 71, UKCA, CPSIA, 식품 접촉
- "Add to quote list" 버튼은 유지

미국 관세 중립 품목(봉제, 텀블러, 우산) 페이지에는 "US: DDP available" 표시를 추가합니다.

### 3-7. 견적 폼 (/quote/)

지금 폼 항목:
- 회사, 이름, 국가, 유형, 이메일, WhatsApp
- 카테고리, 수량, in-store date, 항구, 인코텀즈
- 파일 링크, 메시지, 유입 경로, 동의

수정할 것:

| 항목 | 지금 | 바꿀 것 |
|---|---|---|
| 제목 | Request a GWP or merch quote | **Send us your brief** |
| "You are a" 순서 | Distributor or importer가 첫 번째 | **Agency (experiential / events / PR)**를 첫 번째로. Brand, Creator, Company, Other 순 |
| 날짜 | In-store date (소매 용어) | **Event / launch date**(필수) + "Is this date fixed?" (Yes / Flexible) |
| **예산** | 없음 | **Total budget (USD):** under $3k / $3–5k / $5–10k / $10–25k / $25k+ |
| **프로젝트 유형** | 없음 | Pop-up / Event or exhibition / VIP or launch kit / Creator merch / Staff or client gift |
| **품목 수** | 없음 | Number of different items (1 / 2–3 / 4+) |
| **화이트라벨·NDA** | 없음 | "We need white-label packing / an NDA" 체크박스 |
| 파일 | 링크만 가능 | 파일 업로드(10MB): 로고, 레퍼런스, 브리프 PDF |
| 인코텀즈 | EXW/FOB/CIF/DAP/DDP | 기본값을 **DDP (delivered, duties paid)**로. 에이전시는 대부분 DDP를 원합니다. |
| 접수 후 안내 | "24시간 안에 단가·MOQ·리드타임 답변" | "Qualified briefs get **2 concepts and an estimated delivered price within 48 hours** (business days). Final price in 5 business days." |
| 제출 후 | 메일 앱·WhatsApp 열기·텍스트 복사 중 선택 | **폼이 서버로 바로 접수되게** 합니다. 지금은 사용자가 메일이나 WhatsApp으로 다시 보내야 하는 구조라 이탈이 생깁니다. 접수하면 자동 회신 메일에 룩북 PDF와 사례 3개 링크를 보냅니다. |
| 예산이 $3k 미만이면 | – | 안내 문구: "For orders under $3k we can suggest ready-made Express items" 또는 정중한 거절 안내 |

### 3-8. 가이드 (/guides/)

- **유지:** 일정 역산, EU/UK 규제, 견적에 보낼 것, MOQ와 단가, 계절별 마감일, 키링 비교. 모두 좋은 글입니다.
- **수정:** K-beauty 런칭 가이드는 뷰티 런칭으로 일반화합니다. 1달러 이하 가이드는 내부 링크를 줄입니다.
- **새로 쓸 글 (에이전시 검색어용):**
  1. How far ahead to order merch for a trade show booth (with a count-back table)
  2. Custom plush for brand activations: MOQ, safety testing, lead time
  3. VIP / influencer seeding kits: what goes in, cost per set, timeline
  4. US tariffs on custom merch made in China (2027): which items are hit, which are not. USITC 확인 데이터가 있어 바로 쓸 수 있습니다.
  5. GPSR for event giveaways in the EU: what agencies must check
  6. White-label merch production for agencies: how it works
  7. Seoul pop-up merch: what overseas brands order. 서울 팝업 시장 데이터를 활용합니다.

### 3-9. 정책·조건 페이지

- `/terms/`: 새 결제 조건을 반영합니다.
  - 선금 50%, 잔금은 QC 승인 후 선적 전
  - 두 번째 주문부터 조건부 30일 지급
  - 샘플 유료·차감, 수정 2회
  - 견적 유효 14일과 관세 조정 조항
  - 디자인비 차감 규칙
- `/shipping/`: DDP를 기본으로 합니다. UK EORI와 GPSR 책임자 정보를 확보하면 추가합니다.
- `/compliance/`: 시험 비용 범위를 추가합니다.

---

## 4. 기술·SEO 수정 (P1~P2)

| 항목 | 지금 | 바꿀 것 | 우선 |
|---|---|---|---|
| **404 페이지** | 없는 주소로 가면 **AWS S3 XML 에러(403)**가 뜹니다 | CloudFront 커스텀 에러 응답으로 404.html을 띄웁니다(상태 코드 404, 홈·작업·브리프 링크 포함) | P1 |
| **non-www 주소** | `https://meomerch.com/`이 200으로 그대로 열립니다(canonical은 www) | www로 **301 리디렉션**. http→https→www 체인도 한 번에 처리합니다. | P1 |
| **다국어** | 25개 언어, 그런데 언어별로 **16개 페이지만** 번역(영어는 82개). 상품 상세·가이드는 번역 없음 | 1차 시장(UK, UAE, SG, US)은 모두 영어입니다. **EN + KO만 유지**하고, 나머지 23개 언어는 전체 번역 전까지 언어 선택기에서 빼고 noindex 처리합니다. 반쪽 번역은 품질 신호를 떨어뜨리고 유지 비용만 듭니다. 나중에 아랍어(UAE)와 일본어를 검수 번역으로 추가합니다. | P1 |
| **llms.txt / llms-full.txt** | "K-beauty exporter", 화장품 수치, 1달러 가격 중심 | 새 포지셔닝, 가격 정책, 트랙, 사례 링크로 다시 씁니다. AI 검색이 지금 잘못된 정보를 학습하고 있습니다. | **P0** |
| 구조화 데이터 | 상품 14개에 `Product` 없음 | 가격 범위와 함께 `Product` + `AggregateOffer` 추가. 사례 페이지는 `CreativeWork` 또는 `Article`. 홈 `Organization`에 `sameAs`(Instagram, LinkedIn) 추가. | P2 |
| 이미지 alt | 홈 5개, /process/ 5개 alt 없음 | 장식이면 `alt=""`를 명시하고, 아니면 설명을 넣습니다 | P2 |
| OG 이미지 | AI 히어로 / 기본 이미지 | 실제 제작물. 사례 페이지마다 개별 OG 이미지. | P1 |
| 사이트맵 | 사례 상세 URL 없음 | 새 페이지들을 추가합니다 | 새 페이지와 함께 |
| 모바일 히어로 | 이미지가 첫 화면을 다 차지하고 **H1이 화면 아래로 밀립니다** | 모바일에서는 H1과 버튼을 먼저 보이고 이미지를 아래로 내리거나 높이를 줄입니다 | P1 |
| 속도 | 홈 LCP 0.86초, 510KB | 유지. 실사 이미지로 교체해도 WebP와 480px 썸네일 규칙을 지킵니다. | – |
| 분석 | GA4 + `whatsapp_click` 이벤트만 | 이벤트를 추가합니다: `brief_submit`, `email_click`, `pdf_download`, `case_view`, `calendar_book`. **LinkedIn Insight Tag**(에이전시 리타기팅, 쿠키 동의 연동). UTM 규칙: 콜드메일 `utm_source=outbound&utm_campaign=uk-agencies-01`. | P1 |
| 리드 관리 | 폼이 메일 발송 API로 감 | 무료 CRM(HubSpot Free 등)으로 연결합니다. 리드 점수(예산, 날짜, 유형)를 매겨 48시간 컨셉 대상인지 자동 표시합니다. | P1 |
| 미팅 예약 | 없음 | "Book a 20-min call" 예약 링크. 영국·두바이·싱가포르와 겹치는 시간대만 엽니다. | P2 |
| 연락처 | 개인 휴대폰 번호(+82-10-…) 노출 | 업무용 WhatsApp Business 번호로 분리하고, 응답 시간대를 KST와 GMT로 같이 표시합니다 | P2 |
| 가격표 PDF | 단가표 | 룩북 + 프로젝트 가격 범위 + ME,O Standard 1장으로 다시 만듭니다 | P1 |

---

## 5. 사이트 전체에서 서로 맞지 않는 문구 (함께 정리)

| 충돌 | 위치 | 정리 |
|---|---|---|
| "K-beauty exporter의 서비스" ↔ 화장품 수출과 무관 | 홈, About, llms.txt | 화장품 언급 삭제 |
| "Selected items start at 100 pcs" ↔ 프로젝트 최소 $3k | 홈, FAQ | "MOQ from 100 pcs per design; projects from $3k" |
| "We reply within 24 hours with prices" ↔ 48시간 컨셉 + 5일 확정가 | 홈, 견적 폼, 푸터 | "We reply within 1 business day. Qualified briefs get 2 concepts and an estimate within 48 hours." |
| "A mockup is available on request" ↔ 디자인 스튜디오 | 홈 Process 2단계 | "2 concepts within 48 hours for qualified briefs" |
| "Sample 5–25 days, bulk 10–45 days" ↔ 총 10–14주 | 홈, /process/ | 총 주 수를 함께 표기 |
| "Designed in Korea" (좋음) ↔ AI 이미지 | 전체 | 실사로 교체 |
| 화이트라벨 가능 여부 언급 없음 | – | /white-label/ 페이지와 FAQ 추가 |

---

## 6. 대표님이 준비해 주셔야 할 것 (제가 대신 만들 수 없는 것)

| 자료 | 어디에 쓰나 | 우선 |
|---|---|---|
| 실제 제작물 원본 사진 (me-o.kr 원본 포함), 없으면 대표 품목 10~15개 재촬영 | 히어로, 카테고리, 사례, OG | **P0** |
| 사례 3~6건 상세: 브리프, 수량, 기간, 약속일과 도착일, 시안→샘플→완성 사진, QC 사진, 행사 사진 | 사례 상세 페이지 | **P0** |
| 고객 코멘트 1~2문장, 로고·이름 사용 허락 | 후기, 로고 줄 | **P0** |
| 팀 사진·이름·역할 (대표, 디자이너, 이우 QC) | About, /studio/ | P1 |
| 이우 검수 현장 사진·영상, 실제 QC 리포트 샘플 1부(가림 처리) | /standard/ | P1 |
| 히어로 품목 가격 범위 (봉제·자수·아크릴 등 14개) | 상품 상세 | **P0** |
| 날짜 보장 10개 품목 선정 | 배지, 메일 | **P0** |
| 사업자등록번호, 설립연도 | About 회사 정보 | P1 |
| Instagram·회사 LinkedIn 계정 (게시물 9~12개) | 헤더·푸터 링크 | P1 |
| 사이트 소스 접근 권한 (저장소 또는 CMS) | 아래 참고 | – |

---

## 7. 작업 순서 제안

**1주차 (P0 텍스트):**
- 홈 문구 교체
- K-beauty와 화장품 수치 삭제
- llms.txt 재작성
- 가격 표현 교체
- 견적 폼 항목 추가
- 리드타임 2트랙 표기

**2~3주차 (P0 비주얼·증거):**
- 실사 사진 교체
- 사례 상세 3개
- 고객 로고와 후기
- 히어로 품목 가격 범위

**3~4주차 (P1):**
- /for-agencies/, /standard/, /pricing/, /lead-times/
- 404, www 리디렉션, 다국어 정리
- 분석 이벤트, CRM

**4주차 이후:** 아웃바운드 시작(전략 보고서의 90일 계획). 가이드 7편은 주 1편씩 씁니다.

---

## 부록: 점검 데이터

- 영문 페이지 82개 전부 200 응답
- 제목 길이 20~62자, 메타 설명 136~165자: 정상
- H1: 모든 페이지 1개
- 홈 성능: 요청 24개, 510KB, LCP 856ms. /work/ 536KB, LCP 956ms.
- hreflang: 16개 페이지에만 26개(25개 언어 + x-default), 나머지 66개 페이지는 2개뿐
- 언어별 사이트맵: ko, ja, de, fr, ar, th, ms 모두 16개 URL
- 없는 주소 응답: CloudFront/S3 403, `application/xml`
- `https://meomerch.com/`: 200(리디렉션 없음), canonical은 www
- SNS 링크: 82개 페이지 전부 0개
- 후기·testimonial 문구: 0개 페이지
