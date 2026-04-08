[File] /Sherpabiz/docs/FEATURE_CONFIG_GUIDE.md

# FEATURE_CONFIG_GUIDE.md
# Sherpabiz 기능 권한, 카테고리, 메뉴 구성 가이드

---

## 이 문서의 역할

이 문서는 Sherpabiz의 기능 권한 체계와 메뉴 구성을 정의하는 문서다.

이 문서에서 다루는 것은 다음이다.

- feature-config가 어떤 역할을 하는가
- role, tags, plan, status가 어떻게 연결되는가
- 카테고리를 어떻게 구성하는가
- Core와 Actions를 메뉴에 어떻게 반영하는가
- 즐겨찾기와 메뉴의 관계는 무엇인가
- 기능을 추가할 때 어떤 절차를 따라야 하는가

이 문서는 사이드바와 기능 접근 구조의 기준 문서다.
페이지를 새로 만들거나 기능을 이관할 때 반드시 이 문서를 먼저 확인해야 한다.

---

## 1. feature-config의 역할

Sherpabiz에서 feature-config는 단순 메뉴 목록이 아니다.

feature-config는 다음을 동시에 담당한다.

- 기능 id와 이름 정의
- 기능의 카테고리 정의
- 기본 접근 권한 정의
- plan별 잠금 여부 정의
- 상태 정의
- 사이드바 렌더링의 기준 제공
- 향후 즐겨찾기와 빠른 실행의 기준 id 제공

즉 feature-config는 제품 구조를 코드로 반영하는 가장 핵심적인 설정 파일 중 하나다.

---

## 2. 기본 구성 요소

Sherpabiz의 기능 접근 구조는 다음 요소를 함께 본다.

- feature id
- category
- role
- tags
- plan
- status

초기 구현에서는 role과 plan을 우선 적용하고, tags는 단계적으로 확장 반영한다.

---

## 3. 메인 role 기준

초기 기준에서 메인 role은 다음 세 가지를 기본으로 사용한다.

- owner
- blogger
- marketer

franchise는 별도 시스템이다.

기존 general은 사용하지 않고 owner로 전환한다.

---

## 4. tags 반영 원칙

Sherpabiz는 role + tags 구조를 가지지만,
feature-config에 처음부터 모든 기능을 완전 복합 규칙으로 넣지는 않는다.

### 초기 원칙
- 메인 role 기준 접근 우선
- tags는 메뉴 확장 또는 추천 보조로 먼저 반영
- tags 기반 세부 허용은 후순위

이유:
- 초기 복잡도를 줄이기 위해서
- 구조를 먼저 안정화하기 위해서
- 모든 기능을 한 번에 복합 조건으로 바꾸면 유지보수가 어려워지기 때문

즉 문서상 tags 구조는 확정하지만, 실제 권한 적용은 단계적으로 한다.

---

## 5. plan 체계

Sherpabiz의 기본 plan은 기존 구조를 계승한다.

- a = BASIC
- b = STANDARD
- c = PRO
- - = 플랜 무관
- x = 비노출 또는 접근 없음

plan은 기능 접근의 기본 단위이며, 일부 기능은 관리자 설정에 따라 추가 제어될 수 있다.

---

## 6. status 체계

status는 기능의 현재 준비 상태를 나타낸다.

권장 상태값은 다음과 같다.

- active
- dev
- planned
- hidden

필요 시 향후 extension 관련 표시를 badge로 처리할 수 있다.
하지만 초기에는 status를 과도하게 늘리지 않는다.

---

### active
- 정상 노출
- 접근 가능
- 클릭 시 페이지 이동 또는 기능 사용

### dev
- 개발중 기능
- 메뉴 노출 가능
- 클릭 시 안내 메시지 또는 제한 화면 표시 가능

### planned
- 아직 구현 전
- 메뉴 노출은 가능하나 실제 접근은 차단
- 향후 로드맵 표시용

### hidden
- 메뉴 비노출
- 직접 접근 또는 내부 테스트용
- 관리자 또는 향후 기능용

---

## 7. Core와 Actions의 카테고리 분리

Sherpabiz는 Core와 Actions를 제품적으로 분리하므로 메뉴에서도 이를 반영한다.

### 기본 원칙
- Core 기능은 기존 분석/운영/작성 카테고리에 배치
- 실제 실행 중심 기능은 actions 카테고리에 배치
- 단, 한 기능이 Core와 Actions를 함께 가질 경우 Core 페이지는 기존 카테고리에 두고, 실행 허브 또는 실행 진입점은 actions에 둔다

예:
- blog-posting은 blog 카테고리에 둔다
- actions-center는 actions 카테고리에 둔다
- smartplace-keywords는 actions 성격이 강하면 actions 카테고리 또는 연결 페이지로 둔다

즉 메뉴 구조도 기능의 제품적 성격을 반영해야 한다.

---

## 8. 추천 카테고리 구조

초기 Sherpabiz 기준 권장 카테고리는 다음과 같다.

### home
- dashboard

### place
- 플레이스 관련 분석 및 운영 기능

### blog
- 블로그 분석, 작성, 유입 관련 기능

### ad
- 광고 분석 및 향후 광고 실행 관련 기능

### keyword
- 검색량, 트렌드, 로직 분석 등 키워드 관련 기능

### review
- 리뷰 생성, 리뷰 활용, 리뷰 연동 관련 기능

### data-ops
- 운영 데이터, 손익, 수집, 도구 관련 기능

### marketer
- 클라이언트, 리포트, ROI 등 마케터 전용 기능

### actions
- 실행 도구 허브
- 확장 연결형 기능
- 실제 실행 진입 기능

### settings
- 계정, 결제, 알림, 가이드, 문의 등

이 구조는 기존 Sherpain의 카테고리를 계승하되 actions를 명시적으로 추가한 구조다.

---

## 9. owner 기준 기능 성격

owner는 사장님 역할이다.

초기 owner 중심 기능 예시:
- place-rank
- place-seo-analysis
- review-qr
- review-sns
- keyword-volume
- keyword-trend
- cost-calc
- sales-sync
- parking-data
- photo-meta
- 일부 actions 기능

owner는 플레이스, 리뷰, 운영, 지역 유입 중심으로 메뉴를 본다.

---

## 10. blogger 기준 기능 성격

blogger는 콘텐츠 성장 중심 역할이다.

초기 blogger 중심 기능 예시:
- blog-analysis
- blog-posting
- keyword-volume
- keyword-trend
- youtube-analysis
- review-sns 일부
- 향후 블로그 순위
- 향후 체험 알림
- 일부 actions 기능

blogger는 블로그, 키워드, 콘텐츠, 유입 중심으로 메뉴를 본다.

---

## 11. marketer 기준 기능 성격

marketer는 다중 운영 중심 역할이다.

초기 marketer 중심 기능 예시:
- client-manage
- report-center
- place-rank
- place-seo-analysis
- keyword-volume
- keyword-cpc
- ad-fraud
- ROI 계열
- actions 기능

marketer는 클라이언트, 리포트, 분석, 실행 도구 중심으로 메뉴를 본다.

---

## 12. Actions 카테고리의 역할

actions 카테고리는 Sherpabiz에서 실행 도구 전용 영역이다.

이 카테고리의 목적:
- 확장프로그램과 연결되는 기능을 한 곳에 모음
- 실행 도구 허브 제공
- 설치 및 연결 상태 안내
- 실제 실행이 필요한 기능의 진입점 제공

actions 카테고리의 대표 초기 기능은 다음이 될 수 있다.

- actions-center
- smartplace-keywords
- 향후 extension install guide
- 향후 고위험 기능 진입 페이지

이 카테고리는 Core 분석 메뉴와 구분되어야 한다.

---

## 13. Actions 카테고리와 개별 기능의 관계

모든 실행 기능을 actions 카테고리에만 넣는 것은 아니다.

원칙:
- 기능의 중심이 Core면 원래 카테고리에 둔다
- 실행 허브 또는 실행 진입 기능만 actions에 둔다

예:
- blog-posting은 blog 카테고리
- actions-center는 actions 카테고리
- 블로그 발행 버튼은 blog-posting 안에 존재 가능
- 스마트플레이스 키워드 수집 페이지는 actions 성격이 강하면 분리 가능

즉 actions는 기능 전체를 빼앗는 카테고리가 아니라 실행 레이어를 드러내는 카테고리다.

---

## 14. feature id 설계 원칙

각 기능은 고유한 feature id를 가져야 한다.

원칙:
- 파일명과 최대한 일치
- 의미가 분명해야 함
- 너무 추상적이지 않아야 함
- 기존과 충돌하지 않아야 함

예:
- dashboard
- blog-posting
- actions-center
- smartplace-keywords
- place-rank

feature id는 즐겨찾기, 권한, 메뉴 노출, 빠른 실행, 상태 관리의 기준이 되므로 일관성이 중요하다.

---

## 15. 기능 추가 절차

새 기능을 추가할 때는 다음 순서를 따른다.

1. 이 기능이 Core인지 Actions인지 먼저 판단
2. 어떤 role이 기본 사용자군인지 판단
3. 어떤 카테고리에 배치할지 정함
4. feature-config에 id, 이름, category, access, status 추가
5. 실제 페이지와 js 파일 생성
6. CURRENT_STATUS.md에 기록
7. 필요 시 문서도 갱신

즉 메뉴 추가보다 구조 판단이 먼저다.

---

## 16. 기존 기능 이관 절차

기존 Sherpain 기능을 Sherpabiz로 이관할 때는 다음을 먼저 본다.

1. 기능의 중심이 분석인지 실행인지
2. Core/Actions 분리가 필요한지
3. owner, blogger, marketer 중 누가 기본 사용자군인지
4. 현재 status를 active, dev, planned 중 어디로 둘지
5. 기존 파일명을 유지할지 변경할지

이 과정을 거치지 않고 그대로 복붙하지 않는다.

---

## 17. 즐겨찾기와 feature-config의 관계

즐겨찾기는 feature id를 기반으로 저장된다.

따라서 feature-config는 즐겨찾기의 기준 데이터가 된다.

즐겨찾기에서 필요한 정보:
- feature id
- 기능명
- 현재 접근 가능 여부
- 현재 status
- 현재 URL

즉 feature-config가 흔들리면 즐겨찾기 구조도 흔들린다.
feature id는 가능한 한 안정적으로 유지해야 한다.

---

## 18. 메뉴 노출의 실제 판단 흐름

초기 기준에서 기능 메뉴 노출은 아래 순서로 판단한다.

1. hidden 여부 확인
2. 메인 role 기준 접근 여부 확인
3. 필요 시 tags 기준 추가 노출 여부 판단
4. plan 기준 잠금 여부 판단
5. status 기준 표시 방식 결정
6. 즐겨찾기 영역 반영 여부 판단

이 흐름을 sidebar 설계와 맞춰야 한다.

---

## 19. 상태별 UI 처리 원칙

### active
- 정상 클릭
- 정상 접근
- 결과 제공

### dev
- 메뉴 노출 가능
- 안내 메시지 또는 제한 화면
- 현재 개발중임을 보여줌

### planned
- 실제 사용 차단
- 향후 기능이라는 점만 보여줌
- 제품 로드맵 관점에서 사용

### hidden
- 메뉴에서 제거
- 내부 테스트 또는 관리자 전용 가능
- 일반 사용자에게는 보이지 않음

이 상태값은 단순 배지 표시가 아니라 실제 사용성을 결정한다.

---

## 20. 관리자 기능과 feature-config

관리자 hidden page에서 기능 허용을 조정할 수 있더라도,
feature-config의 기본 구조는 계속 필요하다.

구분:
- feature-config = 기본 제품 구조
- 관리자 설정 = 예외 허용/차단 또는 세부 제어

즉 관리자 설정이 feature-config를 대체하지 않는다.
feature-config는 항상 기본 기준이다.

---

## 21. owner 전환 원칙

기존 general은 owner로 전환한다.

문서와 코드에서 단계적으로 다음을 반영한다.

- 표시명 변경
- role key 변경
- feature-config access key 변경
- dashboard, sidebar, auth 관련 반영
- CURRENT_STATUS에 반영 여부 기록

이 전환은 Sherpabiz에서 매우 중요한 구조 변경이다.

---

## 22. tags의 반영 시기

role + tags 구조는 제품 철학상 확정되어 있지만,
feature-config에 tags 조건을 처음부터 모두 넣지는 않는다.

초기 반영 원칙:
- 메인 role 중심 접근
- tags는 메뉴 확장 또는 추천 보조로 먼저 사용
- 후속 단계에서 세부 접근 확장

즉 tags는 문서상 존재하지만, 코드는 단계적으로 반영한다.

---

## 23. actions-center의 위치

actions-center는 actions 카테고리의 대표 기능이다.

역할:
- 실행 도구 허브
- 확장 연결 상태 확인
- 실행 가능한 기능 모음
- 설치/업데이트/오류 안내

이 기능은 Sherpabiz에서 actions 카테고리의 시작점이 된다.

---

## 24. smartplace-keywords의 위치

기존 place-keyword-map 탭2에서 분리되는 기능은 별도 feature로 두는 것이 좋다.

권장 id:
- smartplace-keywords

권장 카테고리:
- actions
또는
- actions와 연결되는 별도 실행 페이지

이 기능은 실제 수집은 Actions, 결과 시각화는 Core라는 이중 성격을 가지므로 구조를 명확히 드러내야 한다.

---

## 25. CURRENT_STATUS.md와 함께 관리할 것

기능 구조가 바뀔 때마다 CURRENT_STATUS.md에는 최소한 아래를 남긴다.

- 새 feature id 추가 여부
- owner 전환 반영 여부
- actions 카테고리 반영 여부
- 어떤 기능이 Core-only인지
- 어떤 기능이 Core + Actions인지
- 어떤 기능이 문서만 있고 구현 전인지

이 기록이 없으면 새 채팅 복원이 어려워진다.

---

## 26. 최종 요약

Sherpabiz의 feature-config는 단순 메뉴 목록이 아니라 제품 구조를 반영하는 핵심 설정이다.

핵심 원칙은 다음과 같다.

- owner, blogger, marketer를 메인 role로 본다
- franchise는 별도 시스템이다
- plan은 BASIC, STANDARD, PRO를 유지한다
- status는 active, dev, planned, hidden을 기본으로 사용한다
- Core와 Actions를 카테고리 구조에 반영한다
- actions 카테고리를 새로 둔다
- actions-center는 실행 도구 허브다
- 즐겨찾기는 feature id 기반 개인화 레이어다
- tags는 초기엔 단계적으로 반영한다
- 새 기능 추가 전에 반드시 구조를 먼저 판단한다

이 문서는 Sherpabiz의 사이드바, 메뉴 노출, 기능 접근 설계의 기준 문서다.