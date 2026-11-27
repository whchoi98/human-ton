# Contributing

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

### Start locally

Use Python 3.9+ and a local checkout. The scripts and tests use the standard
library; no dependency installation is needed. Follow [onboarding](docs/onboarding.md)
to try the package in a temporary project.

Edit `skills/human-ton/` for shared skill changes, `scripts/install.py` for
installation, and `integrations/kiro/human-ton.json` for the Kiro agent template.
The [architecture](docs/architecture.md) explains how these pieces fit.

### Validate a change

From the repository root:

```bash
python3 -m unittest discover -s tests -v
git diff --check
```

For installer or checker behavior changes, exercise the affected success and
failure paths in `tests/`. For editing-rule changes, use relevant
[evaluation cases](evals/cases.json) and compare meaning, voice, and scope
manually. Passing Python tests does not establish editing quality.

The [trigger cases](evals/trigger-cases.json) are fixtures, not measured automatic
selection results. Record later model or host CLI evaluations separately with
the actual CLI, model, skill version, and checks performed. Preserve existing
files in `evals/results/`.

Check local document links and command examples after documentation changes.
The repository currently has no bundled documentation checker or CI workflow.
Keep new English/Korean guides aligned and preserve existing single-language
documents.

### Prepare a review

Update the affected guides and [Unreleased](CHANGELOG.md#unreleased).
The skill version lives in `skills/human-ton/SKILL.md`; ordinary documentation
changes do not require a release bump. Preserve published history and previous
[evaluation evidence](docs/evaluation.md).

Inspect `git status --short`, `git diff`, and, after staging selected files,
`git diff --cached`. Keep installed copies, backups, and unrelated work out of
the change. Describe the problem, resulting behavior, checks actually run,
and any untested runtime behavior in the commit or pull request.

The project uses the [MIT license](LICENSE). Keep the package license and
[third-party notices](skills/human-ton/THIRD_PARTY_NOTICES.md) with redistributed
skill files.

<a id="korean"></a>

## 한국어

### 로컬에서 시작하기

Python 3.9 이상과 로컬 저장소 사본을 준비합니다. 스크립트와 테스트는 표준
라이브러리만 쓰므로 의존성을 따로 설치할 필요가 없습니다.
[시작 안내](docs/onboarding.md)에 따라 임시 프로젝트에서 패키지를 확인할 수 있습니다.

공통 스킬은 `skills/human-ton/`, 설치 도구는 `scripts/install.py`, Kiro 에이전트
템플릿은 `integrations/kiro/human-ton.json`에서 수정합니다. 구성 요소의 관계는
[아키텍처](docs/architecture.md)에 설명했습니다.

### 변경 검증하기

저장소 루트에서 실행합니다.

```bash
python3 -m unittest discover -s tests -v
git diff --check
```

설치 도구나 문자열 대조 도구의 동작을 바꾸면 `tests/`에서 관련 성공 경로와 실패
경로를 확인합니다. 편집 지침을 바꾸면 해당 [평가 원고](evals/cases.json)를 사용해
의미와 말투, 수정 범위를 직접 대조합니다. Python 테스트 통과만으로 윤문 품질을
검증했다고 볼 수는 없습니다.

[자동 선택용 입력](evals/trigger-cases.json)은 시험용 사례이며 자동 선택률을 측정한
결과가 아닙니다. 이후 모델이나 호스트 CLI로 평가하면 실제 사용한 CLI, 모델, 스킬
버전과 수행한 검사를 별도로 기록합니다. `evals/results/`의 기존 파일은 보존합니다.

문서를 바꾼 뒤에는 로컬 링크와 명령 예시를 확인합니다. 현재 저장소에는 문서 검사
도구나 CI 워크플로가 포함되어 있지 않습니다. 새 영문·한국어 안내는 서로 맞추고,
기존 단일 언어 문서는 그 형식을 유지합니다.

### 리뷰 준비하기

영향받는 안내 문서와 [Unreleased](CHANGELOG.md#unreleased)를 갱신합니다.
스킬 버전은 `skills/human-ton/SKILL.md`에 있습니다. 일반적인 문서 변경에는 버전을
올릴 필요가 없습니다. 배포 이력과 이전 [평가 근거](docs/evaluation.md)는 보존합니다.

`git status --short`, `git diff`를 확인하고, 의도한 파일만 스테이징한 뒤
`git diff --cached`를 검토합니다. 설치 사본, 백업, 관련 없는 작업은 변경에 넣지
않습니다. 커밋이나 풀 리퀘스트에는 문제와 바뀐 동작, 실제 수행한 검사, 확인하지
못한 런타임 동작을 적습니다.

프로젝트는 [MIT 라이선스](LICENSE)를 사용합니다. 스킬 파일을 재배포할 때는 패키지의
라이선스와 [외부 저작권 고지](skills/human-ton/THIRD_PARTY_NOTICES.md)를 함께 유지합니다.
