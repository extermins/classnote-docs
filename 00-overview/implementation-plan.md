# 구현 계획

[로드맵](roadmap.md)의 MVP를 **어떤 순서로, 어떤 단위로** 만들지 정한다. 무엇을 만들지는 [유저 스토리](../01-planning/user-stories/README.md)를 따른다.

## 나누는 방식
- **기능 단위로 끝낸다.** 단위 하나마다 be API와 fe 화면을 함께 만들어, 단위가 끝나면 배포된 서비스에서 써 볼 수 있게 한다.
- **Issue 하나 = 유저 스토리 하나 × 저장소 하나.** 유저 스토리마다 `classnote-be`에 하나, `classnote-fe`에 하나 만든다. 한쪽에 할 일이 없으면 그쪽 Issue는 만들지 않는다. Issue를 어디에 두는지는 [Issue 규칙](../04-conventions/git/issue.md)을 따른다.
- 유저 스토리 하나가 너무 크면 Issue를 만들 때 나누고, 여기 표에 함께 적는다.
- 여러 기능이 같이 쓰는 부품(메일 보내기, 하루 한 번 정리, 파일 올리기 등)은 **처음 필요한 Issue에서** 만든다. 미리 만들어 두지 않는다.

## 디자인 먼저
모든 화면을 Figma로 먼저 그린다 ([디자인](../07-ui/README.md), [fe#24](https://github.com/extermins/classnote-fe/issues/24)). 그래서 fe의 유저 스토리 Issue는 디자인이 끝난 뒤 시작한다.
- 디자인하는 동안 be를 앞서 진행한다. be#1(뼈대), be#2(운영 준비), 회원 단위의 be Issue는 화면 없이 supertest로 끝낼 수 있다
- fe#1(뼈대)은 디자인 규칙(Figma 변수)이 정해지면 시작한다
- 디자인이 끝나면 단위 순서대로 fe Issue를 붙여, 단위마다 be와 fe가 모두 끝난 상태로 맞춘다

## 순서
앞 단위의 데이터가 있어야 다음 단위를 써 볼 수 있는 순서다. Issue는 모두 Milestone "MVP"에 넣고 GitHub Project "classnote 프로젝트"에 모은다.

| 단위 | 유저 스토리 | be Issue | fe Issue |
|---|---|---|---|
| 0. 뼈대와 첫 배포 | (아래 "뼈대와 첫 배포") | [be#1](https://github.com/extermins/classnote-be/issues/1), [be#2](https://github.com/extermins/classnote-be/issues/2) | [fe#1](https://github.com/extermins/classnote-fe/issues/1) |
| 1. 회원 | US-001 이메일로 가입하기 | [be#3](https://github.com/extermins/classnote-be/issues/3) | [fe#2](https://github.com/extermins/classnote-fe/issues/2) |
| | US-002 원장 가입으로 학원 만들기 | [be#4](https://github.com/extermins/classnote-be/issues/4) | [fe#3](https://github.com/extermins/classnote-fe/issues/3) |
| | US-003 로그인·로그아웃 | [be#5](https://github.com/extermins/classnote-be/issues/5) | [fe#4](https://github.com/extermins/classnote-fe/issues/4) |
| | US-004 비밀번호 재설정 | [be#6](https://github.com/extermins/classnote-be/issues/6) | [fe#5](https://github.com/extermins/classnote-fe/issues/5) |
| | US-005 내 정보 수정 | [be#7](https://github.com/extermins/classnote-be/issues/7) | [fe#6](https://github.com/extermins/classnote-fe/issues/6) |
| 2. 학원 승인 | US-022 학원 승인·반려 | [be#8](https://github.com/extermins/classnote-be/issues/8) | [fe#7](https://github.com/extermins/classnote-fe/issues/7) |
| | US-021 승인 결과 확인과 다시 제출 | [be#9](https://github.com/extermins/classnote-be/issues/9) | [fe#8](https://github.com/extermins/classnote-fe/issues/8) |
| 3. 학원 | US-006 학원 정보 수정 | [be#10](https://github.com/extermins/classnote-be/issues/10) | [fe#9](https://github.com/extermins/classnote-fe/issues/9) |
| | US-007 회원 초대하기 | [be#11](https://github.com/extermins/classnote-be/issues/11) | [fe#10](https://github.com/extermins/classnote-fe/issues/10) |
| | US-008 초대 수락·거절 | [be#12](https://github.com/extermins/classnote-be/issues/12) | [fe#11](https://github.com/extermins/classnote-fe/issues/11) |
| | US-009 소속 회원 보기와 내보내기 | [be#13](https://github.com/extermins/classnote-be/issues/13) | [fe#12](https://github.com/extermins/classnote-fe/issues/12) |
| 4. 반 | US-010 반 만들고 강사·학생 배정 | [be#14](https://github.com/extermins/classnote-be/issues/14) | [fe#13](https://github.com/extermins/classnote-fe/issues/13) |
| 5. 분류 | US-011 유형 분류 관리 | [be#15](https://github.com/extermins/classnote-be/issues/15) | [fe#14](https://github.com/extermins/classnote-fe/issues/14) |
| 6. 문제 | US-012 문제 등록 | [be#16](https://github.com/extermins/classnote-be/issues/16) | [fe#15](https://github.com/extermins/classnote-fe/issues/15) |
| | US-013 문제 찾기·수정·복제 | [be#17](https://github.com/extermins/classnote-be/issues/17) | [fe#16](https://github.com/extermins/classnote-fe/issues/16) |
| 7. 시험지 | US-014 시험지 만들기 | [be#18](https://github.com/extermins/classnote-be/issues/18) | [fe#17](https://github.com/extermins/classnote-fe/issues/17) |
| | US-015 시험지·정답지 인쇄 | 없음 | [fe#18](https://github.com/extermins/classnote-fe/issues/18) |
| 8. 시험 | US-016 시험 배정 | [be#19](https://github.com/extermins/classnote-be/issues/19) | [fe#19](https://github.com/extermins/classnote-fe/issues/19) |
| 9. 채점 | US-017 채점 입력과 결과 공개 | [be#20](https://github.com/extermins/classnote-be/issues/20) | [fe#20](https://github.com/extermins/classnote-fe/issues/20) |
| 10. 결과·분석 | US-018 내 시험 결과 보기 | [be#21](https://github.com/extermins/classnote-be/issues/21) | [fe#21](https://github.com/extermins/classnote-fe/issues/21) |
| | US-019 오답 노트로 복습하기 | [be#22](https://github.com/extermins/classnote-be/issues/22) | [fe#22](https://github.com/extermins/classnote-fe/issues/22) |
| | US-020 시험 결과와 오답 분석 보기 | [be#23](https://github.com/extermins/classnote-be/issues/23) | [fe#23](https://github.com/extermins/classnote-fe/issues/23) |
| 11. MVP 마무리 | (아래 "MVP 마무리") | [be#24](https://github.com/extermins/classnote-be/issues/24) | 없음 |

- 학원 승인을 회원 바로 뒤에 둔다. 원장 가입으로 만든 학원은 관리자가 승인해야 쓸 수 있어서, 승인이 없으면 3단위부터 써 볼 수 없다.
- 내용 분류 기초 데이터(2022 개정 교육과정 수학)는 US-012의 be Issue에서 넣는다. 관리자 계정 기초 데이터는 US-022의 be Issue에서 넣는다.
- 인쇄(US-015)는 `GET /exam-papers/:id`(US-014)로 그리므로 fe Issue만 만든다.

## 뼈대와 첫 배포
기능 코드가 쌓이기 전에 배포 경로를 끝까지 뚫는다. 구성은 [시스템 구성](../02-design/architecture/system-overview.md)을 따른다.

| 저장소 | 할 일 |
|---|---|
| be | Express·TypeScript·Prisma 초기 설정, 로컬 PostgreSQL(Docker Compose), Jest·supertest, `GET /health`, 공통 에러 응답 형식, GitHub Actions(타입 검사, 테스트) |
| be | 운영 준비: 도메인 구입, AWS(EC2, RDS, S3, ECR, Parameter Store, GitHub Actions OIDC), Caddy, 배포 스크립트, Resend 도메인 인증, AWS Budgets 알림 |
| fe | Next.js 초기 설정, 공통 레이아웃, API 호출 모듈, Vercel 연결 |

**완료 조건**
- [ ] `https://app.<도메인>`의 첫 화면이 `https://api.<도메인>/health`를 불러 결과를 보여 준다
- [ ] be는 main에 합치면 GitHub Actions가 테스트하고 EC2에 배포한다. fe는 Vercel이 배포한다
- [ ] 첫 운영 배포 전에 [백업과 복구](../02-design/architecture/backup-restore.md) 연습을 한 번 하고 기록한다
- [ ] Resend 무료 한도, AWS 크레딧 만료일, 고정한 버전을 [시스템 구성](../02-design/architecture/system-overview.md)과 [기술 스택](../02-design/architecture/tech-stack.md)에 적는다

운영 준비 Issue는 배포 스크립트와 Caddy 설정이 들어가는 be 저장소에 둔다.

## 유저 스토리 Issue의 완료 조건
- [ ] Issue 본문에 유저 스토리 링크를 걸고, 그 저장소가 맡는 완료 조건을 체크리스트로 옮긴다. 유저 스토리 문서의 체크박스는 고치지 않는다
- [ ] be: 완료 조건과 권한(역할마다 되는 것과 안 되는 것)을 supertest로 확인한다
- [ ] fe: 완료 조건을 화면에서 직접 확인한다
- [ ] CI가 통과하고, main에 합친 뒤 운영에서 동작한다
- [ ] 만들다가 명세와 다르게 해야 하면 docs를 먼저 고친다 (docs 저장소 Issue)

## MVP 마무리
- [ ] [로드맵](roadmap.md)의 MVP 완료 조건을 운영에서 처음부터 끝까지 확인한다
- [ ] 시연 데이터를 넣는다 ([데이터 정책](../02-design/database/data-policy.md))
- [ ] be·fe README에 서비스 주소와 기획 문서 링크를 적는다 ([프로젝트 헌장](project-charter.md)의 기준)

## MVP 뒤로 미룬 것
기능 요구사항에서 "선택"인 것은 위 단위가 모두 끝난 뒤 시간이 남으면 한다. 유저 스토리 안의 선택 항목도 그 Issue에서 하지 않고 여기로 미룬다.
- 카카오·구글 가입과 로그인 (FR-005~FR-008)
- 초대 취소 (FR-016)
- 본문 글자로 문제 검색 (FR-042, US-013의 선택 항목)
