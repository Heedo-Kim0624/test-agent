# OpenClaw CompanyOS — ERD + 인간 개입 경계 v1.0

## 왜 ERD를 한 장이 아니라 여러 뷰로 나눴나

이 시스템은 단순 채팅 앱이 아니라, **요구사항 개발 → 설계 → 구현 → 테스트 → 변경관리 → 추적관리**를 모두 품는 운영체제다.
그래서 ERD도 한 장짜리 스파게티보다 **bounded context 기준**으로 나누는 쪽이 더 읽기 쉽다.
요구사항은 개발의 출발점이고, 테스트의 근거(Test Basis)이며, 변경과 추적의 기준점이 되어야 한다. 또한 구현은 Issue/PR/CI와 연결되고, 변경은 양방향 추적과 승인 절차로 통제돼야 한다. fileciteturn12file0 fileciteturn12file1 fileciteturn12file9 fileciteturn12file11 fileciteturn12file12 fileciteturn12file16 fileciteturn12file18 fileciteturn12file19

---

## 1) 조직 / 협업 ERD

```mermaid
erDiagram
    PROJECT {
        string project_id PK
        string name
        string root_path UK
        string project_kind
        string state
        string github_repo
    }

    PROJECT_CONFIG {
        string project_id PK,FK
        string safe_point_policy_json
        string build_commands_json
        string test_commands_json
    }

    RUNTIME_HEALTH {
        string project_id PK,FK
        bool claude_code_ready
        bool openclaw_ready
        bool github_ready
        string last_checked_at
    }

    ROOM {
        string room_id PK
        string project_id FK
        string kind
        string display_name
        int position_x
        int position_y
    }

    TEAM {
        string team_id PK
        string project_id FK
        string team_type_id FK
        string room_id FK
        string display_name
        string state
        string lead_member_id FK
    }

    MEMBER {
        string member_id PK
        string project_id FK
        string team_id FK
        string member_type_id FK
        string display_name
        string state
        string assigned_work_item_id FK
        string active_session_id FK
    }

    CHANNEL {
        string channel_id PK
        string project_id FK
        string room_id FK
        string kind
        string title
        string state
    }

    MEETING {
        string meeting_id PK
        string project_id FK
        string room_id FK
        string channel_id FK
        string purpose
        string state
        string scheduled_at
        string started_at
        string ended_at
    }

    MEETING_PARTICIPANT {
        string meeting_id PK,FK
        string participant_ref_type PK
        string participant_ref_id PK
        string role
    }

    AGENDA_ITEM {
        string agenda_item_id PK
        string meeting_id FK
        string title
        int order_index
    }

    DECISION_RECORD {
        string decision_id PK
        string meeting_id FK
        string decision_type
        string summary
        string rationale
    }

    ACTION_ITEM {
        string action_item_id PK
        string meeting_id FK
        string title
        string owner_ref_type
        string owner_ref_id
        string derived_work_item_id FK
        string state
    }

    FEEDBACK_ENTRY {
        string feedback_id PK
        string project_id FK
        string author_ref_type
        string author_ref_id
        string target_type
        string target_id
        string classification
    }

    PROJECT ||--|| PROJECT_CONFIG : has
    PROJECT ||--|| RUNTIME_HEALTH : monitors
    PROJECT ||--o{ ROOM : contains
    ROOM ||--o{ TEAM : hosts
    TEAM ||--o{ MEMBER : has
    PROJECT ||--o{ CHANNEL : contains
    ROOM ||--o{ CHANNEL : owns
    PROJECT ||--o{ MEETING : owns
    ROOM ||--o{ MEETING : occurs_in
    CHANNEL ||--o{ MEETING : logs_to
    MEETING ||--o{ MEETING_PARTICIPANT : includes
    MEETING ||--o{ AGENDA_ITEM : has
    MEETING ||--o{ DECISION_RECORD : yields
    MEETING ||--o{ ACTION_ITEM : creates
    PROJECT ||--o{ FEEDBACK_ENTRY : records
```

### 핵심 해석
- `PROJECT` 가 최상위 aggregate root다. 네가 말한 **“폴더 하나 = 프로젝트 하나”**가 여기서 보장된다.
- `ROOM → TEAM → MEMBER`는 탑다운 오피스 맵과 1:1로 대응된다.
- `MEETING / DECISION_RECORD / ACTION_ITEM / FEEDBACK_ENTRY`는 “회사처럼 회의하고 로그 남기고 수정 요청을 받는다”는 UX를 데이터로 고정한 부분이다.

---

## 2) 요구사항 / 유스케이스 / 설계 / 테스트 ERD

```mermaid
erDiagram
    BUSINESS_REQUIREMENT {
        string br_id PK
        string project_id FK
        string title
        string state
        string priority
    }

    STAKEHOLDER_REQUIREMENT {
        string stk_id PK
        string project_id FK
        string title
        string state
        string priority
    }

    SOFTWARE_REQUIREMENT {
        string req_id PK
        string project_id FK
        string title
        string state
        string priority
        string test_basis_id FK
        string baseline_id FK
    }

    REQUIREMENT_PARENT_LINK {
        string parent_type PK
        string parent_id PK
        string req_id PK,FK
    }

    USE_CASE {
        string uc_id PK
        string project_id FK
        string name
        string goal
        string state
    }

    USE_CASE_REQUIREMENT {
        string uc_id PK,FK
        string req_id PK,FK
    }

    USE_CASE_SCENARIO {
        string scenario_id PK
        string uc_id FK
        string kind
        string preconditions
        string postconditions
    }

    USE_CASE_SCENARIO_STEP {
        string scenario_step_id PK
        string scenario_id FK
        int order_index
        string step_text
    }

    DESIGN_CANDIDATE {
        string design_id PK
        string project_id FK
        string title
        string state
        float selection_score
    }

    DESIGN_CANDIDATE_REQUIREMENT {
        string design_id PK,FK
        string req_id PK,FK
    }

    DESIGN_SELECTION {
        string selection_id PK
        string project_id FK
        string selected_design_id FK
        string rationale
    }

    DESIGN_SPEC {
        string design_spec_id PK
        string project_id FK
        string source_design_id FK
        string state
        string baseline_id FK
    }

    DESIGN_SPEC_REQUIREMENT {
        string design_spec_id PK,FK
        string req_id PK,FK
    }

    DESIGN_SPEC_STATE {
        string design_spec_state_id PK
        string design_spec_id FK
        string state_key
        string state_name
    }

    DESIGN_SPEC_TRANSITION {
        string design_spec_transition_id PK
        string design_spec_id FK
        string from_state_key
        string to_state_key
        string transition_name
        string trigger_event
    }

    TEST_BASIS {
        string test_basis_id PK
        string project_id FK
        string name
    }

    TEST_PLAN {
        string test_plan_id PK
        string project_id FK
        string kind
        string state
        string test_basis_id FK
        string baseline_id FK
    }

    TEST_PLAN_REQUIREMENT {
        string test_plan_id PK,FK
        string req_id PK,FK
    }

    TEST_CASE {
        string tc_id PK
        string project_id FK
        string test_plan_id FK
        string kind
        string state
        string expected_result
    }

    TEST_CASE_REQUIREMENT {
        string tc_id PK,FK
        string req_id PK,FK
    }

    TEST_CASE_USE_CASE {
        string tc_id PK,FK
        string uc_id PK,FK
    }

    TEST_CASE_STEP {
        string test_case_step_id PK
        string tc_id FK
        int order_index
        string step_text
        string input_value
        string expected_value
    }

    TEST_RUN {
        string test_run_id PK
        string project_id FK
        string test_case_id FK
        string test_plan_id FK
        string result
        string executor_ref_type
        string executor_ref_id
        string executed_at
    }

    DEFECT {
        string defect_id PK
        string project_id FK
        string detected_by_test_run_id FK
        string title
        string severity
        string state
        string assigned_member_id FK
        string fix_slice_id FK
    }

    DEFECT_REQUIREMENT {
        string defect_id PK,FK
        string req_id PK,FK
    }

    BUSINESS_REQUIREMENT ||--o{ REQUIREMENT_PARENT_LINK : parents
    STAKEHOLDER_REQUIREMENT ||--o{ REQUIREMENT_PARENT_LINK : parents
    SOFTWARE_REQUIREMENT ||--o{ REQUIREMENT_PARENT_LINK : linked

    USE_CASE ||--o{ USE_CASE_REQUIREMENT : maps
    SOFTWARE_REQUIREMENT ||--o{ USE_CASE_REQUIREMENT : mapped_by
    USE_CASE ||--o{ USE_CASE_SCENARIO : has
    USE_CASE_SCENARIO ||--o{ USE_CASE_SCENARIO_STEP : has

    DESIGN_CANDIDATE ||--o{ DESIGN_CANDIDATE_REQUIREMENT : covers
    SOFTWARE_REQUIREMENT ||--o{ DESIGN_CANDIDATE_REQUIREMENT : covered_by
    DESIGN_CANDIDATE ||--o| DESIGN_SELECTION : may_be_selected
    DESIGN_CANDIDATE ||--o{ DESIGN_SPEC : becomes
    DESIGN_SPEC ||--o{ DESIGN_SPEC_REQUIREMENT : realizes
    SOFTWARE_REQUIREMENT ||--o{ DESIGN_SPEC_REQUIREMENT : realized_by
    DESIGN_SPEC ||--o{ DESIGN_SPEC_STATE : defines
    DESIGN_SPEC ||--o{ DESIGN_SPEC_TRANSITION : defines

    TEST_BASIS ||--o{ SOFTWARE_REQUIREMENT : grounds
    TEST_BASIS ||--o{ TEST_PLAN : drives
    TEST_PLAN ||--o{ TEST_PLAN_REQUIREMENT : covers
    SOFTWARE_REQUIREMENT ||--o{ TEST_PLAN_REQUIREMENT : planned_for
    TEST_PLAN ||--o{ TEST_CASE : contains
    TEST_CASE ||--o{ TEST_CASE_REQUIREMENT : verifies
    SOFTWARE_REQUIREMENT ||--o{ TEST_CASE_REQUIREMENT : verified_by
    TEST_CASE ||--o{ TEST_CASE_USE_CASE : exercises
    USE_CASE ||--o{ TEST_CASE_USE_CASE : exercised_by
    TEST_CASE ||--o{ TEST_CASE_STEP : contains
    TEST_CASE ||--o{ TEST_RUN : executed_as
    TEST_RUN ||--o{ DEFECT : detects
    SOFTWARE_REQUIREMENT ||--o{ DEFECT_REQUIREMENT : implicated_in
    DEFECT ||--o{ DEFECT_REQUIREMENT : impacts
```

### 핵심 해석
- 요구사항은 `Business → Stakeholder → Software Requirement` 계층을 가진다. 이는 비즈니스/이해관계자/소프트웨어 요구사항을 구분하라는 요구사항 공학 원칙에 맞춘 구조다. fileciteturn12file8
- `USE_CASE`는 사용자 가치가 보이는 서비스 단위이고, 각 유스케이스는 시나리오와 스텝으로 상세화된다. 시스템 경계·액터·유스케이스·관계 정의가 요구사항 분석의 핵심이라는 자료와 맞닿아 있다. fileciteturn12file10 fileciteturn12file14
- `TEST_BASIS / TEST_PLAN / TEST_CASE / TEST_RUN / DEFECT`는 **요구사항 기반 테스트**를 강제하는 축이다. 요구사항이 테스트 근거(Test Basis)여야 하고, V-모델에서 사용자/소프트웨어 요구사항과 인수/시스템 테스트가 연결되어야 한다는 원칙을 반영했다. fileciteturn12file1 fileciteturn12file5 fileciteturn12file13 fileciteturn12file18

---

## 3) 실행 / 에이전트 / GitHub / CI ERD

```mermaid
erDiagram
    WORK_ITEM {
        string work_item_id PK
        string project_id FK
        string work_item_type_id FK
        string title
        string state
        string priority
        string owner_team_id FK
        string owner_member_id FK
        string issue_id FK
    }

    WORK_ITEM_DEPENDENCY {
        string dependency_id PK
        string from_work_item_id FK
        string to_work_item_id FK
        string kind
    }

    IMPLEMENTATION_SLICE {
        string slice_id PK
        string project_id FK
        string work_item_id FK
        string title
        string branch_id FK
        string state
    }

    IMPLEMENTATION_SLICE_REQUIREMENT {
        string slice_id PK,FK
        string req_id PK,FK
    }

    IMPLEMENTATION_SLICE_DESIGN_SPEC {
        string slice_id PK,FK
        string design_spec_id PK,FK
    }

    AGENT_SESSION {
        string session_id PK
        string project_id FK
        string member_id FK
        string runtime
        string cwd
        string state
        string last_safe_point_id FK
    }

    TOOL_INVOCATION {
        string invocation_id PK
        string session_id FK
        string tool_name
        string result_state
        string stdout_artifact_id FK
        string stderr_artifact_id FK
    }

    GITHUB_ISSUE {
        string github_issue_id PK
        string project_id FK
        string repo
        int number
        string title
        string state
        string linked_work_item_id FK
    }

    GIT_BRANCH {
        string branch_id PK
        string project_id FK
        string repo
        string name
        string head_sha
        string linked_issue_id FK
    }

    PULL_REQUEST {
        string pr_id PK
        string project_id FK
        string repo
        int number
        string state
        string linked_branch_id FK
        string ci_summary
    }

    PULL_REQUEST_WORK_ITEM {
        string pr_id PK,FK
        string work_item_id PK,FK
    }

    CI_WORKFLOW_RUN {
        string ci_run_id PK
        string project_id FK
        string workflow_name
        string status
        string conclusion
        string sha
    }

    RELEASE_RECORD {
        string release_id PK
        string project_id FK
        string version
        string candidate_baseline_id FK
        string accepted_by_ref_type
        string accepted_by_ref_id
    }

    WORK_ITEM ||--o{ WORK_ITEM_DEPENDENCY : blocks_or_relates
    WORK_ITEM ||--o{ IMPLEMENTATION_SLICE : realized_as
    IMPLEMENTATION_SLICE ||--o{ IMPLEMENTATION_SLICE_REQUIREMENT : implements
    IMPLEMENTATION_SLICE ||--o{ IMPLEMENTATION_SLICE_DESIGN_SPEC : follows
    MEMBER ||--o{ AGENT_SESSION : runs
    AGENT_SESSION ||--o{ TOOL_INVOCATION : invokes
    WORK_ITEM ||--o| GITHUB_ISSUE : tracked_as
    GITHUB_ISSUE ||--o{ GIT_BRANCH : spawns
    GIT_BRANCH ||--o{ IMPLEMENTATION_SLICE : carries
    GIT_BRANCH ||--o{ PULL_REQUEST : proposed_as
    PULL_REQUEST ||--o{ PULL_REQUEST_WORK_ITEM : includes
    WORK_ITEM ||--o{ PULL_REQUEST_WORK_ITEM : included_in
    PROJECT ||--o{ CI_WORKFLOW_RUN : executes
    PROJECT ||--o{ RELEASE_RECORD : ships
```

### 핵심 해석
- `WORK_ITEM`이 실제 수행 단위고, `IMPLEMENTATION_SLICE`가 세로 슬라이스 단위 구현이다.
- `AGENT_SESSION → TOOL_INVOCATION`은 각 팀원이 로컬 Claude Code 런타임을 통해 실제로 일하는 흔적을 남긴다.
- `GITHUB_ISSUE → GIT_BRANCH → PULL_REQUEST → CI_WORKFLOW_RUN`은 네가 v1 필수로 박은 형상관리/CI 흐름이다. 모든 코드 수정은 Issue에서 시작하고, PR과 Action 기반 검증으로 이어지는 구조가 권장된다. fileciteturn12file16

---

## 4) 변경관리 / 베이스라인 / 추적성 ERD

```mermaid
erDiagram
    BASELINE {
        string baseline_id PK
        string project_id FK
        string kind
        string version
        string state
        string supersedes_baseline_id FK
    }

    SAFE_POINT {
        string safe_point_id PK
        string project_id FK
        string kind
        string state
        string source_session_id FK
        string source_object_type
        string source_object_id
    }

    SNAPSHOT {
        string snapshot_id PK
        string project_id FK
        string baseline_id FK
        string storage_path
        string compare_parent_snapshot_id FK
    }

    CHANGE_REQUEST {
        string cr_id PK
        string project_id FK
        string title
        string classification
        string state
        string requester_ref_type
        string requester_ref_id
        string requested_rewind_level
        string priority
        string impact_id FK
        string decision_id FK
    }

    CHANGE_REQUEST_FEEDBACK {
        string cr_id PK,FK
        string feedback_id PK,FK
    }

    CHANGE_REQUEST_TARGET {
        string cr_target_id PK
        string cr_id FK
        string target_type
        string target_id
    }

    CHANGE_IMPACT {
        string impact_id PK
        string cr_id UK,FK
        string loss_scope_summary
        string recommended_action
        string estimated_effort
    }

    CHANGE_IMPACT_REQUIREMENT {
        string impact_id PK,FK
        string req_id PK,FK
    }

    CHANGE_IMPACT_DESIGN {
        string impact_id PK,FK
        string design_spec_id PK,FK
    }

    CHANGE_IMPACT_TEST_CASE {
        string impact_id PK,FK
        string tc_id PK,FK
    }

    CHANGE_IMPACT_BASELINE {
        string impact_id PK,FK
        string baseline_id PK,FK
    }

    TRACE_LINK {
        string trace_id PK
        string project_id FK
        string from_type
        string from_id
        string relation_kind_id FK
        string to_type
        string to_id
        bool is_bidirectional
    }

    EVENT_LOG {
        string event_id PK
        string project_id FK
        string actor_ref_type
        string actor_ref_id
        string event_code
        string object_type
        string object_id
    }

    STATE_TRANSITION_LOG {
        string transition_id PK
        string project_id FK
        string object_type
        string object_id
        string from_state
        string to_state
        string event_code
    }

    BASELINE ||--o{ SNAPSHOT : captures
    PROJECT ||--o{ SAFE_POINT : reaches
    CHANGE_REQUEST ||--o{ CHANGE_REQUEST_FEEDBACK : sourced_from
    FEEDBACK_ENTRY ||--o{ CHANGE_REQUEST_FEEDBACK : linked_to
    CHANGE_REQUEST ||--o{ CHANGE_REQUEST_TARGET : targets
    CHANGE_REQUEST ||--|| CHANGE_IMPACT : analyzed_as
    CHANGE_IMPACT ||--o{ CHANGE_IMPACT_REQUIREMENT : touches
    CHANGE_IMPACT ||--o{ CHANGE_IMPACT_DESIGN : touches
    CHANGE_IMPACT ||--o{ CHANGE_IMPACT_TEST_CASE : touches
    CHANGE_IMPACT ||--o{ CHANGE_IMPACT_BASELINE : touches
    PROJECT ||--o{ TRACE_LINK : governs
    PROJECT ||--o{ EVENT_LOG : records
    PROJECT ||--o{ STATE_TRANSITION_LOG : records
```

### 핵심 해석
- `CHANGE_REQUEST`는 단순 댓글이 아니라 **상태를 가진 관리 객체**다.
- `CHANGE_IMPACT`는 “무엇이 얼마나 깨지는가”를 계산하는 테이블 묶음이다.
- `BASELINE / SNAPSHOT / SAFE_POINT`는 네가 원한 **이어가기 / 일부 재작업 / 단계 되감기 / 베이스라인 롤백**을 가능하게 하는 핵심 축이다.
- `TRACE_LINK`는 요구사항 ↔ 설계 ↔ 구현 ↔ 테스트 ↔ 변경요청의 양방향 추적을 일반화한 테이블이다. 요구사항 변경은 어느 단계에서나 발생할 수 있고, 변경 요청은 분석·승인·추적·종결과 양방향 추적성을 가져야 한다는 원칙을 그대로 반영했다. fileciteturn12file12 fileciteturn12file19

---

## 사람이 개입할 수 있는 부분 vs 개입할 필요가 없는 부분

여기서는 세 단계로 나누는 게 제일 현실적이다.

- **A. 사람이 반드시 개입해야 하는 부분**
- **B. 사람 개입은 가능하지만 기본은 자동화하는 부분**
- **C. 사람 개입이 거의 필요 없는 부분**

### A. 사람이 반드시 개입해야 하는 부분

| 영역 | 왜 사람이 반드시 들어와야 하나 | 관련 엔터티 |
|---|---|---|
| 프로젝트 폴더 선택 | 폴더 하나 = 프로젝트 하나라는 경계를 사용자가 확정해야 함 | `project` |
| 비즈니스/이해관계자/소프트웨어 요구사항 합의 | 요구사항은 사용자 문제를 해결하는 solution specification이고, 합의 후 baseline되어야 함 | `business_requirement`, `stakeholder_requirement`, `software_requirement`, `baseline` |
| 요구사항 우선순위와 trade-off | 성능 vs 보안, 일정 vs 범위 같은 충돌은 비즈니스 판단이 필요 | `software_requirement`, `decision_record` |
| 디자인 선택 | 여러 디자인안 중 어떤 걸 채택할지는 사용자/PO 판단 영역 | `design_candidate`, `design_selection` |
| Change Request 승인/보류/거절 | A-SPICE 관점에서도 변경은 구현 전 승인과 추적이 필요 | `change_request`, `change_impact`, `decision_record` |
| rewind/rollback 최종 승인 | 되감기는 손실 범위와 일정 영향이 있어 의사결정이 필요 | `change_request`, `baseline`, `snapshot`, `safe_point` |
| PM 검증/인수 판정 | 테스팅은 결함 발견과 검증이고, PM/QA가 “정말 맞는 제품인가”를 판단해야 함 | `test_run`, `defect`, `release_record` |
| release acceptance | 최종 출시는 자동 merge와 별개로 승인 지점이 있어야 함 | `release_record`, `baseline` |

### B. 사람 개입은 가능하지만 기본은 자동화하는 부분

| 영역 | 기본 동작 | 사람이 끼어들 상황 | 관련 엔터티 |
|---|---|---|---|
| 요구사항 질문 루프 | PM 에이전트가 질문 배치를 생성 | 질문이 빗나가거나 빠진 이해관계자가 있을 때 | `meeting`, `feedback_entry`, `business_requirement`, `stakeholder_requirement` |
| 테스트 시나리오 초안 생성 | PM팀이 Test Basis 기반으로 자동 생성 | 도메인 특수 규칙, 법규, edge case 추가 필요 시 | `test_basis`, `test_plan`, `test_case` |
| 디자인 후보 생성 | 디자인팀이 복수 안 생성 | 특정 레퍼런스 강제, 감성 수정 시 | `design_candidate` |
| GitHub Issue/Branch/PR 생성 | 슬라이스 기준 자동 생성 | 네이밍/라벨링/브랜치 전략 수정 시 | `github_issue`, `git_branch`, `pull_request` |
| 회의 소집 | 오케스트레이션팀이 자동으로 소집 | 민감한 의사결정 회의는 수동 소집 가능 | `meeting`, `agenda_item`, `meeting_participant` |
| 영향 분석 초안 | CR 발생 시 자동 draft 생성 | 비용·리스크 재평가가 필요할 때 | `change_impact`, `trace_link` |
| PM 재테스트 범위 산정 | defect fix 후 regression 범위를 자동 추천 | 대형 리팩토링 등으로 범위를 넓혀야 할 때 | `defect`, `test_case`, `change_impact_test_case` |
| PR 검토 | CI는 자동, PR 템플릿도 자동 | 코드 품질/제품 판단상 수동 리뷰 필요 시 | `pull_request`, `ci_workflow_run` |

### C. 사람 개입이 거의 필요 없는 부분

| 영역 | 왜 자동화가 맞나 | 관련 엔터티 |
|---|---|---|
| 팀 상태 반영 | 세션/작업 상태에서 기계적으로 계산 가능 | `team`, `member`, `agent_session`, `state_transition_log` |
| 회의 로그/행동 로그 저장 | 발생 이벤트를 그대로 적재하면 됨 | `channel`, `meeting`, `event_log`, `decision_record` |
| trace link 생성/갱신 초안 | 요구사항↔테스트↔코드↔변경의 링크는 규칙으로 대량 생성 가능 | `trace_link`, `test_case_requirement`, `implementation_slice_requirement` |
| safe point queue 적재 | 네가 정한 정책대로 자동 보류/반영 가능 | `safe_point`, `agent_session` |
| artifact 해시/저장 경로 관리 | 완전히 기계적 | `artifact_record` |
| Claude 세션 실행/도구 호출 기록 | 런타임 계측으로 자동 수집 | `agent_session`, `tool_invocation` |
| CI 실행과 결과 수집 | GitHub Actions/CI가 기계적으로 처리 | `ci_workflow_run`, `ci_workflow_artifact` |
| baseline snapshot 생성 | 승인 시점의 상태 캡처는 자동화가 자연스러움 | `baseline`, `snapshot` |
| defect와 원 테스트 런 연결 | 테스트 결과에서 자동 생성 가능 | `test_run`, `defect` |

---

## 내가 추천하는 “인간 개입 경계” 최종 운영 원칙

### 1. 요구사항/디자인/변경 승인만은 사람이 잡아라
요구사항은 단순 문서가 아니라 프로젝트의 발생 원인이고, 품질 판단의 기준이며, 변경의 출발점이다. 그래서 **합의와 baseline은 인간 승인이 필요**하다. fileciteturn12file1 fileciteturn12file12

### 2. 구현과 기록은 최대한 자동화해라
Issue/PR/CI, 세션 로그, trace link, safe point 적재, artifact 수집은 자동화할수록 좋다. 구현 초반부터 CI를 붙여야 품질 문제를 뒤늦게 몰아치지 않는다. fileciteturn12file16

### 3. 테스트 “작성 초안”은 자동화, “최종 판정”은 PM이 잡아라
테스트 베이시스가 명확하면 AI가 테스트 케이스 초안을 잘 만들 수 있지만, 테스팅과 디버깅은 다르고, 재테스트와 회귀 범위는 품질 책임자가 최종 판단해야 한다. fileciteturn12file18

### 4. Change Request는 절대 댓글로 끝내지 마라
변경 요청은 기록, 상태 관리, 분석, 승인, 구현 검토, closure, bidirectional traceability까지 가야 한다. 그래서 `feedback_entry`는 입력이고, 실제 통제 단위는 `change_request`다. fileciteturn12file19

---

## 실무적으로 가장 중요한 한 줄

이 시스템에서 **사람은 방향·승인·판정**을 맡고, **기계는 생성·기록·연결·재실행**을 맡는 게 맞다.

즉,
- **사람이 잡아야 하는 것**: 요구사항 합의, 디자인 선택, CR 승인, release acceptance
- **자동화해야 하는 것**: 세션 실행, 로그 적재, trace 연결, CI, snapshot, safe point queue

