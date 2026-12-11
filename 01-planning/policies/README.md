# 정책

## 언제 쓰나
기능을 정하다가 **"이런 경우엔 어떻게 하지?"**라는 질문이 나오면 그 답을 규칙으로 정리합니다.
- 삭제하면 복구할 수 있나?
- 다른 사람이 볼 수 있나?
- 탈퇴하면 데이터는 어떻게 되나?

## 작성 형식
- 양식: [_templates/policy.md](../../_templates/policy.md)
- 주제별로 파일 하나씩 만듭니다: `account.md`, `note.md`, `privacy.md`
- 규칙 하나에 ID(P-001) 하나를 붙입니다. 코드나 다른 문서에서 이 ID로 규칙을 가리킵니다.
- 이미 정한 규칙을 바꿀 때는 **정책 변경** Issue를 먼저 만들고, 변경 이력 표에 Issue 번호를 남깁니다.

## 예시
[_templates/examples/policy.md](../../_templates/examples/policy.md)

## 목록
| 문서 | 내용 |
|---|---|
| [account.md](account.md) | 계정: 가입 여부, 확인 코드 제한, 로그인 시도 제한, 소셜 가입 이메일과 해제 제한 (P-001~P-011, P-032) |
| [academy.md](academy.md) | 학원과 소속: 초대 만료, 원장 (P-012~P-015) |
| [academy-approval.md](academy-approval.md) | 학원 승인: 사업자등록번호 중복, 학원 이름, 등록증 파일 보관, 승인되지 않은 학원 (P-016~P-023) |
| [question.md](question.md) | 문제: 이미지 형식·크기·개수, 보기 권한, 정리 (P-024~P-031) |
