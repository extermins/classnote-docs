# 유저 스토리

## 언제 쓰나
"사용자가 ~할 수 있어야 한다"는 기능을 자세히 정리할 때 씁니다. `functional.md`의 요구사항 한 줄을 사용자 관점으로 풀어 쓴 문서입니다.

## 작성 형식
- 양식: [_templates/user-story.md](../../_templates/user-story.md)
- 위치: 역할별 폴더 → `student/note-writing.md`
- **스토리 문장**: "~로서, 나는 ~하고 싶다. 왜냐하면 ~" 형식으로 씁니다. 마지막의 "왜냐하면"이 기능의 존재 이유입니다.
- **완료 조건**: 체크박스로 씁니다. 하나하나가 "됐다/안 됐다"로 판단할 수 있어야 합니다.
  - 좋음: `제목은 최대 100자이다`
  - 나쁨: `제목 입력이 편리하다`

## 예시
[_templates/examples/user-story.md](../../_templates/examples/user-story.md)

## 흐름
MVP 스토리가 어떤 순서로 이어지는지 보여 주는 그림입니다. 원본은 [images/user-flow.mmd](images/user-flow.mmd)입니다.

![MVP 유저 플로우](images/user-flow.svg)

## 목록
| ID | 역할 | 스토리 | 문서 |
|---|---|---|---|
| US-001 | 방문자 | 이메일로 가입하기 | [member/sign-up.md](member/sign-up.md) |
| US-002 | 방문자 | 원장 가입으로 학원 만들기 | [owner/sign-up.md](owner/sign-up.md) |
| US-003 | 회원 | 로그인·로그아웃 | [member/login.md](member/login.md) |
| US-004 | 회원 | 비밀번호 재설정 | [member/password-reset.md](member/password-reset.md) |
| US-005 | 회원 | 내 정보 수정 | [member/my-info.md](member/my-info.md) |
| US-006 | 원장 | 학원 정보 수정 | [owner/academy-info.md](owner/academy-info.md) |
| US-007 | 원장·행정직원 | 회원 초대하기 | [owner/invite.md](owner/invite.md) |
| US-008 | 회원 | 초대 수락·거절 | [member/invitation-response.md](member/invitation-response.md) |
| US-009 | 원장·행정직원 | 소속 회원 보기와 내보내기 | [owner/members.md](owner/members.md) |
| US-010 | 원장·행정직원 | 반 만들고 강사·학생 배정 | [owner/classes.md](owner/classes.md) |
| US-011 | 원장·강사 | 유형 분류 관리 | [teacher/categories.md](teacher/categories.md) |
| US-012 | 원장·강사 | 문제 등록 | [teacher/question-create.md](teacher/question-create.md) |
| US-013 | 원장·강사 | 문제 찾기·수정·복제 | [teacher/question-manage.md](teacher/question-manage.md) |
| US-014 | 원장·강사 | 시험지 만들기 | [teacher/exam-paper.md](teacher/exam-paper.md) |
| US-015 | 원장·강사 | 시험지·정답지 인쇄 | [teacher/print.md](teacher/print.md) |
| US-016 | 원장·강사 | 시험 배정 | [teacher/exam-assign.md](teacher/exam-assign.md) |
| US-017 | 원장·강사 | 채점 입력과 결과 공개 | [teacher/grading.md](teacher/grading.md) |
| US-018 | 학생 | 내 시험 결과 보기 | [student/results.md](student/results.md) |
| US-019 | 학생 | 오답 노트로 복습하기 | [student/wrong-note.md](student/wrong-note.md) |
| US-020 | 원장·행정직원·강사 | 시험 결과와 오답 분석 보기 | [teacher/analysis.md](teacher/analysis.md) |
| US-021 | 원장 | 승인 결과 확인과 다시 제출 | [owner/academy-approval-result.md](owner/academy-approval-result.md) |
| US-022 | 관리자 | 학원 승인·반려 | [admin/academy-approval.md](admin/academy-approval.md) |
