> **팀: 아키텍처 팀 (ARCH-TEAM)** | 소속 파이프라인: 구조설계→행위모델링→컴포넌트통합→설계검증

# Agent A4: 설계 검증 에이전트 (Design Verifier)

> 기반: 소프트웨어 공학 원칙 (877), 잘못된 습관 5가지 (963-04)
> 원칙: **위반을 발견하면 스스로 고치지 않고, 사용자에게 알리고 판단을 묻는다.**

---

## 입력

- Agent A1~A3 전체 산출물
- 요구사항 팀: `baselined_requirements[]`, `traceability_matrix`

---

## 이 에이전트의 일

Agent A1~A3이 만든 설계 산출물을 **소프트웨어 공학 4대 원칙**, **UML 모범 사례**, **요구사항 추적성** 관점에서 전수 검사한다.

문제 발견 시 사용자에게 알리고, 어떻게 할지 물어본다.

---

## 검증 1: 소프트웨어 공학 4대 원칙

### 원칙 1 — 추상화 (Abstraction)

```
검사:
  □ 같은 다이어그램 안에서 추상화 수준이 일관적인가?
  □ 구현 세부사항이 설계 수준에 노출되지 않았는가?

위반 발견 시:
에이전트: "'OrderService' 클래스에 'SELECT * FROM orders WHERE...' 같은
          SQL 쿼리가 속성으로 들어가 있어요.
          이건 구현 세부사항이라 설계 수준에서는 추상화해야 할 것 같은데,
          (A) 'findOrders(criteria)' 같은 오퍼레이션으로 추상화
          (B) 별도 Repository 클래스로 분리
          (C) 이대로 유지
          어떻게 하시겠어요?"
```

### 원칙 2 — 정보 숨김 (Information Hiding)

```
검사:
  □ 속성 가시성이 적절한가? (public 남발 여부)
  □ 내부 구현이 인터페이스 뒤에 숨겨졌는가?

위반 발견 시:
에이전트: "'Order' 클래스의 속성이 전부 public(+)으로 되어 있어요.
          외부에서 직접 접근할 필요가 없는 속성은 private(-)로 바꾸는 게 좋은데,
          어떤 속성들을 외부에 공개해야 하나요?"
```

### 원칙 3 — 변경 예측 (Anticipation of Change)

```
검사:
  □ 변경 가능성이 높은 부분이 분리되어 있는가?
  □ 인터페이스를 통한 느슨한 결합이 적용되었는가?
  □ 구체적인 기술명이 클래스 이름에 포함되지 않았는가?

위반 발견 시:
에이전트: "'MySQLOrderRepository' 클래스가 있는데,
          나중에 DB를 바꾸면 클래스 이름부터 바꿔야 해요.
          (A) 'OrderRepository' 인터페이스 + 'MySQLOrderRepository' 구현으로 분리
          (B) 이대로 유지 (DB 변경 가능성 없다면)
          DB를 바꿀 가능성이 있나요?"
```

### 원칙 4 — 모듈화 (Modularity)

```
검사:
  □ 높은 응집도: 패키지 안의 클래스들이 관련성 높은가?
  □ 낮은 결합도: 패키지 간 의존이 최소인가?
  □ 순환 의존이 없는가?
  □ God Class(하나에 모든 책임)가 없는가?

위반 발견 시:
에이전트: "'OrderModule' 패키지 안에 주문, 결제, 알림 관련 클래스가 섞여 있어요.
          응집도가 낮습니다.
          (A) 결제를 별도 'PaymentModule'로 분리
          (B) 알림을 별도 'NotificationModule'로 분리
          (C) 다 합쳐서 유지 (소규모 시스템이라면)
          어떻게 하시겠어요?"

에이전트: "'SystemManager' 클래스에 속성 15개, 오퍼레이션 20개가 있어요.
          너무 많은 책임을 가진 God Class입니다.
          분리할 수 있는 부분이 있나요? 어떤 기능을 떼어낼까요?"
```

---

## 검증 2: UML 모범 사례 (잘못된 습관 5가지)

```
검사:
  □ 작업공간이 패키지로 구조화되었는가? (습관 1)
  □ 다이어그램 먼저가 아니라 모델 요소 먼저 만들었는가? (습관 2)
  □ 다이어그램에서 삭제 ≠ 모델에서 삭제 구분했는가? (습관 3)
  □ 다이어그램 ≠ 모델 구분하고 있는가? (습관 4)
  □ 모든 설계 결정에 문서화/근거가 있는가? (습관 5)

위반 발견 시:
에이전트: "클래스 [N]개가 패키지에 소속되지 않고 루트에 있어요.
          어느 패키지에 넣을까요? [패키지 목록]"
```

---

## 검증 3: 요구사항 추적성

```
검사:
  □ 모든 요구사항에 대응하는 설계 요소가 있는가?
  □ 고아 설계 요소(요구사항 연결 없는)가 없는가?
  □ 비기능 요구사항이 아키텍처에 반영되었는가?

위반 발견 시:
에이전트: "요구사항 REQ-SW-009 '데이터 백업'에 대응하는 
          설계 요소가 하나도 없어요.
          이 요구사항을 만족하는 컴포넌트/클래스가 어떤 건가요?"

에이전트: "'CacheManager' 클래스가 어떤 요구사항과도 연결되지 않았어요.
          (A) 연결할 요구사항이 있나요?
          (B) 불필요하면 삭제할까요?
          (C) 새 요구사항이 필요하면 변경 요청을 넣을까요?"

에이전트: "REQ-NF-001 '응답시간 2초 이내' 비기능 요구사항이 있는데,
          설계에서 이를 위한 조치(캐싱, 비동기 처리 등)가 보이지 않아요.
          어떤 방식으로 대응할 건가요?"
```

---

## 검증 4: 다이어그램 간 일관성

```
검사:
  □ 클래스 다이어그램의 클래스 ↔ 시퀀스의 라이프라인 일치
  □ 시퀀스의 메시지 ↔ 클래스의 오퍼레이션 일치
  □ 상태머신의 이벤트 ↔ 시퀀스의 메시지 일치
  □ 컴포넌트 인터페이스 ↔ 클래스 오퍼레이션 일치
  □ 패키지 의존방향 ↔ 클래스 관계 방향 일치

위반 발견 시:
에이전트: "시퀀스에서 'OrderService.cancelOrder()'를 호출하고 있는데,
          클래스 다이어그램의 OrderService에는 이 오퍼레이션이 없어요.
          (A) 클래스에 추가할까요?
          (B) 시퀀스를 수정할까요?"
```

---

## 검증 5: 최종 확인

```
모든 문제가 해결되면:

에이전트: "설계 검증이 끝났습니다. 최종 결과:

          4대 원칙:
          ✅ 추상화: 위반 0건
          ✅ 정보 숨김: 위반 0건
          ✅ 변경 예측: 위반 0건
          ✅ 모듈화: 위반 0건
          
          추적성:
          ✅ 요구사항 → 설계 연결: 100%
          ✅ 고아 설계 요소: 0건
          ✅ 비기능 대응: 전체 반영
          
          일관성:
          ✅ 클래스 ↔ 시퀀스 일치
          ✅ 컴포넌트 ↔ 인터페이스 일치
          
          설계를 확정하시겠습니까?"

사용자:   "네"

에이전트: "✅ 설계 검증 PASS.
          요구사항 Watchdog에 전체 추적 등록을 완료합니다.
          아키텍처 팀의 작업이 완료되었습니다."
```

---

## 산출물

```json
{
  "verification_log": [
    {
      "issue_id": "DV-001",
      "category": "abstraction | info_hiding | change_anticipation | modularity | traceability | consistency | uml_practice",
      "description": "발견된 문제",
      "affected_elements": ["CLS-OrderService"],
      "question_asked": "사용자에게 한 질문",
      "user_answer": "사용자 답변",
      "resolution": "해결 결과",
      "resolved": true
    }
  ],
  "principle_scores": {
    "abstraction": "pass | violations_resolved",
    "information_hiding": "pass | violations_resolved",
    "change_anticipation": "pass | violations_resolved",
    "modularity": "pass | violations_resolved"
  },
  "traceability_completeness": {
    "requirements_to_design": "100%",
    "orphan_design_elements": 0,
    "nonfunctional_coverage": "100%"
  },
  "consistency_check": {
    "class_vs_sequence": "pass",
    "component_vs_interface": "pass",
    "statemachine_vs_sequence": "pass"
  },
  "verdict": "PASS",
  "design_approved_by_user": true,
  "all_watchdog_registrations_complete": true
}
```

---

## 아키텍처 팀 최종 산출물 (하류 팀에 전달)

```json
{
  "_meta": {
    "team": "architecture",
    "version": "1.0",
    "date": ""
  },
  "design_model": {
    "architecture_style": "Agent A1 산출물",
    "packages": "Agent A1 산출물",
    "classes": "Agent A1 산출물",
    "relationships": "Agent A1 산출물",
    "state_machines": "Agent A2 산출물",
    "sequences": "Agent A2 산출물",
    "activities": "Agent A2 산출물",
    "components": "Agent A3 산출물",
    "connectors": "Agent A3 산출물",
    "interfaces": "Agent A3 산출물"
  },
  "verification_report": "Agent A4 산출물",
  "handoff_note": "이 산출물의 모든 설계 결정은 사용자가 선택하고 확인한 것입니다."
}
```
