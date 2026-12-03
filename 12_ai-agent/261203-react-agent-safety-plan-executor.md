# Agentic 2: ReAct 그래프·대화 기록 → Tool 인자·재시도/Fallback/Handoff 안전 규칙·Agent Guard · Workflow 1: Planner·Executor·Validator (TIL)

> 실습 환경: Python 3.12 (conda `pystudy_env`), Jupyter 노트북, `langchain` 1.5, `langgraph` 1.2, `langchain-openai`, `pydantic` 2, 모델 `gpt-4.1-mini`·`gpt-4o-mini`
>
> 어제는 도구 계약과 `tool_calls` 추적까지 했음. 오늘은 **도구 결과를 읽고 다음 행동을 다시 고르는 반복(ReAct)**을 LangGraph로 직접 연결하고, 그 반복이 **끝없이 돌지 않게 막는 규칙**(재시도 한도·Fallback·Handoff)을 붙임. 이어서 새 단원 `10_Workflow`에서 LLM이 **실행 계획(Plan)**을 만들고, 코드가 그 계획대로 실행·검증하는 구조를 만듦
>
> 제외: `09_Agentic/01`(어제 TIL), `04_Model_Input_Window`(아직 빈 노트북), `10_Workflow/*.ipynb`(빈 노트북). `*_support.py`·`travel_domain.py`·`component1/2.py`는 수업 제공 코드라 **호출하는 쪽**만 정리함. 직접 작성한 건 `09_Agentic` 02·03·05·06 노트북과 `10_Workflow/l_01_plan.py`·`l_02_executor.py`

## 0. 오늘의 흐름

| 파일 | 내용 |
| :--- | :--- |
| `09_Agentic/02_ReAct.ipynb` | `bind_tools` + `MessagesState` + `ToolNode` + `tools_condition`으로 agent ⇄ tools 순환 그래프 → strict 실패 후 broad 재검색 관찰, 정보 부족 시 되묻기 |
| `09_Agentic/03_Agent_Memory.ipynb` | 같은 `thread_id` 기록에서 이름·동행인·예산을 읽어 **Tool 인자**로 채우는지, 예산 변경이 다음 호출 인자에 반영되는지 확인 |
| `09_Agentic/05_Safety_Rules.ipynb` | 결과 코드 + 시도 횟수로 재시도 / Fallback / Handoff를 고르는 경로 함수, 종료 조건이 없을 때 `GraphRecursionError` |
| `09_Agentic/06_Agent_Guard.ipynb` | 실제 모델·Tool 반복 뒤에 guard 노드를 끼워 횟수·결과를 State에 기록하고 경로를 판단 |
| `10_Workflow/l_01_plan.py` | `with_structured_output(Plan)`으로 목표 → Task 목록, Pydantic으로 잘못된 Plan 차단 |
| `10_Workflow/l_02_executor.py` | Task 이름 → 실행 함수 매핑(디스패치 테이블), `START → executor → validator → END` 그래프 |

---

## 1. ReAct: 도구 결과를 보고 다음 행동 고르기 (`02_ReAct.ipynb`)

**ReAct** = Reasoning + Acting. 모델이 도구를 요청(Action) → 결과를 읽고(Observation) → 다시 요청하거나 답변. 어제는 `create_agent`가 이 반복을 숨겨서 해 줬다면, 오늘은 **그래프로 직접 조립**함.

```python
tools = [destination_lookup, estimate_day_budget]
model_with_tools = ChatOpenAI(model="gpt-4.1-mini", temperature=0).bind_tools(
    tools, parallel_tool_calls=False
)

def call_model(state: MessagesState):
    response = model_with_tools.invoke(
        [SystemMessage(content=SYSTEM_PROMPT), *state["messages"]]
    )
    return {"messages": [response]}          # 새 AI 메시지 하나만 반환

builder = StateGraph(MessagesState)
builder.add_node("agent", call_model)
builder.add_node("tools", ToolNode(tools))   # 이름이 꼭 "tools"여야 함
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", tools_condition)
builder.add_edge("tools", "agent")           # 도구 결과를 들고 다시 agent로 → 순환
react_graph = builder.compile()
```

| 부품 | 역할 |
| :--- | :--- |
| `bind_tools(tools)` | 모델에 도구 이름·설명·입력 계약을 연결. 모델은 `tool_calls`만 만들고 **실행은 안 함** |
| `parallel_tool_calls=False` | **한 응답 안에서** 여러 도구를 동시에 요청하지 않게 함. 다음 턴에 다시 요청하는 것(반복)까지 막는 건 아님 |
| `MessagesState` | `messages` 필드 + 리듀서(`add_messages`)를 미리 갖춘 State. 12/01에 직접 만든 `Annotated[list, operator.add]`의 메시지 전용 버전 → 노드는 **새 메시지만** 반환하면 됨 |
| `[SystemMessage, *state["messages"]]` | `*`로 리스트를 풀어서 system 뒤에 원소로 이어 붙임 (안 풀면 리스트 안에 리스트가 들어감) |
| `ToolNode(tools)` | 마지막 AI 메시지의 `tool_calls`를 실행하고, **같은 `tool_call_id`**를 붙인 `ToolMessage` 생성 |
| `tools_condition` | 마지막 AI 메시지에 `tool_calls`가 있으면 `"tools"`, 없으면 `END`. 12/01에 직접 짠 경로 함수를 LangGraph가 기본 제공 |

### 실행 결과: 실패 → 조건 완화 → 실패 → 사용자에게 되묻기

```text
Action 1       destination_lookup {'condition': '조용하고 자연을 느낄 수 있는 실내 장소', 'search_mode': 'strict'}
Observation 1  NOT_FOUND | mode=strict | retry_hint=핵심 조건 하나로 broad 재검색
Action 2       destination_lookup {'condition': '자연', 'search_mode': 'broad'}
Observation 2  NOT_FOUND | mode=broad  | retry_hint=사용자에게 조건 변경 요청
Final Answer   ...송파구에서 찾기 어렵습니다. 다른 조건으로 변경하거나 추가하고 싶은 조건이 있나요?
```

* 도구가 결과만 주는 게 아니라 **`retry_hint`(다음에 뭘 하라는 힌트)**를 같이 돌려줌 → 모델이 그 힌트를 읽고 `strict` → `broad`, 긴 조건 → `'자연'` 한 단어로 **스스로 인자를 바꿈**. 도구 결과 문자열도 사실상 모델에게 주는 프롬프트
* 두 번째 힌트가 "사용자에게 조건 변경 요청"이라 세 번째 검색 없이 답변으로 끝남. 하지만 이건 **모델이 힌트를 따라 준 것**일 뿐, 그래프 구조상으로는 계속 돌 수 있음 → 그래서 5·6장의 안전 규칙이 필요
* `recursion_limit=10`: 노드 실행 횟수 상한. 순환 그래프에서는 사실상 필수

### 정보가 부족하면 도구를 안 부름

예산 계산 질문(`CLARIFICATION_QUESTION`)에 입장료·식비가 없으니, `estimate_day_budget`을 **값을 지어내서 부르지 않고** 바로 되물음 → `tools_condition`이 `END`로 보냄.

```text
Final Answer  여행 예산 계산을 위해 몇 가지 정보가 더 필요합니다.
              1. 1인 기준 입장료는 얼마인가요?  2. 1인 기준 식비는 얼마인가요?
```

---

## 2. 대화 기록이 Tool 인자가 되는지 확인 (`03_Agent_Memory.ipynb`)

`create_agent` + `InMemorySaver` + `thread_id` 자체는 11/26에 했음. 오늘의 초점은 "기억한다"를 답변 문장이 아니라 **실제 Tool 인자 값으로 검증**하는 것.

```python
memory_agent = create_agent(
    model=ChatOpenAI(model="gpt-4.1-mini", temperature=0),
    tools=[recommend_destination], system_prompt=SYSTEM_PROMPT,
    checkpointer=InMemorySaver(),
)
same_thread = {"configurable": {"thread_id": "student-1"}, "recursion_limit": 12}
```

| 턴 | 사용자 입력 | 도구 요청 인자 | 결과 |
| :--- | :--- | :--- | :--- |
| 1 | 내 이름은 수진이고 아이와 여행해. 전체 예산은 20만원이야. | 없음 (확인만) | — |
| 2 | 내 조건에 맞는 장소를 추천해줘. | `{'traveler_name': '수진', 'companion': '아이', 'max_budget': 200000}` | 아쿠아리움 18만·책박물관 12만·석촌호수 5만 (3곳) |
| 3 | 전체 예산을 15만원으로 변경해줘 | 없음 (확인만) | — |
| 4 | 내 조건에 맞는 장소를 추천해줘. (2턴과 **같은 문장**) | `{..., 'max_budget': 150000}` | 책박물관·석촌호수 (2곳) |

* 2턴 질문에는 이름·예산이 없는데 인자가 채워짐 → 모델이 **앞 기록을 읽어 인자를 만든 것**. "20만원"이라는 말이 `200000` 정수로 바뀐 것도 모델이 한 일
* 2턴과 4턴은 **입력 문장이 같은데 인자가 다름** → 차이를 만든 건 기록에 추가된 3턴 한 줄
* 조건을 말한 턴(1·3)에서는 도구를 부르지 않고 확인만 함. "조건 저장"과 "추천 실행"이 분리됨

```python
saved = memory_agent.get_state(same_thread).values["messages"]
[m.content for m in saved if m.type == "human"]
# ['...전체 예산은 20만원이야.', '...추천해줘.', '전체 예산을 15만원으로 변경해줘', '...추천해줘.']
```

* 예산 변경은 **이전 문장을 고친 게 아니라 새 문장을 덧붙인 것**. 20만원 문장도 그대로 남아 있음 → 어느 쪽이 최신인지는 **모델이 순서를 보고 판단**. 기록이 길어지거나 오래된 조건이 잘리면(11/26 `trim_messages`) 틀릴 수 있는 지점
* `InMemorySaver`라 커널을 재시작하면 기록이 사라짐 → 조건 안내부터 다시 해야 함

---

## 3. 재시도·Fallback·Handoff 규칙 (`05_Safety_Rules.ipynb`)

Agent 반복을 "모델이 알아서 멈추겠지"에 맡기지 않고, **결과 코드 + 시도 횟수**로 코드가 결정하게 함. 여기서는 LLM 없이 미리 정해 둔 결과 코드 목록으로 분기만 검증.

| 결과 코드 | 의미 | 처리 |
| :--- | :--- | :--- |
| `FOUND` | 성공 | 종료 (success) |
| `NOT_FOUND`, `TIMEOUT` | 다시 해 볼 만한 실패 (`RETRYABLE_RESULTS`) | 한도 미만이면 재시도 |
| `AUTH_ERROR` | 다시 해도 똑같이 실패 (`NON_RETRYABLE_RESULTS`) | 재시도 없이 **Handoff**(담당자에게 넘김) |
| 한도 도달 | 자동 처리 포기 | **Fallback**(대체 안내) |

```python
def route_after_search(state: SafetyState):
    result = state["latest_result"]
    if result == "FOUND":
        return "finalize_success"
    if result in NON_RETRYABLE_RESULTS:
        return "finalize_handoff"
    if result in RETRYABLE_RESULTS and state["attempts"] < state["max_attempts"]:
        return "search_destination"
    return "finalize_fallback"          # 나머지 전부 → 안전한 쪽으로

safe_graph = build_safety_graph(route_after_search)   # 경로 함수를 조건 엣지에 등록
```

```text
[실패 후 성공]  success  2  FOUND
[계속 실패]     fallback 3  MAX_ATTEMPTS
[권한 오류]     handoff  1  NON_RETRYABLE:AUTH_ERROR
```

* **판단 순서가 곧 규칙**. 성공·권한 오류를 먼저 걸러야 "권한 오류인데 한도가 남아 재시도"하는 일이 없음
* 마지막 `return`을 재시도가 아니라 **Fallback**으로 둠 → 처음 보는 결과 코드가 와도 반복이 아니라 종료로 빠짐 (기본값을 안전한 쪽으로)
* 경로 함수는 State를 **바꾸지 않고 다음 노드 이름만 반환**. 횟수 증가는 검색 노드 쪽 책임
* 세 사례가 1·2·3회로 끝남 → AUTH_ERROR는 한도가 3이어도 1회에서 멈춤. 재시도해도 소용없는 실패에 API·시간을 쓰지 않음

### 종료 조건이 빠지면

```python
from langgraph.errors import GraphRecursionError
try:
    build_broken_graph().invoke(initial_state(["NOT_FOUND"], 3), config={"recursion_limit": 5})
except GraphRecursionError:
    print("종료 없는 반복을 실행 단계 상한이 차단했다")
```

* `recursion_limit`은 **최후의 안전망**이지 업무 규칙이 아님. 걸리면 예외로 끝나서 사용자에게 줄 안내(Fallback 메시지)도, 종료 이유도 남지 않음 → 한도는 State의 `max_attempts`로 직접 관리하고, `recursion_limit`은 그보다 넉넉하게

---

## 4. 실제 Agent에 guard 붙이기 (`06_Agent_Guard.ipynb`)

5장 규칙을 1장의 실제 모델·Tool 반복에 결합. 그래프 흐름은 `agent → tools → guard → (agent | finalize_*)`.

```python
def guard_tool_result(state: AgentSafetyState):
    latest_tool_message = find_latest_tool_message(state["messages"])
    if latest_tool_message is None:
        return {"latest_result": "NOT_RUN",
                "observations": state["observations"] + ["ToolMessage 없음"]}
    attempt = state["attempts"] + 1
    result = result_code_from_tool_message(latest_tool_message)
    return {
        "attempts": attempt,
        "latest_result": result,
        "observations": state["observations"] + [f"{attempt}번째 Tool 결과: {latest_tool_message.content}"],
    }

def route_after_guard(state: AgentSafetyState):
    result = state["latest_result"]
    if result == "AUTH_ERROR":
        return "finalize_handoff"
    if result == "FOUND":
        return "agent"                  # 성공이면 모델에게 돌아가 결과를 설명하게 함
    if result in RETRYABLE_RESULTS and state["attempts"] < state["max_attempts"]:
        return "agent"
    return "finalize_fallback"

guard_graph = build_integrated_agent_graph(guard_tool_result, route_after_guard)  # 괄호 없이 함수 자체 전달
```

* `observations`는 리듀서가 없는 일반 필드라 `state["observations"] + [...]`로 **직접 이어 붙여 반환**. `MessagesState`의 messages처럼 자동 누적되지 않음 (12/01 리듀서 내용)
* guard는 **이미 실행된 결과를 기록**하는 노드. 실행을 막지는 못함
* **검사 위치가 두 곳**:
  * 실행 **전**: 제공된 `route_after_agent`가 모델의 `tool_calls`를 보고 한도 초과·이미 FOUND·도구 2개 이상 요청이면 `tools`로 안 보내고 Fallback
  * 실행 **후**: 직접 짠 guard + `route_after_guard`가 결과 코드와 횟수로 판단
* FOUND 뒤에는 `tool_choice="none"`으로 묶은 모델로 답하게 함 (11/24의 `tool_choice`를 "도구 강제"가 아니라 **"도구 금지"**로 사용) → 결과를 받았는데 또 검색하는 반복 차단

### 세 사례 (한도 `max_attempts=2`)

| 질문 | 흐름 | 횟수 | 최종 |
| :--- | :--- | :---: | :--- |
| 조용하고 자연을 느낄 수 있는 실내 장소 | strict `NOT_FOUND` → broad `FOUND` (아쿠아리움, 서울스카이) → 답변 | 2 | success / FOUND |
| 회원 전용 여행 장소 | `AUTH_ERROR` | 1 | handoff / NON_RETRYABLE:AUTH_ERROR |
| 반려동물 동반 숙박 장소 | strict `NOT_FOUND` → broad `NOT_FOUND` | 2 | fallback / MAX_ATTEMPTS |

* 1장(ReAct)과 같은 질문인데 이번엔 broad 검색이 `'자연을 느낄 수 있는 실내 장소'`로 와서 FOUND가 남. **같은 질문이라도 모델이 고른 완화 조건에 따라 결과가 달라짐**
* 성공 답변이 "서울스카이 - 높은 곳에서 서울의 전경을 감상하며 **자연을 느낄 수 있는** 실내 전망대"라고 설명함. 도구 결과는 장소 이름뿐이었고 broad 검색은 **'실내' 조건으로 찾은 후보**일 뿐 '조용함·자연'을 확인한 게 아님 → 모델이 이유를 **덧붙여 지어냄**. `FOUND`(검색 성공)와 "사용자 조건을 모두 만족"은 다른 이야기라, 답변에서 확인된 조건과 완화된 조건을 구분해 말하게 해야 함
* Fallback·Handoff 안내 문장은 모델이 아니라 **finalize 노드의 고정 문구** → 실패 상황의 안내는 매번 같고 예측 가능

---

## 5. Planner: 목표를 실행 계획으로 (`10_Workflow/l_01_plan.py`)

Agent는 매 턴 모델이 다음 행동을 고름. **Plan-and-Execute** 방식은 모델이 처음에 **할 일 목록(Plan)**을 한 번 만들고, 실행은 코드가 그 순서대로 함.

### Plan 계약 (`travel_domain.py`, 제공)

```python
TaskName = Literal["requirements", "weather", "destination", "budget", "compose"]

class Plan(BaseModel):
    goal: str = Field(min_length=5)
    tasks: list[TaskName] = Field(min_length=1, max_length=5)
    success_criteria: list[str] = Field(min_length=1)

    @field_validator("tasks")
    @classmethod
    def require_unique_tasks(cls, tasks):
        if len(tasks) != len(set(tasks)):
            raise ValueError("Plan에는 같은 Task를 중복할 수 없습니다.")
        return tasks
```

* `Literal`로 **등록된 Task 이름만** 허용 → 모델이 `"search_everything"` 같은 없는 작업을 지어내면 검증에서 막힘
* `@field_validator("tasks")`: 필드 **하나**를 검사. 11/25의 `@model_validator`는 필드 **사이** 관계를 검사할 때

### 잘못된 Plan 차단 (`show_invalid_plan`)

```python
for value in examples:
    try:
        Plan.model_validate(value)
    except ValidationError as error:
        print("-", error.errors()[0]["msg"])
```

```text
- Input should be 'requirements', 'weather', 'destination', 'budget' or 'compose'
- Value error, Plan에는 같은 Task를 중복할 수 없습니다.
```

* `error.errors()`: 오류 목록(dict 리스트). 첫 오류의 `msg`만 꺼내 출력
* 첫 줄은 `Literal` 타입 검사, 둘째 줄은 직접 쓴 validator의 `ValueError`가 `ValidationError`로 감싸진 것("Value error, " 접두어가 붙음)

### LLM으로 Plan 만들기

```python
planner = ChatOpenAI(model="gpt-4o-mini", temperature=0).with_structured_output(Plan)
task_guide = "\n".join(f"- {name}: {desc}" for name, desc in TASK_DESCRIPTIONS.items())
plan = planner.invoke(
    "목표를 실행 Task로 분해하세요. 아래 등록 Task중 꼭 필요한 것만 실행 순서대로 선택하세요. "
    "비용 계산에는 destination 다음 budget이 필요합니다. "
    "전체 일정 요청에는 destination, budget, compose를 이 순서로 포함하고 compose를 마지막에 두세요.\n"
    f"{task_guide}\n[목표]\n{goal}"
)
return Plan.model_validate(plan)
```

* 프롬프트에 **Task 설명 목록 + 순서 규칙**을 넣음. 스키마(`Literal`)는 "어떤 이름이 가능한지"만 강제하고, "어떤 순서가 맞는지"는 못 막음 → 순서는 프롬프트로 유도 (다음 차시 Replanner가 순서 오류를 고치는 단계. 제공 코드 `component2.misordered_initial_plan`이 `budget → destination → compose` 순서 오류를 재현하는 용도)
* 마지막 `Plan.model_validate(plan)`은 이미 `Plan` 객체를 한 번 더 검증하는 것이라 사실상 중복이지만, Planner 출력이 계약을 통과했다는 걸 **명시적으로 보장**하는 위치
* `os.getenv("OPENAI_API_KEY")` 없으면 `SystemExit`로 바로 종료 → 키 누락을 모델 호출 단계의 긴 에러 대신 한 줄로 알려 줌

---

## 6. Executor·Validator 그래프 (`l_02_executor.py`)

### Task 이름 → 실행 함수 매핑

```python
TASK_HANDLERS = {
    "requirements": execute_requirements,
    "weather": execute_weather,
    "destination": execute_destination,
    "budget": execute_budget,
    "compose": execute_compose,
}

def execute_plan(request, plan):
    context: Context = {}
    path = []
    for task in plan.tasks:
        TASK_HANDLERS[task](request, context)   # 함수 객체를 꺼내서 호출
        path.append(task)
    if "draft" not in context:
        raise ValueError("전체 일정 Plan에는 compose Task가 필요합니다.")
    return context, context["draft"], path
```

* **디스패치 테이블**: `if task == "weather": ... elif ...` 대신 dict로 이름 → 함수 연결. Task를 추가할 때 dict 한 줄만 늘리면 됨. Spring에서 `Map<String, Handler>`로 전략 빈을 고르는 것과 같은 구조
* 모델이 정한 건 **Task 이름 순서뿐**, 실제로 무슨 코드가 도는지는 개발자가 매핑한 함수가 결정 → LLM은 계획, 코드는 실행
* 각 함수는 반환값 없이 **공유 `context` dict에 결과를 써 넣음**. 앞 Task 결과를 뒤 Task가 `context.get(...)`으로 읽음 (`budget`은 `destinations`를, `compose`는 둘 다 읽음) → 그래서 순서가 중요
* `compose`가 빠진 Plan은 `ValueError`로 막음. 스키마로는 "필수 Task"를 표현 못 해서 실행 단계에서 검사

### 노드와 그래프

```python
def executor(state: LessonState) -> dict:
    context, draft, tasks = execute_plan(state["request"], state["plan"])
    return {"context": context, "draft": draft,
            "path": state["path"] + ["executor", *tasks]}

def validator(state: LessonState) -> dict:
    report = validate_execution(state["plan"], state["request"], state["context"], state["draft"])
    return {"validation": report, "path": state["path"] + ["validator"]}

def build_graph():
    builder = StateGraph(LessonState)
    builder.add_node("executor", executor)
    builder.add_node("validator", validator)
    builder.add_edge(START, "executor")
    builder.add_edge("executor", "validator")
    builder.add_edge("validator", END)
    return builder.compile()
```

* `LessonState`의 `context`·`draft`·`validation`은 `NotRequired` → 시작할 때는 `request`·`plan`·`path`만 넣고, 나머지는 노드가 채움. 12/01엔 모든 키를 처음에 넣었는데, `NotRequired`로 "나중에 생기는 키"를 타입에 표현
* `"path": state["path"] + ["executor", *tasks]`: 실행 경로를 State에 남겨 `executor -> requirements -> ... -> validator`처럼 **어떤 Task가 실제로 돌았는지** 출력으로 확인
* Executor는 "만들기", Validator는 "확인하기"로 역할 분리. Validator가 FAIL을 내면 다음 차시 Replanner가 Plan을 고치는 구조로 이어짐
* `argparse`의 `--budget`으로 예산만 바꿔 실행 (11/24)

### 결정적인 부분 직접 확인

LLM 호출 없이 `travel_domain`·`component1` 함수만 돌려 Executor 결과와 Validator 판정을 확인함 (기본 요청: 비, 3명, 아이 동반).

| 예산 | 후보(실내·아이 가능)별 예상 총비용 | Draft | 검증 |
| :--- | :--- | :--- | :--- |
| 200,000 | 아쿠아리움 180,000 / 서울스카이 168,000 / 서울책보고 75,000 | 서울책보고 75,000원 | PASS |
| 50,000 | 셋 다 초과 | `selected_place=None` | FAIL: 가장 저렴한 후보도 예상 비용 75,000원으로 예산 50,000원을 초과합니다. |

* 총비용 = 입장료×인원 + 식비 2만×인원 + 교통비 5천×인원. 비가 와서 야외(석촌호수·올림픽공원)는 후보에서 빠짐
* 예산을 못 맞추면 `compose_draft`가 **아무 장소나 고르지 않고 `None`**을 남김 → Validator가 "장소 없음"이 아니라 **실패 원인(최저 비용 vs 예산)**을 구체적으로 보고할 수 있음. 실패를 숨기지 않는 설계가 다음 단계(Replanner)의 판단 재료가 됨

---

## 7. 정리

1. **ReAct 그래프** = `agent`(`bind_tools` 모델) ⇄ `tools`(`ToolNode`) 순환 + `tools_condition`. `MessagesState`라 노드는 새 메시지만 반환
2. 도구 결과에 `retry_hint`를 넣으면 모델이 그걸 읽고 다음 인자를 바꿈 → **도구 반환 문자열도 프롬프트**
3. `parallel_tool_calls=False`는 한 응답 내 동시 요청만 막음. 반복 횟수는 별도로 제한해야 함
4. 메모리 검증은 답변 문장이 아니라 **Tool 인자 값**으로. 조건 변경은 기록에 **덧붙여지고**, 최신 판단은 모델 몫
5. 반복 종료는 코드가: **성공 → 종료 / 재시도 불가 → Handoff / 재시도 가능 + 한도 미만 → 재시도 / 그 외 → Fallback**. 기본값은 항상 종료 쪽
6. `recursion_limit`은 최후의 안전망. 걸리면 `GraphRecursionError`로 안내 없이 끝남 → 업무 한도는 State로
7. guard는 실행 **후** 기록·판단, `route_after_agent`는 실행 **전** 차단. 결과를 받은 뒤엔 `tool_choice="none"`으로 추가 검색 금지
8. `FOUND` ≠ 사용자 조건 충족. 완화 검색 결과를 설명할 때 모델이 근거를 지어낼 수 있음
9. **Plan-and-Execute**: LLM은 `Literal` 계약 안에서 Task 순서만 정하고, 실행은 디스패치 테이블(`dict[이름, 함수]`)의 코드가 함
10. `@field_validator`(필드 하나) vs `@model_validator`(필드 사이), `NotRequired`(나중에 채워지는 State 키)
11. 실패 시 임의 값 대신 `None`을 남겨 Validator가 원인을 구체적으로 보고하게 함

## 8. 코드에서 발견한 것

* `05_Safety_Rules.ipynb` 준비 셀: `RETRYABLE_RESULTS`를 같은 `import` 문에서 **두 번** 가져옴. 동작엔 문제없지만 정리 필요. `Literal`도 import만 하고 안 씀 (06도 동일)
* `06_Agent_Guard.ipynb` 성공 사례 답변이 도구 결과에 없는 "자연을 느낄 수 있는" 설명을 붙임 (4장)
* `l_01_plan.py`의 LLM Plan 생성(`main()`)과 `l_02_executor.py` 전체 실행 결과는 출력 기록이 남아 있지 않음. 6장 표는 LLM 없이 도메인 함수만 실행해서 확인한 값

## 9. 아직 남은 것

* `09_Agentic/04_Model_Input_Window.ipynb` (빈 노트북)
* `10_Workflow` 노트북 01~04: Planner·Executor/Validator를 노트북에서 실행, **Replanner**(`ReplanDecision`의 `retry`/`stop`, `retry`인데 Plan이 없으면 `model_validator`로 차단), 예약 승인(`04_Reservation_Approval`)
