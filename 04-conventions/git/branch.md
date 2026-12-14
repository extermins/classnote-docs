# 브랜치 규칙

## 이 저장소 (classnote-docs)
혼자 쓰는 문서 저장소이므로 **`main`에 바로 커밋**합니다.

## 코드 저장소 (classnote be/fe)
| 브랜치 | 용도 | 예 |
|---|---|---|
| `main` | 언제든 실행 가능한 상태 | |
| `feat/<이슈번호>-<설명>` | 기능 개발 | `feat/12-login` |
| `fix/<이슈번호>-<설명>` | 버그 수정 | `fix/15-print-layout` |
| `chore/<이슈번호>-<설명>` | 설정, CI, 배포 | `chore/1-setup` |

`<이슈번호>`는 그 저장소의 Issue 번호입니다. ([issue.md](issue.md))

## main에 합치기 (코드 저장소)
`main`에 바로 커밋하지 않고 **PR로 합칩니다.** `main`에 합치면 바로 운영에 배포되므로, 테스트를 합치기 전에 돌립니다.

1. 브랜치를 push하고 PR을 엽니다.
   ```powershell
   gh pr create --fill
   ```
2. PR 제목은 [커밋 메시지 형식](commit-message.md)으로 쓰고, 본문에 `closes #이슈번호`를 적습니다.
3. CI가 통과하면 **squash merge**로 합치고 브랜치를 지웁니다. 혼자 하는 프로젝트라 리뷰 승인은 받지 않습니다.
   ```powershell
   gh pr merge --squash --delete-branch
   ```

squash merge는 브랜치의 커밋을 하나로 묶어 `main`에 올립니다. 그래서 `main`의 커밋 하나가 Issue 하나가 되고, 브랜치 안의 커밋 메시지는 자유롭게 써도 됩니다.
