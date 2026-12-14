# fe 코드 구조

`classnote-fe`는 Next.js App Router를 쓴다. 화면 폴더는 [화면 목록](../../02-design/screens/screen-list.md)의 경로와 똑같이 둔다.

## 폴더
```
src/
  app/
    login/page.tsx            SCR-001 `/login`
    signup/owner/page.tsx     SCR-003 `/signup/owner`
    questions/
      page.tsx
      _components/            이 화면들에서만 쓰는 부품
    ...
  components/
    ui/                       shadcn/ui 부품 (`npx shadcn add`로 복사한 코드)
    ...                       여러 화면이 같이 쓰는 부품
  lib/
    api.ts                    API 호출 (access token, 갱신, 에러 응답 처리)
```

## 스타일
Tailwind CSS와 shadcn/ui를 쓴다.

| 쓰는 것 | 이유 |
|---|---|
| Tailwind CSS | 색, 간격, 글자 크기를 설정 한 곳에 정하고 화면은 그 이름만 쓴다 |
| shadcn/ui (Radix UI) | 폼, 표, 대화상자, 드롭다운 같은 부품이 키보드 조작과 화면 읽기 프로그램까지 처리되어 있다. 부품 코드를 저장소에 복사하므로 직접 고칠 수 있다 |

## 규칙
- 화면은 [Figma](../../07-ui/README.md)에 그린 대로 만들고, 색, 간격, 글자 크기는 디자인 규칙에 정한 테마 이름만 쓴다. `text-[13px]`, `bg-[#123456]` 같은 임의 값은 쓰지 않는다
- 휴대폰부터 맞춘다. 클래스는 휴대폰 기준으로 쓰고 `md:`, `lg:`로 넓힌다 (NFR-005). 360px에서 깨지지 않는다 (NFR-004)
- shadcn/ui 부품을 고칠 때는 `components/ui/` 안의 코드를 고친다. 같은 부품을 감싸는 새 부품을 만들지 않는다
- 한 화면에서만 쓰는 부품은 그 화면 폴더의 `_components/`에 두고, 두 화면 이상에서 쓰면 `components/`로 옮긴다
- 인쇄 화면은 `print:` 접두어로 화면과 인쇄를 나누고, A4 2단 배치처럼 길어지는 CSS는 그 화면 폴더의 CSS 파일에 둔다
- API 호출은 `lib/api.ts`를 거친다. 화면에서 `fetch`를 바로 부르지 않는다
