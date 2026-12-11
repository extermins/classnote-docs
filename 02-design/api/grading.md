# 채점 API

채점 표 입력, 미응시 표시, 결과 공개를 다룬다. 상태가 바뀌는 규칙은 [상태 전이](../domain/state-transitions.md)의 "시험"과 "응시"를 따른다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /exams/:id/grading` | 채점 표 | 원장, 강사(담당 반) | SCR-303 |
| `PATCH /exams/:id/grading/cells` | 칸 입력 (여러 칸) | 원장, 강사(담당 반) | SCR-303 |
| `PUT /exams/:id/grading/students/:studentId/absence` | 미응시 표시와 해제 | 원장, 강사(담당 반) | SCR-303 |
| `POST /exams/:id/publish` | 결과 공개 | 원장, 강사(담당 반) | SCR-303 |

- 종료한 반의 시험은 원장만 쓸 수 있다. 강사는 403이다 (FR-103)
- 같은 칸을 두 사람이 동시에 고치면 마지막에 저장한 값이 남는다

## `GET /exams/:id/grading`

채점 전이면 시험 날짜에 수강 중인 학생으로, 채점을 시작했으면 확정된 대상 학생으로 표를 만든다. 학생은 이름 가나다순이다.

- 인증: 필요
- 권한: 원장, 강사(담당 반)

### 응답 `200`
```json
{
  "exam": {
    "id": "0193a5b2-...",
    "examPaperName": "중2 일차함수 단원평가",
    "className": "중2 A반",
    "examDate": "2026-12-10",
    "status": "GRADING",
    "publishedAt": null,
    "lastGradedBy": { "id": "0193a5b2-...", "name": "김선생" },
    "lastGradedAt": "2026-12-10T08:00:00Z"
  },
  "canGradeNow": true,
  "questions": [
    { "examPaperQuestionId": "0193a5b2-...", "number": 1, "points": 5, "type": "MULTIPLE", "correctChoices": [2], "answer": null }
  ],
  "students": [
    {
      "studentId": "0193a5b2-...",
      "name": "박학생",
      "isAbsent": false,
      "cells": { "0193a5b2-...": true },
      "score": 5
    }
  ],
  "emptyCount": 12
}
```

- `canGradeNow`: 오늘이 시험 날짜와 같거나 뒤. false면 "3월 10일부터 채점할 수 있어요"를 보여 준다
- `cells`: 시험지 문제 ID → 맞음(true) 또는 틀림(false). 없는 칸은 비어 있다
- `emptyCount`: 응시 학생의 비어 있는 칸 수. 0이고 공개 전이면 공개할 수 있다

## `PATCH /exams/:id/grading/cells`

칸을 입력할 때마다 보낸다. 화면은 짧은 시간 안의 입력을 모아 한 번에 보내도 된다. "비어 있는 칸을 모두 맞음으로"도 이것으로 보낸다.

- 인증: 필요
- 권한: 원장, 강사(담당 반)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `cells` | object[] | O | 1~500칸 |
| body | `cells[].studentId` | string | O | 대상 학생 |
| body | `cells[].examPaperQuestionId` | string | O | 이 시험지의 문제 |
| body | `cells[].isCorrect` | boolean, null | O | 맞음, 틀림, 또는 비우기(null) |

- 처음 입력이면 그때의 대상 학생으로 응시 행을 모두 만들어 대상 학생을 확정한다 (FR-060). 한 트랜잭션이다
- 입력한 칸과 미응시가 모두 없어지면 응시 행을 지워 채점 전으로 돌아간다
- 마지막으로 채점한 사람과 시각을 바꾼다. 공개한 뒤에 고치면 학생의 결과와 오답 노트에 바로 반영되고 메일은 보내지 않는다

### 응답 `200`
```json
{
  "status": "GRADING",
  "students": [{ "studentId": "0193a5b2-...", "cells": { "0193a5b2-...": true }, "score": 10 }],
  "emptyCount": 11
}
```

- `students`에는 이번 요청으로 바뀐 학생만 들어간다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `GRADING_CELL_INVALID` | 대상 학생이 아니거나 이 시험지의 문제가 아님 |
| 409 | `GRADING_BEFORE_EXAM_DATE` | 시험 날짜 전. `details.examDate` |
| 409 | `GRADING_STUDENT_ABSENT` | 미응시 학생의 칸 |
| 409 | `GRADING_CANNOT_CLEAR` | 공개한 뒤 칸을 비우려 함. 맞음과 틀림 사이로만 바꿀 수 있다 |

## `PUT /exams/:id/grading/students/:studentId/absence`

미응시로 표시하면 그 학생의 칸을 지운다. 칸이 있으면 화면이 먼저 "입력한 채점 결과가 지워져요"를 확인한다. 처음 입력이면 칸 입력처럼 대상 학생을 확정한다.

- 인증: 필요
- 권한: 원장, 강사(담당 반)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `isAbsent` | boolean | O | true 미응시, false 응시 |

### 응답 `200`
`PATCH /exams/:id/grading/cells`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `GRADING_CELL_INVALID` | 대상 학생이 아님 |
| 409 | `GRADING_BEFORE_EXAM_DATE` | 시험 날짜 전 |
| 409 | `GRADING_CANNOT_MARK_ABSENT` | 공개한 뒤 응시를 미응시로 바꾸려 함. 미응시를 응시로 바꾸는 것은 된다 |

## `POST /exams/:id/publish`

결과를 공개하고, 응시 학생마다 결과 메일을 보낼 목록에 넣는다 (FR-105, NFR-023). 확인 창("학생 12명에게 결과가 공개되고 이메일이 가요")의 숫자는 채점 표에서 계산한다.

- 인증: 필요
- 권한: 원장, 강사(담당 반)

### 응답 `200`
```json
{ "publishedAt": "2026-12-11T09:00:00Z", "notifiedCount": 12 }
```

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `EXAM_NOT_GRADED` | 채점 전 (입력한 칸이 없음) |
| 409 | `GRADING_INCOMPLETE` | 응시 학생의 빈칸이 남음. `details.emptyCount` |
| 409 | `EXAM_ALREADY_PUBLISHED` | 이미 공개함 |
