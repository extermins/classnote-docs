# 인증 · 인가

## 언제 쓰나
- **인증**(누구인지 확인): 로그인 방식, 토큰 처리 흐름을 정할 때
- **인가**(무엇을 할 수 있는지): 역할별로 허용되는 기능을 정할 때

## 둘 문서
| 문서 | 내용 |
|---|---|
| `auth-flow.md` | 로그인, 토큰 갱신, 로그아웃 흐름 (Mermaid sequenceDiagram) |
| `permission-matrix.md` | 역할 × 기능 권한표 |

## 예시 (가상)
**auth-flow.md**
```mermaid
sequenceDiagram
  participant B as 브라우저
  participant A as API
  B->>A: POST /auth/login (이메일, 비밀번호)
  A-->>B: access token + refresh token
  B->>A: 요청 (access token)
  A-->>B: 401 만료
  B->>A: POST /auth/refresh (refresh token)
  A-->>B: 새 access token
```

**permission-matrix.md**
| 기능 | 비로그인 | 학생 | 관리자 |
|---|---|---|---|
| 공개 노트 보기 | O | O | O |
| 노트 작성 | X | O | O |
| 다른 사람 노트 비공개 전환 | X | X | O |
