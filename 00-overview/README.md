# 00-overview: 프로젝트 개요

## 이 폴더는
프로젝트를 처음 보는 사람(몇 달 뒤의 나 포함)이 가장 먼저 읽는 문서를 둡니다.

## 언제 쓰나
| 문서 | 언제 작성·수정하나 | 변경 빈도 |
|---|---|---|
| [project-charter.md](project-charter.md) | 프로젝트를 시작할 때. 목표나 대상 사용자가 바뀔 때만 수정 | 거의 안 바뀜 |
| [roadmap.md](roadmap.md) | 마일스톤을 정하거나 일정·범위가 바뀔 때 | 자주 바뀜 |
| [implementation-plan.md](implementation-plan.md) | 개발 순서를 바꾸거나 Issue를 만들 때 | 개발 중 자주 바뀜 |

## 작성 형식
- **charter**는 짧게 씁니다. 한 화면에 들어오는 분량이 좋습니다.
- **roadmap**의 마일스톤 이름은 GitHub Milestone 이름과 똑같이 씁니다.
  ```powershell
  gh api repos/extermins/classnote-docs/milestones -f title="MVP" -f due_on="2027-02-28T00:00:00Z"
  ```
- 기능 하나하나는 여기에 적지 않습니다. 기능 목록은 `01-planning/requirements/functional.md`에 적습니다.
