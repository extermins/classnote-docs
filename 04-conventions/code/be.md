# be 코드 구조

`classnote-be`의 폴더는 **기능별로** 나눈다. Issue 하나가 대개 폴더 하나 안에서 끝나고, 폴더 하나가 [API 명세](../../02-design/api/README.md)의 문서 하나와 짝이 된다.

## 폴더
```
src/
  app.ts            Express 앱 조립 (공통 미들웨어, 모듈 라우터 연결). 포트를 열지 않는다
  server.ts         포트를 열고 예약 작업을 시작한다
  common/           여러 기능이 같이 쓰는 것 (권한 미들웨어, 에러, 메일, S3, 날짜 계산)
  modules/
    auth/
      router.ts     경로, 권한 미들웨어, zod 검사, service 호출
      service.ts    업무 규칙, Prisma로 DB 읽고 쓰기
      schema.ts     요청의 zod 스키마
      auth.test.ts  supertest
    academy/
    ...
prisma/
  schema.prisma
  migrations/
```

## 모듈
모듈 이름은 API 명세 문서 이름과 같다.

| 모듈 | API 명세 |
|---|---|
| `auth` | [auth.md](../../02-design/api/auth.md) |
| `me` | [me.md](../../02-design/api/me.md) |
| `academy` | [academy.md](../../02-design/api/academy.md) |
| `members` | [members.md](../../02-design/api/members.md) |
| `classes` | [classes.md](../../02-design/api/classes.md) |
| `categories` | [categories.md](../../02-design/api/categories.md) |
| `files` | [files.md](../../02-design/api/files.md) |
| `questions` | [questions.md](../../02-design/api/questions.md) |
| `exam-papers` | [exam-papers.md](../../02-design/api/exam-papers.md) |
| `exams` | [exams.md](../../02-design/api/exams.md) |
| `grading` | [grading.md](../../02-design/api/grading.md) |
| `my` | [my.md](../../02-design/api/my.md) |
| `analysis` | [analysis.md](../../02-design/api/analysis.md) |
| `admin` | [admin.md](../../02-design/api/admin.md) |

## 규칙
- 파일은 `router.ts`, `service.ts`, `schema.ts`, 테스트 세 종류로 시작한다. 파일이 길어지면 그때 나눈다
- controller와 repository 계층은 따로 두지 않는다. 요청을 다루는 일은 `router.ts`가, 업무 규칙과 DB는 `service.ts`가 맡는다
- 다른 모듈의 기능이 필요하면 그 모듈의 `service.ts`를 부른다. 다른 모듈의 `router.ts`는 부르지 않는다
- 응답의 권한 값(`canEdit` 등)은 서버 검사와 같은 함수로 만든다. 그 함수는 `service.ts`에 둔다 ([API 공통 규칙](../../02-design/api/README.md))
- 테스트는 고치는 파일 옆에 둔다. supertest는 `app.ts`를 바로 불러 쓴다
- 예약 작업은 일을 하는 함수를 그 데이터의 모듈에 두고, `server.ts`에서 node-cron에 등록한다
