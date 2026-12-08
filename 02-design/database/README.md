# 데이터베이스

## 언제 쓰나
도메인 모델이 정해진 뒤, 실제 테이블을 설계할 때 씁니다. 스키마가 바뀌면 함께 수정합니다.

## 둘 문서
| 문서 | 내용 |
|---|---|
| `erd.md` | 테이블과 관계 (Mermaid erDiagram) |
| `naming-rules.md` | 테이블·컬럼 이름 규칙 |
| `data-policy.md` | 삭제 방식(soft/hard), 인덱스 전략, 보관 기간 |

## 예시 (가상)
**erd.md**
```mermaid
erDiagram
  users ||--o{ notes : writes
  classes ||--o{ notes : contains
  notes {
    string id PK
    string user_id FK
    string class_id FK
    string title
    text content
    string visibility
    datetime deleted_at "soft delete"
  }
```

**naming-rules.md**
| 대상 | 규칙 | 예 |
|---|---|---|
| 테이블 | 복수형 snake_case | `notes` |
| 외래키 | `<단수>_id` | `class_id` |
| 시각 | `<동사>_at` | `deleted_at` |
