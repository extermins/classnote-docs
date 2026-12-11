# 아키텍처

## 언제 쓰나
기술 스택을 정하거나, 서버·DB·외부 서비스 구성이 바뀔 때 씁니다.

## 둘 문서
| 문서 | 내용 |
|---|---|
| `system-overview.md` | 구성 요소(프론트, API, DB, 스토리지)와 연결 관계 그림 |
| `tech-stack.md` | 사용하는 기술과 버전, 선택 이유 (자세한 이유는 ADR 링크) |
| `backup-restore.md` | DB와 파일 복구 절차, 복구 연습 기록 |

## 예시 (가상)
**system-overview.md**
```mermaid
flowchart LR
  user[브라우저] --> fe[fe: 웹 프론트]
  fe -->|REST| be[be: API 서버]
  be --> db[(DB)]
  be --> storage[(파일 저장소)]
```

**tech-stack.md**
| 영역 | 기술 | 버전 | 이유 |
|---|---|---|---|
| 프론트 | (미정) | | ADR 번호로 링크 |
| 백엔드 | (미정) | | |
| DB | (미정) | | |
