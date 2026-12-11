# 인증 API

가입, 로그인, 토큰 갱신, 로그아웃, 비밀번호를 다룬다. 흐름과 보안 규칙은 [인증 흐름](../auth/auth-flow.md)을 따른다. 확인 코드 규칙은 P-002~P-006이다.

| API | 설명 | 인증 | 화면 |
|---|---|---|---|
| `POST /auth/signup/code` | 가입 확인 코드 보내기 | 불필요 | SCR-002, SCR-003, SCR-009 |
| `POST /auth/signup` | 일반 가입 | 불필요 | SCR-002 |
| `POST /auth/signup/owner` | 원장 가입 | 불필요 | SCR-003 |
| `POST /auth/login` | 로그인 | 불필요 | SCR-001 |
| `POST /auth/refresh` | access token 갱신 | 쿠키 | 모든 화면 |
| `POST /auth/logout` | 로그아웃 | 쿠키 | 모든 화면 |
| `POST /auth/password` | 비밀번호 변경 | 필요 + 쿠키 | SCR-005 |
| `POST /auth/password-reset/code` | 재설정 확인 코드 보내기 | 불필요 | SCR-004 |
| `POST /auth/password-reset/verify` | 재설정 코드 확인 | 불필요 | SCR-004 |
| `POST /auth/password-reset` | 새 비밀번호 저장 | 불필요 | SCR-004 |
| `POST /auth/social/:provider/start` | 소셜 로그인·연결 시작 (선택) | 불필요, 연결은 필요 | SCR-001, SCR-005 |
| `GET /auth/social/:provider/callback` | 소셜 제공자에서 돌아옴 (선택) | 불필요 | |
| `GET /auth/social/pending` | 소셜 가입 중인 정보 (선택) | 가입 쿠키 | SCR-009 |
| `POST /auth/social/signup` | 소셜 가입 (선택) | 가입 쿠키 | SCR-009 |

**로그인이 되는 응답**

가입, 로그인, 갱신은 성공하면 아래 본문과 refresh token 쿠키(`Set-Cookie`)를 준다. 쿠키 속성은 인증 흐름의 "토큰과 쿠키"를 따른다.

```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiJ9...",
  "expiresIn": 900
}
```

- `expiresIn`은 access token이 끝나기까지 남은 초다. 프론트는 끝나기 1분 전에 갱신한다
- 로그인한 사람의 정보와 시작 화면은 이어서 `GET /me`([me.md](me.md))로 정한다

## `POST /auth/signup/code`

가입할 이메일로 6자리 확인 코드를 보낸다. 다시 보내면 이전 코드는 쓸 수 없다.

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | 이메일 형식 |

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 409 | `USER_EMAIL_TAKEN` | 이미 가입된 이메일 (P-001). 로그인이나 비밀번호 재설정을 안내한다 |
| 429 | `EMAIL_CODE_TOO_SOON` | 받은 지 60초가 안 됨 (P-003) |
| 429 | `EMAIL_CODE_DAILY_LIMIT` | 이 이메일로 24시간 동안 10개를 받음 (P-004) |
| 429 | `EMAIL_CODE_IP_LIMIT` | 이 IP에서 1시간 동안 20번 요청함 (P-005) |
| 503 | `MAIL_SEND_FAILED` | 메일을 보내지 못함. P-004의 개수에 세지 않는다 (NFR-022) |

## `POST /auth/signup`

확인 코드를 확인하고 회원을 만든다. 로그인 상태 유지를 고르지 않은 것처럼 로그인된다 (US-001).

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | 코드를 받은 이메일 |
| body | `code` | string | O | 숫자 6자리 |
| body | `password` | string | O | 8자 이상, 영문과 숫자를 모두 포함 |
| body | `name` | string | O | 1~20자 |

- 비밀번호 확인 칸은 화면에서만 비교하고 보내지 않는다

### 응답 `201`
위의 "로그인이 되는 응답"

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `EMAIL_CODE_MISMATCH` | 코드가 틀림. `details.remainingAttempts` (P-002) |
| 409 | `EMAIL_CODE_EXPIRED` | 코드가 없거나, 10분이 지났거나, 이미 썼거나, 새 코드를 받음 |
| 409 | `EMAIL_CODE_LOCKED` | 5번 틀려서 쓸 수 없음. 새 코드를 받는다 (P-002) |
| 409 | `USER_EMAIL_TAKEN` | 코드를 받은 뒤 같은 이메일이 먼저 가입됨 |

## `POST /auth/signup/owner`

회원, 학원(승인 대기), 원장 소속을 한 번에 만든다. 하나라도 실패하면 아무것도 만들지 않는다 (US-002).

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email`, `code`, `password`, `name` | | O | `POST /auth/signup`과 같다 |
| body | `academyName` | string | O | 1~30자 |
| body | `businessNumber` | string | O | 숫자 10자리, 하이픈은 있어도 된다. 마지막 자리 검사를 한다 (FR-003). 숫자만 저장한다 |
| body | `certificateId` | string | O | 먼저 올린 학원 등록증 ID ([files.md](files.md)) |

### 응답 `201`
위의 "로그인이 되는 응답"

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `EMAIL_CODE_MISMATCH` | `POST /auth/signup`과 같다 |
| 400 | `VALIDATION_FAILED` | 사업자등록번호 검사가 맞지 않거나 등록증 ID를 쓸 수 없음 (`fields`) |
| 409 | `EMAIL_CODE_EXPIRED`, `EMAIL_CODE_LOCKED`, `USER_EMAIL_TAKEN` | `POST /auth/signup`과 같다 |

## `POST /auth/login`

회원과 관리자가 함께 쓴다 (FR-091). 확인 순서는 인증 흐름의 "1. 로그인"을 따른다.

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | |
| body | `password` | string | O | |
| body | `remember` | boolean | X | 로그인 상태 유지. 처음 값 false |

### 응답 `200`
위의 "로그인이 되는 응답"

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 401 | `AUTH_LOGIN_FAILED` | 이메일이나 비밀번호가 맞지 않음. 무엇이 틀렸는지 알리지 않는다 (P-001) |
| 429 | `AUTH_IP_BLOCKED` | 이 IP의 로그인이 막힘 (P-008) |
| 429 | `AUTH_ACCOUNT_LOCKED` | 계정이 15분 동안 잠김. 재설정을 안내한다 (P-007, P-009) |

## `POST /auth/refresh`

refresh token 쿠키를 회전하고 새 access token을 준다. `Origin`이 `app` 주소가 아니면 403이다.

- 인증: refresh token 쿠키

### 응답 `200`
위의 "로그인이 되는 응답"

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 401 | `AUTH_REFRESH_INVALID` | 쿠키가 없거나, 찾을 수 없거나, 없앴거나, 만료됨. 회전하고 10초가 지난 토큰이 다시 오면 그 묶음을 모두 없앤다 |
| 409 | `AUTH_REFRESH_GRACE` | 회전하고 10초 안에 같은 토큰이 다시 옴. 새 쿠키로 한 번 더 갱신한다 |

## `POST /auth/logout`

이 기기의 refresh token 묶음을 없애고 쿠키를 지운다. 쿠키가 없거나 쓸 수 없어도 204다.

- 인증: refresh token 쿠키

### 응답 `204`

## `POST /auth/password`

현재 비밀번호를 확인하고 바꾼다. 이 기기를 뺀 모든 기기에서 로그아웃된다 (US-005). `/auth` 아래라서 쿠키로 이 기기를 안다.

- 인증: 필요 (회원) + refresh token 쿠키

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `currentPassword` | string | O | |
| body | `newPassword` | string | O | 가입과 같은 규칙 |

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `AUTH_PASSWORD_MISMATCH` | 현재 비밀번호가 틀림. 로그인처럼 연속 실패로 센다 (P-007) |
| 409 | `AUTH_PASSWORD_NOT_SET` | 소셜로만 가입해 비밀번호가 없음. 재설정으로 만든다 |
| 429 | `AUTH_ACCOUNT_LOCKED` | 계정이 잠김 |

## `POST /auth/password-reset/code`

재설정 확인 코드를 보낸다. 가입하지 않은 이메일이면 알려 준다 (P-001).

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | |

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 404 | `USER_EMAIL_NOT_FOUND` | 가입되지 않은 이메일. 가입 화면으로 가는 버튼을 보여 준다. 관리자 이메일도 이것이다 |
| 429 | `EMAIL_CODE_TOO_SOON`, `EMAIL_CODE_DAILY_LIMIT`, `EMAIL_CODE_IP_LIMIT` | 가입 코드와 같다 |
| 503 | `MAIL_SEND_FAILED` | 가입 코드와 같다 |

## `POST /auth/password-reset/verify`

코드가 맞는지만 확인한다. 사용 처리는 하지 않는다. 틀리면 P-002의 횟수에 센다.

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | |
| body | `code` | string | O | 숫자 6자리 |

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `EMAIL_CODE_MISMATCH` | 코드가 틀림 |
| 409 | `EMAIL_CODE_EXPIRED`, `EMAIL_CODE_LOCKED` | 가입과 같다 |

## `POST /auth/password-reset`

코드를 다시 확인해 사용 처리하고 비밀번호를 바꾼다. 모든 기기에서 로그아웃되고 계정 잠금이 풀린다 (P-009). 로그인시키지 않는다 (US-004).

- 인증: 불필요

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `email` | string | O | |
| body | `code` | string | O | |
| body | `newPassword` | string | O | 가입과 같은 규칙 |

### 응답 `204`

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `EMAIL_CODE_MISMATCH` | 코드가 틀림 |
| 409 | `EMAIL_CODE_EXPIRED` | 확인한 뒤 10분이 지남. "코드가 만료됐어요. 다시 받아 주세요"와 함께 이메일 입력 단계로 간다 |
| 409 | `EMAIL_CODE_LOCKED` | 5번 틀림 |

## 소셜 로그인 (선택, FR-005~FR-008)

`:provider`는 `kakao` 또는 `google`이다. 흐름은 인증 흐름의 "4. 소셜 로그인"을 따른다.

### `POST /auth/social/:provider/start`

제공자 로그인 주소를 만들고 `state`·PKCE 쿠키(`SameSite=Lax`, 10분)를 준다. 프론트는 받은 주소로 이동한다.

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `mode` | string | O | `LOGIN`(로그인과 가입) 또는 `LINK`(내 정보에서 연결, access token 필요) |

응답 `200`: `{ "url": "https://kauth.kakao.com/oauth/authorize?..." }`

### `GET /auth/social/:provider/callback`

제공자가 브라우저를 보내는 주소다. JSON이 아니라 `app` 화면으로 이동(302)시킨다.

| 결과 | 이동하는 곳 |
|---|---|
| 연결된 회원이 있음 | `/` (refresh token 쿠키를 준다. 로그인 상태 유지를 고르지 않은 것과 같다) |
| 연결된 회원이 없음 | `/signup/social` (가입 쿠키, 10분) |
| 연결(`LINK`) 성공 | `/me` |
| 실패 | 로그인은 `/login?error=<코드>`, 연결은 `/me?error=<코드>` |

실패 코드: `SOCIAL_AUTH_FAILED`(취소하거나 제공자 오류), `SOCIAL_ACCOUNT_TAKEN`(다른 회원에게 연결된 소셜 계정)

### `GET /auth/social/pending`

가입 쿠키에 담긴 정보를 준다. 쿠키가 없거나 10분이 지났으면 401 `SOCIAL_SIGNUP_EXPIRED`다.

```json
{
  "provider": "KAKAO",
  "email": "user@example.com",
  "emailVerified": true
}
```

- `emailVerified`가 false이거나 `email`이 없으면 이메일을 직접 입력하고 `POST /auth/signup/code`로 코드를 받는다 (P-010)

### `POST /auth/social/signup`

가입 쿠키와 입력한 정보로 회원을 만든다. `owner`가 있으면 원장 가입이다 (FR-006).

| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `name` | string | O | 1~20자 |
| body | `email` | string | X | 제공자 이메일이 인증되지 않았을 때 직접 입력한 이메일 |
| body | `code` | string | X | `email`을 보냈으면 필수 |
| body | `owner` | object | X | `academyName`, `businessNumber`, `certificateId`. 원장 가입과 같은 규칙 |

응답 `201`: 위의 "로그인이 되는 응답"

| 상태 | 코드 | 상황 |
|---|---|---|
| 401 | `SOCIAL_SIGNUP_EXPIRED` | 가입 쿠키가 없거나 10분이 지남. 처음부터 다시 한다 |
| 409 | `USER_EMAIL_TAKEN` | 이미 가입된 이메일. 자동으로 연결하지 않고, 이메일로 로그인한 뒤 내 정보에서 연결하라고 안내한다 (FR-007, P-011) |
| 400, 409 | 확인 코드 에러 | 일반 가입과 같다 |
