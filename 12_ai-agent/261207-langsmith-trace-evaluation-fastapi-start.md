# LangSmith: Trace 기록·실패 구분·Dataset 평가·수정 전후 실험 비교 · FastAPI 시작: 경로·쿼리 파라미터 검증 (TIL)

> 실습 환경: Python 3.12 (conda `pystudy_env`), `langsmith`, `langgraph` 1.2, `fastapi` 0.165, `pydantic` 2
>
> 지난주에 만든 여행 Workflow(Planner → Executor → Validator)를 **LangSmith**로 관찰하고 평가함. ① 함수 실행을 Trace로 기록하고, ② "검증 실패"와 "실행 예외"를 구분하고, ③ 입력·기대값을 **Dataset**으로 저장해 수정 전(baseline)·수정 후(fixed) 코드를 **같은 기준으로 채점**하는 흐름. 오후에는 새 단원 **FastAPI**를 시작함
>
> `lesson_support.py`·`workflow_components.py`·`provided_workflow/`는 수업 제공 코드. 스크립트는 `--run`을 붙여야 LangSmith로 전송되는데, 이 TIL의 실행 결과는 **전송 없이 로컬에서 실행한 값**임 (LangSmith 화면의 Trace·실험 비교는 여기 없음). 노트북 2-3~2-5는 아직 빈 셀이라 같은 내용을 로컬에서 직접 돌려 확인함

## 0. 오늘의 흐름

| 파일 | 내용 |
| :--- | :--- |
| `11_langsmith/01_setup_check.py` | `.env`의 `LANGSMITH_API_KEY`·`LANGSMITH_LESSON_ALIAS` 확인, `--run`이면 `Client().list_projects()`로 인증 확인 |
| `02_trace_workflow.py` | `@traceable` + `tracing_context`로 함수 실행 기록, `client.flush()` |
| `03_trace_failure.py` | 검증 실패(정상 종료) vs 실행 예외(`--runtime-error`) 구분 |
| `04a_debug_and_fix.py` / `04b_graph_trace.py` | 장소 검색을 넣은 fixed 버전 / LangGraph 노드별 Trace(`run_name`·`wait_for_all_tracers`) |
| `01_Evaluation_Comparison.ipynb` | 같은 사례로 baseline·fixed 로컬 채점 |
| `05_dataset_evaluation.py` / `06_compare_experiments.py` | Dataset 생성 → `client.evaluate()`로 baseline·fixed 실험 → 같은 Dataset에서 비교 |
| `12_fastapi/01_fastapi_start` | `FastAPI()`, `@app.get`, 경로 변수 → dict 반환 = JSON |
| `12_fastapi/02_request_parameters` | `Annotated` + `Path`/`Query` 검증, `response_model`, 페이징·필터 |

---

## 1. LangSmith가 필요한 이유

지금까지는 실행 과정을 보려고 `print_react_trace()`, `print_latest_turn()`, `path` 리스트 같은 **출력 함수를 직접** 만들었음. LangSmith는 이걸 서버에 자동으로 남겨 줌.

| 개념 | 의미 |
| :--- | :--- |
| **Trace** | 한 번의 실행 전체 기록. 안에 **Run**(함수·노드 하나의 입력·출력·시간·에러)이 트리로 들어 있음 |
| **Project** | Trace를 모아 두는 폴더. 수업에선 `travel-workflow-{별칭}` |
| **Dataset** | 평가용 사례 묶음. 각 사례(Example) = `inputs` + 기대 `outputs` |
| **Evaluator** | 실제 출력과 기대값을 비교해 점수를 내는 함수 |
| **Experiment** | Dataset 전체를 특정 버전 코드로 돌리고 채점한 결과 한 벌. 같은 Dataset의 실험끼리 비교 |

### 설정 확인 (`01_setup_check.py`, 제공)

* 필수 값: `LANGSMITH_API_KEY`, `LANGSMITH_LESSON_ALIAS`(수강생마다 다른 별칭 → 프로젝트·Dataset 이름이 겹치지 않게)
* 별칭은 `re.fullmatch(r"[a-z0-9][a-z0-9-]{0,31}", alias)`로 소문자·숫자·하이픈 32자 이내만 허용
* API 키는 화면에 `SET`/`MISSING`으로만 표시 (`masked()`) → 로그에 키가 찍히지 않게
* `your_`·`여기에`로 시작하면 "예시 값을 안 바꿨다"고 판단해 차단
* `list_projects(limit=1)` 성공은 **인증 확인**일 뿐, Trace 업로드 성공과는 별개라고 출력에서 명시

---

## 2. `@traceable`과 `tracing_context` (`02_trace_workflow.py`)

```python
from langsmith import Client, traceable, tracing_context

@traceable
def search_destination(weather: str) -> str:
    return "서울책보고" if weather == "비" else "석촌호수"

@traceable
def plan_trip(weather: str) -> str:
    place = search_destination(weather)
    return f"오늘은 {place}에 가보세요."
```

```python
if not args.run:
    with tracing_context(enabled=False):   # 기본 실행: 기록 안 함
        print(plan_trip("비"))
    return

client = Client(api_key=api_key)
with tracing_context(enabled=True, client=client, project_name=f"travel-workflow-{alias}"):
    print(plan_trip("비"))
client.flush()                             # 전송 대기 중인 기록을 다 보낼 때까지 기다림
```

* `@traceable`: 함수 호출의 **입력 인자·반환값·실행 시간·예외**를 Run으로 기록. 데코레이터를 붙인 함수 안에서 또 데코레이터 함수를 부르면 **부모-자식 Run**으로 연결됨 → `plan_trip` 아래에 `search_destination`이 트리로 보임
* `@traceable(name="d-travel-workflow")`처럼 `name`으로 화면에 보일 이름을 바꿀 수 있음 (`workflow_components.run_workflow`)
* `tracing_context(enabled=..., client=..., project_name=...)`: **이 `with` 블록 안에서만** 기록 여부·보낼 곳을 정함. 환경 변수(`LANGSMITH_TRACING=true`)로 전역으로 켜는 것보다 범위가 분명함
* 기록은 **백그라운드로 모아서 전송**함 → 스크립트가 바로 끝나면 일부가 안 올라갈 수 있어서 마지막에 `client.flush()`
* 기본값을 "전송 안 함"으로 두고 `--run`일 때만 보내는 구조 → API 키 없이도 로컬 실행 가능, 실수로 외부 전송하지 않음

```text
$ python 02_trace_workflow.py
오늘은 서울책보고에 가보세요.
```

### 공통 래퍼 `lesson_trace` (`lesson_support.py`, 제공)

```python
@contextmanager
def lesson_trace(upload: bool):
    client = Client() if upload else None       # (실제 코드는 설정 확인 포함)
    project = lesson_project_name() if upload else None
    try:
        with tracing_context(enabled=upload, client=client, project_name=project):
            yield
    finally:
        if client is not None:
            client.flush()
```

* 02의 "켜기/끄기 + flush"를 `@contextmanager`로 묶은 것. `finally`라서 **블록 안에서 예외가 나도 flush** → 실패한 실행의 기록도 서버에 남음 (3장에서 중요)
* 11/24에 배운 `@contextmanager`·`yield`를 실제로 쓰는 예

---

## 3. 검증 실패 vs 실행 예외 (`03_trace_failure.py`)

`run_workflow(inputs, version=...)` 하나로 세 버전을 실행함 (제공 코드).

| version | 동작 |
| :--- | :--- |
| `baseline` | **장소 검색을 건너뜀**(`places = []`) → 비용 계산에 빈 후보 목록이 들어감 (일부러 넣은 버그) |
| `fixed` | `search_destinations()` 포함 |
| `runtime_error` | 초안 작성 직전에 `raise ValueError(...)` |

```text
$ python 03_trace_failure.py
Draft: {'selected_place': None, ...}
Validation: {'passed': False, 'failed_conditions': ['budget Task의 실행 결과가 없습니다.',
  '조건을 만족하는 장소가 선택되지 않았습니다.', '비 오는 날에는 실내 장소가 필요합니다.', '아이 동반 가능 장소가 필요합니다.']}

$ python 03_trace_failure.py --runtime-error
ValueError: 실행 결과에 Draft가 없습니다. compose Task를 확인하세요.
```

| | 검증 실패 (baseline) | 실행 예외 (runtime_error) |
| :--- | :--- | :--- |
| 프로그램 | **정상 종료**, 결과 반환 | 예외로 **중단**, 결과 없음 |
| Trace | Run은 성공, **출력값 안에** `passed: False` | Run 자체가 **에러 상태**, 스택 트레이스 기록 |
| 찾는 법 | 출력 내용을 열어봐야 앎 | 에러 Run으로 바로 보임 |

* 검증 실패는 LangSmith 입장에서 "성공한 실행"이라 겉으로는 안 보임 → **평가(Evaluator)로 따로 채점**해야 잡힘 (5장으로 연결)
* baseline 실패 이유 4개 중 **진짜 원인은 첫 줄**("budget Task의 실행 결과가 없습니다") 하나. 장소가 없으니 실내·아이 동반 조건이 줄줄이 따라서 실패한 것 → Trace에서 `calculate_budget_options`에 **빈 리스트가 들어간 입력**을 보면 원인이 바로 보임

### 수정 후 (`04a_debug_and_fix.py`)

```text
Draft: {'selected_place': '서울책보고', 'indoor': True, 'child_friendly': True, 'estimated_cost': 75000, ...}
Validation: {'passed': True, 'failed_conditions': []}
```

### LangGraph 노드 Trace (`04b_graph_trace.py`)

```python
result = builder.compile().invoke(inputs, config={"run_name": "lesson-budget-graph"})
wait_for_all_tracers()
# 예상 비용: 75,000원 / 예산 통과: True
```

* LangGraph·LangChain 객체는 `@traceable` 없이도 **`tracing_context`만 켜면 자동으로** 노드별 Run이 기록됨 (내부 콜백 사용)
* `config={"run_name": ...}`: 그래프 실행 Trace의 이름 지정 (`thread_id`·`recursion_limit`을 넣던 그 `config`)
* `wait_for_all_tracers()`: LangChain 콜백 방식 기록의 전송 대기. `@traceable`의 `client.flush()`와 같은 역할

---

## 4. 같은 사례로 수정 전후 채점 (`01_Evaluation_Comparison.ipynb`)

### 평가 사례 (`EVALUATION_CASES`, 제공)

| # | 입력 | 기대값 (`outputs`) |
| :---: | :--- | :--- |
| 1 | 비, 3명, 20만원, 아이 동반 | `expected_pass: True` |
| 2 | 맑음, 2명, 10만원, 아이 없음 | `expected_pass: True` |
| 3 | 비, 3명, **5만원**, 아이 동반 | `expected_pass: False`, `expected_failure_keyword: "예산 50,000원을 초과"` |

* 3번은 **거절하는 게 정답**인 사례. 성공 사례만 있으면 "아무거나 통과시키는 코드"도 만점이 나옴

### Evaluator: "통과했나"가 아니라 "기대대로 됐나"

```python
def workflow_evaluator(outputs: dict, reference_outputs: dict) -> dict:
    actual_pass = bool(outputs["validation"]["passed"])
    expected_pass = bool(reference_outputs["expected_pass"])
    selected_place = outputs["draft"]["selected_place"]
    failures = list(outputs["validation"]["failed_conditions"])
    has_missing_task = any("Task의 실행 결과가 없습니다." in f for f in failures)

    passed = actual_pass == expected_pass
    if expected_pass:      # 통과가 정답: 장소가 있고 실패 이유가 없어야
        passed = passed and selected_place is not None and not failures
    else:                  # 거절이 정답: 기대한 이유로 거절해야, Task 누락은 오답
        expected_failure = reference_outputs.get("expected_failure_keyword", "")
        passed = passed and bool(expected_failure) and any(
            expected_failure in f for f in failures
        ) and not has_missing_task
    return {"key": "workflow_requirement_match", "score": int(passed), "comment": ...}
```

* `outputs`(실제 반환값) vs `reference_outputs`(Dataset에 적어 둔 기대값). LangSmith `evaluate()`가 이 **매개변수 이름**을 보고 값을 넣어 줌
* 반환 dict의 `key`(지표 이름)·`score`·`comment`가 실험 화면의 점수 열이 됨. `comment`에 판단 근거를 남겨서 0점 이유를 화면에서 바로 확인
* 12/02 LLM-as-a-judge는 LLM이 채점했다면, 이건 **코드 규칙으로 채점**(결정적·무료·매번 같음). 판정 기준이 명확하면 코드 Evaluator가 우선

### 세 사례 결과 (로컬 실행)

| # | baseline 장소 | baseline 검증 | **점수** | fixed 장소 | fixed 검증 | **점수** |
| :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| 1 | None | FAIL | 0 | 서울책보고 | PASS | 1 |
| 2 | None | FAIL | 0 | 서울책보고 | PASS | 1 |
| 3 | None | FAIL | **0** | None | FAIL | **1** |

```text
[로컬 평가] baseline: [0, 0, 0]
[로컬 평가] fixed: [1, 1, 1]
```

### 3번: 둘 다 FAIL인데 점수가 다른 이유 (노트북 2-5 질문)

```text
baseline 실패 이유: ['budget Task의 실행 결과가 없습니다.', '조건을 만족하는 장소가 선택되지 않았습니다.', ...]
fixed    실패 이유: [..., '최저 예상 비용 75,000원이 예산 50,000원을 초과합니다.']
```

* baseline도 결과는 "거절"이라 `actual_pass == expected_pass`는 맞음. 하지만 **이유가 Task 누락**이고 "예산 50,000원을 초과" 문구가 없음 → **우연히 맞은 오답**이라 0점
* fixed는 예산 초과라는 **올바른 이유로** 거절 → 1점
* `score`는 Workflow의 `passed`가 아니라 **기대 기준과 일치했는지**. "FAIL인데 1점", "FAIL이라 0점"이 동시에 나올 수 있음
* 만약 `passed == expected_pass`만 봤다면 baseline도 3번에서 1점 → 버그가 있는 코드가 33% 점수를 받음. **실패 사례는 실패 이유까지** 검사해야 하는 이유

---

## 5. Dataset과 Experiment (`05`·`06`)

### Dataset 만들기 (`ensure_dataset`, 제공)

```python
dataset = lesson_dataset_name()                    # workflow-v1-{별칭}
if not client.has_dataset(dataset_name=dataset):
    client.create_dataset(dataset_name=dataset, description="여행 Workflow 평가용 세 사례")
if not list(client.list_examples(dataset_name=dataset)):
    client.create_examples(dataset_name=dataset, examples=EVALUATION_CASES)
require_lesson_dataset(client)                     # 저장된 사례가 수업 데이터와 같은지 확인
```

* "없으면 만들고, 비어 있을 때만 추가" → 여러 번 실행해도 **사례가 중복으로 쌓이지 않음** (멱등)
* `require_lesson_dataset`: 서버 사례와 `EVALUATION_CASES`를 `json.dumps(sort_keys=True)` 문자열로 바꿔 정렬 후 비교 → 순서·키 순서와 상관없이 내용이 같은지 확인. 다르면 "새 별칭으로 다시 만들라"고 중단
* `workflow-v1-...`처럼 Dataset 이름에 버전을 붙이는 이유: 사례가 바뀌면 이전 실험과 **점수 비교가 무의미**해짐

### 실험 실행

```python
client.evaluate(
    baseline_target,                       # 06에서는 fixed_target
    data=lesson_dataset_name(),            # 같은 Dataset
    evaluators=[workflow_evaluator],       # 같은 채점 규칙
    experiment_prefix="workflow-baseline", # 실험 이름 앞부분
    max_concurrency=1,                     # 사례를 하나씩
    upload_results=True,
    metadata={"version": "baseline", "lesson": "workflow-evaluation"},
)
```

* `evaluate`가 Dataset의 각 사례 `inputs`로 target 함수를 호출 → 반환값과 사례 `outputs`를 evaluator에 넣어 채점 → 결과를 실험으로 저장
* target 함수는 `inputs` dict 하나를 받는 함수여야 해서 `baseline_target(inputs)`/`fixed_target(inputs)`로 감쌈. 안에서 `langsmith_extra={"metadata": ..., "tags": [...]}`를 넘겨 Trace에 버전 태그를 붙임
* **비교 조건: 같은 Dataset + 같은 Evaluator, 코드 버전만 다르게**. 하나라도 바뀌면 점수 차이가 코드 때문인지 알 수 없음
* `experiment_names()`로 같은 prefix 실험이 이미 있으면 **새로 만들지 않고 멈춤**(`--new-experiment`로만 강제) → 실수로 실험이 계속 쌓이지 않게
* 06은 baseline 실험이 없으면 `SystemExit` → "비교 대상 먼저" 순서를 코드로 강제
* `argparse`의 `add_mutually_exclusive_group()`: `--create-dataset`과 `--evaluate-baseline`을 **동시에 못 쓰게** 함. `parser.error()`는 사용법과 함께 종료

---

## 6. FastAPI 시작 (`12_fastapi/01_fastapi_start`)

```python
from fastapi import FastAPI

app = FastAPI(title="FastAPI Start")

@app.get("/", tags=["start"])
def root():
    return {"message": "Hello FastAPI"}

@app.get("/hello/{name}", tags=["start"])
def say_hello(name: str):
    return {"message": f"Hello {name}"}   # dict를 반환하면 JSON으로 자동 변환
```

| FastAPI | Spring |
| :--- | :--- |
| `app = FastAPI()` | `@SpringBootApplication` + `@RestController` |
| `@app.get("/hello/{name}")` | `@GetMapping("/hello/{name}")` |
| 함수 매개변수 `name: str` (경로에 같은 이름) | `@PathVariable String name` |
| `dict`/Pydantic 객체 반환 → JSON | 객체 반환 → Jackson이 JSON |
| `tags=["start"]` | Swagger `@Tag` |

* 실행: `uvicorn main:app --reload` (`main.py` 파일의 `app` 객체). `--reload`는 코드 저장 시 재시작 (DevTools 비슷)
* `/docs`에서 **Swagger UI가 자동 생성**됨. `title`·`tags`가 그 화면의 제목·그룹
* 경로의 `{name}`과 **매개변수 이름이 같으면** 경로 변수로 연결. 별도 어노테이션 없음

```text
GET /            → 200 {"message": "Hello FastAPI"}
GET /hello/수진  → 200 {"message": "Hello 수진"}
```

---

## 7. 경로·쿼리 파라미터 검증 (`02_request_parameters`)

```python
from typing import Annotated
from fastapi import FastAPI, Path, Query
from pydantic import BaseModel

class ItemResponse(BaseModel):
    id: int
    name: str
    category: str

@app.get("/items/{item_id}")
def read_item(item_id: Annotated[int, Path(ge=1, description="1 이상의 item ID")]):
    return {"item_id": item_id}

@app.get("/items", response_model=list[ItemResponse])
def list_items(
    skip: Annotated[int, Query(ge=0)] = 0,
    limit: Annotated[int, Query(ge=1, le=10)] = 3,
    category: str | None = None,
):
    filtered = [item for item in ITEMS if category is None or item.category == category]
    return filtered[skip : skip + limit]
```

* **경로 변수 vs 쿼리 파라미터 구분 규칙**: 경로 `{}`에 있는 이름이면 경로 변수, 아니면 쿼리 파라미터. 기본값이 있으면 선택, 없으면 필수
* `Annotated[int, Path(ge=1)]`: **타입**(`int`)과 **추가 규칙**(1 이상)을 한 곳에. 11/25 Pydantic `Field(ge=...)`와 같은 방식이고, 실제로 내부에서 Pydantic이 검증
* `category: str | None = None`: 안 보내도 되는 선택 필터. `None`이면 전체
* `response_model=list[ItemResponse]`: 응답 형식을 선언 → 반환값을 이 형식으로 검증·직렬화하고 `/docs`에 응답 스키마로 표시. 선언에 없는 필드는 응답에서 빠짐 (Spring의 응답 DTO 역할)
* `filtered[skip : skip + limit]`: 슬라이싱으로 페이징. Spring Data `Pageable`의 `offset`/`size`를 직접 구현한 것

### 실행 확인 (`TestClient`로 로컬 호출)

| 요청 | 상태 | 결과 |
| :--- | :---: | :--- |
| `/items/3` | 200 | `{"item_id": 3}` |
| `/items/0` | **422** | `greater_than_equal`, `loc: ["path", "item_id"]` |
| `/items/abc` | **422** | `int_parsing` (정수로 변환 불가) |
| `/items` | 200 | id 1~3 (기본 `limit=3`) |
| `/items?skip=1&limit=2` | 200 | id 2, 3 |
| `/items?category=python` | 200 | id 1, 4 |
| `/items?limit=11` | **422** | `less_than_equal`, `loc: ["query", "limit"]` |

* URL로 들어오는 값은 전부 **문자열**인데, 타입 힌트(`int`)를 보고 FastAPI가 변환 → 실패하면 함수가 **호출되지도 않고** 422 반환
* 검증 실패 상태 코드가 **422 Unprocessable Entity**. Spring은 `@Min` 위반이나 타입 변환 실패가 보통 **400**이라 다름
* 에러의 `loc`이 `["path", ...]`/`["query", ...]`로 **어디서 온 값이 틀렸는지** 알려 줌. `input`에 원래 값이 문자열(`"0"`)로 찍히는 것도 "URL 값은 문자열"이라는 증거
* `category`로 거른 뒤에 `skip`/`limit`을 적용 → 필터 → 페이징 순서

---

## 8. 정리

1. LangSmith: **Trace**(실행 기록, Run 트리) / **Dataset**(입력+기대값) / **Evaluator**(채점 함수) / **Experiment**(Dataset × 코드 버전 채점 결과)
2. `@traceable`로 함수 입력·출력·예외 기록, 중첩 호출은 부모-자식 Run. LangGraph는 `tracing_context`만 켜면 노드가 자동 기록
3. `tracing_context(enabled=...)`로 기록 범위를 `with` 블록으로 한정. 끝나기 전 `client.flush()` / `wait_for_all_tracers()`
4. 기본은 전송 안 함, `--run`일 때만 전송. API 키는 `SET`/`MISSING`으로만 출력
5. **검증 실패는 성공한 실행**이라 Trace에서 에러로 안 보임 → Evaluator로 따로 잡아야 함. 실행 예외는 에러 Run
6. Evaluator 점수는 "통과했나"가 아니라 **"기대대로 됐나"**. 거절이 정답인 사례는 **거절 이유까지** 검사해야 우연히 맞은 오답을 걸러냄
7. 비교 조건: **같은 Dataset + 같은 Evaluator, 코드 버전만 다르게**. 사례가 바뀌면 Dataset 이름(버전)도 바꿈
8. Dataset·실험 생성은 "없을 때만 만들기"로 중복 방지
9. FastAPI: `@app.get` + 함수 매개변수 이름으로 경로 변수/쿼리 파라미터 구분, dict 반환 = JSON, `/docs` 자동 생성
10. `Annotated[타입, Path/Query(규칙)]`로 검증, 실패 시 함수 호출 전에 **422** + `loc`으로 위치 표시. `response_model`로 응답 형식 고정

## 9. 코드에서 발견한 것

* `12_fastapi/01_fastapi_start/main.py`: `Query`를 import만 하고 안 씀
* `02_request_parameters`의 `read_item`은 `item_id`만 돌려주고 `ITEMS`에서 찾지 않음. 없는 ID(예: 99)도 200 → 다음 단계에서 조회·404 처리가 들어갈 자리
* `01_setup_check.py`·`06_compare_experiments.py`의 안내 문구 경로가 `D_11_Langsmith/...`로 되어 있음. 실제 폴더는 `11_langsmith`
* 노트북 2-3~2-5는 빈 셀 (선택 실습). 4장 표는 같은 내용을 로컬에서 실행한 값
* 공유 수업 저장소에 루트 `.env`가 커밋되어 있음 (API 키 노출 위험)

## 10. 아직 남은 것

* `--run`으로 실제 LangSmith 전송 후 화면에서 Trace 트리·baseline/fixed 실험 비교 확인
* 노트북 2-3~2-5 직접 작성
* `09_Agentic/04_Model_Input_Window.ipynb` (빈 노트북)
