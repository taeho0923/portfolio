# 포트폴리오 사이트

퍼블리셔 & 프론트엔드 개발자 김태호의 포트폴리오. 사용자와는 한국어로 대화한다. 명령 실행 시 표시되는 설명(description)과 진행 메시지도 한국어로 쓴다.

- 라이브: https://taeho0923.github.io/portfolio/
- 스택: Next.js 16 (App Router, 정적 export), React 19, TypeScript, SCSS Modules, pnpm

## 명령어

- `pnpm dev`: 로컬 확인
- `pnpm build`: 정적 파일을 `out/`에 생성. 수정 후 항상 통과 여부를 확인한다
- `pnpm lint`: `ThemeToggle.tsx`의 `set-state-in-effect` 오류 1건은 기존에 있던 것

## 배포

- `main`에 푸시하면 GitHub Actions(`.github/workflows/deploy.yml`)가 GitHub Pages에 바로 배포한다
- 푸시가 곧 공개이므로, 커밋·푸시는 사용자에게 확인받은 뒤에 한다
- Pages에서는 `/portfolio` 하위 경로로 서빙된다 (`GITHUB_PAGES=true`일 때 `basePath` 적용)

## 콘텐츠: `src/data/portfolio.ts`

사이트 문구는 모두 이 파일에서 관리한다.

- `projects` (구축 프로젝트)
  - `title`에는 프로젝트·고객사명만 쓴다. "웹사이트", "리뉴얼", "이벤트" 같은 유형은 `labels`에 넣는다
  - "홈페이지"는 라벨에서 "웹사이트"로 통일한다
  - 배열 순서가 곧 노출 순서이고, 앞 6개가 메인에 나온다
- `maintenance` (유지·운영): `points`는 작업 내용, `tags`는 사용 기술. `tags`를 생략하면 `maintenanceTags`가 표시되므로 실제 기술과 다르면 직접 지정한다
- `stats` (경력 숫자): 만으로 채운 햇수에 `+`를 붙인다. 퍼블리싱은 2022년, 프론트엔드는 2024년 10월에 시작했다. 해가 지났으면 갱신을 제안한다
- 이력서 성격의 사이트이므로 하지 않은 작업이나 기술을 지어내지 않는다. 모르는 내용은 사용자에게 묻는다

## 디자인

- 토큰은 `src/styles/_variables.scss`, 색상은 `globals.scss`의 CSS 변수(라이트/다크), 공용 스타일은 `_mixins.scss`
- 색상은 하드코딩하지 않고 CSS 변수를 쓴다. 무채색 웜톤을 유지하고, 라이트·다크 모두 확인한다
- 폰트: 본문·제목은 Pretendard, 번호·연도·기술 태그는 Geist Mono. 한글이 없는 웹폰트를 본문이나 제목에 쓰지 않는다
- 제목 굵기는 `$weight-display`로 한 번에 조절한다
- 클릭할 수 있는 카드에만 hover 효과를 준다 (유지·운영 카드는 링크가 아님)
