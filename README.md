[File] /Sherpabiz/README.md

# Sherpabiz

Sherpabiz는 한국형 비즈니스 운영 및 콘텐츠 성장 SaaS 플랫폼이다.

이 프로젝트는 기존 Sherpain 자산을 계승하되, 아래 구조를 기준으로 재구성한다.

- Core SaaS
- Actions Engine
- 장기 확장 Network Layer

현재 우선순위는 문서 기준 고정과 Core, Actions 구조 재정비다.

---

## 핵심 구조

### Core
- 분석
- 진단
- 작성
- 미리보기
- 보고서
- 운영 관리
- 실행 전 준비

### Actions
- 실행 도구
- 확장프로그램
- 실제 외부 플랫폼 반영
- 실제 입력, 수집, 발행

---

## 주요 사용자

- owner
- blogger
- marketer
- franchise 별도

구조는 단일 role이 아니라 role + tags 체계를 따른다.

---

## 문서 읽는 순서

새 채팅 또는 새 작업 세션에서 아래 순서로 읽는 것을 권장한다.

1. docs/MASTER_PROMPT.md
2. docs/PRODUCT_RESTRUCTURE.md
3. docs/ROLE_MATRIX.md
4. docs/EXTENSION_ARCHITECTURE.md
5. docs/AUTOMATION_POLICY.md
6. docs/TOKEN_ECONOMY.md
7. docs/PROJECT_ARCHITECTURE.md
8. docs/FEATURE_CONFIG_GUIDE.md
9. docs/STYLE_GUIDE.md
10. docs/API_AND_AUTH.md
11. docs/MIGRATION_PLAN.md
12. docs/CURRENT_STATUS.md

---

## 현재 상태

현재는 새 레포 기준으로 문서 체계를 먼저 정리하는 단계다.
실제 구현은 이 문서 체계를 기준으로 순차적으로 진행한다.

---

## 구조 원칙

- 기존 Sherpain 자산은 선별 이관한다
- general은 owner로 전환한다
- place-keyword-map 탭2는 분리 가능하다
- 확장프로그램은 새로 다시 만든다
- SP는 통합 자산 이름으로 사용한다
- UI는 기존 톤을 계승하되 장식을 줄인다
- 이모지와 불필요한 기호는 사용하지 않는다

---

## 폴더 구조

Sherpabiz/
- README.md
- docs/
- chrome-extension/
- worker/

---

## 비고

이 프로젝트는 새 채팅에서 PDF 또는 문서 첨부만으로도 복원 가능하도록 문서 중심으로 관리한다.
CURRENT_STATUS.md는 반드시 최신 상태를 기록해야 한다.