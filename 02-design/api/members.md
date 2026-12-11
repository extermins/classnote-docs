# 소속 회원과 초대 API

학원의 소속 회원, 내보내기, 초대 보내기, 보낸 초대 목록을 다룬다. 승인 대기·반려된 학원에서는 쓸 수 없다 (403).

| API | 설명 | 권한 | 화면 |
|---|---|---|---|
| `GET /members` | 소속 회원 목록 (이메일 포함) | 원장, 행정직원 | SCR-102 |
| `DELETE /members/:userId` | 학원에서 내보내기 | 원장, 행정직원 | SCR-102 |
| `POST /invitations` | 초대 보내기 (최대 50명) | 원장, 행정직원 | SCR-103 |
| `GET /invitations` | 보낸 초대 목록 | 원장, 행정직원 | SCR-102 |

## `GET /members`

소속 중인 회원만 준다. 역할 순서(원장, 행정직원, 강사, 학생) 다음 이름 가나다순이다.

- 인증: 필요
- 권한: 원장, 행정직원

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| query | `role` | string | X | `OWNER`, `STAFF`, `TEACHER`, `STUDENT` 중 하나만 |

### 응답 `200`
```json
{
  "items": [
    {
      "userId": "0193a5b2-...",
      "name": "박학생",
      "email": "student@example.com",
      "role": "STUDENT",
      "joinedAt": "2026-12-09T01:00:00Z",
      "canRemove": true
    }
  ]
}
```

- `canRemove`: 원장은 원장이 아닌 모두, 행정직원은 강사와 학생만 true다 (FR-018, P-015)

## `DELETE /members/:userId`

소속을 내보냄으로 바꾸고, 그 회원의 반 배정을 모두 해제한다. 수강 종료일은 오늘이다 (FR-102).

- 인증: 필요
- 권한: 원장 (원장 말고 모두), 행정직원 (강사와 학생만)

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 403 | `MEMBER_REMOVE_FORBIDDEN` | 원장을 내보내려 함, 또는 행정직원이 행정직원을 내보내려 함 |
| 404 | `MEMBER_NOT_FOUND` | 소속 중인 회원이 아님 |

## `POST /invitations`

이메일 여러 개를 같은 역할로 초대한다. 문제가 있는 이메일이 섞여 있어도 나머지는 보낸다 (FR-099). 보낸 초대마다 메일을 보낼 목록에 넣는다 (NFR-023).

- 인증: 필요
- 권한: 원장 (행정직원, 강사, 학생), 행정직원 (강사, 학생)

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `emails` | string[] | O | 1~50개. 화면이 줄바꿈과 쉼표로 나눠 보낸다. 같은 이메일은 한 번만 센다 |
| body | `role` | string | O | `STAFF`, `TEACHER`, `STUDENT` |

### 응답 `200`
```json
{
  "sentCount": 12,
  "invalidFormat": ["kim@"],
  "notRegistered": ["new@example.com"],
  "alreadyMember": ["lee@example.com"],
  "alreadyInvited": ["park@example.com"]
}
```

- 다른 학원에 소속된 회원에게도 보낸다. 수락할 수 있는지는 받는 쪽에서 정한다 (US-007)
- 거절됨, 만료됨인 회원에게는 새 초대를 보낸다 (P-013)

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 403 | `INVITATION_ROLE_FORBIDDEN` | 행정직원이 행정직원을 초대하려 함 |

## `GET /invitations`

보낸 초대를 모두 준다. 보낸 날짜가 최근인 것부터다.

- 인증: 필요
- 권한: 원장, 행정직원

### 응답 `200`
```json
{
  "items": [
    {
      "id": "0193a5b2-...",
      "email": "student@example.com",
      "name": "박학생",
      "role": "STUDENT",
      "invitedByName": "이원장",
      "createdAt": "2026-12-09T01:00:00Z",
      "status": "EXPIRED"
    }
  ]
}
```

- `status`: `PENDING`, `ACCEPTED`, `REJECTED`, `EXPIRED`. `EXPIRED`는 저장하지 않고, 대기 중인데 `expiresAt`이 지난 것을 응답할 때 바꾼다
