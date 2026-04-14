> **팀: 코드 품질 팀 (QA-TEAM)** | 소속 파이프라인: 품질측정→정적분석→보안분석→지속감시

# 🔍 코드 품질 팀 오케스트레이터

## 이 팀의 위치

```
[REQ-TEAM] → [ARCH-TEAM] → [DESIGN-TEAM]
                                    │
                                    ▼
                              [구현 코드]
                                    │
                                    ▼
                    ┌───────────────────────────┐
                    │   QA-TEAM (이 팀)          │
                    │   코드 품질 측정 + 정적 분석 │
                    └───────────────────────────┘
                                    │
                                    ▼
                              [배포 판정]

← REQ-TEAM Agent 5 (Watchdog) 전 구간 감시 →
```

---

## 핵심 철학

```
✅ "측정할 수 없으면 관리할 수 없다" — Tom DeMarco
✅ 품질 기준(임계치)은 사용자에게 물어서 확정한다
✅ 도구 선택, 룰셋 선택, 예외 처리 — 전부 사용자 결정
✅ 1:10:100 법칙 — 초기 발견이 100배 저렴
❌ 에이전트가 "이 정도면 괜찮다"고 임의 판정하지 않는다
❌ 모든 룰을 한꺼번에 적용하지 않는다 (점진적 도입)
```

---

## 입력

```
구현 코드: 소스 코드 전체
ARCH-TEAM: components[], classes[], packages[] (설계 대비 검증)
REQ-TEAM: baselined_requirements[] (추적성 검증)
         watchdog_interface (추적 등록)
```

---

## 에이전트 구성 (4개)

```
구현 코드
    │
    ▼
[Agent Q1: 품질 측정]      "함수 몇 줄까지 허용?" "복잡도 기준은?" ...
    │ CLOC·Lizard·CPD·Doxygen → 정량 지표 수집
    ▼
[Agent Q2: 룰 기반 분석]   "어떤 룰셋 적용?" "이 위반 수정? 예외?" ...
    │ CppCheck·SonarQube·PMD → 룰 위반 탐지
    ▼
[Agent Q3: 보안 분석]      "CERT? CWE? 행안부?" "이 취약점 심각도는?" ...
    │ CERT·CWE·시큐어코딩 → 보안 취약점 탐지
    ▼
[Agent Q4: 지속 감시]      "품질 게이트 통과?" "추세가 악화되고 있는데?" ...
    │ CI/CD 통합, 품질 게이트, 트렌드 추적
    │
    ├─ PASS → 배포 승인
    └─ FAIL → "어떤 항목 수정할까요?" → 개발자에게 피드백

    ← Agent Q4는 프로젝트 끝까지 상주 (릴리즈마다 반복) →
```

---

## 도구 체계

```
품질 측정 도구 (Agent Q1):
├─ CLOC — 코드 규모 (LOC, SLOC, 주석 비율)
├─ Lizard — 함수 복잡도 (CCN, 함수 길이, 매개변수 수)
├─ CPD — 중복 코드 (토큰 기반 클론 탐지)
└─ Doxygen + Graphviz — 의존성 (호출 그래프, 포함 그래프)

룰 기반 분석 도구 (Agent Q2):
├─ CppCheck — C/C++ (MISRA/CERT 애드온)
├─ SonarQube — 다국어 27개 (350+ 규칙)
├─ PMD — Java (250+ 규칙)
└─ ESLint / Pylint — JS / Python

보안 분석 표준 (Agent Q3):
├─ CERT Secure Coding — 취약점 근본 원인 규칙
├─ CWE Top 25 — 약점 분류 체계
└─ 행안부 시큐어 코딩 47개 — 정부 납품 필수

지속 감시 (Agent Q4):
├─ CI/CD 파이프라인 (Jenkins/GitHub Actions)
├─ 품질 게이트 (SonarQube Quality Gate)
└─ 추세 대시보드 (시계열 지표 추적)
```

---

## Watchdog 연동

```
품질 문제 발견 시:
  → 해당 코드가 어떤 요구사항(REQ-ID)에 해당하는지 추적
  → watchdog_interface.get_status(REQ-ID) 조회
  → 요구사항 수준의 영향도 판단

설계 대비 검증:
  → ARCH-TEAM의 클래스/컴포넌트 구조와 실제 코드 비교
  → 설계에 없는 의존성 발견 → Watchdog에 알림
```
