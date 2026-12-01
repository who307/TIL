# LangGraph 1: State·Node·Edge · 리듀서(`operator.add`) · 조건 엣지 · 일반/RAG 질문 라우터 (TIL)

> 실습 환경: Python 3.12 (conda `pystudy_env`), Jupyter 노트북, `langgraph` 1.2, `langchain-core` 1.8, `langchain-openai` 1.8, 임베딩 `text-embedding-3-small`, 모델 `gpt-4.1-mini`
>
> 지금까지는 `prompt | model | parser`처럼 **한 줄로 이어지는 체인**만 만들었음. 오늘은 **LangGraph**로 작업을 노드로 나누고, 노드들이 **하나의 공유 상태(State)**를 읽고 고치게 함. 같은 작업을 체인과 그래프로 만들어 비교하고, 값을 누적하는 **리듀서**, 상태를 보고 다음 노드를 고르는 **조건 엣지**를 배운 뒤, 질문에 따라 **검색(RAG) 경로와 일반 답변 경로를 나누는 라우터**를 만듦

## 0. 오늘의 흐름

| 노트북 | 내용 |
| :--- | :--- |
| `08_langgraph/01_State_Node_Edge.ipynb` | 같은 작업을 체인·그래프로 조립해 비교 → 노드의 부분 반환 → `stream_mode="values"`로 단계별 전체 상태 관찰 (입장료 계산) |
| `08_langgraph/02_Reducer_And_Routing.ipynb` | `Annotated[list, operator.add]` 리듀서로 메모 누적 → 분류 노드 + `add_conditional_edges` 분기 → `stream_mode="updates"` |
| `08_langgraph/03_Question_Router.ipynb` | 분류 → (검색 → 근거 답변) 또는 (일반 답변) 두 경로를 가진 질문 라우터 |

> 02의 2-2~2-4 셀과 03의 코드 셀은 강의 파일에서 **비어 있음**(직접 채우는 실습). 아래 해당 부분 코드는 마크다운 설명대로 작성해 `pystudy_env`에서 **직접 실행한 결과**임

### 오늘 만든 그래프 모양

```text
01  START → retrieve → generate → END                       (고정 경로)
02  START → destination → budget → meal → END               (notes 누적)
    START → classify ─┬→ budget ──────┐
                      ├→ destination ─┼→ END                (조건 분기, 하나만 실행)
                      └→ general ─────┘
03  START → classify ─┬→ retrieve → rag_answer → END        (RAG 경로)
                      └→ general → END                      (일반 경로)
```

---

## 1. 그래프의 세 요소

| 요소 | 뜻 | 코드 |
| :--- | :--- | :--- |
| **State** | 노드 사이에 전달되는 작업 데이터 (딕셔너리) | `class LessonState(TypedDict)` |
| **Node** | 현재 상태를 읽고 **바꿀 값만** 돌려주는 함수 | `builder.add_node("retrieve", retrieve)` |
| **Edge** | 다음에 실행할 노드. `START`·`END`는 시작·종료 지점 | `builder.add_edge(START, "retrieve")` |

### `TypedDict`로 상태 모양 선언

```python
class LessonState(TypedDict):
    question: str
    context: str
    answer: str
    path: list[str]   # 어떤 노드를 지나왔는지 기록
```

* 딕셔너리의 키와 값 타입을 **표시만** 함. Pydantic `BaseModel`처럼 실행 중에 값을 검사하지는 않음 → 타입이 틀린 값을 넣어도 에러가 나지 않음
* `StateGraph(LessonState)`에 넘기면 "이 그래프는 이런 키를 가진 상태를 공유한다"는 뜻

### 노드는 바뀐 키만 반환 (부분 반환)

```python
def retrieve(state: LessonState) -> dict:
    ...
    return {"context": context, "path": state["path"] + ["retrieve"]}
```

* `question`, `answer`는 건드리지 않으니 반환하지 않음
* 그래프가 이 반환값을 **기존 상태에 덮어써서 합쳐 줌**

---

## 2. 같은 작업을 체인 vs 그래프로 (`01_State_Node_Edge.ipynb`)

```python
# 체인: 부분 반환을 원래 상태와 직접 합쳐야 다음 단계가 전체 상태를 받음
def retrieve_chain_step(state):
    return {**state, **retrieve(state)}

chain = RunnableLambda(retrieve_chain_step) | RunnableLambda(generate_chain_step)

# 그래프: 노드로 등록만 하면 합치기는 그래프가 대신 함
builder = StateGraph(LessonState)
builder.add_node("retrieve", retrieve)
builder.add_node("generate", generate)
builder.add_edge(START, "retrieve")
builder.add_edge("retrieve", "generate")
builder.add_edge("generate", END)
graph = builder.compile()   # 실행 가능한 그래프로 만듦. 실행은 invoke()에서
```

* 같은 입력("비 오는 날 송파에서 갈 만한 실내 장소는?")으로 실행하면 **두 결과가 완전히 같음** (`path: ['retrieve', 'generate']`)
* 차이는 결과가 아니라 **합치는 책임이 어디 있느냐**: 체인은 `{**state, **반환값}`을 내가 써야 하고, 그래프는 실행기가 함
* 이 예제는 고정 경로라 체인으로도 충분함. 그래프의 장점은 뒤에 나오는 **누적 규칙·분기**에서 드러남

---

## 3. 부분 갱신이 쌓이는 과정 보기 — 입장료 계산

```python
def calculate_total(state: TripState) -> dict:
    total = state["travelers"] * state["ticket_price"]
    return {"total_price": total, "path": ["calculate_total"]}

def make_message(state: TripState) -> dict:
    message = f"{state['place']} 여행자 {state['travelers']}명의 예상 입장료는 {state['total_price']:,}원 입니다."
    return {"message": message, "path": state["path"] + ["make_message"]}
```

### 노드 함수만 단독 호출하면

```text
입력      {'place': '서울스카이', 'travelers': 2, 'ticket_price': 31000, 'total_price': 0, 'message': '', 'path': []}
노드 반환 {'total_price': 62000, 'path': ['calculate_total']}
```

* 반환값은 **일부 키만 있는 딕셔너리**. 입력 딕셔너리의 `total_price`는 여전히 0 → 노드가 상태를 직접 수정하지 않음
* 전체 상태에 반영하는 일은 그래프 실행기 몫

### `stream(..., stream_mode="values")` — 단계마다 합쳐진 전체 상태

```python
for snapshot in trip_graph.stream(trip_initial, stream_mode="values"):
    trip_states.append(snapshot)
trip_result = trip_states[-1]   # 마지막 스냅샷 = 최종 결과
```

| 단계 | `total_price` | `message` | `path` |
| :--- | :--- | :--- | :--- |
| 시작 | 0 | `''` | `[]` |
| `calculate_total` 후 | 62000 | `''` | `['calculate_total']` |
| `make_message` 후 | 62000 | `서울스카이 여행자 2명의 예상 입장료는 62,000원 입니다.` | `['calculate_total', 'make_message']` |

* 여기서 `stream`은 LLM 토큰을 조금씩 받는 스트리밍이 아니라 **그래프 단계별 상태**를 받는 것
* 다른 입력은 **매번 새 초기 상태**로 실행 (`아쿠아리움 3명 → 105,000원`, `석촌호수 4명 → 0원`). 앞 결과를 다음 입력으로 재사용하지 않음
* `total_price`(정수 62000)와 `message` 속 `62,000`(쉼표 넣은 문자열)은 별개의 값

---

## 4. 리듀서: 덮어쓰지 않고 누적하기 (`02_Reducer_And_Routing.ipynb`)

기본 규칙은 **덮어쓰기**. 여러 노드가 같은 키에 값을 보태야 하면 **리듀서**(기존 값 + 새 값을 합치는 규칙)를 붙임

```python
import operator
from typing import Annotated

class ResearchState(TypedDict):
    topic: str
    notes: Annotated[list[str], operator.add]   # 기존 리스트 + 새 리스트

def find_destination(state):
    return {"notes": [f"관광지 조사: {state['topic']}의 실내 장소를 찾았습니다."]}   # 새 메모만 반환
```

* `Annotated[타입, 추가정보]`: 타입에 메모를 붙이는 표기. LangGraph가 두 번째 칸을 **합치는 규칙**으로 읽음
* `operator.add`는 리스트에서 `a + b` (이어 붙이기)

### 결과 비교 (destination → budget → meal 순차 실행)

| 단계 | 리듀서 있음 (`notes` 길이) | 리듀서 없음 |
| :--- | :--- | :--- |
| 시작 | 0 | `[]` |
| destination | 1 | `['관광지']` |
| budget | 2 | `['예산']` |
| meal | **3** (관광지·예산·식사) | **`['식사']`만 남음** |

* "리듀서 없음"은 같은 그래프에서 `Annotated`만 뺀 `list[str]`로 직접 돌려 본 결과
* ⚠️ 리듀서가 있을 때 노드가 `state["notes"] + [새 메모]`처럼 **기존 목록까지 다시 반환하면 중복**됨. 리듀서를 쓰면 **새 값만** 반환
* 반대로 리듀서가 없는 `path`는 `state["path"] + ["노드"]`로 직접 이어 붙여야 기록이 남음 → 키마다 "누가 합치는지"를 맞춰야 함

---

## 5. 조건 엣지: 상태를 보고 다음 노드 하나 선택

### 분류 노드 + 경로 함수

```python
def classify(state: RouteState) -> dict:          # 노드: 상태 갱신값(dict) 반환
    question = state["question"]
    if any(word in question for word in ("예산", "비용", "얼마", "입장료")):
        route = "budget"
    elif any(word in question for word in ("장소", "관광지", "실내", "갈 만한")):
        route = "destination"
    else:
        route = "general"
    return {"route": route, "path": ["classify"]}

def choose_route(state: RouteState) -> Literal["budget", "destination", "general"]:
    return state["route"]                          # 경로 함수: 다음 노드 "이름"(str) 반환
```

| | 노드 (`classify`) | 경로 함수 (`choose_route`) |
| :--- | :--- | :--- |
| 반환 | 상태에 반영할 **딕셔너리** | 다음 노드 **이름 문자열** |
| 등록 | `add_node` | `add_conditional_edges` (노드 아님) |
| `path`에 기록 | 됨 | 안 됨 |

* `any(... for ...)`: 키워드 중 하나라도 들어 있으면 `True`
* `if`를 **위에서부터** 검사하므로 "실내 관광지 **입장료**는?"처럼 둘 다 걸리면 먼저 나온 `budget`이 선택됨 → 조건 순서가 곧 우선순위
* `Literal[...]`은 가능한 이름을 **표시**할 뿐, 다른 문자열을 반환해도 자동으로 막거나 고쳐 주지 않음 (그래프 시각화·가독성용)

### 연결

```python
builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", choose_route)   # classify 실행 후 choose_route로 다음 노드 결정
for name in ("budget", "destination", "general"):
    builder.add_edge(name, END)
```

* 반복문은 종료 엣지 **3개를 등록**할 뿐. 실행 시에는 선택된 **한 노드만** 실행됨

### `stream_mode="updates"` — 어느 노드가 무엇을 바꿨나

```text
Q: 실내 관광지 입장료는 얼마인가요?
   {'classify': {'route': 'budget', 'path': ['classify']}}
   {'budget': {'answer': '인원과 항목을 확인해 예산을 계산합니다.', 'path': ['classify', 'budget']}}
Q: 비 오는 날 갈 만한 실내 장소는?
   {'classify': {'route': 'destination', ...}}  →  {'destination': {...}}
Q: 여행 준비물 알려줘
   {'classify': {'route': 'general', ...}}      →  {'general': {...}}       # 키워드 없음 → 기본 분기
```

| `stream_mode` | 한 번에 받는 것 |
| :--- | :--- |
| `"values"` | 그 단계까지 합쳐진 **전체 상태** |
| `"updates"` | `{노드이름: 그 노드의 부분 반환}` |

* 분기 디버깅은 `updates`가 편함 (어느 노드를 탔는지 이름이 바로 보임)
* 경로 함수만 따로 불러 `budget`이라는 **이름을 얻는 것**과, 그래프가 `budget` 노드를 **실제로 실행한 것**은 별개

---

## 6. 일반 질문 vs RAG 질문 라우터 (`03_Question_Router.ipynb`)

모든 질문에 검색을 붙일 필요는 없음. 문서 근거가 필요한 질문만 검색 경로로 보내고, 나머지는 모델에 바로 묻는 구조

### 상태와 준비

```python
class RouterState(TypedDict):
    question: str
    route: str          # "rag" 또는 "general"
    context: list[str]  # 검색된 본문 문자열들 (Document 목록이 아님)
    answer: str
    path: list[str]

embeddings = OpenAIEmbeddings(model="text-embedding-3-small")   # 검색용 벡터
model = ChatOpenAI(model="gpt-4.1-mini", temperature=0)          # 답변 생성
store = InMemoryVectorStore.from_texts(travel_texts, embedding=embeddings)
```

* `from_texts()`: Document를 만들지 않고 **문자열 리스트를 바로** 임베딩해 저장
* 메모리 저장소라 프로그램이 끝나면 사라짐 (11/27의 디스크 Chroma와 다름)
* 객체 생성만으로는 API 호출이 없음. 실제 임베딩·답변은 문서·질문을 넘기는 시점에 일어남

### 경로 값 ≠ 노드 이름

```python
def choose(state) -> Literal["retrieve", "general"]:
    return "retrieve" if state["route"] == "rag" else "general"

def retrieve(state):
    docs = store.similarity_search(state["question"], k=2)
    return {"context": [d.page_content for d in docs], "path": state["path"] + ["retrieve"]}

def rag_answer(state):      # 질문 + 근거를 함께 전달
    ...
def general(state):         # 질문만 전달
    return {"answer": model.invoke(state["question"]).content, "path": state["path"] + ["general"]}
```

* 분류 결과는 `"rag"`처럼 **의미**를 담고, 경로 함수가 그걸 실제 노드 이름 `"retrieve"`로 **변환**함 → 분류 기준과 그래프 구조를 따로 바꿀 수 있음
* 검색 노드는 Document에서 `page_content`만 꺼내 문자열 리스트로 상태에 넣음

### 연결

```python
builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", choose)
builder.add_edge("retrieve", "rag_answer")
builder.add_edge("rag_answer", END)
builder.add_edge("general", END)
```

### 실행 결과 (직접 실행)

| | RAG 질문 | 일반 질문 |
| :--- | :--- | :--- |
| 질문 | 롯데월드 아쿠아리움 성인 2명 입장료는 얼마인가요? | 여행 갈 때 챙기면 좋은 준비물 3가지만 알려줘 |
| `path` | `classify → retrieve → rag_answer` | `classify → general` |
| `context` | 아쿠아리움 35,000원 문장 + 서울스카이 31,000원 문장 | `[]` → 출력은 "사용하지 않음" |
| 답변 | 35,000원 × 2 = **70,000원** | 여권·충전기·응급약품 (모델 일반 지식) |
| API 호출 | 질문 임베딩 1 + 채팅 1 | 채팅 1 (임베딩·검색 생략) |

* RAG 결과는 **두 가지를 따로** 확인해야 함: ① 필요한 문장(35,000원)이 검색됐는가 ② 답변이 그 값을 정확히 썼는가. 검색에 서울스카이 문장도 섞여 왔지만 답변은 올바른 값을 사용함
* `context or "사용하지 않음"`은 **출력 문구만** 바꾸는 것. 상태의 `context`는 여전히 빈 리스트
* 각 질문은 **새 빈 상태**로 시작. 체크포인터(11/26의 `InMemorySaver` 같은 것)를 붙이지 않았으므로 앞 질문의 결과를 다음 질문이 자동으로 이어받지 않음
* 분류가 키워드 규칙이라 "아쿠아리움은 몇 시까지 해?"처럼 키워드 없는 문서 질문은 `general`로 빠져 **근거 없이** 답할 수 있음 → 분류 자체를 LLM에 맡기는 방식이 다음 단계로 보임

---

## ⚠️ 코드에서 본 것

| 위치 | 내용 |
| :--- | :--- |
| `01` 1-1 vs 2-1 셀 | `retrieve`는 `state["path"] + ["retrieve"]`로 이어 붙이고, `calculate_total`은 `["calculate_total"]`만 반환함. 첫 노드라 결과는 같지만, 앞에 노드가 하나 더 붙으면 `calculate_total`이 그전 기록을 지워 버림. 리듀서 없는 키는 한 가지 방식으로 통일하는 게 안전 |
| `01` 1-2·2-3 셀 | `build_graph()`를 같은 이름으로 두 번 정의함. 노트북에서 셀 순서를 바꿔 실행하면 다른 그래프가 만들어질 수 있음 |
| `02` 1-2 마크다운 | "조사·요약 문장은 준비된 값"이라고 되어 있지만 그래프에 요약 노드는 없음 (조사 노드 3개만) |
| `02` 2-2~2-4, `03` 전체 | 코드 셀이 비어 있음. 위 내용은 마크다운 설명대로 채워 실행한 결과 |

---

## 📝 오늘의 정리

1. LangGraph = **State**(공유 딕셔너리, `TypedDict`) + **Node**(바꿀 키만 반환하는 함수) + **Edge**(실행 순서, `START`/`END`) → `compile()` → `invoke()`/`stream()`
2. 고정 경로는 체인으로도 같은 결과. 차이는 **부분 반환을 합치는 책임**: 체인은 `{**state, **update}`를 직접, 그래프는 실행기가
3. 노드는 상태를 직접 수정하지 않음. 단독 호출하면 부분 딕셔너리만 나오고, 입력 원본은 그대로
4. `stream_mode="values"`는 단계별 **전체 상태**, `"updates"`는 **노드별 변경분**. 마지막 values 스냅샷이 최종 결과
5. 기본은 덮어쓰기, `Annotated[list, operator.add]` **리듀서**를 붙이면 누적. 리듀서가 있으면 노드는 **새 값만** 반환
6. `add_conditional_edges(노드, 경로함수)`: 경로 함수는 다음 노드 **이름**을 반환. `if` 순서가 우선순위, `Literal`은 표시용
7. **질문 라우터**: 분류 → (검색 → 근거 답변) / (일반 답변). 필요할 때만 검색해서 임베딩 호출을 줄이고, RAG 결과는 검색 적중과 답변 정확성을 따로 확인

---

## 느낀 점

* 체인과 그래프가 같은 결과를 내는 걸 먼저 보여 주니, 그래프를 왜 쓰는지가 "결과"가 아니라 "구조(누적·분기)"의 문제라는 게 분명해짐
* 노드가 바뀐 키만 반환하고 실행기가 합치는 방식은 React에서 `setState`로 일부만 넘기고 상태 관리를 프레임워크에 맡기던 것과 비슷하다고 느낌. 리듀서라는 이름도 같은 맥락
* 리듀서를 빼고 돌려 봤을 때 메모가 하나만 남는 걸 보고, 키마다 "덮어쓸지 쌓을지"를 정하는 게 상태 설계의 핵심이라는 걸 체감함. `path`처럼 직접 이어 붙이는 키와 섞이면 실수하기 쉬움
* 라우터로 일반 질문은 검색을 건너뛰게 하니, 지난주 RAG처럼 모든 질문에 검색을 붙이는 것보다 비용과 엉뚱한 근거 위험이 둘 다 줄어듦. 다만 키워드 분류는 쉽게 빠져나가는 질문이 있어서, 분류 품질도 검색 품질처럼 따로 평가해야 할 것 같음
