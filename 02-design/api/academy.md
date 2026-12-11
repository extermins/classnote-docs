# 학원 API

원장의 학원 설정과, 승인 전 학원의 승인 상태와 다시 제출을 다룬다. 학원 이름은 모든 회원이 `GET /me`의 `membership.academyName`으로 본다.

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /academy` | 학원 정보와 등록증 | 원장 | SCR-101 |
| `PATCH /academy` | 학원 이름 고치기 | 원장 | SCR-101 |
| `GET /academy/application` | 승인 상태, 반려 사유, 제출한 내용 | 승인 전 학원의 원장 | SCR-007, SCR-008 |
| `PUT /academy/application` | 고쳐서 다시 제출 | 반려된 학원의 원장 | SCR-008 |

## `GET /academy`

- 인증: 필요
- 권한: 원장 (승인된 학원)

### 응답 `200`
```json
{
  "id": "0193a5b2-...",
  "name": "한빛수학학원",
  "businessNumber": "1234567891",
  "status": "APPROVED",
  "certificate": {
    "fileName": "학원등록증.pdf",
    "contentType": "application/pdf",
    "url": "https://<버킷>.s3.ap-northeast-2.amazonaws.com/...&X-Amz-Expires=600"
  }
}
```

- `certificate.url`은 서명 URL이다 ([files.md](files.md)). 원장과 관리자만 받는다 (P-021)

## `PATCH /academy`

학원 이름만 고친다. 사업자등록번호와 등록증은 바꿀 수 없다 (FR-011). 고친 이름은 시험지 머리말과 초대에 바로 쓰인다.

- 인증: 필요
- 권한: 원장 (승인된 학원)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~30자 |

### 응답 `200`
`GET /academy`와 같다

## `GET /academy/application`

승인 대기나 반려 상태의 학원을 가진 원장만 부른다. 승인된 뒤에는 409 `ACADEMY_ALREADY_APPROVED`다.

- 인증: 필요
- 권한: 원장 (승인 대기, 반려)

### 응답 `200`
```json
{
  "status": "REJECTED",
  "name": "한빛수학학원",
  "businessNumber": "1234567891",
  "submittedAt": "2026-12-09T01:00:00Z",
  "rejection": {
    "reason": "등록증의 학원 이름이 보이지 않습니다. 선명한 파일로 다시 올려 주세요.",
    "reviewedAt": "2026-12-10T02:00:00Z"
  },
  "certificate": { "fileName": "학원등록증.pdf", "contentType": "application/pdf", "url": "https://..." }
}
```

- `rejection`은 반려 상태일 때만 있고, 가장 최근 반려 기록이다

## `PUT /academy/application`

반려된 학원의 정보를 고쳐 다시 제출한다. 학원은 승인 대기가 되고 제출 시각이 바뀐다 (US-021). 새 등록증을 보내면 이전 파일을 지운다 (P-020).

- 인증: 필요
- 권한: 원장 (반려)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~30자 |
| body | `businessNumber` | string | O | 원장 가입과 같은 규칙 |
| body | `certificateId` | string | X | 새로 올린 등록증 ID. 없으면 지금 파일을 그대로 쓴다 |

### 응답 `200`
`GET /academy/application`과 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `ACADEMY_NOT_REJECTED` | 승인 대기 중이라 고칠 수 없음 (US-021), 또는 이미 승인됨 |
