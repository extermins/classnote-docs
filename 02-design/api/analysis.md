# 오답 분석 API

반이나 학생 하나를 골라 기간 안의 공개된 시험으로 오답률을 묶어 본다 (US-020). 응답은 2초 안에 준다 (NFR-010).

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /analysis/options` | 고를 수 있는 반과 학생 | 원장, 행정직원, 강사 | SCR-310 |
| `GET /analysis` | 오답 분석 | 원장, 행정직원, 강사 | SCR-310 |

## `GET /analysis/options`

- 인증: 필요
- 권한: 원장, 행정직원, 강사

### 응답 `200`
```json
{
  "classes": [{ "id": "0193a5b2-...", "name": "중2 A반", "status": "ACTIVE" }],
  "students": [{ "userId": "0193a5b2-...", "name": "박학생" }]
}
```

- 반은 진행 중인 반과 종료한 반 모두, 학생은 지금 소속 중인 학생만이다. 이메일은 넣지 않는다

## `GET /analysis`

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `classId` | string | 둘 중 하나 | 그 반의 시험을 본 학생 모두 (지금 반에 없는 학생도) |
| query | `studentId` | string | 둘 중 하나 | 그 학생이 학원의 모든 반에서 본 시험 |
| query | `from`, `to` | string | X | `YYYY-MM-DD`, 둘 다 포함. 없으면 오늘까지 최근 3개월 |
| query | `groupBy` | string | X | `UNIT`(처음 값), `SUB_UNIT`, `CATEGORY`, `SUB_CATEGORY`, `DIFFICULTY` |

- 시험 날짜가 기간 안에 있고 결과가 공개된 시험만 센다. 미응시와 칸이 남은 학생은 빠진다
- 같은 문제도 시험마다 따로 센다 (오답 노트와 다르다)

### 응답 `200`
```json
{
  "from": "2026-09-12",
  "to": "2026-12-12",
  "examCount": 6,
  "groups": [
    { "id": "0193a5b2-...", "name": "일차함수", "wrongCount": 42, "gradedCount": 120, "wrongRate": 35 },
    { "id": null, "name": "지정 안 함", "wrongCount": 3, "gradedCount": 20, "wrongRate": 15 }
  ]
}
```

- `wrongRate`: 틀린 수 ÷ 채점된 수, 정수 퍼센트(소수 첫째 자리에서 반올림). 오답률이 높은 순, 같으면 틀린 수가 많은 순이다
- 세부분류나 세부유형이 없는 문제는 `id`가 null인 "지정 안 함"으로 묶는다. 난이도는 `HIGH`, `MEDIUM`, `LOW` 세 묶음이다
- `examCount`가 0이면 `groups`는 빈 배열이고, 화면은 "이 기간에 공개된 시험이 없어요"를 보여 준다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `VALIDATION_FAILED` | `classId`와 `studentId`가 둘 다 있거나 둘 다 없음, `from`이 `to`보다 뒤 |
