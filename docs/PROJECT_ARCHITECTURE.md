[File] /Sherpabiz/docs/PROJECT_ARCHITECTURE.md

# PROJECT_ARCHITECTURE.md
# Sherpabiz 시스템 구조, 폴더, 페이지 역할 기준서

---

## 이 문서의 역할

이 문서는 Sherpabiz의 실제 시스템 구조를 정의하는 문서다.

이 문서에서 다루는 것은 다음이다.

- 프로젝트 전체 시스템 구조
- 폴더 구조
- 외부 페이지와 내부 앱의 구분
- Core와 Actions의 배치 위치
- 확장프로그램의 위치
- Worker와 기타 서버의 역할
- 페이지 역할 정의
- 새 레포 기준 구현 위치

이 문서는 실제 파일을 어디에 두고 어떤 역할로 운영할지를 고정하는 문서다.
문서만 예쁘게 정리하는 것이 아니라 실제 구현 구조의 기준이 된다.

---

## 1. 전체 구조 개요

Sherpabiz는 아래 구조를 가진다.

### 1. 외부 공개 영역
- 랜딩
- 사용자 유형 안내
- 요금제
- 문의
- 로그인/회원가입 진입

### 2. 내부 Core 앱
- 대시보드
- 분석
- 작성
- 운영 관리
- 보고서
- 설정

### 3. Actions 계층
- 실행 도구 허브
- 확장프로그램
- 실제 외부 플랫폼 반영 기능

### 4. API / 서버 계층
- Cloudflare Worker
- D1
- 외부 분석 서버
- 향후 관리자 기능

즉 Sherpabiz는 정적 프론트와 실행 도구, API 계층이 분리된 구조다.

---

## 2. 시스템 구조도

사용자 브라우저
- 외부 공개 페이지
- 내부 Core 앱
- Actions 허브
- 확장프로그램 연동

Core 앱
- 정적 페이지
- API 호출
- 결과 표시
- 실행 전 준비

Actions Engine
- 브라우저 확장프로그램
- 실제 외부 플랫폼 상호작용
- same-origin fetch
- DOM 조작

API 계층
- Worker
- D1
- 향후 관리자 제어 API
- 일부 외부 분석 서버 연결

외부 플랫폼
- 네이버 블로그
- 네이버 스마트플레이스
- 향후 광고 관리 페이지
- 기타 외부 서비스

---

## 3. 외부와 내부의 구분

Sherpabiz는 외부 공개 페이지와 내부 앱을 절대 혼동하지 않는다.

### 외부 공개 페이지
목적:
- 브랜드 소개
- 사용자 유형 안내
- 요금제 안내
- 로그인/회원가입 진입
- 문의/상담

특징:
- 상단 GNB
- 사이드바 없음
- 랜딩 전용 스타일 사용
- Actions 실행 기능을 직접 수행하지 않음
- 제품 설명 중심

---

### 내부 Core 앱
목적:
- 분석
- 작성
- 대시보드
- 리포트
- 운영 관리
- 실행 전 준비

특징:
- 좌측 사이드바
- 우측 메인 콘텐츠
- role + tags + plan 반영
- 기능별 페이지
- Actions와 연결되지만 직접 실행은 하지 않음

---

### Actions 허브
목적:
- 실행 도구 진입
- 확장프로그램 상태 확인
- 사용 가능 기능 확인
- 실행 환경 안내

특징:
- 내부 앱의 일부 페이지로 존재
- Core와 Actions 사이의 관문
- 설치/연결/실행 상태 중심

---

## 4. 새 레포 기준 권장 폴더 구조

Sherpabiz는 다음 구조를 기본으로 한다.

Sherpabiz/
- README.md
- docs/
  - MASTER_PROMPT.md
  - PRODUCT_RESTRUCTURE.md
  - PROJECT_ARCHITECTURE.md
  - ROLE_MATRIX.md
  - AUTOMATION_POLICY.md
  - EXTENSION_ARCHITECTURE.md
  - TOKEN_ECONOMY.md
  - FEATURE_CONFIG_GUIDE.md
  - STYLE_GUIDE.md
  - API_AND_AUTH.md
  - MIGRATION_PLAN.md
  - CURRENT_STATUS.md
  - index.html
  - login.html
  - signup.html
  - css/
  - js/
  - app/
- chrome-extension/
- worker/

이 구조를 기준으로 문서와 코드가 함께 자라도록 한다.

---

## 5. docs 폴더의 역할

docs는 GitHub Pages 또는 정적 배포를 위한 프론트 영역이다.

여기에는 다음이 들어간다.

- 외부 공개 페이지
- 내부 Core 앱 페이지
- 공통 CSS
- 공통 JS
- 문서 파일

즉 docs는 프론트엔드와 문서가 함께 있는 구조를 유지한다.

---

## 6. chrome-extension 폴더의 역할

chrome-extension은 Sherpabiz의 Actions Engine 구현 위치다.

여기에는 다음이 들어간다.

- manifest
- background
- bridge
- 플랫폼별 실행 모듈
- 팝업
- 설치/상태 관련 코드

중요 원칙:
- 기존 Sherpain 확장 구조를 그대로 이어받지 않는다
- Sherpabiz 기준으로 새로 설계한다
- Core 웹과 메시지/검증 구조가 연결되어야 한다

---

## 7. worker 폴더의 역할

worker는 Sherpabiz의 API 계층이다.

초기에는 다음 역할을 가진다.

- 로그인/세션 관련 API
- 권한 검증 API
- 기능 실행 허용 여부 판단
- Core 기능용 데이터 API
- 향후 관리자 제어 API
- SP 관련 API 확장 가능
- 기존 Worker 자산 선별 이관

즉 worker는 데이터 제공뿐 아니라, Actions 허용 여부를 판단하는 서버 계층이 된다.

---

## 8. 외부 페이지 구성 원칙

외부 페이지는 다음 역할을 가진다.

### 기본 외부 페이지 후보
- index.html
- login.html
- signup.html
- pricing 관련 페이지
- contact 관련 페이지
- 향후 role 소개 또는 가이드 페이지

외부 페이지는 다음 특징을 가진다.

- 브랜드 소개 중심
- role 구조 설명
- Core와 Actions를 명확히 설명
- 확장프로그램은 “실행 도구”로 설명 가능
- 직접 실행 기능은 내부 앱에서 수행

---

## 9. 내부 앱 구성 원칙

내부 앱은 docs/app 하위에서 관리한다.

초기 내부 앱 페이지는 다음 범주로 나눈다.

### 9-1. 공통
- dashboard.html
- my-account 계열
- 설정 계열

### 9-2. owner / local business 중심
- place-rank
- place-seo-analysis
- review 계열
- cost-calc
- sales 계열
- 체험단/모집 준비 기능

### 9-3. blogger 중심
- blog-analysis
- blog-posting
- 블로그 순위/유입 관련 기능
- 체험단 참여/알림 준비 기능

### 9-4. marketer 중심
- client-manage
- report-center
- ROI 계열
- 다중 운영 계열

### 9-5. Actions 관련
- actions-center.html
- smartplace-keywords 전용 페이지
- 향후 실행 기능 진입 페이지

---

## 10. Actions 페이지 배치 원칙

Actions는 전부 확장프로그램 안에만 두지 않는다.
웹 안에도 Actions 관련 페이지가 필요하다.

### 이유
- 설치 상태를 알려줘야 한다
- 사용 가능 여부를 보여줘야 한다
- 실행 전 준비가 필요하다
- Core 결과를 확인한 뒤 실행해야 한다

즉 Actions 기능은 두 층으로 나뉜다.

### 웹 페이지
- 설정
- 실행 전 준비
- 결과 확인
- 상태 안내

### 확장프로그램
- 실제 실행

---

## 11. 권장 Actions 관련 페이지

### 11-1. actions-center.html
역할:
- 실행 도구 허브
- 확장 설치 상태
- 로그인 연동 상태
- 사용 가능 기능 목록
- 업데이트/오류 안내

이 페이지는 Actions의 관문이다.

---

### 11-2. blog-posting.html
역할:
- Core 중심
- 글 생성
- 편집
- 미리보기
- 발행 실행 버튼

이 페이지는 Core 페이지이면서 Actions와 연결되는 대표 페이지다.

---

### 11-3. smartplace-keywords.html
역할:
- 플레이스 키워드 수집용 별도 페이지
- 기존 place-keyword-map 탭2 분리 대상
- 수집 전 설정
- 결과 표시
- 확장 실행 연동

이 기능은 수집은 Actions, 결과 시각화는 Core로 나눈다.

---

## 12. 기존 place-keyword-map의 처리 원칙

기존 place-keyword-map은 역할을 분리한다.

### 유지
- 대표키워드 분석
- 마인드맵
- 상위 업체 키워드 수집 결과 표시

### 분리
- 플레이스 키워드 수집 탭2

권장 방향:
- place-keyword-map은 대표키워드 중심 Core 기능으로 유지
- 플레이스 키워드 수집은 별도 actions 연결 페이지로 분리

이렇게 해야 구조가 명확해진다.

---

## 13. blog-posting의 위치

blog-posting은 Sherpabiz에서 Core와 Actions가 함께 붙는 핵심 페이지다.

### Core 역할
- 입력
- 글 생성
- 편집
- 소스 정리
- 이미지 정리
- 미리보기

### Actions 연결
- 발행 버튼
- 확장 연결 상태 표시
- 발행 실행

따라서 blog-posting은 여전히 내부 앱 페이지에 두되, 구조적으로는 Core 우선 페이지로 본다.

---

## 14. 즐겨찾기 기능의 위치

즐겨찾기는 개별 페이지가 아니라 공통 UI 레이어에 들어간다.

### 초기 위치
- 사이드바 상단 `즐겨찾기`
- 대시보드 빠른 실행

### 저장 방식
- 초기 localStorage
- 향후 서버 저장 가능

즉 즐겨찾기는 특정 role 페이지가 아니라 공통 개인화 구조다.

---

## 15. 공통 JS 구조 원칙

docs/js에는 다음 종류의 스크립트를 둔다.

### 15-1. 공통 인프라
- config.js
- auth.js
- api.js
- feature-config.js
- sidebar.js

### 15-2. 페이지별 로직
- dashboard.js
- blog-posting.js
- smartplace-keywords.js
- 기타 기능별 js

### 15-3. Actions 연결 보조
- 확장 상태 감지
- 실행 요청
- 결과 수신
- 오류 안내

원칙:
- 페이지 로직과 공통 인프라를 섞지 않는다
- Actions 연결은 페이지별로 하되 공통 보조 로직화 가능성을 고려한다

---

## 16. 공통 CSS 구조 원칙

docs/css에는 다음을 둔다.

- landing.css
- app.css

원칙:
- 외부 랜딩과 내부 앱 스타일을 분리
- 기존 Sherpain의 톤을 계승
- 장식 요소 최소화
- 이모지, 과한 아이콘, 불필요한 시각 기호 지양

Actions 관련 페이지도 내부 앱 스타일 계열로 처리한다.

---

## 17. feature-config의 위치와 역할

feature-config는 docs/js에 두고, 내부 앱 메뉴 구성의 중심으로 사용한다.

향후 반영해야 할 것:
- owner 전환
- role + tags 구조 반영 준비
- actions 카테고리 추가
- Actions 관련 기능 정리
- hidden, dev, active 등 상태 정리
- 즐겨찾기 개인화와 연결 가능성 고려

feature-config는 단순 메뉴 배열이 아니라 제품 구조의 반영물이다.

---

## 18. CURRENT_STATUS.md의 위치와 중요성

CURRENT_STATUS.md는 docs 루트에 둔다.

이 문서는 다음을 항상 기록해야 한다.

- 어떤 페이지가 만들어졌는가
- 어떤 구조가 반영됐는가
- owner 전환이 어디까지 되었는가
- actions-center가 만들어졌는가
- 확장프로그램이 어디까지 구현됐는가
- 어떤 기능이 Core만 있고 Actions가 아직 없는가
- 어떤 기능이 후순위인가

이 문서는 새 채팅 복원에 필수다.

---

## 19. 기존 Sherpain과의 차이

Sherpabiz는 기존 Sherpain과 다음 점이 다르다.

### 19-1. role 구조
- general 대신 owner
- role + tags 구조 도입
- franchise 별도 유지

### 19-2. 제품 구조
- Core와 Actions를 명시적으로 분리
- 실행 기능을 별도 카테고리로 다룸

### 19-3. 확장프로그램
- 기존 코드 참고만
- 새 구조로 재설계

### 19-4. 자산 구조
- token 중심에서 SP 중심으로 방향 전환

### 19-5. 장기 방향
- 커뮤니티
- 체험단
- 네트워크
- 블로거/사장님 연결 구조 반영

---

## 20. 초기 구현 기준 파일 우선순위

구조 확정 후 실제 구현 우선순위는 다음이 좋다.

### 1차
- config.js
- auth.js
- api.js
- feature-config.js
- sidebar.js
- dashboard.html/js
- actions-center.html

### 2차
- blog-posting.html/js
- smartplace-keywords.html/js

### 3차
- 확장프로그램 v1
- Worker 권한 검증 구조

즉 공통 인프라를 먼저 맞추고 기능 페이지를 붙인다.

---

## 21. 경로 기준 원칙

초기 배포 환경을 고려하여 경로 기준은 GitHub Pages형을 우선 고려한다.

권장 기본 경로:
- /Sherpabiz/

즉 문서와 코드 작성 시 배포 기준 경로를 명확히 반영해야 한다.

향후 Cloudflare Pages 등으로 전환할 수 있지만, 초기에는 경로 혼란을 줄이기 위해 기준을 분명히 둔다.

---

## 22. 새 채팅 복원 시 구조 확인 순서

새 채팅에서 문서를 다시 올렸을 때 구조를 복원하는 순서는 다음이다.

1. MASTER_PROMPT.md
2. PRODUCT_RESTRUCTURE.md
3. PROJECT_ARCHITECTURE.md
4. ROLE_MATRIX.md
5. EXTENSION_ARCHITECTURE.md
6. CURRENT_STATUS.md
7. 실제 폴더 구조와 비교

구조와 실제 코드가 다르면 CURRENT_STATUS를 우선 보고 반영 상태를 판단한다.

---

## 23. 최종 요약

Sherpabiz의 시스템 구조는 다음 원칙을 따른다.

- docs는 프론트와 문서의 중심이다
- chrome-extension은 Actions Engine이다
- worker는 데이터와 권한 검증의 중심이다
- 외부 페이지와 내부 앱을 분리한다
- Core와 Actions를 구조적으로 분리한다
- actions-center는 실행 도구의 관문 페이지다
- blog-posting은 Core 중심 페이지이며 Actions와 연결된다
- 플레이스 키워드 수집은 기존 탭2에서 분리 가능하다
- 즐겨찾기는 공통 개인화 레이어다
- CURRENT_STATUS는 실제 반영 상태를 기록한다

이 문서는 Sherpabiz의 실제 폴더와 페이지 구조를 고정하는 기준 문서다.