# kairosmotors.github.io

카이로스모터스 GitHub Pages 조직 사이트(organization site)입니다. 지금은 **시험용**이고, 나중에 회사에서 쓰던 도메인(DNS)을 사용자 지정 도메인(custom domain)으로 연결해 예시 사이트로 씁니다.

## 공개 저장소 주의

이 저장소는 **공개(Public)** 입니다(GitHub Free에서 Pages는 공개 저장소만 됨). 파일과 git 기록을 누구나 볼 수 있으므로 아래는 넣지 않습니다.

- 비밀번호, 토큰, API 키 같은 비밀 값
- 서버 주소(IP), 내부 설정, 내부 문서 링크

## 브랜치와 버전

kairosmotors 공통 규칙을 따릅니다: [git-branch-version-rules-all-repos](https://github.com/kairosmotors/.github-private/blob/release/docs/git-branch-version-rules-all-repos.md) (조직 멤버만 열림)

`feature-`·`fix-`·`docs-` → PR → `dev` → PR → `staging` → PR → `release`(기본 브랜치) → 안정되면 `main`

이 저장소만 다른 점:

- **운영 사이트는 `release`에서 올립니다.** GitHub Pages가 저장소마다 사이트를 하나만 주므로 `https://kairosmotors.github.io`(또는 연결한 도메인)는 `release` 내용입니다
- **시험 환경이 따로 없습니다.** `staging`에서는 빌드·확인만 합니다
- PR은 기본 브랜치가 `release`라 base를 꼭 적습니다(개발은 `--base dev`)
