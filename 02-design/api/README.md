# API

## 언제 쓰나
화면과 DB가 어느 정도 정해진 뒤, 프론트(`fe`)와 백엔드(`be`)가 주고받을 요청·응답을 정할 때 씁니다. 코드를 짜기 전에 먼저 쓰고, 구현하다 바뀌면 문서도 함께 고칩니다.

## 둘 문서
| 문서 | 내용 |
|---|---|
| `README.md` (이 문서) | 모든 API에 공통인 규칙 |
| `error-codes.md` | 전체 에러 코드 목록 |
| `<리소스>.md` | 리소스별 명세: `notes.md`, `classes.md` |

## 작성 형식
- 리소스별 문서 양식: [_templates/api-spec.md](../../_templates/api-spec.md)
- 작성 예시: [_templates/examples/api-spec.md](../../_templates/examples/api-spec.md)
- 에러 코드는 `<리소스>_<상황>` 형식의 대문자로 씁니다: `NOTE_TITLE_REQUIRED`

## 공통 규칙 (가상 예시, 확정 시 수정)
| 항목 | 규칙 |
|---|---|
| Base URL | `/api/v1` |
| 인증 | `Authorization: Bearer <access token>` |
| 페이지네이션 | `?cursor=<id>&limit=20` → 응답에 `nextCursor` |
| 날짜 | ISO 8601 UTC (`2026-12-09T10:00:00Z`) |

에러 응답 형식:
```json
{ "code": "NOTE_TITLE_REQUIRED", "message": "제목을 입력해 주세요." }
```
