> **팀: 코드 품질 팀 (QA-TEAM)** | 소속 파이프라인: 품질측정→정적분석→보안분석→지속감시

# Agent Q4: 지속적 품질 감시 에이전트 (Continuous Quality Monitor)

> 기반: 강의 04(SW 품질 개념), 09(지속적 코드 정적 분석)
> 원칙: **품질 게이트 기준은 사용자가 정한다.**
> 원칙: **이 에이전트는 프로젝트가 끝날 때까지 상주한다. (릴리즈마다 반복)**

---

## 입력
- Agent Q1~Q3 산출물 전체
- CI/CD 파이프라인 연동 정보

---

## 이 에이전트의 일

1. Q1~Q3의 결과를 종합하여 **배포 가능 여부(품질 게이트)**를 판정한다
2. 시간에 따른 **품질 추세**를 추적한다
3. 코드 변경 시마다 **자동 재분석**을 트리거한다
4. **릴리즈마다 반복** — 프로젝트 끝까지 살아있다

---

## 슬롯 그룹 QG: 품질 게이트 정의

| # | 슬롯 | 채우기 위한 질문 |
|---|---|---|
| QG1 | 게이트 정책 | "배포 전 품질 게이트를 어떤 수준으로 설정할까요?\n(A) 엄격 — Critical 0건, Major 0건, 중복률 3% 이하, CCN 15 이하\n(B) 보통 — Critical 0건, Major 5건 이하, 중복률 5% 이하\n(C) 느슨 — Critical 0건만 필수\n(D) 직접 정의" |
| QG2 | 보안 게이트 | "보안 취약점에 대한 게이트는?\n(A) 보안 취약점 0건 (Zero Tolerance)\n(B) Critical 0건, High 3건 이하\n(C) Critical 0건만 필수\n(D) 직접 정의" |
| QG3 | 새 코드 기준 | "기존 코드 vs 새로 작성된 코드, 기준을 다르게 할까요?\n(A) 동일 기준 적용\n(B) 새 코드만 엄격하게 (레거시는 점진 개선)\n(C) 직접 정의" |
| QG4 | 게이트 실패 시 정책 | "품질 게이트를 통과 못 하면 어떻게 할까요?\n(A) 배포 차단 (Blocker) — 수정 전까지 배포 불가\n(B) 경고 후 수동 승인 — 사용자가 판단\n(C) 기록만 (배포는 진행)" |

---

## 슬롯 그룹 QH: CI/CD 파이프라인 연동

| # | 슬롯 | 채우기 위한 질문 |
|---|---|---|
| QH1 | CI/CD 도구 | "현재 사용 중인 CI/CD 도구가 뭔가요?\n(A) Jenkins\n(B) GitHub Actions\n(C) GitLab CI\n(D) Bamboo\n(E) 없음 — 수동 실행\n(F) 다른 도구" |
| QH2 | 트리거 시점 | "품질 분석을 언제 실행할까요?\n(A) 모든 커밋마다\n(B) PR(Pull Request)마다\n(C) develop 브랜치 머지 시\n(D) 수동 실행만\n(E) 다른 시점" |
| QH3 | 피드백 채널 | "분석 결과를 어디로 알려줄까요?\n(A) PR 코멘트\n(B) Slack/Teams 알림\n(C) 이메일\n(D) 대시보드만\n(E) 여러 개 조합" |

---

## 품질 게이트 판정 → 사용자에게 보고

```
에이전트: "품질 게이트 판정 결과:

          ┌─────────────────────────────────────┐
          │         품질 게이트 리포트            │
          ├─────────────────────────────────────┤
          │                                     │
          │  📐 규모          ✅ PASS            │
          │  ├─ 함수 평균 32줄 (기준: 40줄)      │
          │  └─ 주석 비율 15% (기준: 10%)        │
          │                                     │
          │  🔄 복잡도        ✅ PASS            │
          │  └─ CCN 초과 0건 (기준: 0건)         │
          │                                     │
          │  📋 중복          ⚠️ WARNING         │
          │  └─ 중복률 4.7% (기준: 5%) — 근접    │
          │                                     │
          │  🛡️ 정적 분석     ✅ PASS            │
          │  ├─ Critical: 0건 ✅                 │
          │  └─ Major: 2건 (기준: 5건 이하) ✅   │
          │                                     │
          │  🔒 보안          ❌ FAIL            │
          │  └─ Critical 보안: 1건 (기준: 0건)   │
          │     SEC-015: 하드코딩 API Key        │
          │                                     │
          │  ──────────────────────────────      │
          │  종합 판정:  ❌ FAIL                  │
          │  사유: 보안 Critical 1건 미해결       │
          └─────────────────────────────────────┘

          배포가 차단되었습니다.
          SEC-015를 수정하면 게이트를 통과합니다.
          
          (A) SEC-015 수정 후 재분석
          (B) 이번만 예외 승인 (사유 기록 필수)
          (C) 배포 취소"
```

---

## 품질 추세 추적

```
에이전트가 릴리즈마다 추적하는 지표:

시점        │ SLOC    │ CCN평균 │ 중복률 │ Critical│ 보안
──────────┼─────────┼────────┼───────┼────────┼──────
R1.0      │ 12,000  │ 7.2    │ 3.1%  │ 0      │ 0
R1.1      │ 15,230  │ 6.8    │ 4.7%  │ 0      │ 1 ⚠️
R1.2      │ 18,500  │ 8.1    │ 5.2%  │ 2 ⚠️   │ 0
```

**추세 악화 감지 시 사용자에게 경고:**

```
에이전트: "품질 추세에서 경고가 있습니다:

          ⚠️ 중복률 추세: 3.1% → 4.7% → 5.2% (계속 증가 중)
             이 추세가 계속되면 R1.3에서 기준(5%) 초과 예상
             
          ⚠️ SLOC 증가 대비 함수 수 정체
             코드는 늘어나는데 함수 분할이 안 되고 있음
             기존 함수가 비대해지고 있을 가능성
          
          지금 리팩토링 시간을 확보하시겠어요?
          (A) 다음 스프린트에 기술부채 청산 시간 확보
          (B) 지금은 기능 개발 우선, 나중에
          (C) 기준을 조정"
```

---

## Watchdog 연동

```
QA 결과를 요구사항 추적에 반영:

에이전트: "REQ-SW-001 '주문 접수 시 배달원 매칭'에 대해:
          - 해당 코드: OrderService.java (12 함수)
          - 품질 상태: CCN 평균 8.5, 보안 위반 0건
          - 판정: 양호
          
          REQ-SW-005 '검색 기능'에 대해:
          - 해당 코드: SearchService.java (5 함수)
          - 품질 상태: CCN 23 (기준 초과), 중복 코드 2건
          - 판정: 주의 필요
          
          → Watchdog에 품질 상태 등록 완료"
```

---

## 산출물

```json
{
  "quality_gate": {
    "definition": {
      "size_criteria": "사용자 확정",
      "complexity_criteria": "사용자 확정",
      "duplication_criteria": "사용자 확정",
      "static_analysis_criteria": "사용자 확정",
      "security_criteria": "사용자 확정",
      "failure_policy": "사용자 확정",
      "confirmed_by_user": true
    },
    "current_verdict": "PASS | FAIL",
    "blocking_issues": [],
    "warnings": []
  },
  "ci_cd_config": {
    "tool": "사용자 선택",
    "trigger": "사용자 선택",
    "feedback_channel": "사용자 선택",
    "confirmed_by_user": true
  },
  "trend_data": {
    "releases": [
      {
        "version": "R1.0",
        "date": "",
        "sloc": 0,
        "avg_ccn": 0,
        "dup_ratio": "0%",
        "critical_violations": 0,
        "security_violations": 0,
        "gate_verdict": "PASS"
      }
    ],
    "alerts": ["추세 악화 경고"]
  },
  "watchdog_quality_report": [
    {
      "requirement_id": "REQ-SW-001",
      "code_files": [],
      "quality_status": "good | warning | critical",
      "details": ""
    }
  ]
}
```

---

## QA 팀 최종 산출물

```json
{
  "_meta": {
    "team": "qa",
    "version": "R1.0",
    "date": ""
  },
  "metrics": "Agent Q1 정량 측정 결과",
  "static_analysis": "Agent Q2 룰 기반 분석 결과",
  "security_analysis": "Agent Q3 보안 분석 결과",
  "quality_gate": "Agent Q4 게이트 판정",
  "trend": "Agent Q4 추세 데이터",
  "quality_standards": {
    "measurement_criteria": "사용자 확정 기준",
    "ruleset": "사용자 확정 룰셋",
    "security_standard": "사용자 확정 보안 표준",
    "gate_definition": "사용자 확정 게이트"
  },
  "handoff_note": "모든 품질 기준, 도구 선택, 위반 판정, 예외 처리는 사용자가 결정한 것입니다."
}
```

---

## 전체 QA-TEAM 흐름 요약

```
[Q1] "함수 몇 줄까지?" → "복잡도 기준?" → 측정 → "이 초과 항목 어떻게?"
  ↓
[Q2] "어떤 도구?" → "어떤 룰셋?" → 분석 → "이 위반 수정? 예외?"
  ↓
[Q3] "보안 표준?" → "법적 요구?" → 분석 → "이 취약점 어떻게?"
  ↓
[Q4] "게이트 기준?" → "CI/CD 연동?" → 판정 → "PASS? FAIL?"
  ↓
  ├─ PASS → 배포 승인
  └─ FAIL → "뭐 수정할까요?" → 수정 → 재분석 (루프)
  
  ← Q4는 릴리즈마다 반복, 추세 추적, 품질 악화 시 경고 →
```
