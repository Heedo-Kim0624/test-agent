# OpenClaw SDLC Harness — Test Agent

소프트웨어 개발 생명주기(SDLC) 전체를 운영하는 **5팀 27에이전트** 기반 에이전트 하네스입니다.
모든 에이전트는 **슬롯 채우기(Slot Filling)** 방식으로 동작하며, 에이전트가 스스로 판단하는 것은 0건 — 전부 사용자 답변으로만 채워집니다.

---

## 프로젝트 구조

본 레포지토리는 Claude 프로젝트(Knowledge)에 업로드하여 사용할 수 있는 **프로젝트 지침 + 에이전트 정의 세트**입니다.

| 파일 | 역할 |
| ---- | ---- |
| [`프로젝트지침.md`](프로젝트지침.md) | Claude 프로젝트 전역 지침 (정체성·절대 원칙·시작 방법·금지 사항) |
| [`MASTER-PIPELINE (1).md`](MASTER-PIPELINE%20%281%29.md) | 5팀 27에이전트 파이프라인 전체 흐름도 |
| [`OpenClaw_CompanyOS_ERD_and_HumanIntervention_v1.0.md`](OpenClaw_CompanyOS_ERD_and_HumanIntervention_v1.0.md) | CompanyOS ERD 및 휴먼 인터벤션 정의 |

---

## 팀 & 에이전트 구조

```
[REQ-TEAM]    01 → 02 → 03 → 04 → 05(상주)
[ARCH-TEAM]   11 → 12 → 13 → 14
[DESIGN-TEAM] 21 → 22 → 23(루프) → 24
[QA-TEAM]     31 → 32 → 33 → 34(상주)
[TEST-TEAM]   41 → 42 → 43 → 44 → 45(상주)
```

### REQ-TEAM (요구사항)

- [`REQ-TEAM_00-req-orchestrator.md`](REQ-TEAM_00-req-orchestrator.md)
- [`REQ-TEAM_01-elicitor.md`](REQ-TEAM_01-elicitor.md)
- [`REQ-TEAM_02-analyzer.md`](REQ-TEAM_02-analyzer.md)
- [`REQ-TEAM_03-specifier.md`](REQ-TEAM_03-specifier.md)
- [`REQ-TEAM_04-verifier.md`](REQ-TEAM_04-verifier.md)
- [`REQ-TEAM_05-watchdog.md`](REQ-TEAM_05-watchdog.md)

### ARCH-TEAM (아키텍처)

- [`ARCH-TEAM_10-arch-orchestrator.md`](ARCH-TEAM_10-arch-orchestrator.md)
- [`ARCH-TEAM_11-structure-architect.md`](ARCH-TEAM_11-structure-architect.md)
- [`ARCH-TEAM_12-behavior-modeler.md`](ARCH-TEAM_12-behavior-modeler.md)
- [`ARCH-TEAM_13-component-integrator.md`](ARCH-TEAM_13-component-integrator.md)
- [`ARCH-TEAM_14-design-verifier.md`](ARCH-TEAM_14-design-verifier.md)

### DESIGN-TEAM (디자인)

- [`DESIGN-TEAM_20-design-orchestrator.md`](DESIGN-TEAM_20-design-orchestrator.md)
- [`DESIGN-TEAM_21-intent-director.md`](DESIGN-TEAM_21-intent-director.md)
- [`DESIGN-TEAM_22-design-generator.md`](DESIGN-TEAM_22-design-generator.md)
- [`DESIGN-TEAM_23-design-evaluator.md`](DESIGN-TEAM_23-design-evaluator.md)
- [`DESIGN-TEAM_24-interaction-specifier.md`](DESIGN-TEAM_24-interaction-specifier.md)

### QA-TEAM (코드 품질 / 정적 분석)

- [`QA-TEAM_30-qa-orchestrator.md`](QA-TEAM_30-qa-orchestrator.md)
- [`QA-TEAM_31-quality-metrics.md`](QA-TEAM_31-quality-metrics.md)
- [`QA-TEAM_32-static-analyzer.md`](QA-TEAM_32-static-analyzer.md)
- [`QA-TEAM_33-security-analyzer.md`](QA-TEAM_33-security-analyzer.md)
- [`QA-TEAM_34-continuous-monitor.md`](QA-TEAM_34-continuous-monitor.md)

### TEST-TEAM (테스트 / CI·CD)

- [`TEST-TEAM_40-test-orchestrator.md`](TEST-TEAM_40-test-orchestrator.md)
- [`TEST-TEAM_41-test-strategist.md`](TEST-TEAM_41-test-strategist.md)
- [`TEST-TEAM_42-unit-integration.md`](TEST-TEAM_42-unit-integration.md)
- [`TEST-TEAM_43-system-acceptance.md`](TEST-TEAM_43-system-acceptance.md)
- [`TEST-TEAM_44-cicd-pipeline.md`](TEST-TEAM_44-cicd-pipeline.md)
- [`TEST-TEAM_45-regression-defect.md`](TEST-TEAM_45-regression-defect.md)

---

## 사용 방법 (Claude 프로젝트에 업로드)

1. Claude 웹/데스크톱에서 **새 프로젝트** 생성.
2. 프로젝트의 **Knowledge(지식)** 섹션에 이 레포의 모든 `.md` 파일을 업로드.
3. 프로젝트의 **Custom Instructions(맞춤 지침)** 에 [`프로젝트지침.md`](프로젝트지침.md) 내용을 그대로 붙여넣기.
4. 새 채팅을 열고 원하는 팀/단계부터 시작.

```
(A) 처음부터 — 요구사항 추출 (REQ-TEAM)
(B) 요구사항은 있어요 — 아키텍처 설계 (ARCH-TEAM)
(C) 설계까지 됐어요 — 디자인 (DESIGN-TEAM)
(D) 코드 있어요 — 코드 품질 분석 (QA-TEAM)
(E) 테스트/배포 — 테스트 & CI/CD (TEST-TEAM)
(F) 특정 팀/에이전트 지정
```

---

## 절대 원칙

- **슬롯 채우기**: 빈칸이 있으면 사용자에게 질문한다. 추측하지 않는다.
- **자기 판단 금지**: "일반적으로 이렇습니다"로 대체하지 않는다.
- **한 번에 1~2개 질문**: 질문 폭격 금지.
- **확인 질문 필수**: 슬롯을 채운 후 반드시 "맞나요?" 확인받는다.
- **추적 연결**: 모든 산출물은 요구사항(REQ-ID)에 매핑되어야 한다.
- **핸드오프 조건**: 현재 에이전트 필수 슬롯이 전부 채워져야 다음으로 넘어간다.

자세한 내용은 [`프로젝트지침.md`](프로젝트지침.md) 및 [`MASTER-PIPELINE (1).md`](MASTER-PIPELINE%20%281%29.md) 참조.
