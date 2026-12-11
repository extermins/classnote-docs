# 이름 규칙

DB는 PostgreSQL, 접근 도구는 Prisma다 ([ADR 0005](../../03-adr/0005-tech-stack.md)). Prisma 모델 이름과 DB 이름을 따로 정하고 `@@map`, `@map`으로 잇는다.

| 대상 | 규칙 | 예 |
|---|---|---|
| 테이블 | 복수형 snake_case | `exam_papers` |
| Prisma 모델 | 단수형 PascalCase. `@@map`으로 테이블에 잇는다 | `ExamPaper` → `exam_papers` |
| 컬럼 | snake_case | `exam_date` |
| Prisma 필드 | camelCase. `@map`으로 컬럼에 잇는다 | `examDate` → `exam_date` |
| 기본키 | `id`, UUID v7 ([ERD](erd.md)의 "정한 것") | `id uuid` |
| 외래키 | `<가리키는 테이블 단수>_id`. 뜻이 다르면 역할을 앞에 붙인다 | `class_id`, `created_by_id`, `invitee_user_id` |
| 시각 | `<동사 과거분사>_at`, `timestamptz` (UTC로 저장) | `published_at`, `expires_at` |
| 날짜만 | `<명사>_date`, `date` (한국 날짜, NFR-018) | `exam_date`, `start_date` |
| 참/거짓 | `is_<형용사>` | `is_absent`, `is_correct` |
| 상태·종류 | 대문자 snake_case 글자로 저장한다 (Prisma enum) | `status = 'PENDING'` |
| 개수 | `<명사>_count` | `failed_login_count` |
| 해시로 저장한 값 | `<명사>_hash` | `password_hash`, `token_hash` |
| 인덱스 | `idx_<테이블>_<컬럼들>` | `idx_exams_class_id_exam_date` |
| 유니크 제약 | `uq_<테이블>_<컬럼들>` | `uq_exam_attempts_exam_id_student_id` |

## 지키는 것
- 용어집의 영문 코드명을 따른다. 예: 시험지 문제(ExamPaperQuestion) → `exam_paper_questions`
- 모든 테이블에 `created_at`을 둔다. 고칠 수 있는 테이블에는 `updated_at`도 둔다. 예외는 두 가지다. 서비스가 넣는 기초 데이터(내용 분류)는 시각 컬럼을 두지 않는다. 인증·발송 기록(`email_codes`, `login_failures`, `refresh_tokens`, `mail_outbox`)은 바뀐 때를 `used_at`, `sent_at` 같은 컬럼에 남기므로 `updated_at`을 두지 않는다
- 이메일은 소문자로 바꿔 저장한다
- 점수, 평균처럼 계산하는 값은 저장하지 않고 계산한다 ([도메인 모델](../domain/domain-model.md)의 "저장하지 않고 계산하는 것")
