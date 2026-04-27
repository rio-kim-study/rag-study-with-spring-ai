# API 명세서

Base URL: `http://localhost:8080`

---

## 목차

- [RAG 질의응답](#rag-질의응답)
  - [POST /ask](#post-ask)
  - [POST /ask/details](#post-askdetails)
- [사용자 관리](#사용자-관리)
  - [GET /users](#get-users)
  - [GET /users/{id}](#get-usersid)
  - [POST /users](#post-users)
  - [PUT /users/{id}](#put-usersid)
  - [DELETE /users/{id}](#delete-usersid)
  - [POST /users/embed](#post-usersembed)
  - [POST /users/{userId}/embed](#post-usersuseridEmbed)
- [공통 응답 코드](#공통-응답-코드)

---

## RAG 질의응답

### POST /ask

벡터 유사도 검색으로 관련 문서를 검색한 뒤, Ollama LLM이 답변을 생성합니다.

**Request**

```
POST /ask
Content-Type: application/json
```

| 필드 | 타입 | 필수 | 기본값 | 설명 |
|------|------|------|--------|------|
| query | String | Y | - | 질의 텍스트 (1~1000자) |
| top_k | Integer | N | 5 | 검색할 유사 문서 수 |
| similarity_threshold | Double | N | null | 유사도 임계값 (0.0~1.0), null이면 임계값 미적용 |

**Request 예시**

```json
{
  "query": "서울에 사는 30대 사용자가 누구인가요?",
  "top_k": 5
}
```

**Response**

```
200 OK
Content-Type: text/plain;charset=UTF-8
```

```
서울에 거주하는 30대 사용자는 홍길동(32세, 서울시 강남구)과 김철수(35세, 서울시 마포구)입니다.
```

---

### POST /ask/details

답변과 함께 검색에 사용된 참조 문서, 컨텍스트 정보를 함께 반환합니다.

**Request**

```
POST /ask/details
Content-Type: application/json
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| query | String | Y | 질의 텍스트 |

**Request 예시**

```json
{
  "query": "이메일이 hong@example.com인 사용자 정보를 알려주세요."
}
```

**Response**

```
200 OK
Content-Type: application/json
```

| 필드 | 타입 | 설명 |
|------|------|------|
| answer | String | LLM이 생성한 답변 |
| query | String | 원본 질의 텍스트 |
| document_count | Integer | 검색된 참조 문서 수 |
| context_used | String | LLM에 전달된 컨텍스트 전문 |
| source_documents | Array | 검색된 참조 문서 목록 |
| source_documents[].id | String | 문서 ID |
| source_documents[].text | String | 문서 내용 |
| source_documents[].metadata | Object | 문서 메타데이터 (userId, name, age, email, type) |

**Response 예시**

```json
{
  "answer": "hong@example.com 이메일을 사용하는 사용자는 홍길동(32세, 서울시 강남구)입니다.",
  "query": "이메일이 hong@example.com인 사용자 정보를 알려주세요.",
  "document_count": 2,
  "context_used": "다음은 관련된 정보입니다:\n\n[문서 1]\n이름: 홍길동, 나이: 32세 ...",
  "source_documents": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "text": "이름: 홍길동, 나이: 32세, 이메일: hong@example.com, 주소: 서울시 강남구",
      "metadata": {
        "userId": "1",
        "name": "홍길동",
        "age": "32",
        "email": "hong@example.com",
        "type": "user"
      }
    }
  ]
}
```

---

## 사용자 관리

### GET /users

전체 사용자 목록을 조회합니다.

**Request**

```
GET /users
```

**Response**

```
200 OK
Content-Type: application/json
```

```json
[
  {
    "id": 1,
    "name": "홍길동",
    "email": "hong@example.com",
    "age": 32,
    "address": "서울시 강남구",
    "created_at": "2024-01-01T00:00:00",
    "updated_at": "2024-01-01T00:00:00"
  }
]
```

---

### GET /users/{id}

특정 사용자를 조회합니다.

**Request**

```
GET /users/{id}
```

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| id | Path | Long | Y | 사용자 ID |

**Response**

```
200 OK
Content-Type: application/json
```

```json
{
  "id": 1,
  "name": "홍길동",
  "email": "hong@example.com",
  "age": 32,
  "address": "서울시 강남구",
  "created_at": "2024-01-01T00:00:00",
  "updated_at": "2024-01-01T00:00:00"
}
```

| 상태 코드 | 설명 |
|-----------|------|
| 200 | 조회 성공 |
| 404 | 해당 ID의 사용자 없음 |

---

### POST /users

새 사용자를 생성하고 자동으로 벡터 임베딩을 등록합니다.

**Request**

```
POST /users
Content-Type: application/json
```

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | String | Y | 이름 |
| email | String | Y | 이메일 (고유값) |
| age | Integer | N | 나이 (0~150) |
| address | String | N | 주소 |

**Request 예시**

```json
{
  "name": "홍길동",
  "email": "hong@example.com",
  "age": 32,
  "address": "서울시 강남구"
}
```

**Response**

```
200 OK
Content-Type: application/json
```

```json
{
  "id": 1,
  "name": "홍길동",
  "email": "hong@example.com",
  "age": 32,
  "address": "서울시 강남구",
  "created_at": "2024-01-01T12:00:00",
  "updated_at": "2024-01-01T12:00:00"
}
```

> 사용자 생성 후 자동으로 Qdrant 벡터스토어에 임베딩이 등록됩니다.

---

### PUT /users/{id}

사용자 정보를 수정하고 벡터 임베딩을 재생성합니다.

**Request**

```
PUT /users/{id}
Content-Type: application/json
```

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| id | Path | Long | Y | 사용자 ID |

| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| name | String | Y | 이름 |
| email | String | Y | 이메일 |
| age | Integer | N | 나이 |
| address | String | N | 주소 |

**Request 예시**

```json
{
  "name": "홍길동",
  "email": "hong_new@example.com",
  "age": 33,
  "address": "서울시 서초구"
}
```

**Response**

```
200 OK
Content-Type: application/json
```

```json
{
  "id": 1,
  "name": "홍길동",
  "email": "hong_new@example.com",
  "age": 33,
  "address": "서울시 서초구",
  "created_at": "2024-01-01T12:00:00",
  "updated_at": "2024-06-01T09:30:00"
}
```

| 상태 코드 | 설명 |
|-----------|------|
| 200 | 수정 성공 (기존 임베딩 삭제 후 재생성) |
| 404 | 해당 ID의 사용자 없음 |

---

### DELETE /users/{id}

사용자를 삭제하고 벡터스토어의 임베딩도 함께 제거합니다.

**Request**

```
DELETE /users/{id}
```

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| id | Path | Long | Y | 사용자 ID |

**Response**

| 상태 코드 | 설명 |
|-----------|------|
| 200 | 삭제 성공 (PostgreSQL + Qdrant 동시 삭제) |
| 404 | 해당 ID의 사용자 없음 |

---

### POST /users/embed

DB에 저장된 전체 사용자를 Qdrant 벡터스토어에 일괄 임베딩합니다.
초기 데이터 셋업이나 벡터스토어 재구축 시 사용합니다.

**Request**

```
POST /users/embed
```

**Response**

```
200 OK
Content-Type: text/plain;charset=UTF-8
```

```
모든 사용자 임베딩 완료
```

---

### POST /users/{userId}/embed

특정 사용자 한 명을 벡터스토어에 임베딩합니다.

**Request**

```
POST /users/{userId}/embed
```

| 파라미터 | 위치 | 타입 | 필수 | 설명 |
|----------|------|------|------|------|
| userId | Path | Long | Y | 사용자 ID |

**Response**

```
200 OK
Content-Type: text/plain;charset=UTF-8
```

```
사용자 임베딩 완료
```

---

## 공통 응답 코드

| 상태 코드 | 설명 |
|-----------|------|
| 200 | 요청 성공 |
| 404 | 리소스를 찾을 수 없음 |
| 400 | 잘못된 요청 (필수 파라미터 누락, 유효성 검증 실패) |
| 500 | 서버 내부 오류 (Qdrant/Ollama 연결 실패 등) |

---

## 문서 메타데이터 구조

사용자가 벡터스토어에 임베딩될 때 저장되는 메타데이터 필드입니다.
`/ask/details` 응답의 `source_documents[].metadata`에서 확인할 수 있습니다.

| 키 | 타입 | 설명 |
|----|------|------|
| userId | String | 사용자 ID |
| name | String | 사용자 이름 |
| age | String | 나이 |
| email | String | 이메일 |
| type | String | 고정값: `"user"` |
