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

## 브랜치와 버전

kairosmotors 공통 규칙을 따릅니다: [git-branch-version-rules-all-repos](https://github.com/kairosmotors/.github-private/blob/release/docs/git-branch-version-rules-all-repos.md) (조직 멤버만 열림)

`feature-`·`fix-`·`docs-` → PR → `dev` → PR → `staging` → PR → `release` → 안정되면 `main`

이 저장소만 다른 점:

- **결재 라인에 보여 줄 사이트는 `release`에서 올립니다.** GitHub Pages가 저장소마다 사이트를 하나만 주므로 `https://kairosmotors.github.io`는 `release` 내용입니다
- **시험 환경이 따로 없습니다.** `staging`에서는 빌드·확인만 합니다
- 기본 브랜치는 `dev`(2026-12-15부터)지만 PR은 base를 꼭 적습니다(개발은 `--base dev`)
