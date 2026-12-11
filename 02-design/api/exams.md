# 시험 API

시험 배정, 목록, 날짜 고치기, 삭제, 시험 결과를 다룬다. 채점은 [grading.md](grading.md)에 있다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /exams` | 시험 목록 (쪽) | 원장, 행정직원, 강사 | SCR-300 |
| `POST /exams` | 시험 배정 (반마다 하나씩) | 원장, 강사(담당 반) | SCR-301 |
| `GET /exams/:id` | 시험과 대상 학생 | 원장, 행정직원, 강사 | SCR-302 |
| `PATCH /exams/:id` | 시험 날짜 고치기 | 원장, 강사(담당 반) | SCR-302 |
| `DELETE /exams/:id` | 시험 삭제 | 원장, 강사(담당 반) | SCR-302 |
| `GET /exams/:id/results` | 시험 결과 (점수, 등수, 정답률) | 원장, 행정직원, 강사 | SCR-304 |

**시험 상태** (`status`, 저장하지 않고 계산한다)

| 값 | 뜻 |
|---|---|
| `NOT_GRADED` | 채점 전. 응시 행이 없다 |
| `GRADING` | 채점 중. 응시 행이 있고 공개하지 않았다 |
| `PUBLISHED` | 결과 공개 (`published_at`이 있다) |

## `GET /exams`

종료한 반을 포함해 학원의 모든 시험을 준다. 시험 날짜가 최근인 것부터다.

- 인증: 필요
- 권한: 원장, 행정직원, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `page`, `size` | number | X | [목록](README.md#목록) |
| query | `classId` | string | X | 반으로 골라 보기 |
| query | `status` | string | X | 상태로 골라 보기 |

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "examPaper": { "id": "0193a5b2-...", "name": "중2 일차함수 단원평가" },
      "class": { "id": "0193a5b2-...", "name": "중2 A반", "status": "ACTIVE" },
      "examDate": "2026-12-10",
      "targetCount": 18,
      "status": "GRADING",
      "canEdit": true
    }
  ],
  "page": 1,
  "size": 20,
  "total": 57
}
```

- `targetCount`: 채점 전이면 시험 날짜에 수강 중인 학생 수, 채점을 시작했으면 확정된 대상 학생 수
- 시험 날짜에 수강 중: 수강 시작일 ≤ 시험 날짜 < 수강 종료일 (종료일이 없으면 시작일만 본다). 종료일 당일에는 수강하지 않는다 ([데이터 정책](../database/data-policy.md))

## `POST /exams`

고른 반마다 시험을 하나씩 만든다. 하나라도 만들 수 없으면 아무것도 만들지 않는다.

- 인증: 필요
- 권한: 원장 (진행 중인 모든 반), 강사 (진행 중인 담당 반)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `examPaperId` | string | O | 이 학원의 시험지 |
| body | `classIds` | string[] | O | 1개 이상 |
| body | `examDate` | string | O | `YYYY-MM-DD`. 지난 날짜도 된다 |

- 응시 방식은 늘 `PAPER`라서 받지 않는다 (FR-057)

### 응답 `201`
```json
{ "items": [{ "id": "0193a5b2-...", "classId": "0193a5b2-..." }] }
```

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 403 | `EXAM_CLASS_FORBIDDEN` | 강사가 담당하지 않는 반을 고름 |
| 409 | `CLASS_ENDED` | 종료한 반을 고름 |

## `GET /exams/:id`

- 인증: 필요
- 권한: 원장, 행정직원, 강사

### 응답 `200`
```json
{
  "id": "0193a5b2-...",
  "examPaper": { "id": "0193a5b2-...", "name": "중2 일차함수 단원평가", "questionCount": 20, "totalPoints": 100 },
  "class": { "id": "0193a5b2-...", "name": "중2 A반", "status": "ACTIVE" },
  "examDate": "2026-12-10",
  "mode": "PAPER",
  "status": "GRADING",
  "targets": [{ "userId": "0193a5b2-...", "name": "박학생" }],
  "targetCount": 18,
  "publishedAt": null,
  "lastGradedBy": { "id": "0193a5b2-...", "name": "김선생" },
  "lastGradedAt": "2026-12-10T08:00:00Z",
  "createdBy": { "id": "0193a5b2-...", "name": "김선생" },
  "canEdit": true,
  "canDelete": true,
  "canGrade": true
}
```

- `targets`는 이름 가나다순이다. 이메일은 넣지 않는다
- `canEdit`: 원장이거나 담당 강사. `canDelete`: `canEdit`이고 공개 전. `canGrade`: 원장이거나, 진행 중인 반의 담당 강사 (FR-103)

## `PATCH /exams/:id`

시험 날짜만 고친다. 시험지와 반은 바꿀 수 없다 (US-016).

- 인증: 필요
- 권한: 원장, 강사(담당 반)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `examDate` | string | O | `YYYY-MM-DD` |

### 응답 `200`
`GET /exams/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `EXAM_TARGETS_WOULD_CHANGE` | 채점을 시작한 시험인데 새 날짜의 수강 학생이 확정된 대상 학생과 다름 (FR-061) |

## `DELETE /exams/:id`

입력한 채점 결과도 함께 지운다. 그 시험지에 채점을 시작한 다른 시험이 없으면 시험지 잠금이 풀린다.

- 인증: 필요
- 권한: 원장, 강사(담당 반)

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `EXAM_PUBLISHED` | 결과를 공개한 시험 |

## `GET /exams/:id/results`

결과를 공개한 시험만 열 수 있다. 공개 전에는 채점 화면에서 점수를 본다 (US-020).

- 인증: 필요
- 권한: 원장, 행정직원, 강사

### 응답 `200`
```json
{
  "exam": { "id": "0193a5b2-...", "examPaperName": "중2 일차함수 단원평가", "className": "중2 A반", "examDate": "2026-12-10", "totalPoints": 100 },
  "average": 72.4,
  "takenCount": 17,
  "questions": [{ "number": 1, "points": 5, "correctRate": 88 }],
  "students": [
    { "studentId": "0193a5b2-...", "name": "박학생", "status": "TAKEN", "score": 95, "rank": 1 },
    { "studentId": "0193a5b2-...", "name": "최학생", "status": "ABSENT", "score": null, "rank": null }
  ]
}
```

- `status`: `TAKEN`(응시, 칸이 모두 채워짐), `ABSENT`(미응시), `INCOMPLETE`(공개 뒤 응시로 바꾸고 아직 칸이 남음). `TAKEN`만 점수, 등수, 평균, 정답률에 들어간다
- 학생 순서: 점수가 높은 순, 같은 점수는 같은 등수이고 다음 등수는 건너뛴다(1, 2, 2, 4등). 그 아래 `INCOMPLETE`, `ABSENT`
- `average`는 소수 둘째 자리에서 반올림한 값, `correctRate`는 정수 퍼센트(소수 첫째 자리에서 반올림)다
- 학원에서 내보낸 학생도 결과에 남는다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `EXAM_NOT_PUBLISHED` | 공개 전의 시험 |
