# 시스템 구성과 운영

[ADR 0005](../../03-adr/0005-tech-stack.md)에서 고른 기술을 어떻게 연결하고 운영할지 정한다. 쓰는 기술과 버전은 [기술 스택](tech-stack.md)에 있다.

## 정한 것
| 항목 | 결정 | 이유 |
|---|---|---|
| 환경 | 로컬 개발과 운영 두 가지만 둔다. 스테이징은 없다 | 혼자 만드는 규모라 배포 전 확인은 자동 테스트와 로컬 실행으로 충분하다. 운영 한 벌만 무료 사용량 안에서 돌리고, 운영 DB를 다른 용도와 함께 쓰지 않는다 |
| 요청과 따로 도는 작업 | 알림 메일 보내기와 하루 한 번 정리를 Express 프로세스 안의 스케줄러로 돌린다 | 보낼 메일을 DB에 먼저 저장하므로 서버가 재시작돼도 잃지 않는다. 작업이 가벼워 따로 띄울 이득보다 부품이 느는 부담이 크다 |
| 비밀 값 | AWS Systems Manager Parameter Store(SecureString)에 두고, be가 시작할 때 EC2의 IAM 역할로 직접 읽는다 | 비밀 값이 메모리에만 있고 디스크, 컨테이너 설정, 저장소에 남지 않는다. 읽고 바꾼 기록이 남는다. AWS 키를 어디에도 두지 않는다 |
| 주소 | 프론트 `app.<도메인>`, API `api.<도메인>` | [인증 흐름](../auth/auth-flow.md)에서 정했다. ADR 0005의 "프론트는 `도메인`"은 이것으로 바뀌었다 |

## 구성도
![시스템 구성도](images/system-overview.svg)

| 구성 요소 | 설정 | 근거 |
|---|---|---|
| Vercel | fe(Next.js). `app.<도메인>`. 비밀 값 없이 API 주소(`NEXT_PUBLIC_API_URL`)만 둔다 | ADR 0005 |
| EC2 | 서울 리전, 작은 인스턴스 하나(t3.micro에서 시작, 메모리 1GB). Docker Compose로 Caddy와 be 컨테이너를 띄운다. 고정 IP(탄력적 IP). 스왑 2GB를 켜서 이미지 처리와 배포 중에 메모리가 모자라 프로세스가 죽지 않게 한다 | ADR 0005 |
| Caddy | `api.<도메인>`의 HTTPS 인증서를 Let's Encrypt로 자동으로 받고 갱신한다. 80은 443으로 보낸다. be로 보낼 때 `X-Forwarded-For`에 사용자의 IP를 넣는다 | NFR-014 |
| RDS | PostgreSQL, 작은 인스턴스 하나, 한 가용 영역. 외부 접속을 막고 EC2에서만 5432로 들어온다. 자동 백업 7일 | NFR-019 |
| S3 | 운영 버킷과 개발 버킷을 나눈다. 공개 접근 차단, 버전 관리를 켠다. 수명 규칙: 이전 버전은 7일 뒤에 없애고, 이전 버전이 없는 삭제 표시와 7일이 지난 끊긴 올리기 조각도 지운다 | NFR-020, P-021, P-028 |
| Parameter Store | 운영 비밀 값. 이름은 `/classnote/prod/<이름>` | |
| ECR | be Docker 이미지. 태그는 커밋 해시이고, 최근 10개만 남긴다 | ADR 0005 |
| CloudWatch Logs | 컨테이너 로그(Docker `awslogs`). 30일 보관 | NFR-017 |
| Resend | 메일 발송. 보내는 주소는 `no-reply@mail.<도메인>` | ADR 0005 |

**네트워크**
- EC2 보안 그룹은 80, 443만 연다. SSH 포트는 열지 않고, 서버에 들어갈 때는 SSM Session Manager를 쓴다
- RDS 보안 그룹은 EC2 보안 그룹에서 오는 5432만 받는다
- Express는 `trust proxy`를 1(Caddy 한 단계)로 두고 `req.ip`로 사용자의 IP를 읽는다. 이 설정이 없으면 모든 요청이 Caddy의 IP로 보여서, IP 제한(P-005, P-008)에 한 사람이 걸리면 모두가 막힌다. 앞에 다른 프록시를 더하면 이 숫자도 함께 바꾼다
- API는 CORS로 `app.<도메인>`만 받는다 ([API 공통 규칙](../api/README.md))

## 도메인과 주소
도메인은 하나를 사서 아래처럼 나눈다 (ADR 0005 후속 작업).

| 주소 | 가리키는 곳 | DNS 레코드 |
|---|---|---|
| `<도메인>` | `app.<도메인>`으로 보낸다. v1.3에서 학원 소개 페이지를 둔다 | Vercel이 알려 주는 값 |
| `app.<도메인>` | Vercel (fe) | CNAME |
| `api.<도메인>` | EC2 탄력적 IP (Caddy) | A |
| `mail.<도메인>` | Resend 메일 발송 | SPF(TXT), DKIM(Resend가 주는 값), 반송 처리(MX) |
| `_dmarc.<도메인>` | 메일 인증 정책 | TXT `v=DMARC1; p=none` 로 시작하고, 발송이 안정되면 `quarantine`으로 올린다 |

- 메일을 루트 도메인이 아니라 `mail.<도메인>`에서 보내서, 메일 평판 문제가 다른 주소에 번지지 않게 한다

## 환경
| | 로컬 | 운영 |
|---|---|---|
| fe | `npm run dev` (localhost:3000) | Vercel |
| be | `npm run dev` (localhost:4000) | EC2 Docker |
| DB | Docker Compose의 PostgreSQL | RDS |
| 파일 | 개발 S3 버킷 | 운영 S3 버킷 |
| 메일 | 보내지 않고 콘솔에 찍는다 | Resend |
| 비밀 값 | 저장소에 올리지 않는 `.env` (예시는 `.env.example`) | Parameter Store를 be가 시작할 때 읽는다 |
| 기초 데이터 | 시연 데이터와 성능 데이터 ([데이터 정책](../database/data-policy.md)) | 관리자 계정과 내용 분류만 |

- 로컬에서는 브라우저와 API가 둘 다 `localhost`라 같은 사이트로 보고, refresh token 쿠키의 `Secure`는 개발 설정에서만 끈다
- Vercel 미리보기 주소(`*.vercel.app`)는 우리 도메인이 아니라 refresh token 쿠키를 받지 못한다. 미리보기에서는 빌드와 로그인 없는 화면만 확인한다

**be 환경 변수**
| 이름 | 비밀 | 설명 |
|---|:-:|---|
| `DATABASE_URL` | ✅ | RDS 접속 주소 (비밀번호 포함) |
| `JWT_SECRET` | ✅ | access token 서명 키 |
| `COOKIE_SECRET` | ✅ | 소셜 가입 쿠키 서명 키 |
| `RESEND_API_KEY` | ✅ | |
| `KAKAO_CLIENT_SECRET`, `GOOGLE_CLIENT_SECRET` | ✅ | 소셜 로그인 (선택) |
| `KAKAO_CLIENT_ID`, `GOOGLE_CLIENT_ID` | | |
| `APP_ORIGIN` | | `https://app.<도메인>`. CORS와 `Origin` 확인 |
| `S3_BUCKET`, `AWS_REGION` | | AWS 권한은 EC2의 IAM 역할로 받는다 |
| `MAIL_FROM` | | `no-reply@mail.<도메인>` |

- 운영에서는 비밀 값(✅)을 환경 변수가 아니라 Parameter Store의 `/classnote/prod/` 아래에서 be가 시작할 때 읽는다. 로컬에서만 `.env`에서 읽는다. 어느 쪽이든 로그에 찍지 않는다 (NFR-017)
- 서버 시간대는 로컬, GitHub Actions, 운영 모두 UTC로 둔다. 운영 Docker 이미지와 GitHub Actions는 원래 UTC이고, 로컬은 한국 시간인 컴퓨터라서 be의 실행·테스트 스크립트에 `TZ=UTC`를 넣는다. 한국 날짜와 "오늘"은 코드에서 Asia/Seoul로 계산한다 (NFR-018). 테스트와 운영의 시간대가 같아야 자정 근처의 날짜 버그가 테스트에서 드러난다
- JWT 서명 키를 바꿀 때는 Parameter Store 값을 바꾸고 be를 재시작한다. 그때 발급된 access token은 401이 되지만, refresh token은 DB에 있는 별도 값이라 화면이 갱신하면 그대로 이어진다 ([인증 흐름](../auth/auth-flow.md))

## 요청과 따로 도는 작업
be 프로세스가 켜질 때 스케줄러(`node-cron`)가 시작한다. 서버는 UTC라서 `timezone: 'Asia/Seoul'` 옵션으로 한국 시각에 맞춘다.

| 작업 | 주기 | 하는 일 | 근거 |
|---|---|---|---|
| 알림 메일 보내기 | 30초마다 | `mail_outbox`에서 `PENDING`이고 `next_attempt_at`이 지난 행을 20개까지 `FOR UPDATE SKIP LOCKED`로 집어 보낸다. 실패하면 1분, 5분, 30분 뒤로 미루고, 네 번째도 실패하면 `FAILED`로 남긴다 | NFR-023 |
| 정리 | 매일 04:00 | 아래 표를 차례로 지우고, 지운 개수를 로그에 남긴다 | [데이터 정책](../database/data-policy.md) |

| 정리 대상 | 조건 |
|---|---|
| `email_codes`, `login_failures` | 만들고 7일이 지남 |
| `refresh_tokens` | `expires_at`이 지남 |
| `mail_outbox` | 보냈거나 `FAILED`이고 30일이 지남 |
| 문제 이미지 | 올리고 24시간이 지났는데 문제에 저장되지 않음 (P-030). S3 파일과 행을 함께 지운다 |
| 학원 등록증 | 올리고 24시간이 지났는데 학원에 연결되지 않음. S3 파일과 행을 함께 지운다 |

- 확인 코드 메일은 이 작업이 아니라 요청 안에서 바로 보낸다 (NFR-022)
- 같은 메일을 두 번 보내지 않도록 `idempotency_key`를 Resend에 함께 보낸다
- Resend 무료 요금제에는 하루 보낼 수 있는 개수와 초당 요청 제한이 있다. 메일은 초당 2건 이하로 하나씩 보낸다. Resend가 한도 초과(429)를 주면 재시도 횟수에 세지 않고, 알려 준 시각이나 다음 날 0시(UTC)로 미룬다. 정확한 한도는 개발을 시작할 때 확인해 여기에 적는다
- 서버가 두 대가 되어도 `SKIP LOCKED` 덕분에 메일은 한 번만 보낸다. 정리 작업은 두 번 돌아도 결과가 같다
- `FAILED`가 생기면 로그에 경고로 남긴다. 알림은 운영하며 필요해지면 붙인다

## 배포
![배포 흐름](images/deploy-flow.svg)

**be**
1. PR과 push마다 GitHub Actions가 타입 검사, Jest, supertest를 돌린다. supertest는 서비스 컨테이너의 PostgreSQL을 쓴다
2. main에 합쳐지면 Docker 이미지를 빌드해 ECR에 올린다. GitHub Actions는 OIDC로 AWS 역할을 받아 키를 저장하지 않는다
3. SSM Run Command로 EC2에서 배포 스크립트를 돌린다: 새 이미지를 받고, 그 이미지로 `prisma migrate deploy`를 돌리고, 새 컨테이너로 바꾼다. 비밀 값은 스크립트가 아니라 각 프로세스가 시작할 때 Parameter Store에서 읽는다
4. `GET /health`(DB 연결 확인)가 실패하면 이전 이미지로 되돌린다

- 컨테이너를 바꾸는 몇 초 동안 API가 응답하지 않는다. 화면은 실패한 요청을 한 번 다시 보낸다
- 되돌려도 DB 변경은 그대로 남는다. 그래서 마이그레이션은 이전 코드가 그대로 돌 수 있게 만든다: 칸을 지우거나 이름을 바꿀 때는 새 칸을 먼저 더하고, 다음 배포에서 옛 칸을 지운다
- Docker 이미지는 `sharp`가 도는 Node 공식 이미지(Debian 계열)를 쓴다
- 메모리를 아끼려고 `sharp`는 이미지를 한 번에 하나씩 처리한다 (`sharp.concurrency(1)`, 올리기 요청을 차례로 처리)

**fe**
- Vercel이 GitHub와 연결되어, PR은 미리보기로, main은 운영(`app.<도메인>`)으로 배포한다

## 백업과 복구
| 대상 | 방법 | 근거 |
|---|---|---|
| DB | RDS 자동 백업 7일, 그 안의 원하는 시각으로 복구(PITR) | NFR-019 |
| 파일 | S3 버전 관리. 지우거나 덮어쓴 파일은 7일 동안 이전 버전에서 되살린다 | NFR-020 |
| 코드와 설정 | GitHub 저장소, ECR 이미지, Parameter Store | |

- 복구 절차와 연습 기록은 [백업과 복구](backup-restore.md)에 둔다. 첫 운영 배포 전에 한 번 해 보고 기록한다 (NFR-021)

## 비용
AWS 크레딧(약 300달러)으로 시작한다. 아래 값은 서울 리전 요금으로 어림한 것이고, 개발을 시작할 때 AWS 요금 계산기로 다시 확인해 고친다.

| 항목 | 한 달 (어림) | 비고 |
|---|---|---|
| EC2 t3.micro | 약 10달러 | |
| RDS 가장 작은 인스턴스, 저장 공간 20GB | 약 20달러 | 단일 AZ |
| 공인 IPv4 (탄력적 IP) | 약 4달러 | 공인 IPv4는 쓰는 동안 시간당 요금이 붙는다 |
| S3, ECR, CloudWatch Logs, Parameter Store | 1달러 안팎 | 시연 규모 |
| Vercel, Resend | 0 | 무료 요금제 |
| 합계 | 약 35달러 | 크레딧 300달러로 8개월쯤 |

- 크레딧 만료일은 개발을 시작할 때 결제 콘솔에서 확인해 여기에 적는다. 만료일이 먼저 오면 그날까지다
- 도메인 구입비는 크레딧으로 내지 못할 수 있다. 1년 단위로 따로 낸다
- AWS Budgets로 한 달 40달러를 넘을 것 같으면 메일을 받게 한다
- 크레딧이 끝날 때가 되면 둘 중 하나를 고른다: 비용을 내고 그대로 두기, 또는 RDS 스냅샷을 남기고 EC2와 RDS를 멈춰 시연을 닫기

## 나중에 할 것
- 스테이징 환경: 사용자가 생겨 배포 전 확인이 꼭 필요해지면 운영과 같은 구성을 한 벌 더 둔다
- 장애 알림: 지금은 로그만 남긴다. 사용자가 생기면 `/health` 외부 감시와 CloudWatch 경보를 붙인다
- 무중단 배포: 컨테이너를 둘 띄우고 Caddy가 바꿔 보내게 한다
