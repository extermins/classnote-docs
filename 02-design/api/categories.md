# 분류 API

서비스가 주는 내용 분류(교과 > 과목 > 세부단원 > 세부분류)와 학원이 만드는 유형 분류(유형 > 세부유형)를 다룬다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /content-categories` | 내용 분류 전체 | 원장, 강사 | SCR-201, SCR-202, SCR-204 |
| `GET /categories` | 유형 분류 전체 | 원장, 강사 | SCR-200, SCR-201, SCR-202, SCR-204 |
| `POST /categories` | 유형 만들기 | 원장, 강사 | SCR-200, SCR-202, SCR-204 |
| `PATCH /categories/:id` | 유형 이름 고치기 | 원장, 강사 | SCR-200 |
| `DELETE /categories/:id` | 유형 지우기 | 원장, 강사 | SCR-200 |
| `POST /categories/:id/sub-categories` | 세부유형 만들기 | 원장, 강사 | SCR-200, SCR-202, SCR-204 |
| `PATCH /sub-categories/:id` | 세부유형 이름 고치기 | 원장, 강사 | SCR-200 |
| `DELETE /sub-categories/:id` | 세부유형 지우기 | 원장, 강사 | SCR-200 |

## `GET /content-categories`

기초 데이터라 모든 학원에 같다. 표시 순서(`sort_order`)대로 준다. 학원은 고칠 수 없다 (FR-029).

- 인증: 필요
- 권한: 원장, 강사

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "name": "수학",
      "subjects": [
        {
          "id": "0193a5b2-...",
          "name": "중2 수학",
          "units": [
            { "id": "0193a5b2-...", "name": "일차함수", "subUnits": [{ "id": "0193a5b2-...", "name": "기울기" }] }
          ]
        }
      ]
    }
  ]
}
```

## `GET /categories`

유형과 세부유형을 이름 가나다순으로 준다. 누가 만들었든 모두 준다 (US-011).

- 인증: 필요
- 권한: 원장, 강사

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "name": "계산",
      "questionCount": 12,
      "canDelete": false,
      "subCategories": [{ "id": "0193a5b2-...", "name": "분수 계산", "questionCount": 0, "canDelete": true }]
    }
  ]
}
```

- `canDelete`: 유형은 쓰는 문제가 없고 세부유형도 없을 때, 세부유형은 쓰는 문제가 없을 때 true다

## `POST /categories`, `POST /categories/:id/sub-categories`

문제 등록 화면에서도 부른다. 만든 것을 그 문제에 바로 지정하는 것은 화면이 한다.

- 인증: 필요
- 권한: 원장, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~20자 |

### 응답 `201`
```json
{ "id": "0193a5b2-...", "name": "계산" }
```

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CATEGORY_NAME_TAKEN` | 학원에 같은 이름의 유형이 있음, 또는 같은 유형 안에 같은 이름의 세부유형이 있음 |

## `PATCH /categories/:id`, `PATCH /sub-categories/:id`

바꾼 이름은 그 유형을 쓰는 문제와 오답 분석에 바로 보인다.

- 인증: 필요
- 권한: 원장, 강사

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~20자 |

### 응답 `200`
`POST`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CATEGORY_NAME_TAKEN` | 만들기와 같다 |

## `DELETE /categories/:id`, `DELETE /sub-categories/:id`

- 인증: 필요
- 권한: 원장, 강사

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `CATEGORY_IN_USE` | 문제에서 쓰고 있음. `details.questionCount` ("12문제에서 사용 중") |
| 409 | `CATEGORY_HAS_SUB_CATEGORIES` | 세부유형이 남은 유형 |
