# rag-api-with-spring-ai

Spring Boot 기반의 RAG(Retrieval-Augmented Generation) API 데모 프로젝트입니다.
Ollama(로컬 LLM)와 Qdrant(벡터DB)를 연동하여, 사용자 데이터를 벡터로 관리하고 RAG 기반 질의응답 기능을 제공합니다.

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| Language | Java 21 |
| Framework | Spring Boot 3.5.3 |
| AI Framework | Spring AI 1.0.0 |
| ORM | Spring Data JPA |
| Relational DB | PostgreSQL 16 |
| Vector DB | Qdrant |
| LLM Server | Ollama (gemma2:2b-instruct-q4_0) |
| Embedding Model | nomic-embed-text |
| Build Tool | Gradle |
| Container | Docker Compose |

---

## 아키텍처 개요

```
┌─────────────────────────────────────────────────────────────┐
│                     Client (HTTP)                           │
└────────────────────────┬────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                   Spring Boot App                           │
│                                                             │
│   ┌──────────────────┐        ┌──────────────────────────┐  │
│   │  UserController  │        │      RagController       │  │
│   │  /users/**       │        │  /ask, /ask/details      │  │
│   └────────┬─────────┘        └────────────┬─────────────┘  │
│            │                               │                │
│   ┌────────▼──────────────────────────────▼─────────────┐   │
│   │   UserEmbeddingService          RagService          │   │
│   │   (CRUD + 임베딩 동기화)          (벡터 검색 + LLM)    │   │
│   └────────┬─────────────────────────────┬──────────────┘   │
│            │                             │                  │
│   ┌────────▼─────────┐         ┌─────────▼──────────────┐   │
│   │  UserRepository  │         │    VectorStore (AI)    │   │
│   │  (Spring JPA)    │         │    (Spring AI Client)  │   │
│   └────────┬─────────┘         └─────────┬──────────────┘   │
└────────────┼─────────────────────────────┼──────────────────┘
             │                             │
   ┌─────────▼──────┐           ┌──────────▼─────────────────┐
   │  PostgreSQL    │           │  Qdrant        Ollama      │
   │  (사용자 데이터) │           │  (벡터 검색)   (LLM 추론)    │
   └────────────────┘           └────────────────────────────┘
```

---

## RAG 처리 흐름

```
사용자 질의 (POST /ask)
        │
        ▼
1. Qdrant 벡터 유사도 검색 (top-K 문서 검색)
        │
        ▼
2. 검색된 문서들로 Context 구성
        │
        ▼
3. System Prompt 생성 (Context 포함)
        │
        ▼
4. Ollama LLM 호출 (gemma2:2b-instruct-q4_0)
        │
        ▼
5. 응답 반환 (answer + source documents)
```

---

## 사용자 임베딩 동기화 흐름

```
사용자 생성/수정/삭제 (POST|PUT|DELETE /users/*)
        │
        ▼
1. PostgreSQL에 사용자 데이터 CRUD
        │
        ▼
2. User 정보를 Document 객체로 변환
   (content: 자연어 텍스트, metadata: userId, name, age, email)
        │
        ▼
3. Qdrant 벡터스토어 동기화
   - 생성: 새 임베딩 저장
   - 수정: 기존 임베딩 삭제 → 재생성
   - 삭제: 임베딩 제거
```

---

## 디렉토리 구조

```
src/
├── main/
│   ├── java/io/rag/demo/ragapidemo/
│   │   ├── RagApiDemoApplication.java         # 애플리케이션 진입점
│   │   ├── rag/
│   │   │   ├── RagController.java             # RAG API 엔드포인트
│   │   │   ├── RagService.java                # RAG 핵심 비즈니스 로직
│   │   │   ├── RagDetails.java                # 상세 응답 모델
│   │   │   └── dto/
│   │   │       ├── RagQueryRequest.java       # 질의 요청 DTO
│   │   │       └── RagFilteredRequest.java    # 필터 질의 DTO
│   │   └── user/
│   │       ├── User.java                      # 사용자 JPA 엔티티
│   │       ├── UserController.java            # 사용자 CRUD API
│   │       ├── UserDto.java                   # 사용자 DTO
│   │       ├── UserEmbeddingService.java      # 벡터 임베딩 관리 서비스
│   │       └── UserRepository.java            # JPA 리포지토리
│   └── resources/
│       ├── application.yml                    # 전체 환경설정
│       └── db/
│           └── user.sql                       # DB 초기화 스크립트 (샘플 데이터 포함)
└── test/
    └── java/io/rag/demo/ragapidemo/
        └── RagApiDemoApplicationTests.java
```

---

## API 엔드포인트

> 상세 API 명세는 [API.md](./API.md)를 참고하세요.

### RAG 질의

| Method | Path | 설명 |
|--------|------|------|
| POST | `/ask` | 단순 RAG 질의 (답변 텍스트만 반환) |
| POST | `/ask/details` | 상세 RAG 질의 (답변 + 참조 문서 + 컨텍스트) |

### 사용자 관리

| Method | Path | 설명 |
|--------|------|------|
| GET | `/users` | 전체 사용자 조회 |
| GET | `/users/{id}` | 특정 사용자 조회 |
| POST | `/users` | 사용자 생성 (자동 임베딩) |
| PUT | `/users/{id}` | 사용자 수정 (임베딩 재생성) |
| DELETE | `/users/{id}` | 사용자 삭제 (임베딩 제거) |
| POST | `/users/embed` | 전체 사용자 일괄 임베딩 |
| POST | `/users/{userId}/embed` | 특정 사용자 임베딩 |

---

## 외부 서비스 연결 정보

| 서비스 | 포트 | 설명 |
|--------|------|------|
| PostgreSQL | 5432 | 사용자 데이터 영속성 |
| Qdrant HTTP | 6333 | 벡터 DB 관리 UI |
| Qdrant gRPC | 6334 | Spring AI 벡터 검색 |
| Ollama | 11434 | LLM 추론 및 임베딩 |

---

## 실행 방법

### 1. 인프라 실행 (Docker Compose)

```bash
docker-compose up -d
```

PostgreSQL, Qdrant, Ollama 컨테이너가 실행됩니다.

### 2. Ollama 모델 다운로드

```bash
# LLM 모델
docker exec rag_ollama ollama pull gemma2:2b-instruct-q4_0

# 임베딩 모델
docker exec rag_ollama ollama pull nomic-embed-text
```

### 3. DB 초기화

```bash
# user.sql 스크립트 실행 (PostgreSQL 접속 후)
psql -U rag -d ragdb -f src/main/resources/db/user.sql
```

### 4. 애플리케이션 실행

```bash
./gradlew bootRun
```

### 5. 사용자 임베딩 초기화

```bash
curl -X POST http://localhost:8080/users/embed
```

### 6. RAG 질의 테스트

```bash
curl -X POST http://localhost:8080/ask \
  -H "Content-Type: application/json" \
  -d '{"query": "서울에 사는 사용자가 누구인가요?"}'
```

---

## 주요 설정 (application.yml)

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/ragdb
    username: rag
    password: ragpass
  ai:
    vectorstore:
      qdrant:
        host: localhost
        port: 6334
    ollama:
      base-url: http://localhost:11434
      chat:
        model: gemma2:2b-instruct-q4_0
      embedding:
        model: nomic-embed-text
```

---

## 참고 사항

- Qdrant와 Ollama 서버가 실행 중이어야 정상 동작합니다.
- 첫 실행 시 `POST /users/embed`로 기존 사용자 데이터를 벡터스토어에 등록해야 합니다.
- 유사도 임계값(similarity threshold) 설정으로 검색 정밀도를 조절할 수 있습니다.
- `POST /ask/details` 엔드포인트는 답변 생성에 사용된 참조 문서와 컨텍스트를 함께 반환합니다.
