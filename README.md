# robin-cloud-deploy

Robin-Cloud의 **CI 배포 로직**을 담는 재사용 워크플로. 온보딩된 프로젝트는 이걸 한 번
호출하면 변경된 컴포넌트만 빌드→ECR 푸시→배포 요청까지 끝난다. **레포 시크릿 0개**
(GitHub OIDC로 단기 자격을 콘솔에서 벤딩).

---

## ⚠️ 이 레포는 런타임 의존이다 — 삭제하지 말고 archive

온보딩된 **모든** 프로젝트의 CI가 매 push마다 이 레포를 참조한다. 삭제하면 그 프로젝트
전부의 배포가 즉시 멈춘다.

이 경고가 있는 이유는 실제로 한 번 겪었기 때문이다. 이전 세대는 배포 액션이
`robintech-seoul/robin-cloud-onboarding` 안에 있었다. 그 레포는 이름 그대로 **1회성
온보딩 도구**로 읽혔고, 온보딩이 끝난 뒤 deprecated 판정을 받아 삭제됐다 —
`.github/actions/deploy-component`가 **영속 런타임 의존**이라는 사실이 이름에
드러나지 않았기 때문이다. 결과적으로 온보딩된 프로젝트의 배포가 전부 정지했고,
`raxis`는 마침 코드 변경 push가 있어서 드러났을 뿐이다(문서만 push하던 레포는
path filter로 job이 스킵돼 조용히 깨져 있었다).

그래서 이 레포는:

1. **이름이 기능**이다(`deploy`). "온보딩"처럼 완료되는 일이 아니다.
2. **대체될 때는 archive**한다. archived 레포는 읽기 전용이지만 `uses:` 해석은 계속 된다.
3. **public**이다. 아래 참조.

## public이어야 하는 이유

호출자는 다른 조직에 있을 수 있다(예: `rbtckr/raxis` → `robintech-seoul/…`).
GitHub Actions의 워크플로 `GITHUB_TOKEN`은 **자기 레포 스코프**라서, **다른 조직의
private 레포**에 있는 워크플로/액션은 원리적으로 해석할 수 없다(조직 단위 Actions 공유
설정도 같은 조직 안에서만 유효하다).

이 레포는 키리스 설계라 비밀이 하나도 없으므로 공개해서 잃는 것이 없다.
**private으로 바꾸면 크로스 조직 호출자가 전부 깨진다.**

---

## 사용법

```yaml
# .github/workflows/deploy-robin-cloud.yml (호출자 레포)
name: Deploy to Robin-Cloud

on:
  push:
    branches: [main]
  workflow_dispatch: {}          # 수동 실행 = 전체 컴포넌트 빌드

permissions:
  id-token: write                # OIDC → 콘솔 자격 벤딩. 이것만 있으면 된다.
  contents: read

jobs:
  deploy:
    uses: robintech-seoul/robin-cloud-deploy/.github/workflows/deploy-component.yml@v1
```

프론트엔드 빌드타임 변수처럼 빌드 인자가 필요하면:

```yaml
jobs:
  deploy:
    uses: robintech-seoul/robin-cloud-deploy/.github/workflows/deploy-component.yml@v1
    secrets:
      build_args: |
        VITE_API_BASE_URL=${{ secrets.VITE_API_BASE_URL }}
```

### 강제 재빌드는 `only` 로 좁혀라 — 특히 인증을 들고 있는 컴포넌트

이미 머지된 코드를 배포해야 하는데 마지막 커밋이 어떤 컴포넌트의 `watch` 에도 안 걸릴
때(예: CI 설정만 고친 커밋), 전체 빌드를 강제하고 싶어진다. 수동 실행(`workflow_dispatch`)
은 **전 컴포넌트**를 빌드한다.

그게 위험한 경우가 있다. **이미지 빌드 *후* 컨테이너 안에서 대화형으로 확립한 자격**
(in-pod OAuth 로그인 등)을 들고 있는 컴포넌트는 재빌드마다 그 자격을 잃는다. 무관한
수정을 배포하려다 그 컴포넌트까지 딸려 롤되면 복구는 수동 작업이 된다.

실제로 raxis 에서 그렇게 됐다 — epic 기능은 server/app/core 만 건드렸는데, CI 수정
커밋을 배포하려고 수동 실행했더니 worker 까지 재빌드돼 in-pod claude 인증이 끊겼다
(`auth_ok=False` → 모든 자율 턴 실패). 그래서 `only` 가 있다:

```bash
gh workflow run "Deploy to Robin-Cloud" -f only=app,server
```

`only` 는 **좁히기만** 한다(변경 감지/`all` 결과와 교집합). 선택되지 않은 이름을 적으면
경고만 남기고 무시한다.

### 컴포넌트 설정은 호출자의 `robin-deploy.yaml`에서 읽는다

```yaml
project: raxis
components:
  - module: app                       # → ECR raxis-app
    context: ./raxis-app              # Dockerfile 기본값 = <context>/Dockerfile

  - module: server
    context: .                        # 모노레포: 공유 sibling을 COPY하려면 넓은 컨텍스트
    dockerfile: raxis-server/Dockerfile
    watch:                            # 이 글롭이 바뀔 때만 재빌드
      - 'raxis-server/**'
      - 'raxis-core/**'

  - module: worker
    context: ./raxis-worker
```

`watch`를 생략하면 컴포넌트 디렉터리(`<context>/**`)가 기본값이다. `context: .`이면서
`watch`가 없으면 모든 변경에 재빌드된다 — 정직한 기본값이지만 보통은 `watch`를 명시하는
게 낫다.

**이 설정을 호출자 워크플로에 `with:`로 넘기지 않는 것이 핵심 설계다.** 이전 세대는
컴포넌트 설정과 자격을 전부 `with:`/`secrets:`로 넘겼고, 액션의 입력 목록이 바뀌었을 때
(v1 시크릿 방식 → v2 키리스) 호출자들이 **조용히 낡았다**. 실제로 `raxis`는 v2에 존재하지
않는 `aws-account-id`·`oidc-role`·`deploy-token`을 계속 넘기고 있었다. 배포되는 레포에서
설정을 읽으면 그 실패 모드가 구조적으로 사라진다.

---

## 동작

| # | 단계 | 비고 |
|---|---|---|
| 1 | 호출자 `robin-deploy.yaml` 파싱 → 컴포넌트 맵 + 변경 감지 글롭 | `plan` job |
| 2 | `dorny/paths-filter`로 변경된 컴포넌트 선별 | push는 `github.event.before`와 diff |
| 3 | GitHub OIDC JWT(`audience=robin-cloud`) → `POST /projects/{p}/registry-credentials` | 단기·프로젝트 스코프 ECR 자격 |
| 4 | `docker login` → 빌드 → `:{sha}` + `:latest` 푸시 | Dockerfile 있으면 Docker, 없으면 Buildpacks |
| 5 | **새** OIDC JWT → `POST /projects/{p}/deployments` | 빌드가 수 분 걸리면 3번 토큰은 이미 만료 |

**5번의 JWT 재발급은 실수로 넣은 중복이 아니다.** GitHub OIDC 토큰은 수 분 내 만료되고
빌드는 그보다 오래 걸리는 경우가 흔하다. 벤딩 때 받은 토큰을 재사용하면 긴 빌드에서만
간헐적으로 배포 요청이 401로 죽는다 — 재현이 어려운 부류의 버그다.

기타 방어:
- 자격 벤딩/배포 요청 모두 **503 1회 재시도**(serve 웜업).
- ECR 레포가 벤딩 목록에 없으면 **경고**(콘솔은 ECR 레포를 자동 생성하지 않으며, 그냥
  두면 push가 불친절한 404로 죽는다).
- 배포 요청 404는 **경고**로 넘긴다("아직 온보딩 전" — 이미지는 ECR에 올라갔다).

---

## 버전 규약

호출자는 **이동식 메이저 태그**를 고정한다: `@v1`.

```
@v1     ← 권장. 하위 호환 개선을 자동으로 받는다
@v1.2.0 ← 완전 고정이 필요할 때
@main   ← 금지. 가변 tip에 CI를 매달면 잘못된 커밋 하나로 모든 프로젝트가 멈춘다
```

### 릴리스 절차

1. `main`에 머지.
2. `vX.Y.Z` 태그를 붙인다.
3. 메이저 태그를 옮긴다: `git tag -f v1 vX.Y.Z && git push -f origin v1`.

호환성이 깨지는 변경(입력 제거/의미 변경)은 **메이저를 올린다.** 이전 메이저 태그는
그대로 남겨 기존 호출자가 계속 돌게 한다 — 이전 세대가 `@main`을 써서 이 완충이 없었다.

---

## 계보

`robintech-seoul/robin-cloud-onboarding`의 `.github/actions/deploy-component` v2를
계승한다(키리스 자격 벤딩, 2026-07-20). 처음부터 키리스이므로 **레포 시크릿이 필요 없다**
— 예전 `AWS_ACCOUNT_ID`·`ROBIN_OIDC_ROLE`·`ROBIN_DEPLOY_TOKEN`은 쓰지 않으며, 호출자
레포에 남아 있으면 지워도 된다.

바뀐 점:
- composite action → **reusable workflow**(`permissions`·matrix·path filter까지 중앙화 →
  호출자가 실제로 몇 줄).
- 컴포넌트 설정을 입력이 아니라 호출자의 `robin-deploy.yaml`에서 **런타임에 읽음**.
- 온보딩 생성기와 **수명 분리** — 이 레포는 생성기가 아니라 배포 런타임이다.
