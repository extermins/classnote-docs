# 문서 작성 규칙

## 파일명
- 영문 소문자와 하이픈 사용: `login-flow.md`
- 작업 일지: `06-logs/YYYY/MM-DD.md`
- ADR: `03-adr/0001-note-storage-format.md`

## 링크
- 저장소 안 문서는 상대 경로로 연결

## 이미지
- 문서와 같은 폴더의 `images/`에 저장

## 그림 (다이어그램)
- 구조도·흐름도는 Mermaid로 그리고, **원본(`.mmd`)과 이미지(`.svg`)를 같은 이름으로 함께 저장**한다
  ```
  00-overview/images/member-structure.mmd   ← 원본 (수정은 여기서)
  00-overview/images/member-structure.svg   ← 원본으로 생성한 이미지
  ```
- 문서에는 이미지를 넣는다: `![회원 구조](images/member-structure.svg)`
- 원본을 수정하면 이미지를 다시 생성하고, **두 파일을 같은 커밋에 넣는다**
  ```powershell
  npx -y -p @mermaid-js/mermaid-cli mmdc -i <원본.mmd> -o <이미지.svg> -b white
  ```
- 글자가 단어 중간에서 줄바꿈되면 `<br/>`로 줄바꿈 위치를 직접 지정한다

## ID 규칙
| 접두사 | 대상 |
|---|---|
| FR- | 기능 요구사항 |
| NFR- | 비기능 요구사항 |
| US- | 유저 스토리 |
| P- | 정책 규칙 |
