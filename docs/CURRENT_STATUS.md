[File] /Sherpabiz/docs/CURRENT_STATUS.md

# CURRENT_STATUS.md
# Sherpabiz 현재 진행 상황 및 다음 작업

---

## 이 문서의 역할

이 문서는 Sherpabiz의 현재 상태를 기록하는 문서다.

이 문서에서 다루는 것은 다음이다.

- 현재까지 확정된 구조
- 아직 구현되지 않은 것
- 기존 Sherpain에서 이어받는 자산
- 새 레포에서 가장 먼저 해야 할 작업
- 새 채팅에서 반드시 기억해야 할 사항

이 문서는 진행 상황 기록 문서이며, 새 채팅 복원 시 가장 중요하게 확인해야 하는 문서 중 하나다.

---

## 1. 현재 프로젝트 상태

Sherpabiz는 새 레포 기준으로 구조와 문서 체계를 먼저 정리하는 단계다.
즉 아직 대규모 구현보다 “기준 고정”이 먼저 진행되고 있다.

현재 상태를 한 줄로 정리하면 다음과 같다.

- 기존 Sherpain 자산을 버리지 않고 계승하되
- Core와 Actions를 분리하고
- owner, blogger, marketer, franchise 구조를 반영하며
- 새 확장프로그램 기반 실행 체계를 갖춘 Sherpabiz로 재구성하는 단계다

---

## 2. 현재까지 확정된 핵심 구조

### 제품 구조
- 메인 웹 = Core SaaS
- 확장프로그램 = Actions Engine
- Core와 Actions를 제품적으로 구분
- Core는 실행 직전까지
- Actions는 실제 실행

### 역할 구조
- owner
- blogger
- marketer
- franchise는 별도 B2B 트랙

### role 구조 방식
- 단일 role 고정이 아니라 role + tags 구조
- 메인 role 하나
- 보조 tags 복수 가능

### owner 전환
- 기존 general은 owner로 전환하는 방향 확정
- 표시명은 사장님

### 실행 도구 카테고리
- category id = actions
- 표시명 = 실행 도구

### Actions 허브
- actions-center.html 방향 확정

### 플레이스 키워드 수집
- 기존 place-keyword-map 탭2는 분리 가능
- 별도 actions 연결 페이지로 재구성 예정

### 자산 구조
- 통합 자산 이름 임시 = 세르파포인트
- 약자 = SP
- 기존 token 개념은 SP로 통합되는 방향

### 확장프로그램 정책
- 기존 chrome-extension은 그대로 쓰지 않음
- 새 구조로 다시 만듦
- 로그인 필수
- 무료체험 없음
- 기능 실행 전 서버 검증 매번
- 관리자 hidden page에서 기능 허용/차단

---

## 3. 현재까지 작성 완료된 핵심 문서

현재까지 작성 완료된 문서 세트는 아래와 같다.

- MASTER_PROMPT.md
- PRODUCT_RESTRUCTURE.md
- ROLE_MATRIX.md
- EXTENSION_ARCHITECTURE.md
- AUTOMATION_POLICY.md
- TOKEN_ECONOMY.md
- PROJECT_ARCHITECTURE.md
- FEATURE_CONFIG_GUIDE.md
- STYLE_GUIDE.md
- API_AND_AUTH.md
- MIGRATION_PLAN.md

즉 초기 기준 문서 세트는 거의 완성된 상태다.

---

## 4. 문서 작성 시 확정된 규칙

### 문서 출력 규칙
- 파일 하나당 하나의 완전한 코드블럭으로 제공
- 문서 전체가 깨지지 않아야 함
- 문서 내부 코드블럭 구문 때문에 바깥 코드블럭이 깨지면 안 됨
- 응답 시 파일 단위 전체 제공

### 스타일 규칙
- 기존 Sherpain 톤 계승
- 아이콘, 이모지, 과한 기호 사용 금지
- 실무형 SaaS 화면 유지
- 구조와 가독성 우선

### 복원 규칙
- 새 채팅에서 문서를 PDF 또는 텍스트로 다시 올려 복원 가능해야 함
- MASTER_PROMPT를 기준으로 전체 문맥을 복원
- CURRENT_STATUS로 현재 상태를 점검

---

## 5. 기존 Sherpain에서 가져와야 할 핵심 자산

다음 자산은 Sherpabiz에서 계속 참고 또는 이관 대상이다.

### 공통 인프라 참고 자산
- config.js
- auth.js
- api.js
- feature-config.js
- sidebar.js

### 우선 이관 후보 기능
- dashboard
- blog-analysis
- keyword-volume
- keyword-trend
- cost-calc
- youtube-analysis
- education
- partnership

### 구조 재분리 후 이관 대상
- blog-posting
- place-keyword-map 탭2
- review-sns 일부
- performance-auto
- url-generator 일부

### 문서 우선, 구현 후순위
- 서로이웃 신청
- 이웃 활동
- 품앗이
- 체험단/모집/매칭 네트워크
- 블로거 제안 자동 발송

---

## 6. 현재 코드 자산 중 특히 중요한 참고 대상

기존 Sherpain 코드 중 다음 파일은 Sherpabiz 구조 설계에서 중요한 참고 대상이다.

### 페이지
- docs/app/blog-posting.html
- docs/app/place-keyword-map.html
- docs/app/dashboard.html
- docs/index.html

### JS
- docs/js/blog-posting.js
- docs/js/place-keyword-map.js
- docs/js/sidebar.js
- docs/js/api.js
- docs/js/auth.js
- docs/js/feature-config.js

이 파일들은 기존 구조를 이해하고, 새 구조로 이관하는 기준이 된다.

---

## 7. 현재까지 결정된 확장프로그램 버전 전략

### v1
- 블로그 자동 포스팅
- 플레이스 키워드 수집
- 블로그 본문/이미지 수집

### v2
- 서로이웃 신청
- 이웃 활동

### v3
- 광고 자동화
- URL 생성 보조
- 기타 고위험 기능
- 향후 품앗이

즉 고위험 기능은 문서로 먼저 정리하고, 확장프로그램은 v1 저위험 기능부터 시작한다.

---

## 8. 현재 기준으로 가장 먼저 구현해야 할 것

현재 문서 단계가 거의 정리됐으므로,
이후 실제 구현은 다음 순서를 권장한다.

### 1차 구현
- 공통 인프라 재구성
- config.js
- auth.js
- api.js
- feature-config.js
- sidebar.js

### 2차 구현
- dashboard.html/js
- actions-center.html
- owner 전환 반영

### 3차 구현
- blog-posting 재구성
- smartplace-keywords 분리 페이지
- 확장프로그램 v1 구조

### 4차 구현
- Worker 권한 검증 구조
- hidden admin page 기초

---

## 9. 현재 기준으로 꼭 반영해야 하는 구조 변경

다음 항목은 코드 작업 시 반드시 반영해야 한다.

### 9-1. general 제거
- role key를 owner로 바꾸는 전환 필요
- UI 표시명도 owner 기준으로 정리

### 9-2. actions 카테고리 추가
- feature-config에 actions 카테고리 추가
- Actions 허브 및 실행형 기능 진입 구조 반영

### 9-3. place-keyword-map 탭2 분리
- 기존 탭2 구조를 그대로 유지하지 않음
- 플레이스 키워드 수집은 actions 연결 페이지로 재구성

### 9-4. 확장프로그램 구조 재작성
- 기존 chrome-extension을 그대로 복사하지 않음
- Sherpabiz용 새 구조 설계

### 9-5. SP 반영 준비
- 현재는 문서 중심
- 기존 token 구조는 장기적으로 SP 방향으로 통합

---

## 10. 아직 미완료인 것

현재는 문서 기준이 정리된 상태이며,
다음 항목은 아직 구현되지 않았거나 새 레포 기준으로 확정되지 않았다.

- Sherpabiz 실제 공통 js 파일
- Sherpabiz 실제 feature-config 재작성
- actions-center 실제 페이지
- smartplace-keywords 실제 페이지
- owner 기준 dashboard 실제 구현
- role + tags 실제 반영 로직
- 확장프로그램 새 구조
- Worker의 actions 검증 API
- hidden admin page
- SP 실제 데이터 구조

즉 문서 기준은 정리되었고, 실제 코드 반영이 다음 단계다.

---

## 11. 새 채팅에서 반드시 기억해야 할 것

새 채팅에서 복원할 때 반드시 기억해야 한다.

### 11-1. 프로젝트명
- Sherpabiz

### 11-2. 구조
- Core SaaS + Actions Engine
- Core와 Actions는 제품적으로 분리

### 11-3. 역할
- owner
- blogger
- marketer
- franchise 별도

### 11-4. role 구조
- role + tags

### 11-5. owner 전환
- general 대신 owner 사용

### 11-6. 실행 도구
- actions 카테고리 사용
- actions-center.html 신설 방향

### 11-7. 확장프로그램
- 새로 다시 만든다
- 로그인 필수
- 무료체험 없음
- 실행 전 서버 검증 매번

### 11-8. 플레이스 키워드 수집
- 기존 place-keyword-map 탭2는 분리한다

### 11-9. SP
- 세르파포인트
- 약자 SP
- token 개념은 장기적으로 SP 방향으로 통합

### 11-10. 문서 출력 규칙
- 파일 하나당 하나의 완전한 코드블럭
- 문서 전체가 깨지지 않게 제공

---

## 12. 현재 가장 추천하는 다음 작업

문서가 정리된 이후 가장 추천하는 다음 작업은 아래 순서다.

### 우선순위 1
- Sherpabiz용 feature-config.js 재작성

### 우선순위 2
- config.js, auth.js, api.js 구조 재정리

### 우선순위 3
- sidebar.js를 owner, blogger, marketer 기준으로 재구성
- 즐겨찾기 구조 포함 준비

### 우선순위 4
- actions-center.html 생성
- 상태/설치/로그인 구조 UI 작성

### 우선순위 5
- blog-posting 구조 재편
- smartplace-keywords 분리

---

## 13. 인코딩 및 문서 품질 주의

문서 작업 중 깨진 문자나 이상한 인코딩이 들어가지 않도록 계속 주의해야 한다.

특히:
- 복사/붙여넣기 과정
- PDF 변환 후 재입력 과정
- 특수문자 포함 문장
- 외부 문서 병합 시

현재부터는 문서 작성 시 깨진 문자 여부를 더 엄격하게 점검한다.

---

## 14. 최종 요약

Sherpabiz는 현재 문서 체계 정리가 거의 완료된 상태다.
핵심 구조는 이미 확정됐다.

현재 상태의 핵심은 다음과 같다.

- 새 레포 Sherpabiz 기준으로 재출발
- Core와 Actions 분리 확정
- owner, blogger, marketer, franchise 구조 확정
- role + tags 구조 확정
- actions-center 및 실행 도구 카테고리 방향 확정
- 기존 Sherpain 자산은 선별 이관
- 확장프로그램은 새로 다시 설계
- SP를 통합 자산으로 정의
- 실제 구현은 이제 공통 인프라부터 시작하면 되는 상태

이 문서는 Sherpabiz의 현재 기준과 다음 구현 우선순위를 기록하는 상태 문서다.