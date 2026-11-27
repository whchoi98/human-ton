# Installer

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

### Overview

`scripts/install.py` copies the canonical skill package using Python 3.9+ and
the standard library. Its source repository is found relative to the script;
the installation base is selected separately. Run the commands below from the
repository root.

```bash
python3 scripts/install.py --help
```

### Components and CLI

| Option | Default | Behavior |
| --- | --- | --- |
| `--target` | `all` | `codex`, `claude`, `kiro`, or all three |
| `--scope` | `project` | `project` uses the project base; `user` uses `Path.home()` |
| `--project-dir` | Current working directory | Project base; rejected with `--scope user` |
| `--dry-run` | Off | Validate and report without writing; conflicts still fail |
| `--replace` | Off | Permit backup and replacement of differing existing content |

Paths relative to the selected base:

| Target | Skill directory | Additional file |
| --- | --- | --- |
| `codex` | `.agents/skills/human-ton/` | None |
| `claude` | `.claude/skills/human-ton/` | None |
| `kiro` | `.kiro/skills/human-ton/` | `.kiro/agents/human-ton.json` |

`install()` compares file contents and directory structure, not permissions or
modification times. Matching destinations produce `unchanged`, even with
`--replace` or `--dry-run`. New destinations produce `installed`; replacements
produce `replaced` with the backup path. A dry run uses `would install` or
`would replace` for destinations that would change.

Normal reports go to stdout. Installation failures go to stderr as `error: ...`.
Exit `0` means success, including an unchanged or valid dry run; `1` is an
installation failure; `2` is an argument parsing error.

If staging-directory cleanup fails after a successful installation, its warning
goes to stdout and the exit code remains `0`. If installation also failed, the
cleanup warning is included in the error on stderr.

### Key decisions

Preflight validates all selected destinations before writing, rejects symbolic
links and special files, and refuses overlap between source inputs and either
selected destinations or the `.human-ton` work directory. Conflicts require
`--replace`, including during a dry run; this flag does not bypass path checks.

Extra files inside an existing installation, including local notes and caches,
count as conflicts. Replacement backs up and replaces the whole differing
directory or file without merging contents. Matching destinations are left
untouched and create no backup, even with `--replace`.

`_apply()` prepares every changed item under `<base>/.human-ton/.stage-*`,
verifies the staged contents against the preflight snapshot, rechecks all
selected destinations, including unchanged ones, and then promotes changes with
per-path renames. Changed existing items are moved under
`<base>/.human-ton/backups/<run>/` with their paths relative to the base, outside
skill discovery directories. Each replacement run uses a distinct backup
directory; earlier backups remain in place.

On an installation error, `_rollback()` tries to remove newly installed items
and restore backed-up items in reverse order. If it detects changed installed
content or an occupied restoration path, it reports a rollback error. An
incomplete rollback lists the paths it could not recover and reports the backup
run directory, if one was created. Previous content may already be restored or
remain in backups; a fresh destination has no previous copy to restore.

Renames are atomic per path, not a crash-proof transaction across paths.
There is no locking; avoid concurrent installations or edits to the source
and destinations.

For `--target kiro` or `--target all`, `_kiro_config()` requires the repository
template's `resources` to be exactly
`["skill://.kiro/skills/human-ton/SKILL.md"]`. A missing or invalid template blocks
all selected installations; the other single targets do not read it. User scope
changes the installed resource to `skill://~/.kiro/skills/human-ton/SKILL.md`.
Other template fields and the source template are retained.
`__pycache__` directories and `*.pyc` files are excluded from source copies.

### Code pointers

- [install.py](../../scripts/install.py): `install()`, `_apply()`, `_rollback()`, `_kiro_config()`, and `main()`.
- [Installer tests](../../tests/test_install.py): copying, idempotency, conflicts, path validation, backups, and injected failures.
- [Kiro template](../../integrations/kiro/human-ton.json): resources and tool configuration.

### Cross-references

Use [onboarding](../onboarding.md#english) for an isolated check,
the [runbook](../runbooks/installation.md#english) for updates and recovery,
and the [architecture](../architecture.md#english) for package boundaries.

<a id="korean"></a>

## 한국어

### 개요

`scripts/install.py`는 Python 3.9 이상과 표준 라이브러리로 공통 스킬 패키지를
복사합니다. 원본 저장소는 스크립트 위치를 기준으로 찾고, 설치 기준 폴더는 별도로
선택합니다. 아래 명령은 저장소 루트에서 실행합니다.

```bash
python3 scripts/install.py --help
```

### 구성과 CLI

| 옵션 | 기본값 | 동작 |
| --- | --- | --- |
| `--target` | `all` | `codex`, `claude`, `kiro` 또는 세 대상 모두 |
| `--scope` | `project` | `project`는 프로젝트 기준 폴더, `user`는 `Path.home()` 사용 |
| `--project-dir` | 현재 작업 디렉터리 | 프로젝트 기준 폴더. `--scope user`와 함께 쓰면 오류 |
| `--dry-run` | 꺼짐 | 파일을 쓰지 않고 검사 결과만 출력. 충돌은 여전히 오류 |
| `--replace` | 꺼짐 | 내용이 다른 기존 항목의 백업과 교체 허용 |

선택한 기준 폴더 아래에 다음 경로를 사용합니다.

| 대상 | 스킬 디렉터리 | 추가 파일 |
| --- | --- | --- |
| `codex` | `.agents/skills/human-ton/` | 없음 |
| `claude` | `.claude/skills/human-ton/` | 없음 |
| `kiro` | `.kiro/skills/human-ton/` | `.kiro/agents/human-ton.json` |

`install()`은 파일 내용과 디렉터리 구조를 비교하며, 권한이나 수정 시각은 비교하지
않습니다. 같으면 `--replace`나 `--dry-run`을 지정해도 `unchanged`를 출력합니다.
새로 설치하면 `installed`, 교체하면 백업 경로와 함께 `replaced`를 출력합니다.
드라이런에서는 변경될 경로에 `would install` 또는 `would replace`를 사용합니다.

일반 결과는 표준 출력으로, 설치 오류는 `error: ...` 형식으로 표준 오류에 보냅니다.
종료 코드 `0`은 무변경과 유효한 드라이런을 포함한 성공, `1`은 설치 실패,
`2`는 인자 해석 오류입니다.

설치에 성공한 뒤 임시 준비 디렉터리를 삭제하지 못하면 경고를 표준 출력에 보내며
종료 코드는 `0`을 유지합니다. 설치도 실패했다면 정리 경고를 표준 오류의 설치
오류 메시지에 포함합니다.

### 주요 결정

파일을 쓰기 전에 선택한 설치 경로를 모두 검사합니다. 심볼릭 링크와 특수 파일,
원본 입력과 설치 대상 또는 `.human-ton` 작업 디렉터리의 겹침을 거부합니다.
충돌이 있으면 드라이런에서도 `--replace`가 필요하며, 이 옵션으로 경로 검사를
건너뛸 수는 없습니다.

기존 설치 안에 추가한 메모나 캐시 파일도 충돌로 판단합니다. 교체할 때는 내용이
다른 디렉터리나 파일 전체를 백업한 뒤 교체하며, 내용을 합치지 않습니다.
같은 내용의 설치 경로는 `--replace`를 지정해도 그대로 두고 백업을 만들지 않습니다.

`_apply()`는 변경할 항목을 모두 `<base>/.human-ton/.stage-*`에 준비하고 사전 검사
때 읽은 내용과 일치하는지 확인합니다. 변경이 없던 경로까지 선택한 설치 경로를
모두 다시 확인한 뒤, 항목별 이름 변경으로 배치합니다. 교체할 기존 항목은 기준
폴더에서의 상대 경로를 유지하며 `<base>/.human-ton/backups/<run>/`으로 옮깁니다.
이 위치는 스킬 탐색 경로 밖입니다. 교체 실행마다 별도 백업 디렉터리를 사용하며,
이전 백업도 유지합니다.

설치 오류가 나면 `_rollback()`이 역순으로 새로 설치한 항목을 제거하고 백업한
항목을 복원하려고 시도합니다. 설치된 내용이 달라졌거나 복원할 경로에 다른 항목이
있는 것을 감지하면 복구 오류를 보고합니다.
복구가 끝나지 않으면 복구하지 못한 경로와, 생성한 경우 해당 실행의 백업 디렉터리를
오류에 표시합니다. 이전 내용은 이미 복원되었거나 백업에 남아 있을 수 있으며,
새 설치 경로에는 복원할 이전 사본이 없습니다.

이름 변경은 경로별로 원자적이지만 여러 경로에 걸친 장애 복구를 보장하는
트랜잭션은 아닙니다. 잠금 기능이 없으므로 설치를 동시에 실행하거나 설치 중
원본과 대상 파일을 편집하지 않습니다.

`--target kiro`나 `--target all`에서는 `_kiro_config()`가 저장소 템플릿의
`resources`가 정확히 `["skill://.kiro/skills/human-ton/SKILL.md"]`인지 검사합니다.
템플릿이 없거나 유효하지 않으면 선택한 설치 전체를 중단하며, 다른 단일 대상은
템플릿을 읽지 않습니다. 개인 설치에서는 설치된 리소스를
`skill://~/.kiro/skills/human-ton/SKILL.md`로 바꿉니다. 나머지 템플릿 필드와 원본
템플릿은 유지합니다.
원본의 `__pycache__` 디렉터리와 `*.pyc` 파일은 복사에서 제외합니다.

### 코드 위치

- [install.py](../../scripts/install.py): `install()`, `_apply()`, `_rollback()`, `_kiro_config()`, `main()`.
- [설치 테스트](../../tests/test_install.py): 복사, 재실행, 충돌, 경로 검사, 백업과 의도적으로 발생시킨 오류.
- [Kiro 템플릿](../../integrations/kiro/human-ton.json): 리소스와 도구 설정.

### 관련 문서

임시 확인은 [시작 안내](../onboarding.md#korean), 업데이트와 복구는
[운영 안내](../runbooks/installation.md#korean), 패키지 범위는
[아키텍처](../architecture.md#korean)를 참고하세요.
