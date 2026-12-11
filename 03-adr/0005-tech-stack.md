# 0005. 기술 스택

- 상태: 승인
- 날짜: 2026-12-11

## 배경
fe(웹 프론트)와 be(API 서버) 저장소를 나눠 개발한다. 고를 기술은 앞서 정한 결정과 기준을 지킬 수 있어야 한다.
- 문제 본문은 Tiptap 블록 JSON, 수식은 MathLive 입력과 KaTeX 표시 (ADR 0003)
- 인증은 JWT access token(메모리) + refresh token 회전(HttpOnly 쿠키) (ADR 0004)
- 모든 요청에서 역할과 학원 범위 검사 (NFR-015)
- 응답 시간 NFR-008~012, 백업 NFR-019~021, 파일 7일 복구 NFR-020, 메일 재시도 NFR-023
- 핵심 로직 자동 테스트, push하면 자동 배포 (헌장 서비스 기준 10, 11번)
- v1.3에 검색에 잡혀야 하는 학원 소개 페이지를 공개한다

## 선택지
| 영역 | 후보 |
|---|---|
| 프론트 | Next.js(App Router) / React + Vite(SPA) / Vue + Vite |
| 백엔드 | NestJS / Express / Spring Boot |
| DB와 접근 도구 | PostgreSQL + Prisma / MySQL + Prisma / PostgreSQL + Drizzle |
| 파일 저장소 | AWS S3 / Cloudflare R2 / 서버 디스크·DB |
| 메일 발송 | Resend / AWS SES / 일반 메일 계정 SMTP |
| 배포 | Vercel + AWS EC2 + RDS / Vercel + PaaS(Render 등) / AWS Amplify + EC2 + RDS |

## 결정
| 영역 | 선택 | 이유 |
|---|---|---|
| 언어 | TypeScript (fe, be 모두) | 프론트와 백엔드가 같은 언어라 타입과 검증 규칙을 맞추기 쉽다 |
| 프론트 | Next.js (App Router) | 써 본 프레임워크다. v1.3 공개 페이지의 서버 렌더링까지 한 프레임워크로 간다. Tiptap의 React 지원이 가장 잘 되어 있다 |
| 백엔드 | Express | 써 본 프레임워크라 바로 시작할 수 있다. NestJS의 구조 대신, 권한 검사는 미들웨어 한곳에 모아 같은 효과를 낸다 |
| DB와 접근 도구 | PostgreSQL + Prisma | 써 본 조합이다. JSONB로 문제 본문을 저장하고, 윈도 함수로 등수와 집계를 계산한다. 무거운 집계는 직접 SQL로 쓸 수 있다 |
| 파일 저장소 | AWS S3 | 비공개 버킷과 서명 URL로 P-021, P-028을 지킨다. 버전 관리와 수명 규칙으로 NFR-020(7일 복구)을 설정만으로 지킨다. R2는 버전 관리가 없다 |
| 메일 발송 | Resend + React Email | 써 본 도구이고 시연 규모는 무료로 충분하다. SES는 샌드박스 해제 심사가 필요하다 |
| 배포 | 프론트 Vercel, 백엔드 AWS EC2(Docker), DB AWS RDS PostgreSQL | RDS 자동 백업 보관 7일로 NFR-019를 지킨다. 서버, DB, S3를 같은 AWS 지역에 둔다. 백엔드가 늘 켜져 있어 재시도와 정리 작업이 돈다. PaaS 무료 요금제는 잠들거나 백업이 짧다 |
| CI/CD | GitHub Actions | push하면 테스트, main에 합쳐지면 배포한다. 백엔드는 Docker 이미지를 ECR에 올리고 EC2가 새 이미지로 바꾼다 |
| 테스트 | Jest, supertest | 써 본 도구다. 채점, 오답 집계, 권한 확인부터 쓴다 |
| 입력 검증 | zod | fe와 be에서 같은 검증 규칙을 쓴다 |

## 결과
- 장점
  - 대부분 써 본 기술이라 배우는 시간 없이 기능과 설계에 집중한다
  - 백업, 파일 복구, 비공개 접근 같은 비기능 요구사항을 관리형 서비스 설정으로 지킨다
- 단점
  - 무빙 프로젝트와 백엔드 스택이 거의 같아서, 새 기술보다 설계와 품질로 차이를 보여 줘야 한다
  - Express는 구조를 강제하지 않는다. 권한 미들웨어를 빠뜨린 API가 없는지 테스트로 확인해야 한다
  - EC2는 직접 관리해야 하고, 무료 크레딧이 끝나면 서버와 DB 비용이 든다
- 후속 작업
  - 도메인을 하나 산다. 프론트(`도메인`)와 백엔드(`api.도메인`)를 같은 도메인 아래 두어야 refresh token 쿠키가 사파리에서 막히지 않는다. 메일 발송 도메인(SPF, DKIM 인증)도 이 도메인을 쓴다
  - 버전과 주요 라이브러리는 `02-design/architecture/tech-stack.md`에 적는다. 상태 관리, 스타일, 폼 라이브러리는 fe 저장소에서 정한다
  - 개발용과 운영용 환경을 나눌지, 메일 재시도와 정리 작업을 어떻게 돌릴지는 설계에서 정한다
