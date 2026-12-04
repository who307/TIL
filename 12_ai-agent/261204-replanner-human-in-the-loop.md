# Workflow 2: Planner·Executor 실행 결과 · Replanner(retry/stop) 반복 그래프 · Human-in-the-loop 예약 승인 (TIL)

> 실습 환경: Python 3.12 (conda `pystudy_env`), Jupyter 노트북, `langchain` 1.5, `langgraph` 1.2, `langchain-openai`, `pydantic` 2, 모델 `gpt-4.1-mini`·`gpt-4o-mini`
>
> 어제 TIL에서 Planner(`l_01_plan.py`)와 Executor·Validator(`l_02_executor.py`)의 **코드 구조**는 정리했지만, LLM 실행 결과는 기록이 없어서 LLM 없이 도메인 함수만 돌려 확인했었음. 오늘은 `10_Workflow` 노트북 01~04를 실제로 실행해서 ① Planner가 목표마다 **어떤 Plan을 냈는지**, ② 검증에 실패하면 LLM이 **고쳐서 다시 실행할지(retry) 멈출지(stop)** 판단하는 Replanner 반복 그래프, ③ 도구 실행 직전에 **사람의 승인을 받는** Human-in-the-loop를 다룸
>
> 어제와 겹치는 `Plan` 계약(`Literal`·`@field_validator`), 디스패치 테이블 `TASK_HANDLERS`, `executor`/`validator` 노드, `NotRequired` State, 비용 계산식은 다시 설명하지 않음. `component2.py`·`travel_domain.py`는 수업 제공 코드

## 0. 오늘의 흐름

| 노트북 | 내용 |
| :--- | :--- |
| `01_Planner.ipynb` | 비용만 묻는 목표 vs 전체 일정 목표 → Planner가 고른 Task 비교 |
| `02_Executor_Validator.ipynb` | 실제 Planner Plan으로 `executor → validator` 실행, 중간 결과·초안·보고서 확인 |
| `03_Replanner.ipynb` | `planner → executor → validator → (replanner → executor)…` 반복 그래프. 순서 오류는 retry로 고치고, 예산 부족은 stop |
| `04_Reservation_Approval.ipynb` | `HumanInTheLoopMiddleware`로 예약 도구 실행 전 멈춤 → `Command(resume=...)`로 승인·거절 |

```text
목표 → Planner(작업 목록·순서) → Executor(실제 함수 실행) → Validator(결과 검사)
                                       ↑                          │ 실패
                                       └──── retry ── Replanner ←─┘
                                                         │ stop → 종료
```

---

## 1. Planner가 실제로 낸 Plan (`01_Planner.ipynb`)

```python
planner = ChatOpenAI(model="gpt-4.1-mini", temperature=0).with_structured_output(Plan)
plan = planner.invoke(planner_instruction + goal)
print(type(plan).__name__)   # Plan  ← 문자열이 아니라 Pydantic 객체
print(plan.model_dump())     # 객체 필드 → dict
```

| 목표 | `tasks` |
| :--- | :--- |
| 송파구 관광지 한 곳의 3명 예상 비용만 계산해줘 | `requirements → destination → budget` |
| 아이와 비 오는 날 20만원 이내의 송파 하루 일정을 만들어줘 | `requirements → destination → budget → compose` |

* 같은 Task 안내에 **목표만 바꿨는데** 비용 목표에는 `compose`가 빠지고, 일정 목표에는 마지막에 붙음 → 프롬프트의 "전체 일정 요청에는 … compose를 마지막에" 규칙을 따름
* `destination → budget` 순서도 지킴 (장소 후보가 있어야 비용 계산 가능)
* 비 오는 날 조건인데 `weather` Task는 안 고름. 그래도 문제없는 이유: `search_destinations()`가 `request.weather`를 **직접** 읽어 실내 장소만 남김. `weather` Task는 날씨를 설명용 정책 dict로 바꿀 뿐이라 결과에 영향 없음
* 일정 목표의 `success_criteria`는 "총 비용이 20만원 이내여야 한다" 등 문장 5개. **이 문장들을 자동으로 검사하는 코드는 없음** → Validator는 문장이 아니라 `TripRequest`의 예산·날씨·아이 동반 값으로 검사. "완료 기준이 적혀 있다"와 "완료 기준을 검증했다"는 다름

---

## 2. Executor·Validator 실행 결과 (`02_Executor_Validator.ipynb`)

```python
request = TripRequest(weather="rain", people=3, budget=200_000, children=True)
goal = f"아이와 갈 송파 하루 일정을 만들어줘.\n조건: {request.model_dump()}"
plan = generate_plan(goal)                       # l_01_plan.py (gpt-4o-mini)
result = execution_graph.invoke({"request": request, "plan": plan, "path": []})
```

```text
작업 순서: ['destination', 'budget', 'compose']
롯데월드 아쿠아리움 180000 원 / 서울스카이 168000 원 / 서울책보고 75000 원
일정 초안 {'selected_place': '서울책보고', 'indoor': True, 'child_friendly': True, 'estimated_cost': 75000, ...}
보고서: {'passed': True, 'failed_conditions': []}
경로: ['executor', 'destination', 'budget', 'compose', 'validator']
```

* 어제 LLM 없이 확인한 값(서울책보고 75,000원, PASS)과 **똑같이 나옴** → Planner가 정하는 건 Task 순서뿐이고, 계산·선택은 결정적인 코드라서
* 01에서는 `requirements`를 앞에 넣었는데 여기선 안 넣음. 모델(`gpt-4.1-mini` vs `gpt-4o-mini`)과 프롬프트(목표 + `model_dump()` 조건)가 달라서 Plan도 달라짐. 그래도 PASS → **필수 Task만 들어 있으면** 실행 결과는 같음
* `request`를 프롬프트(모델용)와 업무 계산·검증(코드용)에 **같은 객체로** 사용 → 모델이 본 조건과 검사 기준이 어긋나지 않음
* 이 그래프는 `validator → END`로 끝나서, 실패해도 고칠 방법이 없음 → 3장 Replanner로 연결

---

## 3. Replanner: 실패 보고서로 고칠지 멈출지 판단 (`03_Replanner.ipynb`)

### 판단 계약 (`component2.py`, 제공)

```python
class ReplanDecision(BaseModel):
    action: Literal["retry", "stop"]
    reason: str
    plan: Plan | None = None

    @model_validator(mode="after")
    def require_plan_for_retry(self):
        if self.action == "retry" and self.plan is None:
            raise ValueError("retry에는 수정 Plan이 필요합니다.")
        return self
```

* `action`과 `plan`의 **관계**를 검사하는 거라 `@field_validator`가 아니라 `@model_validator(mode="after")` (모든 필드가 채워진 뒤 실행)
* "다시 하겠다(retry)"면서 고친 계획을 안 주는 응답을 형식 단계에서 차단

### planner·replanner 노드 (직접 작성)

```python
def planner(state: WorkflowState, plan_for_goal):
    prompt = f"{state['goal']} 조건: {state['request'].model_dump()}"
    plan = plan_for_goal(prompt)
    return {"plan": plan, "path": state["path"] + ["planner"]}

def replanner(state: WorkflowState, decide_replan):
    decision = decide_replan(
        "작업 누락이나 순서 오류를 수정해 해결할 수 있으면 retry와 수정 Plan을 반환하고, "
        "예산처럼 Plan으로 해결할 수 없으면 stop을 반환하세요\n"
        f"등록 Task: {TASK_DESCRIPTIONS}\n"
        f"원래 요청: {state['request'].model_dump()}\n"
        f"Plan: {state['plan']}\n"
        f"조사 결과: {state['context']}\n"
        f"일정 초안: {state['draft']}\n"
        f"실패: {state['validation'].failed_conditions}"
    )
    update = {"action": decision.action, "reason": decision.reason,
              "path": state["path"] + ["replanner"]}
    if decision.action == "retry":          # retry일 때만 Plan 교체·횟수 증가
        assert decision.plan is not None
        update["plan"] = decision.plan
        update["retries"] = state["retries"] + 1
    return update
```

* Replanner에게 **실패 이유만이 아니라** 원래 요청·현재 Plan·조사 결과·초안을 다 넘김 → "왜 실패했는지"를 실제 값으로 판단하게 함
* 프롬프트가 판단 기준을 명시: **Plan으로 고칠 수 있는 실패**(Task 누락·순서 오류) → retry, **Plan으로 못 고치는 실패**(예산 부족) → stop
* `assert decision.plan is not None`: `ReplanDecision` 검증으로 이미 보장되지만, 타입 검사기(Pylance)에게 "여기선 None이 아님"을 알려 주는 용도도 있음
* stop이면 `plan`·`retries`를 **건드리지 않음** → 최종 State에 실패한 원래 Plan과 이유가 그대로 남음

### 두 개의 분기 함수

```python
def after_validation(state: WorkflowState):
    if state["validation"].passed:
        return END
    if state["retries"] >= state["max_retries"]:
        return END
    return "replanner"

def after_replan(state: WorkflowState):
    return "executor" if state["action"] == "retry" else END
```

* 재계획 뒤에는 `planner`가 아니라 **`executor`로** 돌아감. 고친 Plan이 이미 State에 있으니 처음부터 다시 계획할 필요 없음
* 반복 한도가 두 겹: `max_retries`(수정 재실행 횟수, 업무 규칙) + `recursion_limit=20`(그래프 단계 상한, 안전망). 어제 05_Safety_Rules에서 정리한 구조를 Workflow에도 똑같이 적용

### 의존성 주입: 함수를 인자로 받아 노드 만들기

```python
def build_workflow(plan_for_goal, decide_replan):
    builder = StateGraph(WorkflowState)
    builder.add_node("planner", lambda state: planner(state, plan_for_goal))
    builder.add_node("executor", executor)          # l_02_executor.py 재사용
    builder.add_node("validator", validator)
    builder.add_node("replanner", lambda state: replanner(state, decide_replan))
    builder.add_edge(START, "planner")
    builder.add_edge("planner", "executor")
    builder.add_edge("executor", "validator")
    builder.add_conditional_edges("validator", after_validation)
    builder.add_conditional_edges("replanner", after_replan)
    return builder.compile()

first_graph = build_workflow(misordered_initial_plan, replan_model.invoke)   # 괄호 없음
low_graph   = build_workflow(generate_plan,           replan_model.invoke)
```

* LangGraph 노드 함수는 `state` 하나만 받음 → 추가 인자가 필요하면 `lambda state: planner(state, plan_for_goal)`로 감싸서 **인자 하나짜리 함수**로 만듦
* `replan_model.invoke`에 괄호를 안 붙임 → 지금 호출하는 게 아니라 **호출할 함수를 넘김**(콜백)
* 첫 Plan을 만드는 방법만 바꿔 끼우면 사례를 바꿀 수 있음: 순서 오류 재현(`misordered_initial_plan`) ↔ 실제 LLM Planner(`generate_plan`). Spring에서 생성자로 구현체를 주입하는 것과 같은 발상

### 사례 1: 순서 오류 → retry → 통과

```text
첫 플랜: ['budget', 'destination', 'compose']
재계획 전 검증 실패 ['budget Task의 실행 결과가 없습니다.', '조건을 만족하는 장소가 선택되지 않았습니다.']
재계획 판단 retry 예산 조건을 만족하는 장소가 없으므로 예산을 재검토하고, 장소 후보를 다시 검색해야 합니다.

마지막 Plan: ['requirements', 'weather', 'destination', 'budget', 'compose']
최종 보고서: {'passed': True, 'failed_conditions': []}
재시도 1
```

* `budget`이 `destination`보다 먼저 돌아서, 후보 장소가 없는 상태로 비용 계산 → `budget_options`가 빈 리스트 → 초안 장소 없음
* Replanner가 retry + 수정 Plan을 내고, Executor·Validator를 **다시 통과**해서 PASS. 재시도 1회로 끝
* 그런데 **판단 이유(reason)가 틀림**. 실제 원인은 Task 순서 오류인데 "예산 조건을 만족하는 장소가 없으므로 예산을 재검토"라고 씀. 실패 메시지 두 번째 줄("장소가 선택되지 않았습니다")을 예산 문제로 해석한 것으로 보임. 수정 Plan은 맞게 나왔지만 **이유 문장은 믿으면 안 됨** → 그래서 성공 여부를 모델의 말이 아니라 **Validator 재실행 결과**로 확인하는 구조가 중요
* 수정 Plan에 `requirements`·`weather`까지 추가됨. 꼭 필요하진 않지만 결과엔 영향 없음

### 사례 2: 예산 부족 → stop

```python
low_request = TripRequest(weather="rain", people=3, budget=50_000, children=True)
```

```text
첫 플랜: ['destination', 'budget', 'compose']
재계획 전 검증 실패 ['가장 저렴한 후보도 예상 비용 75,000원으로 예산 50,000원을 초과합니다.']
재계획 판단 stop 예산 50,000원을 초과하는 모든 후보가 존재하여 조건을 만족하는 계획을 세울 수 없습니다.
최종 보고서: {'passed': False, ...}
재시도 0
```

* 가장 싼 서울책보고도 입장료 0원 + 식비·교통비 (2만 + 5천) × 3명 = 75,000원 → **어떤 순서로 Task를 바꿔도 해결 불가**
* Replanner가 stop을 골라 **재실행 0회로 바로 종료**. `max_retries=2`까지 같은 실패를 반복하지 않음 → API 호출 절약
* 이 판단이 가능했던 건 어제 본 `compose_draft`가 예산 부족 시 장소를 임의로 고르지 않고 `None`을 남기고, Validator가 **"최저 비용 vs 예산"이라는 구체적 원인**을 적어 줬기 때문. 원인이 구체적이어야 retry/stop을 구분할 수 있음
* `passed: False`로 끝나도 실패를 숨기지 않고 `action`·`reason`을 남김 → 호출한 쪽이 사용자에게 "예산을 늘려 주세요" 같은 안내를 할 수 있음

---

## 4. Human-in-the-loop: 도구 실행 전에 사람이 승인 (`04_Reservation_Approval.ipynb`)

검색·계산과 달리 **예약·결제·삭제처럼 되돌리기 어려운 도구**는 모델이 호출을 결정해도 바로 실행하면 안 됨. 실행 직전에 멈추고 사람의 결정을 받음.

### 모의 예약 도구 + 승인 미들웨어

```python
reservations = []

@tool
def save_reservation(place: str, people: int):
    """장소와 인원으로 모의 예약 한 건을 저장합니다"""
    reservations.append({"place": place, "people": people})
    return f"{place} {people}명 모의 예약을 저장했습니다."

agent = create_agent(
    model=ChatOpenAI(model="gpt-4.1-mini", temperature=0),
    tools=[save_reservation],
    system_prompt=("사용자가 장소와 인원을 명시해 예약을 요청하면 save_reservation을 한 번 호출하세요. "
                   "도구 실행 결과에 따라 답하고, 거절되면 다시 호출하지 말고 거절됐다고 답하세요."),
    middleware=[
        HumanInTheLoopMiddleware(
            interrupt_on={"save_reservation": {"allowed_decisions": ["approve", "reject"]}}
        )
    ],
    checkpointer=InMemorySaver(),
)
```

| 요소 | 역할 |
| :--- | :--- |
| `middleware=[...]` | `create_agent`의 모델 호출·도구 실행 사이에 끼어드는 처리 |
| `HumanInTheLoopMiddleware` | 지정한 도구 호출이 나오면 **실행 전에 그래프를 멈춤**(interrupt) |
| `interrupt_on={"도구명": {...}}` | 어떤 도구에서 멈출지 지정. 등록 안 한 도구는 그냥 실행 |
| `allowed_decisions` | 사람이 고를 수 있는 결정. 여기선 승인(`approve`)·거절(`reject`)만 |
| `checkpointer` | **필수**. 멈춘 지점의 상태를 저장해 둬야 나중에 이어서 실행 가능 |

* 어제 06_Agent_Guard의 guard는 **실행 후** 결과를 보고 판단했다면, 이건 **실행 전**에 사람이 막는 장치. 이미 저장된 예약은 guard로 되돌릴 수 없음

### 멈춤 확인 → 승인

```python
approval_config = {"configurable": {"thread_id": "reservation-approve"}}
approval_pending = agent.invoke(
    {"messages": [{"role": "user", "content": "서울책보고 체험을 3명으로 예약해줘."}]},
    config=approval_config,
)
approval_interrupts = approval_pending.get("__interrupt__", ())
if approval_interrupts:
    request = approval_interrupts[0].value["action_requests"][0]
    print("승인 대기", request["args"])
print("저장 건수:", len(reservations))
```

```text
승인 대기 {'place': '서울책보고 체험', 'people': 3}
저장 건수: 0
```

* `invoke`가 끝났는데 도구는 **실행 안 됨**(저장 0건). 결과 dict의 `__interrupt__` 키에 멈춘 이유가 들어 있음
* `value["action_requests"][0]["args"]`: 모델이 요청한 도구 인자. 사람은 **이 값을 보고** 승인 여부를 결정
* 모델이 장소를 `'서울책보고 체험'`으로 넣음. 사용자 문장을 그대로 잘라 쓴 것이라 실제 장소명(`서울책보고`)과 다름 → 승인 화면에서 인자를 사람이 확인해야 하는 이유 중 하나

```python
from langgraph.types import Command

agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config=approval_config)
print("예약 목록", reservations)   # [{'place': '서울책보고 체험', 'people': 3}]
```

* `Command(resume=...)`: 새 메시지가 아니라 **멈춘 지점을 이어서 실행**하라는 명령. 결정 목록을 `decisions`로 전달
* **같은 `thread_id`**여야 함. 체크포인터가 그 ID로 멈춘 상태를 찾아서 이어 감

### 다른 대화에서 거절

```python
rejection_config = {"configurable": {"thread_id": "reservation-reject"}}
rejection_pending = agent.invoke(
    {"messages": [{"role": "user", "content": "서울책보고 체험을 2명으로 예약해줘"}]},
    config=rejection_config,
)
if rejection_pending.get("__interrupt__"):
    agent.invoke(
        Command(resume={"decisions": [{"type": "reject", "message": "이번 예약은 취소합니다."}]}),
        config=rejection_config,
    )
print("거절 후 예약 목록", reservations)   # 여전히 3명 1건만
```

* 거절하면 도구가 실행되지 않고, `message`가 도구 결과 대신 모델에게 전달됨 → 시스템 프롬프트대로 "다시 호출하지 말고 거절됐다고" 답하게 됨
* 승인·거절을 **다른 `thread_id`**로 나눠서, 서로의 멈춘 상태가 섞이지 않게 함
* `reservations`는 노트북 전역 리스트라 커널을 재시작하면 비워짐. 그래서 노트북 안내가 "처음부터 다시 실행할 때는 1번 셀부터"

---

## 5. 정리

1. Planner는 같은 Task 안내에서 **목표에 따라 필요한 Task만** 고름(비용 목표엔 `compose` 없음). 모델·프롬프트가 바뀌면 Plan도 바뀌지만, 필수 Task만 있으면 실행 결과는 같음
2. `success_criteria` 문장은 **자동으로 검사되지 않음**. 검증은 `TripRequest` 값으로 하는 Validator 코드가 담당
3. `ReplanDecision`: `action`(retry/stop) + `reason` + `plan`. retry인데 Plan이 없으면 `@model_validator`로 차단
4. 재계획 기준: **Plan으로 고칠 수 있으면 retry**(순서·누락), **못 고치면 stop**(예산 부족). stop은 재실행 0회로 바로 종료
5. 재계획 뒤에는 `planner`가 아니라 `executor`로 복귀. 한도는 `max_retries`(업무) + `recursion_limit`(안전망)
6. 모델의 `reason`은 틀릴 수 있음(순서 오류를 예산 문제라고 설명). 성공은 **Validator 재실행 결과**로 판단
7. 노드에 추가 인자가 필요하면 `lambda state: f(state, dep)`. `model.invoke`처럼 괄호 없이 넘기면 콜백
8. `HumanInTheLoopMiddleware(interrupt_on=...)` → 실행 전 멈춤 → `__interrupt__`로 인자 확인 → `Command(resume={"decisions": [...]})`로 같은 `thread_id`에서 이어 감. 체크포인터 필수
9. 실행 전 차단(사람 승인) vs 실행 후 판단(guard). 되돌리기 어려운 도구는 실행 전에 막아야 함

## 6. 코드에서 발견한 것

* `03_Replanner.ipynb` 준비 셀에서 `Literal`·`Plan`을 import만 하고 쓰지 않음
* `03_Replanner.ipynb` 사례 1의 retry 이유가 실제 원인(Task 순서)과 다름 (3장)
* `04_Reservation_Approval.ipynb` 5번 셀 오타 `"거절할 도구 요청이 업습니다."` → `없습니다`로 수정함
* `04_Reservation_Approval.ipynb` 거절 뒤 모델이 실제로 어떻게 답했는지는 출력하지 않아서 확인 못 함. `invoke` 결과의 마지막 메시지를 출력하면 "거절됐다고 답하는지" 확인 가능
* 깃허브 커밋에 `10_Workflow/__pycache__/*.pyc`가 같이 올라가 있음. 실행할 때마다 생기는 파일이라 `.gitignore` 대상

## 7. 아직 남은 것

* `09_Agentic/04_Model_Input_Window.ipynb` (빈 노트북)
