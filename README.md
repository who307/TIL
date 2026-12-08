# 📚 Today I Learned (TIL)

> **AI Agent 실무 프로젝트 기반 풀스택 개발자 양성과정** 학습 및 프로젝트 기록 저장소입니다.  
> 매일 학습한 기술의 핵심 개념, 코드, 그리고 프로젝트 구현 과정을 체계적으로 기록합니다.

---

## 🧭 Curriculum & Navigation

- [00. Program Overview](#-00-program-overview)
- [01. Git & GitHub](#-01-git--github)
- [02. Web Basics & JavaScript](#-02-web-basics--javascript)
- [03. React & Next.js](#-03-react--nextjs)
- [04. UI Projects](#-04-ui-projects)
- [05. Java](#-05-java)
- [06. Database](#-06-database)
- [07. JDBC](#-07-jdbc)
- [08. Spring](#-08-spring)
- [09. JPA](#-09-jpa)
- [10. Security](#-10-security)
- [11. Fullstack Project](#-11-fullstack-project)
- [12. AI Agent](#-12-ai-agent)

---

## 🖼️ 00. Program Overview

* 과정 안내 및 로드맵: [00_overview](./00_overview/)

---

## 🌿 01. Git & GitHub

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.09.02` | [260902-git.md](./01_git/260902-git.md) | Git 기본 명령어, Git과 GitHub 차이, Fork, Clone, Pull Request 워크플로우 |

---

## 🟨 02. Web Basics & JavaScript

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.09.03` | [260903-html-css.md](./02_javascript/260903-html-css.md) | HTML 시맨틱 태그 구조화, CSS 선택자 및 폰트 스타일링 기초 |
| `26.09.04` | [260904-variables.md](./02_javascript/260904-variables.md) | `var`/`let`/`const`, 원시 데이터 타입, 템플릿 리터럴, 암묵적 타입 변환 |
| `26.09.07` | [260907-objects.md](./02_javascript/260907-objects.md) | 객체 프로퍼티 조작(추가/삭제/순회), 조건 분기(`if`/`switch`), 제어문 반복문 |
| `26.09.08` | [260908-functions.md](./02_javascript/260908-functions.md) | 함수 호이스팅, 얼리 리턴 패턴, 일급 객체 특성, 콜백 함수(Callback) |
| `26.09.09` | [260909-prototype.md](./02_javascript/260909-prototype.md) | 옵셔널 체이닝(`?.`), 널 병합(`??`), 생성자 함수, 프로토타입 상속 체인 |
| `26.09.10` | [260910-array.md](./02_javascript/260910-array.md) | 화살표 함수, 배열 복사(얕은/깊은 복사), 조작 메서드, `map` / `forEach` 고차함수 |
| `26.09.11` | [260911-this.md](./02_javascript/260911-this.md) | `Date` 객체 시간 연산, 일반 함수 vs 화살표 함수의 `this` 바인딩 동작 차이 |
| `26.09.14` | [260914-dom.md](./02_javascript/260914-dom.md) | DOM 탐색 및 동적 노드 조작, `dataset`, 실시간 상품 필터링 검색 구현 |
| `26.09.15` | [260915-events.md](./02_javascript/260915-events.md) | `addEventListener`, 이벤트 위임(Delegation), 버블링 제어, 폼 유효성 검사 |

---

## ⚛️ 03. React & Next.js

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.09.16` | [260916-jsx.md](./03_react/260916-jsx.md) | Virtual DOM 동작 기초, JSX 핵심 문법 규칙, 컴포넌트 간 Props 전달 |
| `26.09.17` | [260917-usestate.md](./03_react/260917-usestate.md) | `useState` 동작 원리, 상태 일괄 처리(Batching), 객체 State 및 다중 입력 폼 관리 |
| `26.09.18` | [260918-useeffect.md](./03_react/260918-useeffect.md) | `map` 리스트 렌더링과 불변성 유지, `useEffect` 라이프사이클 및 클린업 함수 |
| `26.09.21` | [260921-hooks.md](./03_react/260921-hooks.md) | `useMemo`, `useCallback`, `useRef`, 커스텀 훅(Custom Hook), `Promise` 기초 |
| `26.09.22` | [260922-async.md](./03_react/260922-async.md) | `async`/`await`, Native `fetch` vs `axios`, `useEffect` 비동기 상태 관리 |
| `26.09.24` | [260924-next-layout.md](./03_react/260924-next-layout.md) | Next.js App Router 아키텍처, `RootLayout` 및 중첩 레이아웃(`Nested Layout`) |
| `26.09.28` | [260928-next-metadata.md](./03_react/260928-next-metadata.md) | 전역 `Providers` 주입, Hydration Mismatch 방지, Zustand 전역 상태·`persist`, `fetch` API 모듈화, TanStack Query 서버 상태 관리 |

---

## 🚀 04. UI Projects

| 프로젝트명 | 문서 링크 | 기간 | 설명 |
| :--- | :--- | :--- | :--- |
| **컬처맵 (Culture Map)** | [culture-map.md](./04_ui-projects/culture-map.md) | 26.09.29 ~ 26.10.01<br>(~26.10.30 개선) | 영화, 공연, 축제, 전시 등 다양한 문화 행사 정보를 날짜/지역별로 통합 탐색하고 지도에서 위치를 확인하는 서비스. 영화관 지도 레이어·주간 편성표 디자인·Vercel 배포 ([배포 사이트](https://culture-map-pi.vercel.app)) |

---

## ☕ 05. Java

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.10.06` | [261006-java-basic.md](./05_java/261006-java-basic.md) | 리터럴·변수·상수, 오버플로우, 형변환, 연산자, 메소드 호출 구조, 패키지와 임포트 |
| `26.10.07` | [261007-scanner-looping-array.md](./05_java/261007-scanner-looping-array.md) | `Scanner` 콘솔 입력, 조건문·반복문·분기문, 1차원/다차원 배열, 배열 복사 |
| `26.10.08` | [261008-sort-oop-basic.md](./05_java/261008-sort-oop-basic.md) | 배열 정렬 알고리즘, 사용자 정의 타입, 캡슐화, DTO 패턴, 생성자와 `this` |
| `26.10.12` | [261012-overloading-singleton.md](./05_java/261012-overloading-singleton.md) | 변수의 종류, 메소드 오버로딩, `static`/`final` 키워드, 싱글톤 패턴 |
| `26.10.13` | [261013-inherit-overriding.md](./05_java/261013-inherit-overriding.md) | 상속과 `super`, 메소드 오버라이딩, 다형성, 추상 클래스 |
| `26.10.14` | [261014-abstract-interface-api.md](./05_java/261014-abstract-interface-api.md) | 추상 클래스·인터페이스, `Object`(`toString`/`equals`/`hashCode`), `String`, `StringBuilder`, Wrapper, `java.time` |
| `26.10.15` | [261015-collection-list-set.md](./05_java/261015-collection-list-set.md) | 컬렉션 프레임워크, `ArrayList`/`LinkedList`, `Comparable`/`Comparator`, `ArrayDeque`, 와일드카드, `Set` |
| `26.10.16` | [261016-exception-io-enum.md](./05_java/261016-exception-io-enum.md) | 예외처리와 사용자 정의 예외, `File`, 바이트/문자/보조 스트림, `Properties`, `enum` |
| `26.10.19` | [261019-lambda-stream.md](./05_java/261019-lambda-stream.md) | 람다식, 함수형 인터페이스(`Consumer`/`Supplier`/`Function`/`Predicate`), 메소드 참조, Stream API, `Optional`, `groupingBy` |

---

## 🗄️ 06. Database

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.10.20` | [261020-sql-select-basic.md](./06_database/261020-sql-select-basic.md) | `SELECT`, `ORDER BY`(`FIELD`·NULL 정렬), `WHERE` 연산자, `DISTINCT`, `LIMIT`, JOIN(INNER/LEFT/SELF), `GROUP BY`·`HAVING`·`ROLLUP`, 서브쿼리, 집합 연산자 |
| `26.10.21` | [261021-dml-ddl-constraints.md](./06_database/261021-dml-ddl-constraints.md) | DML(`INSERT`/`UPDATE`/`DELETE`/`REPLACE`), DDL(`CREATE`/`ALTER`/`DROP`/`TRUNCATE`), `AUTO_INCREMENT`, 제약조건(PK/FK/`UNIQUE`/`CHECK`/`DEFAULT`), `CAST`/`CONVERT` 형변환 |

---

## 🔌 07. JDBC

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.10.22` | [261022-jdbc-connection-statement.md](./07_jdbc/261022-jdbc-connection-statement.md) | JDBC 구조, `DriverManager`로 `Connection` 생성, properties 접속 정보 분리, `JDBCTemplate`, `Statement`·`ResultSet`으로 `SELECT` 조회 |
| `26.10.23` | [261023-preparedstatement-crud-dao.md](./07_jdbc/261023-preparedstatement-crud-dao.md) | `close` 오버로딩, `PreparedStatement` 위치 홀더, XML 쿼리 분리(`loadFromXML`), SQL Injection 비교, `executeUpdate()` CRUD, DAO 패턴 |

---

## 🌱 08. Spring

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.10.26` | [261026-spring-ioc-di-bean-scope.md](./08_spring/261026-spring-ioc-di-bean-scope.md) | IoC Container, XML·Java Config·Component Scan으로 Bean 등록, DI(setter·생성자 주입), `@Autowired`, `@Primary`·`@Qualifier`·List 주입, Bean Scope(singleton/prototype) |
| `26.10.27` | [261027-bean-lifecycle-properties-request-mapping.md](./08_spring/261027-bean-lifecycle-properties-request-mapping.md) | Bean `initMethod`·`destroyMethod`, `@PropertySource`·`@Value` 외부 설정값 주입, Spring Boot 시작, `@RestController`·`@RequestMapping`·HTTP 메소드별 매핑, `@PathVariable`, `ResponseEntity`, `@RequestParam` |
| `26.10.28` | [261028-handler-method-jackson-exception-handler.md](./08_spring/261028-handler-method-jackson-exception-handler.md) | `@RequestParam` Map·`@RequestBody`·`@RequestHeader`·`@CookieValue`, Jackson 직렬화/역직렬화, `@JsonProperty`·`@JsonFormat`, `ObjectMapper`, `@RestControllerAdvice`·`@ExceptionHandler` 전역 예외 처리, `ErrorResponse`, `@Valid` Bean Validation |
| `26.10.29` | [261029-file-upload-interceptor-cors.md](./08_spring/261029-file-upload-interceptor-cors.md) | `multipart/form-data`·`MultipartFile` 단일/다중 파일 업로드, UUID 저장명·경로 검증, `HandlerInterceptor`(`preHandle`·`afterCompletion`)·`addInterceptors`, CORS `addCorsMappings`, Next.js에서 Spring API 호출 |
| `26.10.30` | [261030-rest-api-response-validation-swagger.md](./08_spring/261030-rest-api-response-validation-swagger.md) | REST URI 설계, 요청/응답 DTO 분리, `ResponseEntity` `ok`·`created`(`Location`)·`noContent`, `@NotNull`·`@Size`·`@Past` 검증과 `FieldError.getCode()` 에러 코드 매핑, springdoc Swagger(`@Tag`·`@Operation`·`@ApiResponse`·`@Schema`), `orElseThrow`로 404 처리 |

---

## 🧩 09. JPA

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.11.02` | [261102-jpa-intro-persistence-context.md](./09_jpa/261102-jpa-intro-persistence-context.md) | JDBC 직접 SQL의 문제점(반복 코드·SQL 의존·패러다임 불일치·동일성), `persistence.xml`, `@Entity`·`@Id`·`@GeneratedValue`, `EntityManagerFactory`·`EntityManager`, `find`·`persist`·변경 감지·`remove`, `flush`·`clear`, 엔티티 생명주기(비영속·영속·준영속·삭제), `detach`·`merge` |
| `26.11.03` | [261103-jpa-entity-mapping-association.md](./09_jpa/261103-jpa-entity-mapping-association.md) | Spring Boot JPA 전환(`application.yml`·`@PersistenceContext`·`@Transactional`·`@Commit`), `@Column` 속성, `@Enumerated(STRING)`, `ddl-auto`, `@Embeddable`·`@Embedded` 값 객체, `@ManyToOne`·`@JoinColumn`, `LAZY`·`EAGER`, `@OneToMany` 단방향, 양방향·`mappedBy`·연관관계의 주인, 연관관계 편의 메소드 |
| `26.11.04` | [261104-spring-data-jpa-crud-query-paging.md](./09_jpa/261104-spring-data-jpa-crud-query-paging.md) | `JpaRepository` 기본 메소드(`save`·`findById`·`findAll`·`delete`), 변경 감지 수정, `open-in-view: false`, `@NotBlank`+`@Pattern` 검증, 쿼리 메소드 이름 규칙, JPQL `@Query`·`@Param`, `Pageable`·`Page`·`Page.map()`·`PageResponse`, N+1 문제, `JOIN FETCH`·`countQuery` |
| `26.11.05` | [261105-native-query-transaction-cascade.md](./09_jpa/261105-native-query-transaction-cascade.md) | Native Query(`nativeQuery = true`)·텍스트 블록, 인터페이스 프로젝션, `LEFT JOIN`+`COUNT(컬럼)`, 윈도 함수 `RANK()`(vs `DENSE_RANK`·`ROW_NUMBER`), `ddl-auto: validate`·환경 변수 설정, `record` DTO, `@Transactional` 롤백 규칙(런타임/체크 예외·`rollbackFor`·예외 삼키기·내부 호출), 트랜잭션 없는 커밋 검증 테스트, `cascade = PERSIST`·`orphanRemoval` |
| `26.11.06` | [261106-jpa-auditing-specification.md](./09_jpa/261106-jpa-auditing-specification.md) | JPA Auditing(`@EnableJpaAuditing`·`@MappedSuperclass`·`@EntityListeners`·`@CreatedDate`·`@LastModifiedDate`), 수정 시각과 `flush` 시점, `DATETIME(6)` 정밀도, `Specification`·`JpaSpecificationExecutor` 동적 검색(`Root`·`CriteriaBuilder`·`Predicate`), LIKE 이스케이프, `@RequestParam(required = false)` |

---

## 🔐 10. Security

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.11.06` | [261106-spring-security-basic.md](./10_security/261106-spring-security-basic.md) | 인증(401) vs 인가(403), Security 필터 체인, `PasswordEncoder`·BCrypt 해시·솔트, 회원 가입(중복 검사·권한 고정), `UserDetailsService`·`UserDetails`·`User.withUsername`·`roles`, `DaoAuthenticationProvider`, `SecurityFilterChain`(CSRF·`STATELESS`·`requestMatchers`·`hasRole`), HTTP Basic, H2 테스트 프로필 |
| `26.11.10` | [261110-jwt-login-access-token.md](./10_security/261110-jwt-login-access-token.md) | 컨트롤러 `Authentication`·`getName()`, `MockMvc`+`httpBasic` 보안 테스트(401·403·200), 세션 vs JWT, JWT 구조·Claim, `SecretKey`·`JwtEncoder`·`JwtDecoder`·`JwtAuthenticationConverter`, `AuthenticationManager`(`ProviderManager`) 로그인, `JwtService` Access Token 발급, `TokenResponse`, 로그인 실패 401 처리 |
| `26.11.11` | [261111-refresh-token-cookie.md](./10_security/261111-refresh-token-cookie.md) | Access Token vs Refresh Token, `RefreshToken` 엔티티(`@OneToOne`·회원당 1행·`rotate`), `SecureRandom` 원문·SHA-256 해시 저장(BCrypt와 차이), `RefreshTokenService`(issue·`findValidToken` 4단계 검사·Refresh Token Rotation·revoke), `JwtService` 오버로드·`jti`, `AuthTokens`, `HttpOnly`·`Secure`·`SameSite`·`path` 쿠키, `@CookieValue`, 재발급·로그아웃 API·`permitAll`, `InvalidRefreshTokenException` 401, CORS `allowCredentials`·`.cors()`, Refresh Token·CORS 흐름 테스트 |

---

## 🏗️ 11. Fullstack Project

| 날짜 | 파일명 | 핵심 내용 |
| :--- | :--- | :--- |
| `26.11.02 ~` | [README.md](./11_fullstack-project/README.md) | **포켓헙 (PocketHub)**: Git 같은 파일 관리와 Task 관리를 합친 협업 서비스. 개요·팀 구성·기술 스택(Next.js 16·Spring Boot 3.5·MySQL 8)·구조·협업 규칙 |
| `26.11.02 ~ 11.11` | [261102-planning.md](./11_fullstack-project/261102-planning.md) | **기획**: 프로젝트 개요·유사 서비스 분석, 요구사항 정의서(PR·리뷰 담당분), 정책정의서(권한·PR·리뷰·예외), 사용자 시나리오, 화면 설계서, API 명세서, ERD, 상태 값 불일치 정리 |

---

## 🤖 12. AI Agent

| 날짜 | 파일명 | 핵심 학습 내용 |
| :--- | :--- | :--- |
| `26.11.23` | [261123-python-basics-for-llm.md](./12_ai-agent/261123-python-basics-for-llm.md) | Python 변수·f-string, 리스트(`append`·`insert`·`pop`)·딕셔너리(`get`·`KeyError`), 슬라이싱, 들여쓰기 블록·`if`/`elif`·`for in`, 리스트 컴프리헨션, 함수 타입 힌트·기본값·키워드 인자, `json.dumps`/`loads`·`ensure_ascii`, `try`/`except JSONDecodeError`, LLM 프롬프트 생성·응답 검증(`isinstance`·`raise ValueError`), `if __name__ == "__main__"`·`dict.items()`·예외 순서, NumPy 배열 연산·벡터·내적·코사인 유사도, OpenAI 대화 봇(`system`/`user`/`assistant`·이력 `[-10:]`·`finish_reason`·`temperature`·`with`·함수 인자·클로저), `.env`·`load_dotenv` |
| `26.11.24` | [261124-prompt-engineering-function-calling.md](./12_ai-agent/261124-prompt-engineering-function-calling.md) | 프롬프트 엔지니어링(역할·목표·독자·제약·출력 형식 구체화, Zero-shot vs Few-shot, 구분자 태그로 프롬프트 인젝션 방어, `response_format` JSON 모드·`set`/`type() is int`/범위·개수 검증, Chain of Thought), `@contextmanager`·`yield`, `**kwargs` 전달·딕셔너리 언패킹, `argparse`, Function Calling(도구 선택→실행→답변 흐름, `tools` JSON Schema·`strict`, `tool_calls`·`role: tool`·`tool_call_id`, 인수 검증, `tool_choice` `auto`/`required`) |
| `26.11.25` | [261125-langchain-chain-output-parser-document.md](./12_ai-agent/261125-langchain-chain-output-parser-document.md) | LangChain `PromptTemplate`·`ChatPromptTemplate`(`invoke`·`PromptValue`), Runnable 체인 `prompt \| model \| StrOutputParser()`, `ChatOpenAI` 설정, Pydantic `BaseModel`·`Literal`·`Field`·`extra="forbid"`, `PydanticOutputParser`·`get_format_instructions`·`partial`·`OutputParserException`, `JsonOutputParser` 비교, `@model_validator` 필드 간 검증, RAG 개념, `Document`(`page_content`·`metadata`), `Path(__file__)`, `TextLoader.load()`, `pypdf` 페이지별 Document, Pylance·Pydantic이 못 잡는 오타 |
| `26.11.26` | [261126-rag-retrieval-chatbot-memory.md](./12_ai-agent/261126-rag-retrieval-chatbot-memory.md) | `RecursiveCharacterTextSplitter`·`chunk_size`·`chunk_overlap` 비교, `OpenAIEmbeddings`·`InMemoryVectorStore`·`as_retriever(k)` 의미 검색, context 조립·근거 기반 프롬프트(환각·프롬프트 인젝션 방어·출처 표시), 기대 출처로 검색 적중률 측정, `MessagesPlaceholder` 대화 이력, `trim_messages` 최근 메시지 유지, `create_agent`+`InMemorySaver` 세션 메모리·`thread_id`·`get_state` |
| `26.11.27` | [261127-chroma-vectorstore-notebook-rag.md](./12_ai-agent/261127-chroma-vectorstore-notebook-rag.md) | Jupyter 노트북(커널·셀 실행 순서·마지막 줄 출력), RAG 단계별 중간값(1536차원 벡터·검색 결과·context), `create_agent` 세션별 기록·후속 질문, 프로필 삭제 vs 대화 원문, Chroma 영속 저장(`persist_directory`·`collection_name`·고정 ID·재사용)·`get()`·metadata `filter`, `csv.DictReader`·`utf-8-sig`·`islice`로 CSV → Document, 조용히 무시되는 오타(`search_kwags`·`configuable`·`max_retires`) |
| `26.11.30` | [261130-wine-rag-advanced-rag.md](./12_ai-agent/261130-wine-rag-advanced-rag.md) | 와인 리뷰 RAG 완성(`review-번호` 고정 ID·음식 검색·근거 추적 추천), BM25 키워드 검색(`rank_bm25`·공백 토큰화 한계), `RunnableLambda`, `EnsembleRetriever` 하이브리드 검색(가중 RRF·`id_key`), `LLMListwiseRerank` 리랭킹, Hit@k·RR·MRR 검색 평가 |
| `26.12.01` | [261201-langgraph-state-node-edge-routing.md](./12_ai-agent/261201-langgraph-state-node-edge-routing.md) | LangGraph State(`TypedDict`)·Node(부분 반환)·Edge(`START`/`END`)·`compile`, 체인 vs 그래프 비교(`{**state, **update}`), `stream_mode` `values`/`updates`, 리듀서 `Annotated[list, operator.add]` 누적 vs 덮어쓰기, `add_conditional_edges`·경로 함수·`Literal`·조건 우선순위, 일반/RAG 질문 라우터(`InMemoryVectorStore.from_texts`·경로 값→노드 이름 변환·빈 context) |
| `26.12.02` | [261202-rag-evaluation-tool-calling.md](./12_ai-agent/261202-rag-evaluation-tool-calling.md) | Advanced RAG 마무리(질문 8개 벡터·하이브리드·리랭킹 Hit@2·MRR@2 비교, 평가 데이터 난이도), LLM-as-a-judge(근거 충실성 vs 답변 정확성·`with_structured_output`·`Literal`), Workflow vs Agent, Tool 계약(`@tool(args_schema=...)`·JSON Schema·`ValidationError` vs 업무 `ValueError`), `create_agent` 도구 연결·`tool_calls`·`ToolMessage`·`tool_call_id` 추적·`recursion_limit` |
| `26.12.03` | [261203-react-agent-safety-plan-executor.md](./12_ai-agent/261203-react-agent-safety-plan-executor.md) | ReAct 그래프(`bind_tools`·`parallel_tool_calls`·`MessagesState`·`ToolNode`·`tools_condition`·`retry_hint` 재검색·정보 부족 시 되묻기), 대화 기록 → Tool 인자 검증(예산 변경 반영), 재시도·Fallback·Handoff 경로 함수·`GraphRecursionError`, Agent Guard(실행 전/후 검사·`tool_choice="none"`), Planner(`with_structured_output(Plan)`·`Literal` Task·`@field_validator`), Executor·Validator(디스패치 테이블·공유 context·`NotRequired`) |
| `26.12.04` | [261204-replanner-human-in-the-loop.md](./12_ai-agent/261204-replanner-human-in-the-loop.md) | Planner 목표별 Plan 비교(`success_criteria`는 자동 검사 안 됨), Executor·Validator 실제 실행 결과, Replanner(`ReplanDecision`·`@model_validator`·retry/stop 판단 기준·`executor` 복귀·`max_retries`), `lambda` 의존성 주입·콜백, 순서 오류 retry vs 예산 부족 stop, Human-in-the-loop(`HumanInTheLoopMiddleware`·`interrupt_on`·`__interrupt__`·`Command(resume=...)` 승인/거절·`thread_id`) |
| `26.12.07` | [261207-langsmith-trace-evaluation-fastapi-start.md](./12_ai-agent/261207-langsmith-trace-evaluation-fastapi-start.md) | LangSmith(Trace·Run·Project·Dataset·Evaluator·Experiment, `@traceable`·`tracing_context`·`flush`·`wait_for_all_tracers`), 검증 실패 vs 실행 예외, 코드 Evaluator(기대 기준 일치·거절 이유 검사), `create_examples`·`client.evaluate()` baseline/fixed 비교, FastAPI 시작(`@app.get`·경로 변수·dict→JSON·`/docs`), `Annotated`+`Path`/`Query` 검증·422·`response_model`·페이징 |
| `26.12.08` | [261208-fastapi-body-crud-file-spring-bridge.md](./12_ai-agent/261208-fastapi-body-crud-file-spring-bridge.md) | FastAPI 요청 본문(`BaseModel`·경로/본문/쿼리 자동 구분·`loc: body`), `response_model`로 민감 필드 숨기기, `HTTPException` 404, PUT(전체 교체) vs PATCH(`model_dump(exclude_unset=True)`·null 검사·`model_copy(update=)`), 파일 업로드 서버(`UploadFile`·`File`/`Form`·python-multipart·형식+확장자·`read(MAX+1)` 크기·UUID 저장·`FileResponse`·201/204/413/415), Spring ↔ FastAPI 연동(`RestClient`·`@Value`·multipart 전달·`getFilename()`·`@JsonAlias`·`@ExceptionHandler`로 503/`FASTAPI_REJECTED` 번역·Spring 선검증) |
