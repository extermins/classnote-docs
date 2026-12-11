# ERD

[도메인 모델](../domain/domain-model.md)을 PostgreSQL 테이블로 옮긴 것이다. 이름은 [이름 규칙](naming-rules.md)을, 지우는 방식과 인덱스는 [데이터 정책](data-policy.md)을 따른다.

그림에서 표 이름 옆과 컬럼의 마지막 칸에 한글 이름을 적었다. 마지막 칸은 "한글 이름 · 값이나 규칙" 순서다.

## 정한 것
| 항목 | 결정 | 이유 |
|---|---|---|
| ID | UUID v7을 앱에서 만든다 | 주소로 개수와 순서가 드러나지 않고, 시간 순서라 인덱스가 빠르며, DB에 넣기 전에 ID를 알 수 있다 |
| 대상 학생 확정 | 채점을 시작하는 요청에서 대상 학생마다 `exam_attempts` 행을 만든다. 그 전에는 `enrollments`로 계산한다 | 채점 전에는 맞춰 고칠 데이터가 없고, 행이 있는지로 확정 여부를 안다 |
| 난이도 | Prisma enum `Difficulty`(`HIGH`, `MEDIUM`, `LOW`)로 저장하고, 화면에는 상·중·하로 보인다. 목록과 분석에서는 상·중·하 순서로 앱이 정렬한다 | 정해진 세 값만 들어가고, 글자 순서(HIGH, LOW, MEDIUM)로 정렬되는 것을 막는다 |
| 계산하는 값 | 성적, 반 평균, 등수, 오답 노트, 오답 분석, 시험 상태, 시험지 잠김, 초대 만료는 저장하지 않는다 | 고칠 때마다 맞춰야 할 값이 생기지 않는다. 성능이 모자라면 그때 따로 저장한다 |

## 1. 계정 · 인증
![ERD 계정·인증](images/erd-account.svg)

| 테이블 | 담는 것 | 근거 |
|---|---|---|
| `users` | 회원. 연속으로 틀린 횟수와 잠긴 시각. 소셜로만 가입한 회원은 `password_hash`가 없다 | ADR 0001, P-007, FR-005 |
| `social_accounts` | 회원에게 연결된 카카오·구글 계정. 선택 요구사항이라 그 기능을 만들 때 테이블을 만든다 | FR-005~FR-008, P-010, P-011, P-032 |
| `admins` | 관리자. 기초 데이터로 만든다 | US-022 |
| `refresh_tokens` | 로그인(기기)마다 하나. 회전하면 같은 `family_id`로 새 행이 생긴다 | ADR 0004 |
| `email_codes` | 가입·재설정 확인 코드. 요청 제한을 세는 데도 쓴다 | US-001, US-004, P-002~P-005, NFR-022 |
| `login_failures` | 로그인 실패. IP 제한을 센다 | P-008 |
| `mail_outbox` | 보낼 알림 메일과 재시도 상태 | NFR-023 |

## 2. 학원 · 소속 · 반
![ERD 학원·소속·반](images/erd-academy.svg)

| 테이블 | 담는 것 | 근거 |
|---|---|---|
| `academies` | 학원과 승인 상태 | US-002, US-022 |
| `academy_certificates` | 학원 등록증 파일 정보. 파일은 S3에 있다. 원장 가입을 마치기 전에 올리므로 그때는 `academy_id`가 없다 | US-002, P-020, P-021 |
| `academy_reviews` | 승인·반려 기록 | US-022 |
| `memberships` | 소속과 역할. 내보내면 `REMOVED`로 남는다 | US-009, FR-102 |
| `invitations` | 초대. 만료는 `expires_at`으로 계산한다 | US-007, P-012 |
| `classes` | 반. 종료하면 `ENDED` | US-010 |
| `class_teachers` | 담당 | US-010 |
| `enrollments` | 수강 기간 | US-010 |

## 3. 분류 · 문제 · 시험
![ERD 분류·문제·시험](images/erd-exam.svg)

| 테이블 | 담는 것 | 근거 |
|---|---|---|
| `subject_groups`, `subjects`, `units`, `sub_units` | 내용 분류. 서비스가 기초 데이터로 넣는다 | FR-029 |
| `categories`, `sub_categories` | 학원의 유형 분류 | US-011 |
| `questions` | 문제. 본문, 보기, 정답, 해설은 Tiptap JSON, 검색용 텍스트를 함께 저장한다. 난이도는 꼭 있고, 마지막으로 고친 사람과 시각을 남긴다 | US-012, US-013, ADR 0003 |
| `question_images` | 문제 이미지 정보. 저장 전에는 `question_id`가 없다 | P-024~P-031 |
| `exam_papers`, `exam_paper_questions` | 시험지와 시험지 문제(순서, 배점, 여백) | US-014 |
| `exams` | 시험. `published_at`이 있으면 결과 공개. 학원은 반으로 찾는다 | US-016, US-017 |
| `exam_attempts` | 응시. 채점을 시작할 때 만든다. 학생이 결과를 처음 연 시각(`viewed_at`)으로 "새 결과"를 표시한다 | FR-060, US-018 |
| `answer_results` | 채점 결과. 비어 있는 칸은 행이 없다 | US-017 |
| `review_marks` | 복습 완료 표시 | US-019 |

## 제약
앱에서 확인하는 것과 별개로, DB에서 막는 규칙이다.

| 테이블 | 제약 | 지키는 규칙 |
|---|---|---|
| `users`, `admins` | 테이블마다 `email` 유니크 | 이메일 하나에 계정 하나 |
| `memberships` | (`user_id`, `academy_id`) 유니크 | 같은 학원에 소속은 하나. 다시 소속되면 같은 행을 `ACTIVE`로 되돌린다 |
| `memberships` | `status = 'ACTIVE'`인 행에서 `user_id` 유니크 | MVP는 한 학원에만 소속 (FR-084). 여러 학원 소속(FR-085)을 할 때 뺀다 |
| `memberships` | `role = 'OWNER'`인 행에서 `academy_id` 유니크 | 원장은 학원에 한 명 (P-015) |
| `classes` | `status = 'ACTIVE'`인 행에서 (`academy_id`, `name`) 유니크 | 진행 중인 반끼리 이름이 같을 수 없음. 반을 만들거나 이름을 고치거나 다시 열 때 앱이 먼저 확인해 안내한다 (US-010) |
| `class_teachers` | (`class_id`, `user_id`) 유니크 | |
| `enrollments` | `end_date`가 없는 행에서 (`class_id`, `user_id`) 유니크 | 같은 반을 동시에 두 번 수강할 수 없음 |
| `categories` | (`academy_id`, `name`) 유니크 | 학원 안에서 유형 이름이 같을 수 없음 |
| `sub_categories` | (`category_id`, `name`) 유니크 | 유형 안에서 세부유형 이름이 같을 수 없음 |
| `exam_paper_questions` | (`exam_paper_id`, `question_id`) 유니크, `points` 1~100 | 같은 문제를 두 번 넣을 수 없음, 배점 범위 |
| `exam_attempts` | (`exam_id`, `student_id`) 유니크 | 채점을 동시에 시작해도 응시가 두 번 생기지 않음 |
| `answer_results` | (`exam_attempt_id`, `exam_paper_question_id`) 유니크 | 칸 하나에 결과 하나 |
| `review_marks` | (`student_id`, `question_id`) 유니크 | |
| `social_accounts` | (`provider`, `provider_user_id`) 유니크, (`user_id`, `provider`) 유니크 | 소셜 계정 하나는 회원 한 명에게만, 회원 한 명은 제공자마다 계정 하나만 연결 |
| `refresh_tokens` | `token_hash` 유니크, `user_id`와 `admin_id` 중 하나만 있음 | |
| `mail_outbox` | `idempotency_key` 유니크 | 같은 알림은 한 번만 (NFR-023) |

- DB 제약은 마지막 방어선이다. 화면에 안내가 필요한 규칙은 앱에서 먼저 확인하고, 제약에 걸리면 같은 안내를 보여 준다
- 관리자와 회원은 같은 로그인 화면을 쓰므로(FR-091) 이메일이 두 테이블에 걸쳐 겹치면 안 된다. 테이블이 달라 DB 제약으로 막을 수 없으므로, 회원 가입과 관리자 기초 데이터를 넣을 때 다른 테이블에 같은 이메일이 있는지 앱에서 확인한다
- 소셜 인증을 마치고 가입 정보를 입력하는 중인 상태(예: 원장 가입의 학원 정보 입력)는 DB에 저장하지 않고, 짧게 유효한 서명 쿠키에 담는다. P-010에서 이메일을 직접 입력할 때는 `email_codes`의 `SIGNUP`을 그대로 쓴다
- 초대는 "대기 중이고 만료되지 않은 초대가 하나만"이어야 하는데, 만료가 시각으로 계산되므로 DB 제약 대신 앱에서 확인한다
- 이름 길이, 보기 개수 같은 입력 규칙은 zod로 확인한다 (ADR 0005)
