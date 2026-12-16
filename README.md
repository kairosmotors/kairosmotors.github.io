# kairosmotors.github.io

카이로스모터스 **회사 사이트 리뉴얼 예시(시안)** 를 보여 주는 GitHub Pages 조직 사이트(organization site)입니다.

- **용도:** 리뉴얼을 이렇게 하면 좋겠다는 디자인 시안을 **내부 결재 라인에 보여 주고 시험하는 용도**로만 씁니다
- **지금 회사 사이트는 그대로 둡니다.** 기존 도메인(DNS)은 이 저장소에 연결하지 않습니다(사용자 지정 도메인(custom domain) 안 씀)
- **외부 공개용이 아닙니다.** 주소 `https://kairosmotors.github.io`는 github가 들어가 회사 사이트 주소로 쓰기 어색하므로, 내부에서 시안을 볼 때만 씁니다. 리뉴얼이 결재되면 실제 사이트는 따로 정해서 만듭니다

## 공개 저장소 주의

이 저장소는 **공개(Public)** 입니다(GitHub Free에서 Pages는 공개 저장소만 됨). 내부 결재용이라도 주소를 아는 사람은 누구나 사이트를 볼 수 있고, 파일과 git 기록도 누구나 볼 수 있습니다. 그래서 아래는 넣지 않습니다.

- 비밀번호, 토큰, API 키 같은 비밀 값
- 서버 주소(IP), 내부 설정, 내부 문서 링크
- 아직 공개하면 안 되는 내용(결재 전 계획, 가격, 고객 정보 등). 시안의 글은 지금 회사 사이트에 이미 공개된 내용이나 예시 문구로 채웁니다

검색 엔진에 시안이 잡히지 않게 모든 페이지 `<head>`에 `<meta name="robots" content="noindex, nofollow">`를 넣고, 사이트 맨 위에 `robots.txt`(`Disallow: /`)를 둡니다.

## GitHub Pages로 할 수 있는 것 (2026-12-16 정리)

GitHub Pages는 **정적 사이트(static site)만** 올립니다. 미리 만들어 둔 파일을 그대로 보여 주므로, 화면은 거의 다 만들 수 있고 서버가 필요한 기능만 안 됩니다. 아래는 GitHub 공식 문서 기준이며, 한도는 바뀔 수 있으니 큰 결정 전에는 [GitHub Pages 한도](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)를 다시 봅니다.

되는 것:

- HTML, CSS, JavaScript, 이미지, 폰트, 동영상 파일
- 반응형(모바일) 화면, 애니메이션, 슬라이더, 탭, 지도 삽입(iframe) 같은 화면 쪽 기능
- 빌드 도구: Jekyll은 기본으로 되고, React·Vite·Vue·Astro·Hugo 같은 것은 GitHub Actions로 빌드해서 올림
- HTTPS 자동 적용, 직접 만든 `404.html`
- 브라우저의 JavaScript가 공개 API를 부르는 것(공개 저장소라 API 키는 넣지 않음)

안 되는 것:

- 서버 코드(PHP·Python·Node 서버), DB, 로그인
- 문의 폼 저장·메일 발송(외부 서비스가 필요하고, 결재용 시안이라 넣지 않음)
- 서버 쪽 설정: 응답 헤더, 서버 리다이렉트, 비밀번호로 막기
- 접근 제한: 무료 플랜에서는 주소를 아는 사람은 누구나 봄(비공개 Pages는 Enterprise Cloud만)
- 쇼핑몰·사업용 무료 호스팅으로 쓰는 것(GitHub 약관). 시안을 보여 주는 용도는 괜찮음

용량과 한도:

| 항목 | 한도 |
|---|---|
| 올라가는 사이트 크기 | 1GB 이하 |
| 저장소 크기 | 1GB 이하 권장 |
| 파일 하나 | 100MB 이하(git 제한). 동영상·큰 이미지는 줄여서 넣음 |
| 트래픽 | 한 달 100GB 정도(느슨한 한도) |
| 배포 한 번 | 10분 안 |
| 브랜치에서 바로 빌드 | 한 시간에 10번 정도(느슨한 한도, Actions로 배포하면 해당 없음) |

## 사이트 파일을 두는 곳

- **`docs/` 는 쓸 수 없습니다.** `.gitignore` 에 `docs/**` 가 있어 커밋되지 않으므로, Pages 배포 폴더로 `/docs` 를 고르지 않습니다. 이 저장소에 남길 기록은 이 README에 적습니다
- 빌드 없이 순수 HTML/CSS로 만들면 저장소 맨 위(`/`)에 두고, Settings → Pages 의 Source를 "Deploy from a branch", 브랜치 `release`, 폴더 `/ (root)` 로 둡니다
- React·Vite처럼 빌드가 필요하면 **GitHub Actions로 배포**합니다. Settings → Pages 의 Source를 "GitHub Actions" 로 두고, 빌드 결과물(`dist/`)은 커밋하지 않습니다. 조직 사이트라 주소 맨 위에서 열리므로 `vite.config` 의 `base` 는 `/` 그대로 둡니다
- 배포 워크플로는 `release` 에 합쳐졌을 때만 배포하고, 조건은 `default_branch` 대신 브랜치 이름(`release`)으로 적습니다. PR·`dev`·`staging` 에서는 빌드만 합니다

## 브랜치와 버전

kairosmotors 공통 규칙을 따릅니다: [git-branch-version-rules-all-repos](https://github.com/kairosmotors/.github-private/blob/HEAD/docs/git-branch-version-rules-all-repos.md) (조직 멤버만 열림)

`feature-`·`fix-`·`docs-` → PR → `dev` → PR → `staging` → PR → `release` → 안정되면 `main`

이 저장소만 다른 점:

- **결재 라인에 보여 줄 사이트는 `release`에서 올립니다.** GitHub Pages가 저장소마다 사이트를 하나만 주므로 `https://kairosmotors.github.io`는 `release` 내용입니다
- **시험 환경이 따로 없습니다.** `staging`에서는 빌드·확인만 합니다
- 기본 브랜치는 `dev`(2026-12-15부터)지만 PR은 base를 꼭 적습니다(개발은 `--base dev`)
