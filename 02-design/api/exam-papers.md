# 시험지 API

시험지를 만들고, 보고, 고치고, 복제하고, 지운다. 인쇄용 시험지와 정답지도 `GET /exam-papers/:id`로 그린다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /exam-papers` | 시험지 목록 (쪽) | 원장, 강사 | SCR-210, SCR-301 |
| `POST /exam-papers` | 시험지 만들기 | 원장, 강사 | SCR-211 |
| `GET /exam-papers/:id` | 시험지 보기, 인쇄, 정답지 | 원장, 강사 | SCR-212~215 |
| `PUT /exam-papers/:id` | 시험지 수정 | 원장, 만든 강사 | SCR-213 |
| `DELETE /exam-papers/:id` | 시험지 삭제 | 원장, 만든 강사 | SCR-212 |
| `POST /exam-papers/:id/duplicate` | 시험지 복제 | 원장, 강사 | SCR-212 |

## `GET /exam-papers`

최근에 만든 시험지부터 준다.

- 인증: 필요
- 권한: 원장, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `page`, `size` | number | X | [목록](README.md#목록) |
| query | `mine` | boolean | X | true면 내가 만든 시험지만 |

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "name": "중2 일차함수 단원평가",
      "questionCount": 20,
      "totalPoints": 100,
      "createdBy": { "id": "0193a5b2-...", "name": "김선생" },
      "createdAt": "2026-12-09T01:00:00Z"
    }
  ],
  "page": 1,
  "size": 20,
  "total": 41
}
```

## `POST /exam-papers`

- 인증: 필요
- 권한: 원장, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~50자. 같은 이름도 된다 |
| body | `questions` | object[] | O | 1개 이상. 배열 순서가 문제 번호다 |
| body | `questions[].questionId` | string | O | 이 학원의 문제. 한 시험지에 같은 문제는 한 번만 |
| body | `questions[].points` | number | O | 1~100 정수 |
| body | `questions[].margin` | string | O | `NONE`, `SMALL`, `MEDIUM`, `LARGE`. 처음 값(서술형 `LARGE`, 나머지 `MEDIUM`)은 화면이 채운다 |

### 응답 `201`
`GET /exam-papers/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `VALIDATION_FAILED` | 이름, 문제 수, 배점, 여백이 맞지 않음 (`fields`) |
| 400 | `EXAM_PAPER_QUESTION_DUPLICATE` | 같은 문제를 두 번 넣음 |
| 400 | `EXAM_PAPER_QUESTION_INVALID` | 없거나 다른 학원의 문제 |

## `GET /exam-papers/:id`

인쇄와 정답지에 필요한 내용까지 모두 준다. 학생은 열 수 없다.

- 인증: 필요
- 권한: 원장, 강사

### 응답 `200`
```json
{
  "id": "0193a5b2-...",
  "name": "중2 일차함수 단원평가",
  "academyName": "한빛수학학원",
  "totalPoints": 100,
  "questions": [
    {
      "examPaperQuestionId": "0193a5b2-...",
      "number": 1,
      "points": 5,
      "margin": "MEDIUM",
      "question": {
        "id": "0193a5b2-...",
        "type": "MULTIPLE",
        "difficulty": "MEDIUM",
        "body": { "type": "doc", "content": [] },
        "choices": [],
        "correctChoices": [2],
        "answer": null,
        "explanation": null
      }
    }
  ],
  "images": { "0193a5b2-...": "https://...&X-Amz-Expires=600" },
  "createdBy": { "id": "0193a5b2-...", "name": "김선생" },
  "createdAt": "2026-12-09T01:00:00Z",
  "examCount": 2,
  "isLocked": false,
  "canEdit": true,
  "canDelete": false
}
```

- `examCount`: 이 시험지로 만든 시험 수. 고치기 전 확인 창("2개 시험에 배정된 시험지예요")과 삭제 안내에 쓴다
- `isLocked`: 채점을 시작한 시험이 있음. 이름과 여백만 고칠 수 있다 (FR-046). 저장하지 않고 시험 상태로 계산한다
- `canEdit`: 원장이거나 내가 만든 시험지. `canDelete`: `canEdit`이고 `examCount`가 0
- 인쇄 화면의 긴 문제 안내는 화면이 이 응답으로 그려 보고 판단한다 ([화면 목록](../screens/screen-list.md))

## `PUT /exam-papers/:id`

만들기와 같은 본문을 통째로 보낸다. 잠긴 시험지는 문제, 순서, 배점이 지금과 같아야 한다.

- 인증: 필요
- 권한: 원장, 만든 강사

### 요청
`POST /exam-papers`와 같다

### 응답 `200`
`GET /exam-papers/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `EXAM_PAPER_LOCKED` | 잠긴 시험지의 문제, 순서, 배점을 바꾸려 함. "채점한 시험이 있어 바꿀 수 없어요" |
| 400 | 만들기와 같다 | |

## `DELETE /exam-papers/:id`

- 인증: 필요
- 권한: 원장, 만든 강사

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `EXAM_PAPER_IN_USE` | 시험이 있는 시험지. `details.examCount` |

## `POST /exam-papers/:id/duplicate`

문제, 순서, 배점, 여백을 그대로 복사해 내가 만든 시험지로 만든다. 이름 뒤에 " (복사본)"을 붙이고, 50자를 넘으면 원래 이름을 줄인다 (US-014).

- 인증: 필요
- 권한: 원장, 강사

### 응답 `201`
`GET /exam-papers/:id`와 같다
