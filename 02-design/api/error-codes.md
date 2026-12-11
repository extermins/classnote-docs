# 에러 코드

모든 에러 코드를 모은다. 형식은 `<리소스>_<상황>`이고 대문자다. 응답 모양과 상태 코드의 기준은 [공통 규칙](README.md#에러-응답)에 있다. 새 코드를 만들면 이 표에도 넣는다.

## 공통
| 상태 | 코드 | 상황 | 화면 |
|---|---|---|---|
| 400 | `VALIDATION_FAILED` | 입력 검사 실패. `fields`에 칸마다 이유 | 칸 옆에 보여 준다 |
| 401 | `AUTH_REQUIRED` | access token이 없거나 만료됨 | 갱신하고 다시 보낸다. 갱신도 401이면 로그인 화면 |
| 403 | `FORBIDDEN` | 역할이나 범위 때문에 쓸 수 없음, 또는 `Origin`이 `app` 주소가 아님 | SCR-900 |
| 403 | `MEMBERSHIP_REQUIRED` | 소속 중인 학원이 없음 (내보내진 경우 포함) | SCR-006으로 간다 |
| 403 | `ACADEMY_NOT_APPROVED` | 학원이 승인 대기이거나 반려됨 | SCR-007로 간다 |
| 404 | `NOT_FOUND` | 없거나 다른 학원의 것 (아래 리소스별 코드가 없을 때) | SCR-901 |
| 500 | `INTERNAL_ERROR` | 서버 오류 | 잠시 뒤 다시 하라는 안내 |

## 인증과 확인 코드
| 상태 | 코드 | 상황 | 근거 |
|---|---|---|---|
| 400 | `EMAIL_CODE_MISMATCH` | 확인 코드가 틀림. `details.remainingAttempts` | P-002 |
| 409 | `EMAIL_CODE_EXPIRED` | 코드가 없거나, 10분이 지났거나, 썼거나, 새 코드를 받음 | US-001 |
| 409 | `EMAIL_CODE_LOCKED` | 5번 틀려 쓸 수 없음 | P-002 |
| 429 | `EMAIL_CODE_TOO_SOON` | 받은 지 60초가 안 됨 | P-003 |
| 429 | `EMAIL_CODE_DAILY_LIMIT` | 같은 이메일로 24시간에 10개 | P-004 |
| 429 | `EMAIL_CODE_IP_LIMIT` | 같은 IP에서 1시간에 20번 | P-005 |
| 503 | `MAIL_SEND_FAILED` | 확인 코드 메일을 보내지 못함 | NFR-022 |
| 409 | `USER_EMAIL_TAKEN` | 이미 가입된 이메일 | P-001, P-011 |
| 404 | `USER_EMAIL_NOT_FOUND` | 가입되지 않은 이메일 (재설정) | P-001 |
| 401 | `AUTH_LOGIN_FAILED` | 이메일 또는 비밀번호가 맞지 않음 | P-001 |
| 429 | `AUTH_IP_BLOCKED` | IP 로그인 막힘 | P-008 |
| 429 | `AUTH_ACCOUNT_LOCKED` | 계정 15분 잠금 | P-007, P-009 |
| 401 | `AUTH_REFRESH_INVALID` | refresh token을 쓸 수 없음 | 인증 흐름 |
| 409 | `AUTH_REFRESH_GRACE` | 회전하고 10초 안에 같은 토큰이 옴 | 인증 흐름 |
| 400 | `AUTH_PASSWORD_MISMATCH` | 비밀번호 변경에서 현재 비밀번호가 틀림 | P-007 |
| 409 | `AUTH_PASSWORD_NOT_SET` | 비밀번호가 없는 회원 (소셜로만 가입) | 인증 흐름 |
| 401 | `SOCIAL_SIGNUP_EXPIRED` | 소셜 가입 쿠키가 없거나 10분이 지남 | 인증 흐름 |
| 302 | `SOCIAL_AUTH_FAILED` | 소셜 인증을 취소했거나 제공자 오류 (이동 주소의 `error`) | FR-005 |
| 302 | `SOCIAL_ACCOUNT_TAKEN` | 다른 회원에게 연결된 소셜 계정 (이동 주소의 `error`) | FR-008 |
| 404 | `SOCIAL_ACCOUNT_NOT_FOUND` | 연결되지 않은 제공자 | FR-008 |
| 409 | `SOCIAL_LAST_LOGIN_METHOD` | 해제하면 로그인할 방법이 없음 | P-032 |

## 학원, 소속, 초대
| 상태 | 코드 | 상황 | 근거 |
|---|---|---|---|
| 409 | `ACADEMY_ALREADY_APPROVED` | 승인된 학원의 승인 상태 화면을 엶 | US-021 |
| 409 | `ACADEMY_NOT_REJECTED` | 반려 상태가 아니라 다시 제출할 수 없음 | US-021 |
| 409 | `ACADEMY_NOT_PENDING` | 승인 대기가 아니라 승인·반려할 수 없음 | US-022 |
| 404 | `MEMBER_NOT_FOUND` | 소속 중인 회원이 아님 | US-009 |
| 403 | `MEMBER_REMOVE_FORBIDDEN` | 내보낼 수 없는 대상 | FR-018, P-015 |
| 403 | `INVITATION_ROLE_FORBIDDEN` | 행정직원이 행정직원을 초대함 | FR-012 |
| 409 | `INVITATION_NOT_PENDING` | 이미 응답한 초대 | US-008 |
| 409 | `INVITATION_EXPIRED` | 7일이 지난 초대 | P-012 |
| 409 | `MEMBERSHIP_ALREADY_EXISTS` | 이미 소속 중인 학원이 있음 | FR-084 |

## 반
| 상태 | 코드 | 상황 | 근거 |
|---|---|---|---|
| 409 | `CLASS_NAME_TAKEN` | 진행 중인 반에 같은 이름 | US-010 |
| 409 | `CLASS_ALREADY_ENDED` | 이미 종료한 반을 종료 | US-010 |
| 409 | `CLASS_NOT_ENDED` | 진행 중인 반을 다시 열기 | US-010 |
| 409 | `CLASS_ENDED` | 종료한 반에 배정 | FR-103 |
| 400 | `CLASS_ASSIGNEE_INVALID` | 소속 중인 그 역할의 회원이 아님. `details.userIds` | US-010 |
| 404 | `CLASS_ASSIGNMENT_NOT_FOUND` | 배정되지 않은 사람을 해제 | US-010 |

## 분류, 파일, 문제, 시험지
| 상태 | 코드 | 상황 | 근거 |
|---|---|---|---|
| 409 | `CATEGORY_NAME_TAKEN` | 같은 이름의 유형이나 세부유형 | US-011 |
| 409 | `CATEGORY_IN_USE` | 문제에서 쓰는 유형. `details.questionCount` | FR-030 |
| 409 | `CATEGORY_HAS_SUB_CATEGORIES` | 세부유형이 남은 유형 | US-011 |
| 400 | `FILE_TYPE_NOT_ALLOWED` | 허용하지 않는 파일 형식 | P-024, US-002 |
| 413 | `FILE_TOO_LARGE` | 파일 크기를 넘음 | P-025, US-002 |
| 429 | `FILE_UPLOAD_LIMIT` | 등록증 올리기 요청 제한 (같은 IP에서 1시간에 20번, 24시간에 50번) | |
| 400 | `QUESTION_IMAGE_LIMIT` | 문제 하나에 이미지가 10개를 넘음 | P-026 |
| 400 | `QUESTION_IMAGE_INVALID` | 쓸 수 없는 이미지 ID | P-028, P-029 |
| 409 | `QUESTION_IN_USE` | 시험지에 들어간 문제. `details.paperCount` | FR-038 |
| 400 | `EXAM_PAPER_QUESTION_DUPLICATE` | 한 시험지에 같은 문제를 두 번 | US-014 |
| 400 | `EXAM_PAPER_QUESTION_INVALID` | 없거나 다른 학원의 문제 | US-014 |
| 409 | `EXAM_PAPER_LOCKED` | 잠긴 시험지의 문제, 순서, 배점을 바꿈 | FR-046 |
| 409 | `EXAM_PAPER_IN_USE` | 시험이 있는 시험지. `details.examCount` | FR-046 |

## 시험, 채점, 결과
| 상태 | 코드 | 상황 | 근거 |
|---|---|---|---|
| 403 | `EXAM_CLASS_FORBIDDEN` | 강사가 담당하지 않는 반에 시험 배정 | FR-058 |
| 409 | `EXAM_TARGETS_WOULD_CHANGE` | 채점을 시작한 시험의 날짜를 대상 학생이 바뀌는 날로 고침 | FR-061 |
| 409 | `EXAM_PUBLISHED` | 결과를 공개한 시험을 지움 | FR-061 |
| 409 | `EXAM_NOT_PUBLISHED` | 공개 전 시험의 결과를 엶 | US-020 |
| 409 | `GRADING_BEFORE_EXAM_DATE` | 시험 날짜 전에 채점. `details.examDate` | US-017 |
| 409 | `EXAM_NOT_GRADED` | 채점 전 시험을 공개 | US-017 |
| 409 | `EXAM_ALREADY_PUBLISHED` | 이미 공개한 시험을 공개 | US-017 |
| 400 | `GRADING_CELL_INVALID` | 대상 학생이 아니거나 이 시험지의 문제가 아님 | US-017 |
| 409 | `GRADING_STUDENT_ABSENT` | 미응시 학생의 칸을 입력 | US-017 |
| 409 | `GRADING_CANNOT_CLEAR` | 공개한 뒤 칸을 비움 | US-017 |
| 409 | `GRADING_CANNOT_MARK_ABSENT` | 공개한 뒤 응시를 미응시로 바꿈 | US-017 |
| 409 | `GRADING_INCOMPLETE` | 응시 학생의 빈칸이 남음. `details.emptyCount` | FR-068 |
| 404 | `RESULT_NOT_FOUND` | 학생에게 보이는 시험이 아님 | US-018 |
| 404 | `WRONG_NOTE_NOT_FOUND` | 오답 노트에 없는 문제 | US-019 |
