> ⚠️ 형식을 보여주기 위한 가상 예시입니다.

# 노트 API

## `POST /notes`

새 노트를 만든다.

- 인증: 필요
- 권한: 본인

### 요청
| 위치 | 이름 | 타입 | 필수 | 설명 |
|---|---|---|---|---|
| body | `classId` | string | O | 수업 ID |
| body | `title` | string | O | 1~100자 |
| body | `content` | string | X | 본문 (Markdown) |

### 응답 `201`
```json
{
  "id": "note_01",
  "classId": "class_01",
  "title": "3주차 정리",
  "visibility": "private",
  "createdAt": "2026-12-09T10:00:00Z"
}
```

### 에러
| 상태 | 코드 | 상황 |
|---|---|---|
| 400 | `NOTE_TITLE_REQUIRED` | 제목이 비어 있음 |
| 404 | `CLASS_NOT_FOUND` | 수업이 없음 |
