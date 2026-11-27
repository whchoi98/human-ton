# Installation runbook

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

### Install and verify

From the repository root, select the target and scope you intend to maintain.
Review each preview and resolve any error before continuing to the next command.
For all three tools in user scope:

```bash
python3 scripts/install.py --target all --scope user --dry-run
python3 scripts/install.py --target all --scope user
python3 scripts/install.py --target all --scope user --dry-run
```

The final dry run should report four `unchanged` destinations. For project scope,
use the [README example](../../README.md) with `--scope project --project-dir`.
Keep the same target, scope, and project base across install and update commands.
Use [onboarding](../onboarding.md#english) for a disposable development installation.

Open a new host session or refresh its skill list, then follow the README's
explicit invocation example. File installation alone does not verify model output.

### Update

Use the intended source revision and preview replacement before applying it:

```bash
python3 scripts/install.py --target all --scope user --replace --dry-run
python3 scripts/install.py --target all --scope user --replace
python3 scripts/install.py --target all --scope user --dry-run
```

Each `replaced` line reports its backup path. Backups use
`<base>/.human-ton/backups/<run>/<destination-relative-path>`, where the base is
the user's home or selected project. Only changed existing items are backed up.
The whole differing directory or file is replaced without merging contents.
New or unchanged items create no backup for that run; earlier backups are retained.
Keep the output and backups until the new installation has been checked.
Avoid editing source or destination files while installation is running.

### Restore or remove

The installer has no restore or uninstall subcommand. To restore a backup:

1. Use the item's backup path from the replacement output. If an
   incomplete-rollback error reports a backup run directory, inspect its
   remaining items. Use the [path table](../reference/installer.md#english) to
   map each item to its original destination in the same base and scope.
2. Close sessions using that installation. If the current destination still
   exists, preserve it outside skill discovery paths before removing it from
   its installed location.
3. Recreate the destination's parent directories if needed. Copy the backed-up
   item to its original destination as a complete directory or file, preserving
   file permissions and without merging it into newer contents. Retain the backup.
4. If both the Kiro skill and agent were backed up in that run, restore their
   matching versions. A run may contain only the items that actually changed.
5. Confirm `SKILL.md`, its referenced files, and Kiro's resource path, then reopen
   the host and try the documented invocation.

A dry run against a newer checkout may report differing content after an older
backup is restored; that is expected. After an incomplete automatic rollback,
some selected items may already be restored while others remain in backups.
Inspect the destinations and remaining backups before restoring. New destinations
have no previous copy; to revert a failed fresh installation, remove only its
leftover installed items.

To uninstall, remove only the selected `human-ton` skill directories and, for
Kiro, the same scope's `agents/human-ton.json`. Leave other skills and agent
settings in place. Backups under `.human-ton/backups/` remain available until
you choose to remove them.

### Troubleshoot

| Message or symptom | Action |
| --- | --- |
| `Existing content differs` | Compare the installed content; use `--replace` to update with a backup. A dry run also needs this flag for conflicts. |
| `Refusing symlink` | Use a real source and destination path. The check includes ancestor directories and links inside a package. |
| `Source and destination overlap` | Select a base where the installation destinations and `.human-ton` do not overlap the source package or Kiro template. |
| Missing or invalid Kiro template | For `--target kiro` or `--target all`, restore `integrations/kiro/human-ton.json`; its `resources` must be `["skill://.kiro/skills/human-ton/SKILL.md"]`. |
| `Source changed while staging` or `Destination changed ...` | Stop concurrent edits or installations. Inspect the destinations and any rollback errors before retrying. |
| `Rollback incomplete` | Keep the reported backups and use the restore steps above. |
| `Could not remove staging directory` | This warning can accompany exit `0`. Confirm no installer is running, inspect the reported `.stage-*` directory, and remove it if it is leftover staging. Keep the backups. |
| Skill absent from the host | Check the selected scope and `human-ton/SKILL.md`, refresh the host, and check the Kiro agent's resource path if applicable. |

See the [installer reference](../reference/installer.md#english) for exit codes and
[evaluation record](../evaluation.md) for the historical host versions tested.

<a id="korean"></a>

## 한국어

### 설치와 확인

저장소 루트에서 관리할 대상과 범위를 선택합니다. 각 미리보기 결과를 검토하고,
오류가 있으면 해결한 뒤 다음 명령으로 진행합니다. 세 도구 모두에 개인 스킬로
설치하려면 다음 명령을 실행합니다.

```bash
python3 scripts/install.py --target all --scope user --dry-run
python3 scripts/install.py --target all --scope user
python3 scripts/install.py --target all --scope user --dry-run
```

마지막 드라이런에서 경로 네 개가 `unchanged`로 표시되는지 확인합니다. 프로젝트
설치는 [README 예시](../../README.md)의 `--scope project --project-dir`를 사용합니다.
설치와 업데이트 명령에서 대상, 범위, 프로젝트 기준 폴더를 같게 유지합니다.
개발 중 임시 설치에는 [시작 안내](../onboarding.md#korean)를 사용하세요.

새 호스트 세션을 열거나 스킬 목록을 새로 불러온 뒤 README의 명시적인 호출 예시를
따릅니다. 파일 설치만으로 모델의 출력까지 검증한 것은 아닙니다.

### 업데이트

설치할 원본 리비전을 준비하고 교체 내용을 미리 확인한 뒤 적용합니다.

```bash
python3 scripts/install.py --target all --scope user --replace --dry-run
python3 scripts/install.py --target all --scope user --replace
python3 scripts/install.py --target all --scope user --dry-run
```

`replaced` 출력마다 백업 경로가 표시됩니다. 백업은
`<base>/.human-ton/backups/<run>/<destination-relative-path>` 형태이며, 기준 폴더는
사용자 홈 또는 선택한 프로젝트입니다. 변경된 기존 항목만 백업합니다.
내용이 다른 디렉터리나 파일 전체를 교체하며 내용을 합치지 않습니다. 새 항목이나
변경이 없는 항목에는 해당 실행의 백업을 만들지 않으며, 이전 백업은 유지합니다.
새 설치를 확인할 때까지 출력과 백업을 보관합니다. 설치 중에는 원본이나 대상
파일을 편집하지 않습니다.

### 복원과 제거

설치 도구에는 복원이나 제거 하위 명령이 없습니다. 백업은 다음 순서로 복원합니다.

1. 교체 출력에 표시된 항목별 백업 경로를 사용합니다. 불완전 복구 오류에 해당
   실행의 백업 디렉터리가 표시되면 그 안에 남은 항목을 확인합니다.
   [경로 표](../reference/installer.md#korean)를 보고 각 항목의 원래 설치 위치를
   같은 기준 폴더와 범위에서 찾습니다.
2. 해당 설치를 쓰는 세션을 닫습니다. 현재 설치 항목이 남아 있으면 스킬 탐색 경로
   밖에 보관한 뒤 기존 설치 위치에서 제거합니다.
3. 필요하면 설치 경로의 상위 디렉터리를 다시 만듭니다. 백업 항목은 파일 권한을
   유지하며 원래 위치에 디렉터리나 파일 전체로 복사합니다. 새 버전의 내용과
   합치지 않으며 백업도 유지합니다.
4. 같은 실행에서 Kiro 스킬과 에이전트를 모두 백업했다면 그 버전을 맞춰 복원합니다.
   백업 실행에는 실제로 바뀐 항목만 있을 수 있습니다.
5. `SKILL.md`와 참고 파일, Kiro 리소스 경로를 확인한 뒤 호스트를 다시 열어 문서의
   호출 예시를 실행합니다.

이전 백업을 복원한 뒤 새 리비전의 저장소로 드라이런을 실행하면 내용이 다르다는
오류가 날 수 있습니다. 예상된 결과입니다. 자동 복구가 끝나지 않았다면 선택한
항목 중 일부는 이미 복원되고 나머지는 백업에 남아 있을 수 있습니다.
설치 경로와 남은 백업을 확인한 뒤 복원합니다. 새 설치 경로에는 이전 사본이
없으므로, 실패한 새 설치를 되돌릴 때는 그 실행에서 설치하고 남은 항목만 제거합니다.

제거할 때는 선택한 `human-ton` 스킬 디렉터리만 삭제하고, Kiro는 같은 범위의
`agents/human-ton.json`도 삭제합니다. 다른 스킬과 에이전트 설정은 유지합니다.
`.human-ton/backups/`의 백업은 직접 제거하기 전까지 남아 있습니다.

### 문제 해결

| 메시지 또는 증상 | 조치 |
| --- | --- |
| `Existing content differs` | 설치된 내용을 비교하고, 백업 후 업데이트하려면 `--replace`를 사용합니다. 충돌이 있으면 드라이런에도 이 옵션이 필요합니다. |
| `Refusing symlink` | 실제 원본과 대상 경로를 사용합니다. 상위 디렉터리와 패키지 내부의 링크도 검사합니다. |
| `Source and destination overlap` | 설치 대상과 `.human-ton`이 원본 패키지나 Kiro 템플릿과 겹치지 않는 기준 폴더를 선택합니다. |
| Kiro 템플릿 누락 또는 오류 | `--target kiro`나 `--target all`에서는 `integrations/kiro/human-ton.json`을 복원합니다. `resources`는 `["skill://.kiro/skills/human-ton/SKILL.md"]`여야 합니다. |
| `Source changed while staging` 또는 `Destination changed ...` | 동시에 진행 중인 편집이나 설치를 멈춥니다. 설치 경로와 복구 오류를 확인한 뒤 재시도합니다. |
| `Rollback incomplete` | 보고된 백업을 보관하고 위 복원 절차를 따릅니다. |
| `Could not remove staging directory` | 종료 코드가 `0`이어도 이 경고가 나올 수 있습니다. 실행 중인 설치 도구가 없는지 확인하고, 보고된 `.stage-*` 디렉터리를 살펴본 뒤 남은 임시 준비 디렉터리라면 제거합니다. 백업은 유지합니다. |
| 호스트에서 스킬이 보이지 않음 | 설치 범위와 `human-ton/SKILL.md`를 확인하고 호스트 목록을 새로 불러옵니다. Kiro라면 에이전트의 리소스 경로도 확인합니다. |

종료 코드는 [설치 도구 참고](../reference/installer.md#korean), 과거에 시험한 호스트 버전은
[평가 기록](../evaluation.md)에서 확인할 수 있습니다.
