# Issue 규칙

## 어느 저장소에 만드나
| 작업 | 저장소 |
|---|---|
| 문서 (기획, 설계, 규칙) | `classnote-docs` |
| 백엔드 코드 | `classnote-be` |
| 프런트엔드 코드 | `classnote-fe` |

- 기능 하나가 be와 fe에 걸치면 **저장소마다 Issue를 하나씩** 만듭니다. 둘의 관계는 구현 계획 문서에 적고, 각 Issue 본문에 상대 Issue 링크(예: `extermins/classnote-fe#3`)를 남깁니다.
- 세 저장소의 Issue는 모두 GitHub Project "classnote 프로젝트"에 넣어 한곳에서 봅니다.
- 커밋의 `closes #번호`와 브랜치의 `<이슈번호>`는 **그 코드가 있는 저장소**의 Issue 번호입니다.

## 왜 저장소마다 두나
- `closes #번호`는 같은 저장소의 Issue만 짧게 닫을 수 있습니다.
- be·fe는 공개 저장소라서 Issue, 브랜치, PR, 커밋의 흐름을 누구나 한 저장소 안에서 볼 수 있습니다.

be·fe의 Issue 양식과 라벨은 코드 저장소를 준비할 때 정합니다.
