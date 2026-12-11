# 문제 API

학원의 문제를 등록, 조회, 수정, 복제, 삭제한다. 이미지는 [files.md](files.md)로 먼저 올린다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /questions` | 문제 목록 (쪽, 골라 보기) | 원장, 강사 | SCR-201, SCR-211, SCR-213 |
| `POST /questions` | 문제 등록 | 원장, 강사 | SCR-202 |
| `GET /questions/:id` | 문제 보기 | 원장, 강사 | SCR-203, SCR-204 |
| `PUT /questions/:id` | 문제 수정 | 원장, 만든 강사 | SCR-204 |
| `DELETE /questions/:id` | 문제 삭제 | 원장, 만든 강사 | SCR-203 |
| `POST /questions/:id/duplicate` | 문제 복제 | 원장, 강사 | SCR-203 |

## `GET /questions`

최근에 등록한 문제부터 준다. 시험지를 만들 때 문제를 고르는 목록도 이것을 쓴다 (US-014).

- 인증: 필요
- 권한: 원장, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `page`, `size` | number | X | [목록](README.md#목록) |
| query | `subjectId`, `unitId`, `subUnitId` | string | X | 내용 분류로 골라 보기 |
| query | `categoryId`, `subCategoryId` | string | X | 유형 분류로 골라 보기 |
| query | `type` | string | X | `MULTIPLE`(객관식), `SHORT`(단답형), `ESSAY`(서술형) |
| query | `difficulty` | string | X | `HIGH`, `MEDIUM`, `LOW` |
| query | `mine` | boolean | X | true면 내가 만든 문제만 |
| query | `q` | string | X | 본문 글자 검색 (선택, FR-042) |

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "preview": "일차함수 y = 2x + 1의 그래프가 지나는 점을 모두 고르시오.",
      "type": "MULTIPLE",
      "difficulty": "MEDIUM",
      "unit": { "id": "0193a5b2-...", "name": "일차함수" },
      "category": { "id": "0193a5b2-...", "name": "그래프 해석" },
      "createdBy": { "id": "0193a5b2-...", "name": "김선생" },
      "createdAt": "2026-12-09T01:00:00Z"
    }
  ],
  "page": 1,
  "size": 20,
  "total": 132
}
```

- `preview`는 본문의 글자(`search_text`) 앞 80자다. 수식은 원래 식 글자로, 이미지는 빠진다

## `POST /questions`

- 인증: 필요
- 권한: 원장, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `type` | string | O | `MULTIPLE`, `SHORT`, `ESSAY` |
| body | `difficulty` | string | O | `HIGH`, `MEDIUM`, `LOW`. 처음 값이 없다 (FR-033) |
| body | `body` | object | O | 본문. Tiptap JSON, 비어 있으면 안 된다 |
| body | `choices` | object[] | 객관식 | 보기 2~5개. 보기마다 Tiptap JSON |
| body | `correctChoices` | number[] | 객관식 | 정답 보기 번호(1부터), 1개 이상 |
| body | `answer` | object | 단답형, 서술형 | 정답. 서술형은 모범 답안 |
| body | `explanation` | object | X | 해설 |
| body | `unitId` | string | O | 세부단원 |
| body | `subUnitId` | string | X | 세부분류. 고른 세부단원 아래의 것 |
| body | `categoryId` | string | O | 유형. 이 학원의 것 |
| body | `subCategoryId` | string | X | 세부유형. 고른 유형 아래의 것 |

- 객관식이 아니면 `choices`와 `correctChoices`를, 객관식이면 `answer`를 무시한다
- 정답에는 이미지를 넣을 수 없다 (FR-036). 정답에 이미지 노드가 있으면 400 `VALIDATION_FAILED`다
- 이미지는 본문, 보기, 해설의 이미지 노드에서 서버가 모은다. 따로 보내지 않는다. 합쳐 10개까지다 (P-026). 이 학원에서 올렸고 아직 어느 문제에도 속하지 않은 이미지만 쓸 수 있다
- 저장할 때 `search_text`(본문과 보기의 글자)를 만든다

### 응답 `201`
`GET /questions/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `VALIDATION_FAILED` | 빠진 칸, 보기 수, 정답, 분류가 맞지 않음 (`fields`) |
| 400 | `QUESTION_IMAGE_LIMIT` | 이미지가 10개를 넘음 |
| 400 | `QUESTION_IMAGE_INVALID` | 쓸 수 없는 이미지 ID가 있음 (다른 학원, 다른 문제의 것, 지워짐) |

## `GET /questions/:id`

- 인증: 필요
- 권한: 원장, 강사

### 응답 `200`
```json
{
  "id": "0193a5b2-...",
  "type": "MULTIPLE",
  "difficulty": "MEDIUM",
  "body": { "type": "doc", "content": [] },
  "choices": [{ "type": "doc", "content": [] }],
  "correctChoices": [2, 4],
  "answer": null,
  "explanation": null,
  "subject": { "id": "0193a5b2-...", "name": "중2 수학" },
  "unit": { "id": "0193a5b2-...", "name": "일차함수" },
  "subUnit": null,
  "category": { "id": "0193a5b2-...", "name": "그래프 해석" },
  "subCategory": null,
  "images": { "0193a5b2-...": "https://...&X-Amz-Expires=600" },
  "createdBy": { "id": "0193a5b2-...", "name": "김선생" },
  "createdAt": "2026-12-09T01:00:00Z",
  "updatedBy": { "id": "0193a5b2-...", "name": "이원장" },
  "updatedAt": "2026-12-10T01:00:00Z",
  "paperCount": 3,
  "canEdit": true,
  "canDelete": false
}
```

- `paperCount`: 이 문제가 들어간 시험지 수. 고치기 전 확인 창("3개 시험지에서 사용 중이에요")에 쓴다
- `canEdit`: 원장이거나 내가 만든 문제. `canDelete`: `canEdit`이고 `paperCount`가 0

## `PUT /questions/:id`

등록과 같은 본문을 통째로 보낸다. 고친 내용은 이 문제가 들어간 모든 시험지와 오답 노트에 바로 보이고, 이미 입력한 채점 결과는 바뀌지 않는다 (US-013). 빠진 이미지는 저장할 때 지운다 (P-031).

- 인증: 필요
- 권한: 원장, 만든 강사

### 요청
`POST /questions`와 같다

### 응답 `200`
`GET /questions/:id`와 같다

### 에러
`POST /questions`와 같다. 이 문제에 이미 속한 이미지는 다시 쓸 수 있다.

## `DELETE /questions/:id`

이미지, 복습 완료 표시도 함께 지운다 ([데이터 정책](../database/data-policy.md)).

- 인증: 필요
- 권한: 원장, 만든 강사

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `QUESTION_IN_USE` | 시험지에 들어간 문제. `details.paperCount` (FR-038) |

## `POST /questions/:id/duplicate`

모든 내용과 이미지를 복사해 내가 만든 문제로 만든다 (FR-039, P-029). 이미지는 S3에서 새 파일로 복사한다.

- 인증: 필요
- 권한: 원장, 강사

### 응답 `201`
`GET /questions/:id`와 같다
