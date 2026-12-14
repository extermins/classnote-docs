# 기술 스택

선택 이유는 [ADR 0005](../../03-adr/0005-tech-stack.md)에 있다. 버전은 개발을 시작할 때 각 저장소에서 고정하고 여기에 적는다.

| 영역 | 기술 | 버전 | 이유 |
|---|---|---|---|
| 언어 | TypeScript | | ADR 0005 |
| 프론트 | Next.js (App Router), React | | ADR 0005 |
| 화면 스타일 | Tailwind CSS, shadcn/ui (Radix UI) | | [fe 코드 구조](../../04-conventions/code/fe.md) |
| 문제 에디터 | Tiptap, MathLive, KaTeX(mhchem) | | ADR 0003 |
| 백엔드 | Node.js, Express | | ADR 0005 |
| 인증 | JWT access token + Refresh Token Rotation | | ADR 0004 |
| DB | PostgreSQL (AWS RDS) | | ADR 0005 |
| DB 접근 | Prisma | | ADR 0005 |
| 파일 저장소 | AWS S3 (비공개 버킷, 서명 URL, 버전 관리) | | ADR 0005 |
| 메일 발송 | Resend, React Email | | ADR 0005 |
| 입력 검증 | zod | | ADR 0005 |
| 테스트 | Jest, supertest | | ADR 0005 |
| 배포 | Vercel(프론트), AWS EC2 + Docker(백엔드), AWS ECR | | ADR 0005 |
| CI/CD | GitHub Actions | | ADR 0005 |
| HTTPS | Caddy (Let's Encrypt 자동 인증서) | | [시스템 구성](system-overview.md) |
| 비밀 값 | AWS Systems Manager Parameter Store | | [시스템 구성](system-overview.md) |
| 로그 | AWS CloudWatch Logs | | [시스템 구성](system-overview.md) |
| 예약 작업 | node-cron (be 프로세스 안) | | [시스템 구성](system-overview.md) |
| 파일 받기, 이미지 처리 | multer, sharp | | [파일 API](../api/files.md) |
