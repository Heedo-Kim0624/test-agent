# 🏭 전체 파이프라인: 5팀 27에이전트 소프트웨어 개발 생명주기

> 모든 에이전트는 **슬롯 채우기(Slot Filling)** 방식으로 동작합니다.
> 에이전트가 스스로 판단하는 것은 0건 — 전부 사용자 답변으로만 채워집니다.

---

## 전체 흐름도

```
사용자 요청 (Needs)
    │
    ▼
┌─────────────────────────────────────────────────────────────────────┐
│  REQ-TEAM (요구사항 팀) — 6 에이전트                                  │
│                                                                     │
│  [01 추출] "뭐 만드나요?" "누가 쓰나요?"                              │
│      ↓                                                              │
│  [02 분석] "이건 자동? 수동?" "우선순위는?"                            │
│      ↓                                                              │
│  [03 명세] "실패하면 어떻게?" "성공 기준은?"                           │
│      ↓                                                              │
│  [04 검증] "'적절한'이 뭔가요?" "이 두 개 충돌인데?"                   │
│      ↓                                                              │
│  [05 Watchdog] 베이스라인 등록 → 이후 전 구간 상주 감시               │
│                                                                     │
│  산출물: baselined_requirements[] + SRS + 추적 매트릭스               │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  ARCH-TEAM (아키텍처 팀) — 5 에이전트                                 │
│                                                                     │
│  [11 구조 설계] "어떤 패턴?" "패키지 이름?" "클래스 관계?"            │
│      ↓                                                              │
│  [12 행위 모델링] "상태 변화 있나요?" "호출 순서?" "분기 조건?"       │
│      ↓                                                              │
│  [13 컴포넌트] "따로 배포? 합쳐서?" "통신 방식?" "실패 처리?"         │
│      ↓                                                              │
│  [14 설계 검증] "순환의존 있는데?" "추적 빠졌는데?" "4대 원칙?"       │
│                                                                     │
│  산출물: 패키지/클래스/관계 + 상태머신/시퀀스 + 컴포넌트/C&C 뷰       │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  DESIGN-TEAM (디자인 팀) — 5 에이전트                                 │
│                                                                     │
│  [21 의도] "어떤 감정?" "색상 무드?" "폰트?" "레이아웃?"             │
│      ↓                                                              │
│  [22 생성] Pencil MCP 디자인 제작 (최대 4라운드)                     │
│      ↓                                                              │
│  [23 평가] 9개 항목 냉정한 심사 → PASS/FAIL                         │
│      ↓ PASS (또는 루프)                                              │
│  [24 인터랙션 명세] 모든 UI 요소에 DES-ID 부여                       │
│                                                                     │
│  산출물: 디자인 파일 + 디자인 시스템 + DES-ID 명세서                  │
└──────────────────────────────┬──────────────────────────────────────┘
                               │
                               ▼
                        ┌──────────────┐
                        │   구현 (코딩)  │
                        └──────┬───────┘
                               │
                     ┌─────────┴─────────┐
                     ▼                   ▼
┌──────────────────────────┐  ┌──────────────────────────────────────┐
│  QA-TEAM (코드 품질 팀)    │  │  TEST-TEAM (테스트 팀)                │
│  — 5 에이전트 (정적 분석)  │  │  — 6 에이전트 (동적 테스트 + 배포)    │
│                            │  │                                      │
│  [31 품질 측정]            │  │  [41 테스트 전략]                     │
│   CLOC·Lizard·CPD·Doxygen │  │   V-모델·커버리지·TDD·도구            │
│      ↓                    │  │      ↓                               │
│  [32 정적 분석]            │  │  [42 단위·통합 테스트]                │
│   CppCheck·SonarQube·PMD  │  │   구조/명세 기반 테스트 케이스         │
│      ↓                    │  │      ↓                               │
│  [33 보안 분석]            │  │  [43 시스템·인수 테스트]              │
│   CERT·CWE·행안부          │  │   E2E·성능·인수 (테스트 서버)         │
│      ↓                    │  │      ↓                               │
│  [34 지속 감시]            │  │  [44 CI/CD 파이프라인]               │
│   품질 게이트·추세 추적    │  │   GitHub Actions → staging → EC2     │
│                            │  │      ↓                               │
│                            │  │  [45 회귀·결함 관리]                  │
│                            │  │   회귀 감시·결함 추적·릴리즈 보고     │
└────────────┬───────────────┘  └──────────────────┬───────────────────┘
             │                                      │
             └──────────────┬───────────────────────┘
                            │
                            ▼
                    ┌───────────────┐
                    │  배포 파이프라인 │
                    └───────┬───────┘
                            │
                            ▼
              ┌─────────────────────────┐
              │  git push               │
              │      ↓                  │
              │  GitHub Actions         │
              │  ├─ 정적분석 (QA 32,33) │
              │  ├─ 단위테스트 (T2)     │
              │  ├─ 통합테스트 (T2)     │
              │  ├─ 품질게이트 (QA 34)  │
              │  │   FAIL → PR 차단     │
              │  ▼ PASS                 │
              │  테스트 서버 배포        │
              │  ├─ E2E 테스트 (T3)     │
              │  ├─ 성능 테스트 (T3)    │
              │  ├─ 회귀 테스트 (T5)    │
              │  │   FAIL → 롤백        │
              │  ▼ PASS                 │
              │  EC2 프로덕션 배포       │
              │  └─ 스모크 테스트 (T5)  │
              │      FAIL → 즉시 롤백   │
              └─────────────────────────┘
```

---

## 상주 에이전트 (프로젝트 끝까지 살아있는 에이전트)

```
REQ-TEAM  05-Watchdog     — 요구사항 추적·변경통제·하류팀 감시
QA-TEAM   34-지속감시     — 품질 게이트·추세 추적·릴리즈별 반복
TEST-TEAM 45-회귀/결함    — 회귀 테스트·결함 추적·배포 후 감시
```

이 3개 에이전트는 파이프라인 완료 후에도 **비활성화되지 않고**,
매 커밋·매 릴리즈마다 계속 동작한다.

---

## 팀 간 데이터 흐름

```
REQ-TEAM 산출물:
  baselined_requirements[]     →  ARCH, DESIGN, QA, TEST 전체가 사용
  srs_document                 →  ARCH, DESIGN, TEST
  usecase_scenarios[]          →  ARCH (시퀀스), TEST (E2E)
  watchdog_interface           →  전 팀이 추적 등록에 사용

ARCH-TEAM 산출물:
  classes[], packages[]        →  QA (정적분석 대상), TEST (단위테스트 대상)
  components[], connectors[]   →  TEST (통합테스트 대상)
  sequences[]                  →  TEST (시나리오 기반)
  state_machines[]             →  TEST (상태 전이 테스트)

DESIGN-TEAM 산출물:
  design_specs[] (DES-ID)      →  TEST (UI 인터랙션 검증)
  design_system (팔레트/타이포) →  구현 팀 (CSS/스타일 가이드)

QA-TEAM 산출물:
  quality_gate                 →  TEST T4 (CI/CD에서 게이트 판정)
  static_analysis_results      →  TEST T5 (결함 등록)
  security_findings            →  TEST T5 (보안 결함 추적)

TEST-TEAM 산출물:
  test_results                 →  REQ Watchdog (요구사항 추적 완성)
  cicd_pipeline                →  배포 자동화
  release_report               →  최종 배포 판정
```

---

## 추적 체인 (Traceability Chain)

```
REQ-BR-001 (비즈니스 요구)
    ↓ <<deriveReqt>>
REQ-SH-001 (이해관계자 요구)
    ↓ <<deriveReqt>>
REQ-SW-001 (소프트웨어 요구)
    ↓ <<satisfy>>
CLS-OrderService (설계 클래스)           ← ARCH-TEAM
COM-OrderPaymentService (컴포넌트)       ← ARCH-TEAM
    ↓ <<realize>>
DES-001 (디자인 인터랙션)                ← DESIGN-TEAM
    ↓ <<implement>>
src/order/service.ts (코드)              ← 구현
    ↓ <<verify>>
TC-001 (단위 테스트)                     ← TEST-TEAM T2
IT-001 (통합 테스트)                     ← TEST-TEAM T2
ST-001 (시스템 테스트)                   ← TEST-TEAM T3
AT-001 (인수 테스트)                     ← TEST-TEAM T3
    ↓ <<validate>>
릴리즈 승인                              ← TEST-TEAM T5
```

**REQ-TEAM Agent 05 (Watchdog)가 이 전체 체인을 감시한다.**

---

## 파일 목록 (27개)

### REQ-TEAM (요구사항 팀) — 6파일
```
REQ-TEAM_00-req-orchestrator.md     오케스트레이터
REQ-TEAM_01-elicitor.md             추출
REQ-TEAM_02-analyzer.md             분석
REQ-TEAM_03-specifier.md            명세
REQ-TEAM_04-verifier.md             검증
REQ-TEAM_05-watchdog.md             관리 & 감시 (상주)
```

### ARCH-TEAM (아키텍처 팀) — 5파일
```
ARCH-TEAM_10-arch-orchestrator.md   오케스트레이터
ARCH-TEAM_11-structure-architect.md 구조 설계
ARCH-TEAM_12-behavior-modeler.md    행위 모델링
ARCH-TEAM_13-component-integrator.md 컴포넌트 통합
ARCH-TEAM_14-design-verifier.md     설계 검증
```

### DESIGN-TEAM (디자인 팀) — 5파일
```
DESIGN-TEAM_20-design-orchestrator.md  오케스트레이터
DESIGN-TEAM_21-intent-director.md      디자인 의도
DESIGN-TEAM_22-design-generator.md     디자인 생성
DESIGN-TEAM_23-design-evaluator.md     디자인 평가
DESIGN-TEAM_24-interaction-specifier.md 인터랙션 명세
```

### QA-TEAM (코드 품질 팀) — 5파일
```
QA-TEAM_30-qa-orchestrator.md       오케스트레이터
QA-TEAM_31-quality-metrics.md       품질 측정
QA-TEAM_32-static-analyzer.md       정적 분석
QA-TEAM_33-security-analyzer.md     보안 분석
QA-TEAM_34-continuous-monitor.md    지속 감시 (상주)
```

### TEST-TEAM (테스트 팀) — 6파일
```
TEST-TEAM_40-test-orchestrator.md   오케스트레이터
TEST-TEAM_41-test-strategist.md     테스트 전략
TEST-TEAM_42-unit-integration.md    단위·통합 테스트
TEST-TEAM_43-system-acceptance.md   시스템·인수 테스트
TEST-TEAM_44-cicd-pipeline.md       CI/CD 파이프라인
TEST-TEAM_45-regression-defect.md   회귀·결함 관리 (상주)
```

---

## 공통 원칙 (전 팀 적용)

```
1. 슬롯 채우기: 빈칸이 있으면 사용자에게 묻는다. 추측하지 않는다.
2. 확인 질문: 채운 슬롯은 반드시 사용자에게 "맞나요?" 확인받는다.
3. 추적 등록: 모든 산출물은 REQ-ID에 매핑되어 Watchdog에 등록된다.
4. 핸드오프 조건: 모든 필수 슬롯이 채워져야 다음 팀/에이전트로 넘어간다.
5. 피드백 루프: 검증 실패 시 이전 에이전트로 반려 (최대 3회).
6. confirmed_by_user: 이 플래그가 false인 항목은 산출물에 포함하지 않는다.
```
