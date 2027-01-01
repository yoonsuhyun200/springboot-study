# springboot-study
Learning Spring Boot 3 and Java Backend Development

# Spring Boot Study

『코딩 자율학습 스프링 부트 3 자바 백엔드 개발 입문』을 기반으로 Spring Boot와 Java 백엔드 개발을 학습하고 정리하는 저장소입니다.

## 학습 환경

- Java 17
- Spring Boot 3
- Gradle
- Mustache

## 학습 내용

### Chapter 01. 스프링 부트 시작하기

- Spring Boot의 개념과 특징
- JDK 및 개발 환경 설정
- Spring Boot 프로젝트 구조
- 클라이언트-서버 구조와 HTTP 요청·응답
- 정적 웹 페이지의 동작 원리

### Chapter 02. MVC 패턴 이해와 실습

- 뷰 템플릿과 Mustache
- MVC(Model-View-Controller) 패턴
- `@Controller`와 `@GetMapping`을 이용한 URL 매핑
- `Model`을 통한 데이터 전달
- MVC 패턴의 실행 흐름
- Header/Footer 레이아웃 구성

## 핵심 개념

| 개념 | 설명 |
|---|---|
| Spring Boot | 자바 웹 애플리케이션 개발을 간소화하는 프레임워크 |
| MVC | Model, View, Controller의 역할을 분리하는 설계 패턴 |
| Controller | 클라이언트 요청을 처리하고 뷰를 결정 |
| Model | 뷰에 필요한 데이터 전달 |
| View | 사용자에게 보여줄 화면 생성 |
| Mustache | 동적 HTML 생성을 위한 뷰 템플릿 엔진 |

## 학습 자료

- 교재: 『코딩 자율학습 스프링 부트 3 자바 백엔드 개발 입문』
- [Spring Boot 공식 문서](https://docs.spring.io/spring-boot/index.html)

## 학습 기록

| Chapter | 주제 | 상태 |
|---|---|---|
| 01 | 스프링 부트 시작하기 | 학습 내용 정리 |
| 02 | MVC 패턴 이해와 실습 | 학습 내용 정리 |

| 06 | 게시판 내 페이지 이동하기 | 학습 내용 정리 |
| 07 | 게시글 수정하기: Update | 학습 내용 정리 |
| 08 | 게시글 삭제하기: Delete | 학습 내용 정리 |

| 12 | 서비스 계층과 트랜잭션 | 학습 내용 정리 |
| 13 | 테스트 코드 작성하기 | 학습 내용 정리 |
| 14 | 댓글 엔티티와 리파지터리 만들기 | 학습 내용 정리 |

### Chapter 03. 게시판 만들고 새 글 작성하기: Create

- HTML Form을 활용한 사용자 입력 데이터 전송
- DTO(Data Transfer Object)를 통한 데이터 전달
- JPA와 Entity를 활용한 객체-데이터베이스 매핑
- Repository의 `save()`를 이용한 데이터 저장
- `@Autowired`를 활용한 의존성 주입(DI)
- H2 Database 및 SQL을 활용한 데이터 확인

**데이터 생성 흐름**

```text
Form → Controller → DTO → Entity → Repository → DB
```

### Chapter 04. 롬복과 리팩터링

- Lombok을 활용한 반복 코드 최소화
- DTO 및 Entity 리팩터링
- 생성자와 `toString()` 메서드 자동 생성
- `@Slf4j`를 활용한 로깅

| 어노테이션 | 역할 |
|---|---|
| `@AllArgsConstructor` | 전체 필드 생성자 생성 |
| `@NoArgsConstructor` | 기본 생성자 생성 |
| `@ToString` | 객체의 문자열 표현 생성 |
| `@Slf4j` | 로그 객체 생성 |

### Chapter 05. 게시글 읽기: Read

- `@PathVariable`을 활용한 URL 경로 변수 추출
- `findById()`를 이용한 단일 데이터 조회
- `findAll()`을 이용한 전체 데이터 조회
- Model을 통한 조회 데이터 전달
- Mustache를 활용한 게시글 및 목록 출력

**데이터 조회 흐름**

```text
Client → Controller → Repository → DB
DB → Repository → Controller → Model → View → Client
```

### Create와 Read 비교

| 구분 | Create | Read |
|---|---|---|
| 기능 | 데이터 생성 | 데이터 조회 |
| HTTP Method | POST | GET |
| JPA 메서드 | `save()` | `findById()`, `findAll()` |
| SQL | INSERT | SELECT |


### Chapter 06. 게시판 내 페이지 이동하기

- HTML 링크를 활용한 페이지 간 이동
- `redirect:`를 활용한 리다이렉트
- 게시글 작성, 목록, 상세 페이지 연결
- Mustache를 활용한 동적 URL 생성
- PRG(Post-Redirect-Get) 패턴 이해

**게시글 생성 후 페이지 이동 흐름**

```text
입력 페이지 → POST 요청 → Controller → DB 저장
→ Redirect → GET 요청 → 상세 페이지
```

| 구분 | Link | Redirect |
|---|---|---|
| 이동 계기 | 사용자의 링크 선택 | 서버의 리다이렉트 응답 |
| 구현 방식 | `<a>` 태그 | `redirect:` |
| 사용 목적 | 페이지 간 이동 | 데이터 처리 후 페이지 이동 |

### Chapter 07. 게시글 수정하기: Update

- `findById()`를 활용한 기존 게시글 조회
- Model과 Mustache를 활용한 수정 페이지 구성
- Hidden Field를 이용한 게시글 ID 전달
- HTTP 메서드의 종류와 역할
- `data.sql`을 활용한 더미 데이터 설정
- DTO를 통한 수정 데이터 전달
- Repository의 `save()`를 이용한 데이터 갱신
- SQL `UPDATE` 문을 활용한 데이터 수정

**데이터 수정 흐름**

```text
기존 데이터 조회 → 수정 페이지 출력 → 사용자 입력
→ Controller → DTO → Entity → Repository → DB 갱신
→ Redirect → 상세 페이지
```

### Chapter 08. 게시글 삭제하기: Delete

- 게시글 ID를 활용한 삭제 대상 식별
- `findById()`를 이용한 삭제 대상 조회
- Repository의 `delete()`를 이용한 데이터 삭제
- `RedirectAttributes`를 활용한 데이터 전달
- `addFlashAttribute()`를 활용한 삭제 완료 메시지 출력
- SQL `DELETE` 문을 활용한 데이터 삭제

**데이터 삭제 흐름**

```text
삭제 요청 → Controller → Repository → 삭제 대상 조회
→ DB 삭제 → Redirect → 목록 페이지
```

### CRUD 종합 정리

| 구분 | Create | Read | Update | Delete |
|---|---|---|---|---|
| 기능 | 생성 | 조회 | 수정 | 삭제 |
| 일반적인 HTTP Method | POST | GET | PUT/PATCH | DELETE |
| Repository 메서드 | `save()` | `findById()`, `findAll()` | `save()` | `delete()` |
| SQL | INSERT | SELECT | UPDATE | DELETE |

### 주요 개념

| 개념 | 역할 |
|---|---|
| Link | 페이지 간 이동 |
| Redirect | 클라이언트에 새로운 URL 요청 지시 |
| PRG | POST 처리 후 GET 요청으로 전환 |
| Hidden Field | 화면에 표시하지 않는 데이터 전달 |
| Dummy Data | 개발 및 테스트용 데이터 |
| RedirectAttributes | 리다이렉트 시 데이터 전달 |
| Flash Attribute | 다음 요청에 일시적으로 데이터 전달 |
| CRUD | 데이터 생성, 조회, 수정, 삭제 |

6~8장에서는 페이지 간 이동 방식과 데이터 수정 및 삭제 과정을 학습하고, 앞서 학습한 Create와 Read를 결합하여 게시판의 전체 CRUD 구조를 정리하였다.

### Chapter 12. 서비스 계층과 트랜잭션

- 서비스 계층을 활용한 비즈니스 로직 분리
- `@Service`를 활용한 서비스 객체 등록
- 게시글 CRUD 기능 리팩터링
- 트랜잭션(Transaction)의 개념과 필요성
- `@Transactional`을 활용한 데이터 일관성 유지
- Commit과 Rollback의 동작 원리

**데이터 처리 흐름**

Client ↔ Controller ↔ Service ↔ Repository ↔ DB

| 구분 | 역할 |
|---|---|
| Controller | HTTP 요청 및 응답 처리 |
| Service | 비즈니스 로직 처리 |
| Repository | 데이터베이스 접근 |
| Commit | 변경 사항 확정 |
| Rollback | 변경 사항 취소 |

### Chapter 13. 테스트 코드 작성하기

- JUnit을 활용한 테스트 코드 작성
- `@SpringBootTest`를 활용한 테스트 환경 구성
- Given-When-Then 기반 테스트 코드 설계
- `index()`, `show()`, `create()` 메서드 검증
- 성공 및 실패 테스트 케이스 작성
- `@Transactional`을 활용한 테스트 간 독립성 유지

| 메서드 및 어노테이션 | 역할 |
|---|---|
| `@Test` | 테스트 메서드 지정 |
| `@SpringBootTest` | Spring Boot 테스트 환경 구성 |
| `assertEquals()` | 예상값과 실제값 비교 |
| `assertNull()` | null 여부 확인 |
| `assertNotNull()` | null이 아닌지 확인 |

### Chapter 14. 댓글 엔티티와 리파지터리 만들기

- 게시글과 댓글의 일대다(1:N) 관계 이해
- 기본 키(PK)와 외래 키(FK)의 개념
- `@ManyToOne`, `@JoinColumn`을 활용한 연관관계 매핑
- `JpaRepository`를 활용한 댓글 리파지터리 설계
- `@Query`와 `orm.xml`을 활용한 네이티브 쿼리 작성
- 게시글 ID 및 닉네임 기반 댓글 조회
- `@DataJpaTest`를 활용한 리파지터리 테스트

**게시글과 댓글의 데이터베이스 구조**

| Article | Comment |
|---|---|
| id (PK) | id (PK) |
| title | article_id (FK) |
| content | nickname |
| | body |

**주요 조회 메서드**

| 메서드 | 역할 |
|---|---|
| `findByArticleId()` | 특정 게시글의 댓글 조회 |
| `findByNickname()` | 특정 닉네임으로 작성된 댓글 조회 |
