# Onboarding

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

### Prerequisites and checks

Use a local checkout and Python 3.9+. Installation and unit tests need no
third-party Python dependencies, host CLI, or model access. To try prose editing,
install and configure the host CLI you intend to use separately.

Run these commands from the repository root:

```bash
python3 --version
python3 -m unittest discover -s tests -v
git diff --check
```

### Try an isolated installation

This example uses Bash and `mktemp`. Keep the same shell for all commands so
`human_ton_sandbox` continues to identify the temporary project.

```bash
human_ton_sandbox="$(mktemp -d "${TMPDIR:-/tmp}/human-ton.XXXXXX")"
python3 scripts/install.py --target all --scope project \
  --project-dir "$human_ton_sandbox" --dry-run
python3 scripts/install.py --target all --scope project \
  --project-dir "$human_ton_sandbox"
python3 scripts/install.py --target all --scope project \
  --project-dir "$human_ton_sandbox" --dry-run
```

The first dry run reports four `would install` paths without writing installation
files. Installation reports three skill directories and a Kiro agent file.
The last command reports four `unchanged` paths.

You can read the installed checker's usage independently of the source package:

```bash
python3 "$human_ton_sandbox/.agents/skills/human-ton/scripts/check_literals.py" --help
```

To try editing, open this temporary project in your configured host and follow
the [usage examples](../README.md). Such a model run is a separate check from
installation and unit tests. When finished, remove only the temporary project
identified by `human_ton_sandbox`, after retaining any drafts you want to keep.

### Find the right files

| Work | Start here |
| --- | --- |
| Editing rules | [SKILL.md](../skills/human-ton/SKILL.md) and its linked references |
| Installation | [Installer reference](reference/installer.md), `scripts/install.py`, `tests/test_install.py` |
| Literal comparison | [Checker reference](reference/literal-checker.md), `tests/test_check_literals.py` |
| Prose quality review | [Evaluation record](evaluation.md) and [cases](../evals/cases.json) |

Use the [installation runbook](runbooks/installation.md) for a persistent install
or update. Follow [Contributing](../CONTRIBUTING.md) when preparing a change.

<a id="korean"></a>

## 한국어

### 준비와 검사

로컬 저장소 사본과 Python 3.9 이상을 준비합니다. 설치와 단위 테스트에는 외부
Python 의존성이나 호스트 CLI, 모델 접근 권한이 필요하지 않습니다. 실제 윤문을
해 보려면 사용할 호스트 CLI를 별도로 설치하고 설정합니다.

저장소 루트에서 실행합니다.

```bash
python3 --version
python3 -m unittest discover -s tests -v
git diff --check
```

### 임시 설치 확인

이 예시는 Bash와 `mktemp`를 사용합니다. `human_ton_sandbox`가 같은 임시 프로젝트를
가리키도록 모든 명령을 같은 셸에서 실행합니다.

```bash
human_ton_sandbox="$(mktemp -d "${TMPDIR:-/tmp}/human-ton.XXXXXX")"
python3 scripts/install.py --target all --scope project \
  --project-dir "$human_ton_sandbox" --dry-run
python3 scripts/install.py --target all --scope project \
  --project-dir "$human_ton_sandbox"
python3 scripts/install.py --target all --scope project \
  --project-dir "$human_ton_sandbox" --dry-run
```

첫 드라이런은 설치 파일을 쓰지 않고 경로 네 개에 `would install`을 표시합니다.
설치 단계에서는 스킬 디렉터리 세 개와 Kiro 에이전트 파일 하나를 보고합니다.
마지막 명령은 경로 네 개에 `unchanged`를 표시합니다.

설치된 문자열 대조 도구의 도움말은 원본 패키지와 독립적으로 읽을 수 있습니다.

```bash
python3 "$human_ton_sandbox/.agents/skills/human-ton/scripts/check_literals.py" --help
```

윤문을 확인하려면 설정을 마친 호스트에서 이 임시 프로젝트를 열고
[사용 예시](../README.md)를 따릅니다. 이런 모델 실행은 설치 및 단위 테스트와
별개의 검사입니다. 작업을 마치면 보관할 원고를 먼저 옮기고 `human_ton_sandbox`가
가리키는 임시 프로젝트만 제거합니다.

### 작업할 파일 찾기

| 작업 | 시작 위치 |
| --- | --- |
| 편집 지침 | [SKILL.md](../skills/human-ton/SKILL.md)와 연결된 참고 문서 |
| 설치 | [설치 도구 참고](reference/installer.md), `scripts/install.py`, `tests/test_install.py` |
| 문자열 대조 | [대조 도구 참고](reference/literal-checker.md), `tests/test_check_literals.py` |
| 윤문 품질 검토 | [평가 기록](evaluation.md)과 [원고](../evals/cases.json) |

계속 사용할 설치나 업데이트는 [설치 운영 안내](runbooks/installation.md)를,
변경을 제출할 때는 [기여 안내](../CONTRIBUTING.md)를 따릅니다.
