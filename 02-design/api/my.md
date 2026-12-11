# 학생 API

학생 본인의 시험 결과와 오답 노트를 다룬다. 지금 소속된 학원의 것만 보인다. 학원에서 내보내지면 볼 수 없고, 다시 소속되면 복습 완료 표시까지 그대로 보인다 (FR-102).

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /my/results` | 내 시험 결과 목록 (쪽) | 학생 | SCR-400 |
| `GET /my/results/:examId` | 내 시험 결과 | 학생 | SCR-401 |
| `GET /my/wrong-notes` | 오답 노트 (쪽, 골라 보기) | 학생 | SCR-402 |
| `GET /my/wrong-notes/filters` | 오답 노트의 골라 보기 선택지 | 학생 | SCR-402 |
| `PUT /my/wrong-notes/:questionId/review` | 복습 완료 표시 | 학생 | SCR-402 |
| `DELETE /my/wrong-notes/:questionId/review` | 복습 완료 해제 | 학생 | SCR-402 |

**학생에게 보이는 시험**: 결과가 공개됐고 내가 대상 학생인 시험이다. 공개 뒤 응시로 바뀌어 칸이 남은 시험은 칸을 모두 채울 때까지 미응시로 보인다 (US-017).

## `GET /my/results`

시험 날짜가 최근인 것부터다. 지금 수강하지 않는 반의 시험도 보인다.

- 인증: 필요
- 권한: 학생

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `page`, `size` | number | X | [목록](README.md#목록) |

### 응답 `200`
```json
{
  "items": [
    {
      "examId": "0193a5b2-...",
      "examPaperName": "중2 일차함수 단원평가",
      "className": "중2 A반",
      "examDate": "2026-12-10",
      "isAbsent": false,
      "score": 85,
      "totalPoints": 100,
      "average": 72.4,
      "isNew": true
    }
  ],
  "page": 1,
  "size": 20,
  "total": 8
}
```

- 미응시면 `score`가 null이고 화면에 "미응시"로 보인다
- `isNew`: 아직 상세를 열어 보지 않음 (`exam_attempts.viewed_at`이 없음)
- 등수, 다른 학생의 점수는 넣지 않는다 (FR-073)

## `GET /my/results/:examId`

처음 열면 `viewed_at`을 저장해 "새 결과" 표시를 없앤다.

- 인증: 필요
- 권한: 학생 (본인)

### 응답 `200`
```json
{
  "examId": "0193a5b2-...",
  "examPaperName": "중2 일차함수 단원평가",
  "className": "중2 A반",
  "examDate": "2026-12-10",
  "isAbsent": false,
  "score": 85,
  "totalPoints": 100,
  "average": 72.4,
  "correctCount": 17,
  "questionCount": 20,
  "questions": [
    { "number": 1, "questionId": "0193a5b2-...", "isCorrect": false, "points": 5, "earnedPoints": 0, "difficulty": "HIGH" }
  ]
}
```

- 틀린 문제를 누르면 화면은 `/my/wrong-notes?exam=<examId>#question-<questionId>`로 간다 ([화면 목록](../screens/screen-list.md)). 오답 노트 화면은 `exam`이 있으면 `examId`와 `size=100`으로 한 쪽에 모두 받아 그 문제로 스크롤한다. 한 시험지의 문제는 100개보다 적다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `RESULT_NOT_FOUND` | 나에게 보이는 시험이 아님 |

## `GET /my/wrong-notes`

결과가 공개된 시험에서 틀린 문제를 한 번씩 준다. 마지막으로 틀린 시험의 날짜가 최근인 문제부터다. 분류와 난이도는 문제의 지금 값이다.

- 인증: 필요
- 권한: 학생

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `page`, `size` | number | X | [목록](README.md#목록) |
| query | `examId` | string | X | 이 시험에서 틀린 문제만 |
| query | `subjectId`, `unitId`, `subUnitId` | string | X | 내용 분류로 골라 보기 |
| query | `categoryId`, `subCategoryId` | string | X | 유형 분류로 골라 보기 |
| query | `difficulty` | string | X | `HIGH`, `MEDIUM`, `LOW` |
| query | `includeReviewed` | boolean | X | true면 복습 완료한 문제도. 처음 값 false |

### 응답 `200`
```json
{
  "items": [
    {
      "question": {
        "id": "0193a5b2-...",
        "type": "MULTIPLE",
        "difficulty": "HIGH",
        "body": { "type": "doc", "content": [] },
        "choices": [],
        "correctChoices": [3],
        "answer": null,
        "explanation": { "type": "doc", "content": [] },
        "unit": { "id": "0193a5b2-...", "name": "일차함수" },
        "category": { "id": "0193a5b2-...", "name": "그래프 해석" }
      },
      "wrongCount": 2,
      "wrongExams": [{ "examId": "0193a5b2-...", "examPaperName": "중2 일차함수 단원평가", "examDate": "2026-12-10" }],
      "isReviewed": false
    }
  ],
  "images": { "0193a5b2-...": "https://...&X-Amz-Expires=600" },
  "page": 1,
  "size": 20,
  "total": 23
}
```

- 정답과 해설은 응답에 들어 있고, 접고 펼치는 것은 화면이 한다
- `wrongCount`는 골라 보기와 관계없이 모든 시험에서 틀린 횟수다

## `GET /my/wrong-notes/filters`

오답 노트에 있는 문제에서 나오는 값만 선택지로 준다. 복습 완료한 문제도 포함한다.

- 인증: 필요
- 권한: 학생

### 응답 `200`
```json
{
  "exams": [{ "examId": "0193a5b2-...", "examPaperName": "중2 일차함수 단원평가", "examDate": "2026-12-10" }],
  "subjects": [{ "id": "0193a5b2-...", "name": "중2 수학" }],
  "units": [{ "id": "0193a5b2-...", "name": "일차함수", "subjectId": "0193a5b2-..." }],
  "subUnits": [{ "id": "0193a5b2-...", "name": "기울기", "unitId": "0193a5b2-..." }],
  "categories": [{ "id": "0193a5b2-...", "name": "그래프 해석" }],
  "subCategories": [{ "id": "0193a5b2-...", "name": "교점", "categoryId": "0193a5b2-..." }]
}
```

## `PUT /my/wrong-notes/:questionId/review`, `DELETE /my/wrong-notes/:questionId/review`

복습 완료를 표시하거나 해제한다. 이미 그 상태여도 204다. 학원과 강사에게는 보이지 않는다.

- 인증: 필요
- 권한: 학생 (본인)

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `WRONG_NOTE_NOT_FOUND` | 내 오답 노트에 없는 문제 |
