# FastAPI: 요청 본문·응답 필터·HTTPException·PUT vs PATCH · 파일 업로드 서버 · Spring ↔ FastAPI 연동 (TIL)

> 실습 환경: Python 3.12 (conda `pystudy_env`), `fastapi` 0.165, `pydantic` 2.14, `uvicorn` 0.54 · Spring Boot 4.1 (Java 21, `spring-boot-starter-webmvc`·`validation`), `RestClient`
>
> 12/07에 배운 경로·쿼리 파라미터에 이어, 오늘은 **요청 본문(JSON)**을 받고, 응답에서 **민감한 필드를 걸러 내고**, 없는 자원에 **404**를 돌려주고, **PUT(전체 교체)과 PATCH(일부 수정)**를 구분함. 오후에는 FastAPI로 **파일 업로드 서버**를 만들고, **Spring이 그 서버를 HTTP로 호출**하는 구조(브라우저 → Spring → FastAPI)를 만듦
>
> 수업 저장소 `20260901-sesac/12_ai-agent`의 12/08 커밋(`f1e4ac2`, `543c90d`)에서 추가된 `12_fastapi/03~06`. 아래 실행 결과는 FastAPI는 `TestClient`로, 06은 **uvicorn(8002) + Spring jar(8080)를 실제로 띄워 curl로 호출한 값**임

## 0. 오늘의 흐름

| 폴더 | 내용 |
| :--- | :--- |
| `03_request_body` | Pydantic `BaseModel`로 JSON 본문 받기 + 경로 변수 + 쿼리 파라미터를 한 함수에서 |
| `04_response_error` | `response_model`로 비밀번호 숨기기, `HTTPException(404)` |
| `05_rest_crud` | `PUT`(전체 교체) vs `PATCH`(보낸 것만 수정), `model_dump(exclude_unset=True)`, `model_copy(update=...)` |
| `06_spring_integration/fastapi` | `UploadFile`·`Form` 파일 업로드, 형식·크기 검사, UUID 저장 이름, 목록·다운로드·삭제 |
| `06_spring_integration/spring_app` | `RestClient`로 FastAPI 호출, multipart 전달, `@JsonAlias`, 에러를 503/502로 번역, 정적 HTML 화면 |

### 오늘 만든 구조

```text
브라우저(index.html)
   │  fetch("/api/files")            ← 같은 서버(8080)라 주소가 짧음
   ▼
Spring  :8080   FileBridgeController → FastApiFileClient(RestClient)
   │  HTTP 요청 "/api/v1/files"      ← 파이썬 함수를 직접 부르는 게 아니라 HTTP로 부탁함
   ▼
FastAPI :8002   upload_file / list_files / download_file / delete_file
   │
   ▼
uploads/ 폴더   <uuid>.txt (실제 파일)  +  <uuid>.json (파일 정보)
```

---

## 1. 요청 본문 받기 (`03_request_body`)

### 무엇이 새로운가

12/07까지는 값을 **주소(URL)**에 실어 보냈음 (`/items/3?limit=2`). 그런데 상품 이름·설명·가격처럼 값이 많으면 주소에 다 넣기 어려움. 그래서 값 묶음을 **요청 본문(body)**에 JSON으로 담아 보냄.

```text
PUT /items/5?notify=true          ← 주소: 어떤 상품(5)인지, 옵션(notify)
Content-Type: application/json

{"name": "키보드", "price": 45000}  ← 본문: 상품 내용
```

### 코드

```python
class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=50)
    description: str | None = None          # 안 보내도 됨
    price: float = Field(gt=0)              # 0보다 커야 함
    tax: float | None = Field(default=None, ge=0)

@app.put("/items/{item_id}")
def update_item(item_id: int, item: ItemCreate, notify: bool = False):
    return {"item_id": item_id, "item": item, "notify": notify}
```

### FastAPI가 매개변수 세 개를 어디서 가져올지 정하는 방법

FastAPI는 매개변수를 하나씩 보면서 이렇게 판단함.

1. `item_id: int` → 경로에 `{item_id}`가 있음 → **경로 변수**
2. `item: ItemCreate` → 타입이 Pydantic `BaseModel` → **요청 본문(JSON)**
3. `notify: bool = False` → 경로에 없고, 단순 타입 → **쿼리 파라미터** (기본값이 있으니 선택)

어노테이션을 따로 붙이지 않아도 **타입만 보고** 구분함. Spring에서 `@PathVariable`·`@RequestBody`·`@RequestParam`을 하나하나 붙이던 것과 다른 점

### 실행 결과

| 요청 본문 | 상태 | 결과 |
| :--- | :---: | :--- |
| `{"name":"키보드","price":45000}` + `?notify=true` | 200 | `description`·`tax`는 `null`로 채워짐, `price`는 `45000.0`(float) |
| `{"name":"","price":0,"tax":-1}` | 422 | 에러 **3개를 한 번에** 반환: `string_too_short`, `greater_than`, `greater_than_equal` |
| `{"price":1000}` | 422 | `missing`, `loc: ["body", "name"]` |

* 에러 `loc`의 첫 칸이 `"body"`: 12/07의 `"path"`·`"query"`에 이어 **본문에서 온 값**이 틀렸다는 뜻
* 첫 번째 에러에서 멈추지 않고 **틀린 필드를 전부** 알려 줌 → 클라이언트가 한 번에 고칠 수 있음

---

## 2. 응답에서 비밀번호 숨기기 + 404 (`04_response_error`)

### 문제 상황

저장된 사용자 데이터에는 `password`가 들어 있음. 이걸 그대로 반환하면?

```python
users = {1: {"id": 1, "username": "teacher", "password": "password", "display_name": "판다"}}

@app.get("/unsafe-user")
def unsafe_user():
    return users[1]
```

```text
GET /unsafe-user → 200 {"id":1, "username":"teacher", "password":"password", "display_name":"판다"}   ← 비밀번호 노출!
```

### 해결: 공개할 필드만 적은 응답 모델

```python
class UserResponse(BaseModel):     # password가 없음
    id: int
    username: str
    display_name: str

@app.get("/safe-user", response_model=UserResponse)
def safe_user():
    return users[1]                # 똑같이 password가 든 딕셔너리를 반환해도
```

```text
GET /safe-user → 200 {"id":1, "username":"teacher", "display_name":"판다"}   ← password 사라짐
```

순서대로 보면:
1. 함수는 `password`까지 든 딕셔너리를 반환함
2. FastAPI가 `response_model=UserResponse`를 보고, 그 딕셔너리를 `UserResponse` 모양에 **맞춰 넣음**
3. `UserResponse`에 없는 `password` 칸은 **버려짐**
4. 남은 것만 JSON으로 보냄

👉 함수가 실수로 많이 반환해도 **응답 모델이 마지막 관문**이 됨. Spring에서 Entity를 그대로 반환하지 않고 응답 DTO로 바꿔서 반환하던 것과 같은 이유

### 없는 자원은 404

```python
def find_user(user_id: int):
    user = users.get(user_id)        # 없으면 KeyError 대신 None
    if user is None:
        raise HTTPException(status_code=404, detail="사용자를 찾을 수 없습니다.")
    return user
```

| 요청 | 상태 | 결과 |
| :--- | :---: | :--- |
| `/users/1` | 200 | password 없는 사용자 |
| `/users/99` | **404** | `{"detail": "사용자를 찾을 수 없습니다."}` |
| `/users/abc` | 422 | `int_parsing` (함수가 실행되기도 전) |

* `raise HTTPException(...)`을 하면 함수가 **그 자리에서 멈추고**, FastAPI가 `{"detail": ...}` JSON + 지정한 상태 코드로 응답함
* 일부러 `find_user`라는 **별도 함수에서** raise함 → 조회·수정·삭제 어디서 불러도 "없으면 404"가 똑같이 적용됨. 12/07에 남겨 둔 "없는 ID도 200" 문제가 여기서 해결됨
* `/users/abc`(422)와 `/users/99`(404)의 차이: 422는 **형식이 틀림**(숫자가 아님), 404는 **형식은 맞는데 없음**

---

## 3. PUT vs PATCH (`05_rest_crud`)

### 차이를 한 문장으로

* **PUT** = "이 할 일을 **통째로 이걸로 바꿔**" → 모든 필드를 보내야 함
* **PATCH** = "이 할 일에서 **이 칸만 고쳐**" → 바꿀 필드만 보냄

그래서 요청 모델이 두 개 필요함.

```python
class TaskReplace(BaseModel):     # PUT용: priority·completed가 필수
    title: str = Field(min_length=1, max_length=100)
    description: str | None = Field(default=None, max_length=300)
    priority: Literal["low", "normal", "high"]
    completed: bool

class TaskUpdate(BaseModel):      # PATCH용: 전부 선택 (기본값 None)
    title: str | None = Field(default=None, min_length=1, max_length=100)
    description: str | None = Field(default=None, max_length=300)
    priority: Literal["low", "normal", "high"] | None = None
    completed: bool | None = None
```

### PUT: ID는 그대로, 나머지는 요청 전체로 교체

```python
@app.put("/tasks/{task_id}", response_model=TaskResponse)
def replace_task(task_id: int, request: TaskReplace):
    find_task(task_id)                                         # 없으면 404
    replaced = TaskResponse(id=task_id, **request.model_dump())
    tasks[task_id] = replaced
    return replaced
```

* `request.model_dump()` → `{"title": ..., "description": ..., "priority": ..., "completed": ...}` 딕셔너리
* `**`로 펼쳐서 `TaskResponse(id=task_id, title=..., description=..., ...)`처럼 넘김. **ID는 주소에서**, 나머지는 **본문에서** 가져옴

| 요청 | 상태 | 결과 |
| :--- | :---: | :--- |
| `PUT /tasks/1` `{"title":"새 제목","priority":"low","completed":true}` | 200 | `description`이 원래 `"/docs에서 endpoint 확인"`이었는데 **`null`이 됨** |
| `PUT /tasks/1` `{"title":"제목만"}` | 422 | `priority`·`completed` `missing` |

* ⚠️ PUT에서 `description`을 **안 보냈더니 지워짐**. 버그가 아니라 PUT의 뜻(통째로 교체) 그대로임. "안 보낸 칸은 그대로 두기"를 원하면 PATCH를 써야 함

### PATCH: "안 보낸 것"과 "null을 보낸 것"을 구분하기

PATCH의 어려운 점: `TaskUpdate`의 모든 필드 기본값이 `None`이라, `request.description`이 `None`일 때 두 가지 경우가 섞임.

* (가) 클라이언트가 description을 **아예 안 보냄** → 그대로 둬야 함
* (나) 클라이언트가 `"description": null`을 **직접 보냄** → 지우라는 뜻

이걸 구분하는 게 `exclude_unset=True`

```python
@app.patch("/tasks/{task_id}", response_model=TaskResponse)
def update_task(task_id: int, request: TaskUpdate):
    task = find_task(task_id)
    changed_fields = request.model_dump(exclude_unset=True)   # ① 실제로 보낸 필드만
    for field in ("title", "priority", "completed"):          # ② null이 허용 안 되는 칸 검사
        if field in changed_fields and changed_fields[field] is None:
            raise HTTPException(status_code=422, detail=f"{field}에는 null을 보낼 수 없습니다.")
    updated = task.model_copy(update=changed_fields)          # ③ 기존 값 + 바뀐 칸만 덮어쓴 새 객체
    tasks[task_id] = updated
    return updated
```

예를 들어 본문이 `{"completed": false}`이면:
1. `model_dump()`였다면 → `{"title": None, "description": None, "priority": None, "completed": False}` (안 보낸 것도 None으로 나옴)
2. `model_dump(exclude_unset=True)` → `{"completed": False}` (**보낸 것만**)
3. `task.model_copy(update={"completed": False})` → 기존 task를 복사하면서 `completed`만 바꿈. 원래 task 객체는 건드리지 않음

| 요청 (`PATCH /tasks/2`) | 상태 | 결과 |
| :--- | :---: | :--- |
| `{"completed": false}` | 200 | `completed`만 바뀌고 title·priority 그대로 |
| `{"description": null}` | 200 | description은 null 허용 → 지워짐 |
| `{"title": null}` | **422** | `title에는 null을 보낼 수 없습니다.` (②번 검사) |
| `{"priority": "urgent"}` | 422 | `literal_error` (low·normal·high만 가능) |
| `GET /tasks/99` | 404 | `해당 task를 찾을 수 없습니다` |

* ②번 검사가 왜 필요한가: `TaskUpdate`에서 `title: str | None`이라 Pydantic은 null을 **통과시킴**(선택 필드로 만들려고 None을 허용했으니까). 그런데 저장되는 `TaskResponse.title`은 `str`이라 null이면 안 됨. 그래서 직접 막음
* `model_copy(update=...)`는 **값 검증을 다시 하지 않음**. 그래서 ②번처럼 넣기 전에 직접 검사해 두는 게 중요함

---

## 4. 파일 업로드 서버 (`06_spring_integration/fastapi/main.py`)

### 파일은 JSON으로 못 보냄 → multipart/form-data

JSON은 글자만 담을 수 있음. 파일(바이트 덩어리)과 설명(글자)을 함께 보내려면 **multipart/form-data**를 씀. 택배 상자 하나에 칸을 나눠서 `file` 칸에는 파일, `description` 칸에는 글을 넣는 방식

```python
@app.post("/api/v1/files", response_model=FileInfo, status_code=201)
async def upload_file(
    file: Annotated[UploadFile, File()],                                  # 파일 칸
    description: Annotated[str, Form(min_length=1, max_length=100)],     # 글 칸
) -> FileInfo:
```

* `File()`·`Form()`: "이 값은 JSON 본문이 아니라 **폼의 칸**에서 꺼내라"는 표시
* `UploadFile`: 받은 파일 객체. `.filename`(원래 이름), `.content_type`(형식), `await .read()`(내용)
* `status_code=201`: 성공하면 200이 아니라 **201 Created** (새로 만들었다는 뜻)
* `async def` + `await file.read(...)`: 파일 읽기는 시간이 걸릴 수 있어서, 기다리는 동안 서버가 다른 요청을 처리할 수 있게 함
* ⚠️ 폼 데이터를 쓰려면 **`python-multipart` 패키지가 필요**함. `pystudy_env`에는 없어서 그대로 실행하면 `main.py`를 불러오는 순간 `RuntimeError: ... pip install python-multipart`로 서버가 안 뜸

### 업로드 함수가 하는 일, 순서대로

```python
ALLOWED_TYPES = {"text/plain": ".txt", "application/pdf": ".pdf"}
MAX_FILE_SIZE = 1024 * 1024   # 1MB
```

1. **형식 확인**: `content_type`이 `text/plain` 또는 `application/pdf`인지 보고, 거기에 맞는 확장자를 꺼냄
2. **이름 정리**: `Path(file.filename).name` → `../../evil.txt`처럼 폴더를 거슬러 올라가는 이름이 와도 **마지막 파일 이름(`evil.txt`)만** 남김
3. **형식 ↔ 확장자 일치 확인**: `text/plain`인데 `a.pdf`면 거절 (415). 둘 중 하나만 믿으면 속이기 쉬움
4. **크기 확인**: `await file.read(MAX_FILE_SIZE + 1)` → 1MB보다 **딱 1바이트 더** 읽어 봄. 그만큼 읽혔으면 1MB 초과라 거절 (413). 10GB 파일이 와도 1MB+1바이트까지만 읽고 멈추므로 메모리가 터지지 않음
5. **저장 이름 만들기**: `uuid4()`로 겹치지 않는 ID(`c8ccf316-...`)를 만들고 `<ID>.txt`로 저장. 사용자가 준 이름은 **저장에 쓰지 않음** → 같은 이름 파일 덮어쓰기·이상한 이름 문제 방지
6. **정보 저장**: 원래 이름·형식·크기·설명을 `<ID>.json`에 따로 저장 (DB 대신 JSON 파일)
7. `FileInfo` 반환 → 201

### 나머지 기능

| 기능 | 핵심 코드 | 설명 |
| :--- | :--- | :--- |
| 목록 | `FileInfo.model_validate_json(path.read_text())` | `uploads/`의 `.json`만 골라 읽고, JSON 글자 → `FileInfo` 객체로 변환(검증 포함) |
| 다운로드 | `FileResponse(path, media_type=..., filename=info.original_name)` | 저장 이름(`<uuid>.txt`)으로 찾되, 받는 사람에게는 **원래 이름**으로 내려줌 (`Content-Disposition: attachment; filename*=utf-8''%EB%A9%94%EB%AA%A8.txt` → `메모.txt`) |
| 삭제 | `os.remove(파일)`, `os.remove(json)` → `Response(status_code=204)` | **204 No Content**: 성공했지만 돌려줄 본문이 없음 |
| ID 검사 | `str(UUID(file_id))` | UUID 형식이 아니면 바로 404. 주소에 이상한 값이 와도 `uploads/` 밖의 파일 경로를 만들 수 없음 |

### 실행 결과 (`TestClient`)

| 요청 | 상태 | 결과 |
| :--- | :---: | :--- |
| `메모.txt` (text/plain) + 설명 | 201 | `stored_name: "c8ccf316-....txt"`, `size: 14` (한글은 글자당 3바이트) |
| `a.pdf`인데 형식은 text/plain | 415 | `확장자와 형식이 일치하는 txt/pdf만 허용합니다.` |
| `a.png` (image/png) | 415 | 같은 메시지 |
| 1MB + 1바이트 txt | 413 | `파일은 1MB 이하여야 합니다.` |
| 설명 없이 | 422 | `missing`, `loc: ["body", "description"]` |
| 이름이 `../../evil.txt` | 201 | `original_name: "evil.txt"` (경로 부분 제거됨) |
| `/files/hello/download` | 404 | UUID 아님 → `파일을 찾을 수 없습니다.` |
| 삭제 → 다시 다운로드 | 204 → 404 | 파일·JSON 모두 지워짐 |

---

## 5. Spring이 FastAPI를 부르기 (`spring_app`)

### 왜 서버를 둘로 나누나

* Spring: 지금까지 만든 **본 서비스** (로그인·DB·화면). 브라우저는 Spring만 앎
* FastAPI: 파이썬이 잘하는 일 담당 (파일 처리, 그리고 앞으로 붙일 **LLM·RAG**)
* 둘은 다른 언어라 함수를 직접 부를 수 없음 → **HTTP 요청으로 부탁**함. 브라우저가 서버에 요청하듯, 이번엔 **Spring이 클라이언트**가 됨

### 1) 주소는 설정 파일에서

```yaml
# application.yaml
fastapi:
  url: "http://localhost:8002"
spring:
  servlet:
    multipart:
      max-file-size: 1MB
```

```java
public FastApiFileClient(@Value("${fastapi.url}") String baseUrl) {
    this.restClient = RestClient.builder()
            .baseUrl(baseUrl)                                   // 이후 uri("/health")만 쓰면 됨
            .requestFactory(new SimpleClientHttpRequestFactory())
            .build();
}
```

* `@Value("${fastapi.url}")`: yaml의 값을 생성자에 넣어 줌. 서버 주소가 바뀌어도 코드는 그대로
* `RestClient`: Spring이 다른 서버에 HTTP 요청을 보내는 도구. `get()/post()/delete()` → `uri()` → `retrieve()` → `body(타입)` 순서로 체인을 이어 씀

### 2) 조회: JSON → Java record

```java
public FileInfo[] listFiles() {
    return restClient.get().uri("/api/v1/files").retrieve().body(FileInfo[].class);
}

public record FileInfo(
        String id,
        @JsonAlias("original_name") String originalName,   // 파이썬 snake_case → 자바 camelCase
        @JsonAlias("content_type") String contentType,
        long size, String description,
        @JsonAlias("stored_name") String storedName) {}
```

* 파이썬은 `original_name`, 자바는 `originalName`으로 이름 짓는 습관이 다름
* `@JsonAlias("original_name")`: "JSON을 **읽을 때** 이 이름도 `originalName`으로 받아라"
* 읽기에만 적용되므로, Spring이 브라우저로 **내보낼 때는** `originalName`으로 나감 → 그래서 `index.html`이 `file.originalName`을 씀

```text
FastAPI 직접:  {"original_name":"sample.txt","content_type":"text/plain",...}
Spring 경유:   {"originalName":"sample.txt","contentType":"text/plain",...}
```

### 3) 업로드: 받은 파일을 다시 multipart로 포장해서 전달

```java
ByteArrayResource resource = new ByteArrayResource(file.getBytes()) {
    @Override
    public String getFilename() { return file.getOriginalFilename(); }   // 이름을 꼭 붙여야 함
};

MultiValueMap<String, Object> body = new LinkedMultiValueMap<>();
body.add("file", new HttpEntity<>(resource, fileHeaders));   // FastAPI 매개변수 이름 "file"과 같게
body.add("description", description);                        // "description"과 같게

return restClient.post().uri("/api/v1/files")
        .contentType(MediaType.MULTIPART_FORM_DATA)
        .body(body).retrieve().body(FileInfo.class);
```

순서대로:
1. 브라우저가 Spring에 파일을 보냄 → Spring은 `MultipartFile`로 받음
2. `file.getBytes()`로 내용을 꺼내 `ByteArrayResource`에 담음
3. **`getFilename()`을 오버라이드**: 바이트 배열에는 이름이 없음. 이름이 없으면 받는 쪽이 이걸 "파일 칸"으로 인식하지 못함. 그래서 원래 이름을 붙여 줌
4. `fileHeaders`에 원래 형식(`text/plain`)을 담음 → FastAPI가 형식 검사(415)를 할 수 있게
5. `MultiValueMap`의 키를 FastAPI 함수 매개변수 이름(`file`, `description`)과 **정확히 맞춤**. 다르면 FastAPI가 422(`missing`)를 반환

### 4) 다운로드·삭제

* 다운로드: `.toEntity(byte[].class)`로 **본문 + 헤더**를 함께 받고, FastAPI가 준 `Content-Disposition`(원래 파일 이름)을 브라우저 응답에 옮겨 붙임
* 삭제: FastAPI가 204(본문 없음)를 주므로 `.toBodilessEntity()`로 상태만 받음

### 5) 에러 번역

FastAPI에서 문제가 생기면 Spring이 그걸 브라우저가 이해할 응답으로 바꿔 줌. 두 종류가 있음

| 상황 | Spring이 받는 예외 | Spring 응답 |
| :--- | :--- | :--- |
| FastAPI가 **응답은 했는데** 거절 (404, 415 등) | `RestClientResponseException` | FastAPI 상태 코드 그대로 + `code: FASTAPI_REJECTED` + FastAPI 메시지 |
| FastAPI에 **연결 자체가 안 됨** (꺼짐) | `RestClientException` | **503** `FASTAPI_UNAVAILABLE` |

* `@ExceptionHandler`를 컨트롤러 안에 두면 그 컨트롤러의 모든 메서드에 적용됨 → `listFiles`·`delete`·`download`는 try-catch 없이도 처리됨
* `RestClientResponseException`이 `RestClientException`의 **자식** 클래스라, 둘 다 있으면 더 구체적인 쪽(거절)이 먼저 잡힘

### 실제 실행 결과 (uvicorn 8002 + Spring 8080, curl)

| 요청 (Spring으로) | 상태 | FastAPI 로그 | 결과 |
| :--- | :---: | :--- | :--- |
| `POST /api/files` sample.txt | 201 | `POST /api/v1/files 201` | camelCase 응답 |
| `GET /api/files` | 200 | `GET /api/v1/files 200` | 목록 |
| png 업로드 | 415 | `POST ... 415` | `FASTAPI_REJECTED` + FastAPI 메시지 |
| **1.5MB** 업로드 | **413** | **기록 없음** | Spring의 `max-file-size: 1MB`가 먼저 막음 (`MaxUploadSizeExceededException`) → FastAPI까지 가지도 않음 |
| 다운로드 | 200 | `GET .../download 200` | `Content-Disposition: attachment; filename="sample.txt"` |
| `/api/files/hello/download` | **400** | 기록 없음 | `@PathVariable UUID id` 변환 실패 → Spring이 먼저 거절 |
| 삭제 → 다운로드 | 204 → 404 | `DELETE 204` → `GET 404` | `FASTAPI_REJECTED` |
| **FastAPI 끈 뒤** health·목록 | **503** | — | `FASTAPI_UNAVAILABLE` |
| **FastAPI 끈 뒤** 업로드 | **502** | — | `UPLOAD_FAILED` (아래 ⚠️ 참고) |

* 크기 제한·UUID 형식은 **Spring에서 먼저** 걸러짐 → FastAPI는 쓸데없는 요청을 받지 않음. FastAPI에도 같은 검사가 있어서 **FastAPI를 직접 부르는 경우**도 막힘 (이중 방어)

### 6) 화면과 CORS

* `src/main/resources/static/index.html`은 Spring이 같은 8080에서 제공 → `fetch("/api/files")`처럼 짧은 주소로 호출 (같은 출처라 CORS 문제 없음)
* `@CrossOrigin(origins = {"http://localhost:3000", "http://localhost:5173"})`: Next.js(3000)·Vite(5173) 개발 서버처럼 **다른 포트**의 화면이 부를 때를 위한 허용
* 업로드 폼은 `new FormData(form)`으로 보내서 브라우저가 multipart를 알아서 만들어 줌

---

## 6. 코드에서 발견한 것

| 위치 | 내용 |
| :--- | :--- |
| `pystudy_env` | `python-multipart`가 없어 06 FastAPI가 **시작 단계에서 실패**함. `pip install python-multipart` 필요 (이 TIL은 임시 폴더에 따로 설치해서 실행) |
| `FileBridgeController.upload` | try-catch로 직접 처리해서 FastAPI가 꺼졌을 때 **502 `UPLOAD_FAILED`**, 다른 메서드는 `@ExceptionHandler`로 **503 `FASTAPI_UNAVAILABLE`** → 같은 상황인데 상태 코드가 다름. try-catch를 빼면 핸들러로 통일됨 |
| `FileBridgeController` | Spring의 1MB 초과(413)는 본문이 비어 있음. 다른 에러처럼 `{code, message}` 모양으로 맞추려면 `MaxUploadSizeExceededException` 핸들러 필요 |
| `ai/FastApiAiClient` · `AiController` | 아직 뼈대: 요청을 보내는 메서드와 `@PostMapping` 엔드포인트가 없고 예외 핸들러만 있음. `Valid`·`Pattern`·`PathVariable`·`RequestBody`·`PostMapping`은 import만 됨. `ai-api-test.http`가 부르는 8003 AI FastAPI 서버도 저장소에 없음 |
| 06 `list_files` | 다른 엔드포인트와 달리 `tags=["files"]`가 없어서 `/docs`에서 다른 그룹(default)에 표시됨 |
| 수업 저장소 | `__pycache__/`, `build/`, `.gradle/`, 실습 중 올린 `uploads/<uuid>.*` 파일이 커밋됨 (`.gitignore` 없음) |

---

## 7. 정리

1. 매개변수 타입이 `BaseModel`이면 **요청 본문(JSON)**. 경로 변수·본문·쿼리를 한 함수에서 타입만으로 구분. 본문 에러는 `loc: ["body", ...]`, 틀린 필드를 **전부** 알려 줌
2. `response_model`은 **마지막 관문**: 함수가 password까지 반환해도 응답 모델에 없는 필드는 버려짐
3. `raise HTTPException(404, detail=...)`으로 "없음"을 알림. `find_xxx()` 함수로 모아 두면 조회·수정·삭제에 똑같이 적용. 422(형식 틀림)와 404(형식은 맞는데 없음)는 다름
4. **PUT**은 통째로 교체(안 보낸 선택 필드는 null이 됨), **PATCH**는 보낸 칸만 수정
5. PATCH의 핵심: `model_dump(exclude_unset=True)`로 "안 보냄"과 "null 보냄"을 구분 → null 금지 필드는 직접 검사 → `model_copy(update=...)`로 바뀐 칸만 덮어쓴 새 객체 (검증 안 하므로 미리 검사)
6. 파일 업로드: `UploadFile` + `File()`/`Form()` (python-multipart 필요). 형식·확장자 **둘 다** 검사, `read(MAX+1)`로 크기 검사, `Path().name`으로 경로 제거, **UUID 이름으로 저장** + 정보는 JSON 따로
7. 상태 코드: 201(생성), 204(성공·본문 없음), 404, 413(너무 큼), 415(형식 불가), 422(검증 실패)
8. Spring ↔ FastAPI: `RestClient`로 HTTP 호출, 주소는 `@Value`로 설정에서. multipart 전달 시 `getFilename()` 오버라이드 + 칸 이름을 FastAPI 매개변수와 일치. snake_case → camelCase는 `@JsonAlias`
9. 에러 번역: 거절(`RestClientResponseException`) → 상태 그대로 + `FASTAPI_REJECTED`, 연결 실패(`RestClientException`) → 503. 크기·UUID 형식은 Spring에서 먼저 막혀 FastAPI까지 안 감

## 8. 느낀 점

* PUT으로 제목만 바꾸려다 description이 null로 지워지는 걸 직접 보니, PUT/PATCH 구분이 말장난이 아니라 **데이터가 날아가느냐**의 문제라는 게 와닿음
* `exclude_unset`은 "None인 값"과 "안 보낸 값"이 다르다는 걸 처음으로 의식하게 해 줌. 자바에서 DTO 필드가 null일 때 "안 보낸 건지 지우라는 건지" 모호했던 문제와 같은 고민
* 파일 업로드 하나에 형식·확장자·크기·경로·이름 충돌까지 검사할 게 이렇게 많은 줄 몰랐음. 특히 `read(MAX+1)`로 "1바이트만 더 읽어 보는" 방법이 간단하면서 똑똑하다고 느낌
* FastAPI를 끄고 Spring을 호출했을 때 503이 깔끔하게 나오는 걸 보고, 서버를 나누면 **"상대 서버가 죽었을 때"까지 설계해야** 한다는 걸 알게 됨. 그런데 업로드만 502가 나와서, 같은 상황은 한 곳(핸들러)에서 처리해야 일관성이 지켜진다는 것도 배움
* 오늘 비어 있던 `ai/` 패키지는 이 구조에 LLM 서버를 붙이는 자리로 보임. 지금까지 만든 RAG·LangGraph가 Spring 서비스 뒤에 들어가는 그림이 그려지기 시작함

## 9. 아직 남은 것

* `AiController`·`FastApiAiClient`에 질문 전달 메서드 작성, 8003 AI FastAPI 서버(RAG 답변·대화 ID별 기록) 연결 → `ai-api-test.http`로 확인
* `ai.html`·`ai-chat.html` 화면 동작 확인
