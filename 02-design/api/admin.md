# 관리자 API

관리자가 원장 가입으로 만든 학원을 승인하거나 반려한다 (US-022). 관리자(`kind=admin`)만 쓴다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /admin/academies` | 상태별 학원 목록 (쪽) | 관리자 | SCR-500 |
| `GET /admin/academies/:id` | 학원 심사 정보 | 관리자 | SCR-501 |
| `POST /admin/academies/:id/approve` | 승인 | 관리자 | SCR-501 |
| `POST /admin/academies/:id/reject` | 사유를 넣어 반려 | 관리자 | SCR-501 |

## `GET /admin/academies`

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `status` | string | X | `PENDING`(처음 값), `APPROVED`, `REJECTED` |
| query | `page`, `size` | number | X | [목록](README.md#목록) |

- 승인 대기는 제출 시각이 오래된 순서다 (P-023). 승인과 반려는 처리한 시각이 최근인 순서다

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "name": "한빛수학학원",
      "businessNumber": "1234567891",
      "status": "PENDING",
      "ownerName": "이원장",
      "submittedAt": "2026-12-09T01:00:00Z"
    }
  ],
  "page": 1,
  "size": 20,
  "total": 3
}
```

## `GET /admin/academies/:id`

### 응답 `200`
```json
{
  "id": "0193a5b2-...",
  "name": "한빛수학학원",
  "businessNumber": "1234567891",
  "status": "PENDING",
  "submittedAt": "2026-12-09T01:00:00Z",
  "owner": { "name": "이원장", "email": "owner@example.com" },
  "certificate": { "fileName": "학원등록증.pdf", "contentType": "application/pdf", "url": "https://...&X-Amz-Expires=600" },
  "sameBusinessNumber": [{ "id": "0193a5b2-...", "name": "한빛수학학원 2관", "status": "APPROVED" }],
  "reviews": [{ "result": "REJECTED", "reason": "등록증이 선명하지 않습니다.", "adminName": "관리자", "createdAt": "2026-12-05T01:00:00Z" }]
}
```

- `sameBusinessNumber`: 같은 사업자등록번호를 쓰는 다른 학원 (P-017)
- `reviews`: 지난 처리 기록, 최근 것부터

## `POST /admin/academies/:id/approve`, `POST /admin/academies/:id/reject`

처리 기록을 남기고, 원장에게 결과 메일을 보낼 목록에 넣는다 (FR-090). 승인하면 원장이 다음에 화면을 열 때 학원 기능을 쓸 수 있다.

### 요청 (반려만)
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `reason` | string | O | 1~200자 |

### 응답 `200`
`GET /admin/academies/:id`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `ACADEMY_NOT_PENDING` | 승인 대기가 아닌 학원 |
