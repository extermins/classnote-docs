# 내 정보 API

로그인한 회원 본인의 정보, 받은 초대, 소셜 계정 연결을 다룬다. 소속이 없거나 학원이 승인 전이어도 쓸 수 있다 (FR-088).

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /me` | 내 정보와 소속 | 회원, 관리자 | 모든 화면 |
| `PATCH /me` | 이름 고치기 | 회원 | SCR-005 |
| `GET /me/invitations` | 받은 초대 목록 | 회원 | SCR-005, SCR-006 |
| `POST /me/invitations/:id/accept` | 초대 수락 | 회원 | SCR-005, SCR-006 |
| `POST /me/invitations/:id/reject` | 초대 거절 | 회원 | SCR-005, SCR-006 |
| `DELETE /me/social-accounts/:provider` | 소셜 계정 연결 해제 (선택) | 회원 | SCR-005 |

## `GET /me`

로그인하거나 페이지를 열 때 부른다. 프론트는 이 응답으로 시작 화면과 메뉴를 정한다 ([화면 흐름](../screens/screen-flow.md)).

- 인증: 필요
- 권한: 회원, 관리자

### 응답 `200`
회원:
```json
{
  "kind": "member",
  "id": "0193a5b2-...",
  "email": "teacher@example.com",
  "name": "김선생",
  "hasPassword": true,
  "socialAccounts": ["KAKAO"],
  "membership": {
    "academyId": "0193a5b2-...",
    "academyName": "한빛수학학원",
    "role": "TEACHER",
    "academyStatus": "APPROVED"
  }
}
```

관리자:
```json
{ "kind": "admin", "id": "0193a5b2-...", "email": "admin@example.com", "name": "관리자" }
```

- `membership`은 소속 중인 학원이 없으면 `null`이다
- `role`: `OWNER`, `STAFF`, `TEACHER`, `STUDENT`. `academyStatus`: `PENDING`, `APPROVED`, `REJECTED`
- 시작 화면: 관리자는 SCR-500, `membership`이 없으면 SCR-006, 학원이 승인 전이면 SCR-007, 그 밖에는 역할의 첫 메뉴

## `PATCH /me`

이름을 고친다. 이름이 나오는 모든 화면에 바로 반영된다 (US-005).

- 인증: 필요
- 권한: 회원

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~20자 |

### 응답 `200`
`GET /me`와 같다

## `GET /me/invitations`

대기 중이고 만료되지 않은 초대만 준다 (P-014). 받은 날짜가 최근인 것부터다.

- 인증: 필요
- 권한: 회원

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "academyName": "한빛수학학원",
      "role": "STUDENT",
      "invitedByName": "이원장",
      "createdAt": "2026-12-09T01:00:00Z",
      "expiresAt": "2026-12-16T01:00:00Z",
      "canAccept": true
    }
  ]
}
```

- `canAccept`는 소속 중인 학원이 있으면 false다. 화면은 [수락] 대신 현재 소속된 학원이 있다는 안내를 보여 준다 (FR-084)
- "3일 뒤 만료"는 화면이 `expiresAt`으로 계산한다

## `POST /me/invitations/:id/accept`

초대받은 역할로 소속된다. 같은 학원에서 내보내졌던 회원이면 그 소속이 다시 소속 중이 되고 역할은 새 초대를 따른다 ([상태 전이](../domain/state-transitions.md)).

- 인증: 필요
- 권한: 회원, 초대를 받은 본인

### 응답 `200`
`GET /me`와 같다

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `INVITATION_NOT_PENDING` | 이미 수락하거나 거절한 초대 |
| 409 | `INVITATION_EXPIRED` | 보내고 7일이 지남 (P-012) |
| 409 | `MEMBERSHIP_ALREADY_EXISTS` | 이미 소속 중인 학원이 있음. 다른 초대를 먼저 수락한 경우도 이것이다 (FR-084) |

## `POST /me/invitations/:id/reject`

초대를 거절한다. 학원에 따로 알리지 않는다 (US-008).

- 인증: 필요
- 권한: 회원, 초대를 받은 본인

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `INVITATION_NOT_PENDING`, `INVITATION_EXPIRED` | 수락과 같다 |

## `DELETE /me/social-accounts/:provider`

소셜 계정 연결을 해제한다 (선택, FR-008). 연결은 `POST /auth/social/:provider/start`의 `LINK`로 한다 ([auth.md](auth.md)).

- 인증: 필요
- 권한: 회원

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `SOCIAL_ACCOUNT_NOT_FOUND` | 연결되지 않은 제공자 |
| 409 | `SOCIAL_LAST_LOGIN_METHOD` | 비밀번호가 없고 연결이 이것 하나뿐. 재설정으로 비밀번호를 먼저 만든다 (P-032) |
