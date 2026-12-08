# 06-logs: 작업 일지

## 이 폴더는
그날 한 일, 고민한 것, 결정한 것을 짧게 남깁니다. 다음 날 작업을 이어서 시작할 때와, 나중에 "이건 언제 왜 바뀌었지?"를 찾을 때 씁니다.

## 언제 쓰나
작업한 날 마무리할 때 5분 정도 씁니다. 작업을 안 한 날은 쓰지 않습니다.

## 작성 형식
- 양식: [_templates/log.md](../_templates/log.md)
- 작성 예시: [_templates/examples/log.md](../_templates/examples/log.md)
- 파일명: `2026/12-09.md` (연도 폴더 / 월-일)
- 길게 쓰지 않습니다. 중요한 결정은 일지에 적고 끝내지 말고 해당 문서(정책, ADR 등)에 반영한 뒤 링크만 남깁니다.

```powershell
Copy-Item _templates/log.md 06-logs/2026/12-09.md
```
