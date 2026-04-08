[File] /Sherpabiz/docs/MIGRATION_PLAN.md

# MIGRATION_PLAN.md
# Sherpabiz 기존 Sherpain 기능 이관 계획서

---

## 이 문서의 역할

이 문서는 기존 Sherpain 프로젝트의 기능과 구조를 Sherpabiz로 어떻게 이관할지 정리하는 문서다.

이 문서에서 다루는 것은 다음이다.

- 기존 기능을 어떤 기준으로 평가하는가
- 어떤 기능은 그대로 이관 가능한가
- 어떤 기능은 Core와 Actions로 분리 후 이관해야 하는가
- 어떤 기능은 문서 우선, 구현 후순위인가
- 새 레포에서 우선 가져올 기능은 무엇인가
- 기존 코드와 새 구조 사이의 연결 방식을 어떻게 가져갈 것인가

이 문서는 Sherpabiz가 기존 Sherpain 자산을 무계획하게 복붙하지 않도록 하기 위한 기준 문서다.

---

## 1. 이관의 기본 원칙

Sherpabiz는 기존 Sherpain을 전면 폐기하지 않는다.
기존 자산을 선별적으로 이관한다.

핵심 원칙:
- 기존 구조를 무조건 그대로 복사하지 않는다
- 기능의 본질이 Core인지 Actions인지 먼저 재분류한다
- owner, blogger, marketer 기준으로 다시 본다
- general은 owner로 전환한다
- Actions가 필요한 기능은 새 확장 구조를 기준으로 다시 연결한다
- 문서가 먼저, 코드 이관은 그 다음이다

---

## 2. 이관 분류 기준

기능은 아래 세 가지 분류로 나눈다.

### A. 거의 그대로 이관 가능
- 기존 구조가 이미 안정적
- Core 중심 기능
- 외부 플랫폼 직접 실행 의존이 적음
- 새 role 체계와 경로만 정리하면 이관 가능

### B. 구조 재분리 후 이관
- Core와 Actions가 섞여 있음
- 북마클릿 또는 임시 실행 구조가 있음
- UI와 실행 로직을 다시 나눠야 함
- 새 확장프로그램 구조와 연결해야 함

### C. 문서 우선, 구현 후순위
- 고위험 자동화
- 정책 리스크 큼
- 장기 로드맵 성격
- 현재는 구조와 정책부터 문서화해야 함

---

## 3. 우선 이관 대상

초기 Sherpabiz에 빠르게 가져와야 하는 기능은 아래 기준으로 선정한다.

선정 기준:
- Core 중심
- 현재 코드 자산이 충분히 있음
- 새 구조에 무리 없이 녹일 수 있음
- owner, blogger, marketer 중 하나 이상의 핵심 수요와 맞음
- UI와 로직이 이미 어느 정도 완성되어 있음

---

## 4. A 그룹: 거의 그대로 이관 가능한 기능

### 4-1. dashboard
이관 방식:
- 구조 유지
- general을 owner로 전환
- role + tags 기준으로 대시보드 데이터 구조 재정비
- 즐겨찾기와 actions 연결 포인트 추가

우선순위:
- 매우 높음

---

### 4-2. blog-analysis
이관 방식:
- 거의 그대로 이관 가능
- owner, blogger, marketer 모두 접근 가능하게 재정비 가능
- blogger 중심 기능으로 정체성 강화

우선순위:
- 높음

---

### 4-3. keyword-volume
이관 방식:
- 거의 그대로 이관 가능
- Core 분석형 기능
- 키워드 검색량/조합을 유지하되 UI 문구만 Sherpabiz 기준으로 정리

우선순위:
- 높음

---

### 4-4. keyword-trend
이관 방식:
- 거의 그대로 이관 가능
- Core 분석형 기능
- blogger와 marketer 활용성이 높음

우선순위:
- 높음

---

### 4-5. youtube-analysis
이관 방식:
- 거의 그대로 이관 가능
- blogger 활용도가 높음
- Core 분석형 기능으로 유지

우선순위:
- 중상

---

### 4-6. cost-calc
이관 방식:
- owner 중심 운영 기능으로 거의 그대로 이관 가능
- Core 운영형 기능

우선순위:
- 높음

---

### 4-7. parking-data
이관 방식:
- 기능 독립성이 높음
- Core 도구형 기능으로 이관 가능

우선순위:
- 중

---

### 4-8. education
이관 방식:
- 거의 그대로 이관 가능
- 공통 기능
- 별도 구조 변경 부담 적음

우선순위:
- 중

---

### 4-9. partnership
이관 방식:
- 거의 그대로 이관 가능
- 공통 문의 기능
- 외부/내부 어디에 놓을지 재판단 가능

우선순위:
- 중

---

## 5. B 그룹: 구조 재분리 후 이관해야 하는 기능

### 5-1. blog-posting
현재 상태:
- 글 생성, 편집, 발행 보조가 한 페이지에 함께 있음
- 기존 확장 연동 흔적 존재

재구성 방향:
- Core: 글 생성, 소스 수집, 편집, 미리보기
- Actions: 실제 블로그 에디터 발행

이관 방식:
- 기존 blog-posting을 Core 중심으로 유지
- 확장프로그램은 Sherpabiz 새 구조로 재구축
- Actions 허브와 연결

우선순위:
- 매우 높음

---

### 5-2. place-keyword-map 탭2
현재 상태:
- 북마클릿 기반
- 대표키워드 탭과 플레이스 키워드 수집 탭이 한 페이지에 혼재

재구성 방향:
- 대표키워드 분석은 기존 페이지 유지
- 플레이스 키워드 수집은 별도 페이지로 분리
- 수집은 Actions
- 결과 시각화는 Core

이관 방식:
- 새 feature 분리
- 권장 페이지: smartplace-keywords.html

우선순위:
- 매우 높음

---

### 5-3. review-sns
현재 상태:
- 긍정 리뷰를 콘텐츠화하는 구조
- 일부는 Core 생성형, 일부는 향후 Actions와 연결 가능

재구성 방향:
- Core: 리뷰 선택, 카드 생성, 미리보기, 텍스트 정리
- Actions: 향후 게시 보조 가능

이관 방식:
- 1차는 Core 기능으로 유지
- Actions 연결은 후순위

우선순위:
- 중

---

### 5-4. performance-auto
현재 상태:
- 아직 planned 성격이 큼
- 광고 자동화 문서 존재

재구성 방향:
- Core: 전략표, 시간대 리포트, 추천안
- Actions: 실제 반영

이관 방식:
- 1차는 Core 리포트 중심
- Actions 반영은 후순위

우선순위:
- 중하

---

### 5-5. url-generator
현재 상태:
- 기능 자산이 있음
- 실행 성격과 정책 리스크가 혼재

재구성 방향:
- Core: 캠페인 생성, 흐름 관리, 결과 정리
- Actions 또는 별도 보조 계층: 실제 실행 보조

이관 방식:
- 초기에는 문서 우선
- 코드 이관은 보수적으로 판단

우선순위:
- 하

---

## 6. C 그룹: 문서 우선, 구현 후순위

### 6-1. 서로이웃 신청
상태:
- 고위험 자동화

처리:
- 문서 우선
- v2 이후
- 확장프로그램에서 제한형 기능으로 설계

---

### 6-2. 이웃 활동
상태:
- 고위험 자동화

처리:
- 문서 우선
- v2 이후
- 사용자 승인형 구조 전제

---

### 6-3. 품앗이
상태:
- 장기 네트워크 기능
- 정책상 민감

처리:
- 문서 우선
- 직접 구현 후순위
- 네트워크/보상 구조와 함께 재정의 필요

---

### 6-4. 블로거 제안 자동 발송
상태:
- 고위험 실행
- 대상 자동 접촉 기능

처리:
- 문서 우선
- 후순위
- Core에서는 후보 추출과 분석부터 먼저 제공 가능

---

### 6-5. 체험단/모집/매칭 네트워크
상태:
- 장기 로드맵
- 단일 기능이 아니라 플랫폼 레이어

처리:
- 문서 우선
- 구조 설계 후 별도 구현

---

## 7. role 기준 우선 이관 관점

### owner 중심으로 먼저 이관할 기능
- dashboard
- place-rank
- place-seo-analysis
- review 계열
- cost-calc
- sales-sync
- review-qr
- review-sns 일부

### blogger 중심으로 먼저 이관할 기능
- blog-analysis
- blog-posting
- keyword-volume
- keyword-trend
- youtube-analysis

### marketer 중심으로 먼저 이관할 기능
- client-manage
- report-center
- place-rank
- keyword-cpc
- ad-fraud
- 일부 actions

즉 초기 Sherpabiz는 세 role 모두를 지원하되, blogger와 owner의 Core 기능을 먼저 안정화하고 marketer 기능을 병행 이관하는 방식이 좋다.

---

## 8. 공통 인프라 먼저 이관해야 하는 이유

기능 이관 전 공통 인프라를 먼저 맞춰야 한다.

우선 이관 대상:
- config.js
- auth.js
- api.js
- feature-config.js
- sidebar.js

이유:
- 기능 페이지는 공통 인프라 위에서 움직인다
- owner 전환과 role + tags 구조를 먼저 반영해야 한다
- actions 카테고리와 허브 페이지를 반영해야 한다

기능만 먼저 이관하면 구조가 다시 흔들릴 가능성이 크다.

---

## 9. 기존 chrome-extension의 처리 원칙

기존 chrome-extension은 새 레포로 직접 복사하지 않는다.

처리 원칙:
- 참고용으로 분석
- 필요한 실행 흐름만 문서화
- Sherpabiz에서 새 구조로 다시 작성

즉 migration 대상이라기보다 reference 대상이다.

---

## 10. 기존 Worker의 처리 원칙

기존 Worker는 다음 기준으로 본다.

### 그대로 활용 가능한 자산
- auth 구조 패턴
- request 구조
- rank 관련 API
- place 관련 API
- keyword 관련 API
- blog generate 관련 API
- 기타 데이터 API

### 재정비가 필요한 자산
- general role 기준 구조
- 향후 Actions 검증 API 부재
- 관리자 허용 구조 부재
- SP 구조 미반영

따라서 Worker는 선별 이관 후 Sherpabiz 기준으로 재정리한다.

---

## 11. 페이지 이관 원칙

기존 페이지를 이관할 때는 다음 중 하나를 선택한다.

### 1. 그대로 이관
- 구조와 목적이 거의 일치
- role 명칭과 경로만 수정

### 2. 분리 이관
- 기존 한 페이지가 Core와 Actions를 함께 품고 있음
- 페이지를 둘 이상으로 나눔

### 3. 문서 보류
- 아직 제품 구조가 더 필요
- 구현보다 문서가 우선

이 판단을 페이지마다 해야 한다.

---

## 12. 우선 이관 순서 권장안

### 1차
- 공통 인프라
- dashboard
- blog-analysis
- keyword-volume
- keyword-trend
- cost-calc
- actions-center

### 2차
- blog-posting
- smartplace-keywords
- 확장프로그램 v1
- Worker 검증 구조

### 3차
- client-manage
- report-center
- youtube-analysis
- review-sns
- 기타 안정적 Core 기능

### 4차
- 서로이웃
- 이웃 활동
- 광고 자동화
- URL 생성 보조
- 네트워크 기능

---

## 13. 문서와 코드 동기화 원칙

이관 작업은 코드보다 문서가 먼저지만, 문서만으로 끝나면 안 된다.

따라서 기능 하나를 이관할 때 아래를 함께 갱신해야 한다.

- CURRENT_STATUS.md
- feature-config 관련 반영
- 페이지 경로
- 역할 및 접근 기준
- Core / Actions 분리 여부

즉 migration은 단순 파일 복사가 아니라 문서와 구현의 동기화 작업이다.

---

## 14. 이관 시 반드시 피해야 할 것

- 기존 구조를 검토 없이 그대로 복사
- general을 owner로 바꾸지 않고 혼용
- place-keyword-map 탭2를 그대로 유지
- blog-posting의 기존 확장 구조를 그대로 재사용
- high risk 기능을 먼저 구현
- 문서 없이 기능부터 옮기기

이런 방식은 결국 새 레포를 다시 복잡하게 만든다.

---

## 15. 최종 요약

Sherpabiz의 이관 계획은 다음 원칙을 따른다.

- 기존 Sherpain 기능을 무조건 복붙하지 않는다
- Core 중심 기능부터 우선 이관한다
- blog-posting과 place-keyword-map 탭2는 구조 재분리 후 이관한다
- 확장프로그램은 새로 다시 만든다
- Worker는 선별 이관 후 재정비한다
- 고위험 자동화는 문서 우선, 구현 후순위다
- 공통 인프라를 먼저 맞춘 뒤 기능 페이지를 옮긴다
- CURRENT_STATUS와 함께 이관 상태를 기록한다

이 문서는 Sherpabiz의 기능 이관 순서와 기준을 고정하는 문서다.