# 템플릿 사용 안내

새 문서를 만들 때 이 폴더의 양식을 복사해서 씁니다. 양식 파일 자체는 수정하지 않습니다.

## 문서 양식

| 양식 | 언제 쓰나 | 저장 위치 | 파일명 | 작성 예시 |
|---|---|---|---|---|
| [user-story.md](user-story.md) | 사용자가 할 수 있어야 하는 일을 새로 정할 때 | `01-planning/user-stories/<역할>/` | `note-writing.md` | [예시](examples/user-story.md) |
| [policy.md](policy.md) | "이럴 때는 이렇게 한다"는 규칙을 정할 때 (삭제, 공개 범위, 개인정보 등) | `01-planning/policies/` | `note.md` | [예시](examples/policy.md) |
| [api-spec.md](api-spec.md) | 프론트와 백엔드가 주고받을 API를 정할 때 | `02-design/api/` | 리소스 이름: `notes.md` | [예시](examples/api-spec.md) |
| [adr.md](adr.md) | 선택지가 2개 이상인 기술 결정을 내렸을 때 | `03-adr/` | `0001-note-storage-format.md` | [예시](examples/adr.md) |
| [log.md](log.md) | 작업한 날 하루를 마무리할 때 | `06-logs/YYYY/` | `12-09.md` | [예시](examples/log.md) |

## 복사하는 방법

```powershell
Copy-Item _templates/user-story.md 01-planning/user-stories/student/note-writing.md
```

## Issue 양식 (`.github/ISSUE_TEMPLATE/`)

할 일은 문서가 아니라 GitHub Issue로 관리합니다. `gh issue create`를 실행하면 아래 양식 중 하나를 고르게 됩니다.

| 양식 | 언제 쓰나 | 작업이 끝나면 생기는 문서 |
|---|---|---|
| 유저 스토리 | 새 기능 아이디어가 생겼을 때 | `01-planning/user-stories/` 문서 |
| 정책 변경 | 이미 정한 정책을 바꿔야 할 때 | `01-planning/policies/` 문서 수정 |
| ADR 제안 | 기술 선택을 고민해야 할 때 | `03-adr/` 문서 |
| 문서 수정 | 위에 해당하지 않는 문서 작업 | 해당 문서 |

Issue를 닫을 때는 커밋 메시지에 `closes #번호`를 넣으면 push할 때 자동으로 닫힙니다.

```powershell
git commit -m "docs: 노트 작성 유저 스토리 추가 (closes #3)"
```

> `examples/` 폴더의 문서는 형식을 보여주기 위한 **가상 예시**입니다. 실제 classnote 기획과는 관계없습니다.
