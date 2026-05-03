# OnStyle (온스타일) — 맞춤형 코디 지원 플랫폼

<video src="https://github.com/jaeuk2274/OnStyle/releases/download/v1.0/default.mp4" controls width="100%"></video>

## 1. 프로젝트 개요

| 항목 | 내용 |
|------|------|
| **프로젝트명** | 온스타일 (OnStyle) — 여성 패션 쇼핑몰 연계 맞춤형 코디 지원 시스템 |
| **진행 기간** | 2017 |
| **진행 배경** | 2017 SW 재능기부 챌린지 (과학기술정보통신부 · IITP 주관 ICT 과제) |
| **성과** | 1차 기획/제안 → 2차 사업계획서·PT·개발역량 검증(개발·사업비 지원 선정) → 3차 최종 결과 발표 **전국 8위권 내 선발** |
| **서비스 내용** | 실제 운영 여성 패션 쇼핑몰("미스봄")을 기반으로 한 **가상코디 · 1:1 코디 요청 · 코디 공유 커뮤니티 · 커머스** 통합 플랫폼 |
| **주요 담당 역할** | **나의 옷장, 가상코디 에디터, 1:1 코디 요청/답변 기능 주도 개발** |

> 본 저장소는 2017년 프로젝트 진행 당시 별도 서버에서 버전 관리하던 소스코드를 아카이브 형태로 정리한 레포지토리입니다.

![2017_OnStyle_평가](2017_OnStyle_평가.png)

---

## 2. 기술 스택

| 영역 | 기술 |
|------|------|
| **Backend** | Java, Spring MVC, MyBatis, Maven, Apache Tomcat |
| **Database** | MySQL |
| **Web Frontend** | JSP / JSTL, HTML5 Canvas, jQuery, Bootstrap, Ajax |
| **Mobile (Hybrid)** | Android, Apache Cordova, jQuery Mobile |
| **연동 / 공통** | KG이니시스 표준결제(INIStd, SHA-256 서명), CORS Filter, SLF4J / Log4j |

---

## 3. 시스템 아키텍처 및 구조

사용자 웹(`consmr`), 관리자 백오피스(`admin`), 모바일 하이브리드 앱 API(`app`)를 도메인 단위로 분리하여 단일 플랫폼 서버에서 통합 제공하는 구조로 설계했습니다.

```mermaid
flowchart LR
    Web["사용자 웹 (JSP / Canvas)"] --> Server
    Admin["관리자 백오피스 (JSP)"] --> Server
    App["모바일 앱 (Cordova Hybrid)"] -->|"Ajax / JSON (CORS)"| Server

    subgraph Server["OnStyle 통합 서버 (Spring MVC + MyBatis)"]
        Consmr["consmr 도메인<br/>(회원 / 상품 / 주문 / 코디)"]
        AdminDomain["admin 도메인<br/>(고객 / 상품·진열 / 주문 / 코디관리)"]
        AppAPI["app 도메인<br/>(모바일 JSON API)"]
        Common["common<br/>(CORS / 페이징 / 공통 유틸)"]
    end

    Server --> DB[("MySQL DB")]
    Server --> Storage[("이미지 파일 스토리지")]
    Server --> PG["KG이니시스 결제 모듈"]
```

### 소스 디렉토리 구조

```text
Onstyle0.4/
├── onStyle/                          # 메인 플랫폼 서버 (Spring MVC + MyBatis)
│   ├── pom.xml
│   └── src/main/
│       ├── java/net/su/
│       │   ├── consmr/               # 사용자 도메인 (codi, login, main, mem, ordr, prodct)
│       │   ├── admin/                # 관리자 도메인 (codi, main, mem, ordr, prodct, store)
│       │   ├── app/                  # 모바일 앱 API 도메인
│       │   └── common/               # 공통 모듈 (CORS Filter, 페이징, 보안 유틸)
│       ├── resources/
│       │   └── mybatis/sql/          # 도메인별 MyBatis SQL 매퍼 (consmr / admin / app)
│       └── webapp/WEB-INF/views/     # 사용자(consmrView) / 관리자(adminView) 뷰
├── MainActivity/                     # Android Cordova 하이브리드 앱
└── CordovaLib/                       # Cordova 공용 라이브러리 모듈
```

---

## 4. 핵심 구현 기능

### 4-1. 주도 개발 영역 (나의 옷장 · 가상코디 · 코디요청)

- **나의 옷장 & 서버 사이드 배경 투명화**
  - 사용자가 보유한 의류 이미지를 카테고리(Top / Bottom / Dress / Shoes&Bag / Outer)별로 등록·관리
  - Java `BufferedImage` 픽셀 분석을 통해 업로드된 의류 이미지의 배경을 투명 처리하여 가상코디 합성에 활용
- **HTML5 Canvas 기반 가상코디 에디터**
  - 나의 옷장 의류와 쇼핑몰 판매 상품을 캔버스 위에 드래그·리사이즈·레이어(Z-index) 조정하여 자유롭게 코디 구성
  - 캔버스 최종 결과물(Base64 PNG → 서버 디코딩 및 파일 저장)과 **구성 아이템별 좌표·크기·레이어 메타데이터**를 분리 저장하여 코디 재편집 및 코디 내 사용 상품의 쇼핑몰 페이지 역추적 연동 구현
- **1:1 맞춤형 코디 요청 및 관리자 답변**
  - 사용자가 보유 의류와 쇼핑몰 상품으로 코디 초안 및 요청 메시지를 작성해 스타일링 요청
  - 관리자가 요청 내용을 확인하고 동일 가상코디 에디터로 추천 코디를 구성해 답변 등록
  - 답변 완료 상태 전이 및 사용자의 '내 코디로 저장' 연계 처리

### 4-2. 플랫폼 공통 기능 (커뮤니티 · 커머스 · 백오피스)

- **코디 공유 커뮤니티 ("오늘 나 어때?")**
  - 나의 코디 공유, 좋아요 기반 베스트 코디 노출, 댓글·좋아요·스크랩 기능
  - 공유된 코디에 사용된 쇼핑몰 상품 목록을 함께 노출하여 상품 상세 및 구매로 자연스럽게 연결
- **쇼핑몰 커머스 & 결제**
  - 카테고리/진열 순서 기반 상품 탐색, 색상·사이즈 옵션 장바구니, 적립금(E-Cash) 적립·사용
  - KG이니시스 표준결제(INIStd) 연동(배송비·적립금 반영 결제금액 서명 검증 및 콜백 처리)
- **관리자 백오피스**
  - 대시보드(코디요청·코디공유 현황 요약), 상품/옵션/카테고리 진열 순서 관리
  - 주문 상태 라이프사이클 관리(입금전 → 상품준비중 → 배송준비중/송장등록 → 배송중 → 배송완료, 취소/교환/반품)

---

## 5. 핵심 서비스 프로세스

### 5-1. 1:1 코디 요청 및 답변 프로세스

```mermaid
sequenceDiagram
    actor User as 사용자
    participant Editor as 가상코디 에디터
    participant Server as OnStyle 서버
    actor Admin as 관리자

    User->>Editor: 나의 옷 / 쇼핑몰 상품 배치 및 요청 메시지 작성
    Editor->>Server: 코디 이미지(PNG) + 아이템 좌표 메타데이터 저장
    Admin->>Server: 코디 요청 목록 및 요청 상세 확인
    Admin->>Editor: 요청 기반 답변 가상코디 작성 및 멘트 입력
    Editor->>Server: 답변 코디 저장 및 요청 상태(완료) 업데이트
    User->>Server: 답변 코디 확인 및 '나의 코디'로 저장
```

### 5-2. 코디 공유 → 커머스 전환 프로세스

```text
[나의 옷장] 코디 생성 → [오늘 나 어때?] 게시판 공유
  → 타 사용자 탐색 (베스트 코디 / 좋아요 / 댓글 / 스크랩)
  → 코디에 사용된 상품 목록 확인 → 상품 상세(옵션 선택) → 장바구니 → 결제(KG이니시스)
```

### 5-3. 주문 처리 라이프사이클

```text
결제 완료 → 입금전 확인 → 상품준비중 → 배송준비중(송장번호 등록) → 배송중 → 배송완료
                                          └── 취소 / 교환 / 반품 별도 상태 관리
```

---

## 6. 도메인 데이터 모델 개요

커머스와 코디 서비스가 유기적으로 연결되도록 4개 핵심 도메인으로 테이블을 구성했습니다.

| 도메인 | 주요 테이블 | 역할 |
|--------|-------------|------|
| **회원** | `mem_tb`, `mem_size_tb`, `ecash_tb` | 회원 기본 정보, 신체 사이즈, 적립금(E-Cash) 이력 관리 |
| **상품·진열** | `prodct`, `category_tb`, `prodct_color_tb`, `top_size_tb`, `bottom_size_tb`, `disply_tb`, `client` | 상품 기본·투명 이미지, 옵션(색상/사이즈), 카테고리별 진열 순서, 거래처 관리 |
| **주문·결제** | `shpbag_tb`, `order_tb`, `order_breakdwn_tb`, `takebck_tb` | 장바구니, 주문·결제 및 배송 정보, 주문 상세, 반품 처리 |
| **코디·커뮤니티** | `mycloth_tb`, `codi_tb`, `codi_use_tb`, `codi_reqst_tb`, `codi_answr_tb`, `codi_shr_tb`, `codi_reply_tb`, `like_tb`, `scrap_codi_tb` | 나의 옷장, 코디 유형별 관리, 캔버스 아이템 좌표/레이어, 코디 요청·답변, 공유·소셜 인터랙션 |
