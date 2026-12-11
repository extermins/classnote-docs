# 반 API

반, 담당 강사, 수강 학생을 다룬다. 반 화면의 강사·학생에는 이메일을 넣지 않는다 (NFR-016).

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /classes` | 반 목록 | 원장, 행정직원, 강사 | SCR-110 |
| `POST /classes` | 반 만들기 | 원장, 행정직원 | SCR-110 |
| `GET /classes/:id` | 반과 강사·학생 | 원장, 행정직원, 강사 | SCR-111 |
| `PATCH /classes/:id` | 반 이름 고치기 | 원장, 행정직원 | SCR-111 |
| `POST /classes/:id/end` | 반 종료 | 원장, 행정직원 | SCR-111 |
| `POST /classes/:id/reopen` | 반 다시 열기 | 원장, 행정직원 | SCR-111 |
| `POST /classes/:id/teachers` | 담당 강사 배정 | 원장, 행정직원 | SCR-111 |
| `DELETE /classes/:id/teachers/:userId` | 담당 강사 해제 | 원장, 행정직원 | SCR-111 |
| `POST /classes/:id/students` | 학생 배정 (여러 명) | 원장, 행정직원 | SCR-111 |
| `DELETE /classes/:id/students/:userId` | 학생 배정 해제 | 원장, 행정직원 | SCR-111 |

## `GET /classes`

이름 가나다순이다.

- 인증: 필요
- 권한: 원장, 행정직원, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `status` | string | X | `ACTIVE`(처음 값) 또는 `ENDED`(종료된 반 보기) |

### 응답 `200`
```json
{
  "items": [
    { "id": "0193a5b2-...", "name": "중2 A반", "status": "ACTIVE", "teacherCount": 2, "studentCount": 18, "isMyClass": true }
  ]
}
```

- `isMyClass`: 내가 담당 강사인 반. 강사의 시험 배정과 채점에 쓴다

## `POST /classes`

- 인증: 필요
- 권한: 원장, 행정직원

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~30자 |

### 응답 `201`
`GET /classes/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CLASS_NAME_TAKEN` | 진행 중인 반에 같은 이름이 있음 |

## `GET /classes/:id`

- 인증: 필요
- 권한: 원장, 행정직원, 강사

### 응답 `200`
```json
{
  "id": "0193a5b2-...",
  "name": "중2 A반",
  "status": "ACTIVE",
  "endedAt": null,
  "teachers": [{ "userId": "0193a5b2-...", "name": "김선생" }],
  "students": [{ "userId": "0193a5b2-...", "name": "박학생", "startDate": "2026-12-01" }],
  "canEdit": true
}
```

- 강사와 학생은 지금 배정된 사람만, 이름 가나다순이다
- `canEdit`: 원장과 행정직원이면 true다. 종료한 반은 이름 고치기와 다시 열기만 된다

## `PATCH /classes/:id`

- 인증: 필요
- 권한: 원장, 행정직원

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~30자 |

### 응답 `200`
`GET /classes/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CLASS_NAME_TAKEN` | 진행 중인 다른 반과 이름이 같음 (종료한 반의 이름은 겹쳐도 된다) |

## `POST /classes/:id/end`

남은 배정을 모두 해제하고(수강 종료일은 오늘) 반을 종료한다 (FR-103).

- 인증: 필요
- 권한: 원장, 행정직원

### 응답 `200`
`GET /classes/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CLASS_ALREADY_ENDED` | 이미 종료함 |

## `POST /classes/:id/reopen`

해제된 배정은 돌아오지 않는다.

- 인증: 필요
- 권한: 원장, 행정직원

### 응답 `200`
`GET /classes/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CLASS_NOT_ENDED` | 진행 중인 반 |
| 409 | `CLASS_NAME_TAKEN` | 진행 중인 반과 이름이 같음. 이름을 먼저 바꾸라고 안내한다 |

## `POST /classes/:id/teachers`, `POST /classes/:id/students`

강사나 학생을 배정한다. 이미 배정된 사람은 건너뛴다. 학생은 오늘이 수강 시작일이다. 해제했던 학생을 다시 배정하면 새 수강이 생긴다.

- 인증: 필요
- 권한: 원장, 행정직원

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `userIds` | string[] | O | 1~100명. 그 학원에 소속 중인 강사(강사 배정) 또는 학생(학생 배정) |

### 응답 `200`
`GET /classes/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `CLASS_ASSIGNEE_INVALID` | 소속 중인 그 역할의 회원이 아닌 사람이 섞임. `details.userIds` |
| 409 | `CLASS_ENDED` | 종료한 반 |

## `DELETE /classes/:id/teachers/:userId`, `DELETE /classes/:id/students/:userId`

학생은 오늘이 수강 종료일이 된다. 종료일 당일에는 수강하지 않으므로, 오늘과 그 뒤 날짜의 채점 전 시험에서 대상 학생이 빠진다 (FR-060, [데이터 정책](../database/data-policy.md)).

- 인증: 필요
- 권한: 원장, 행정직원

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `CLASS_ASSIGNMENT_NOT_FOUND` | 배정되지 않은 사람 |
