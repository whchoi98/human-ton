# Architecture

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

### Components

Human-ton has one canonical skill package, a local installer, and an optional
literal checker. Editing is performed by the host agent following the skill.

```mermaid
flowchart TB
    subgraph Repository
        P["skills/human-ton/"] --> I["scripts/install.py"]
        T["integrations/kiro/human-ton.json"] --> I
    end
    subgraph Installation["Selected installation scope"]
        C[".agents/skills/human-ton/"]
        A[".claude/skills/human-ton/"]
        K[".kiro/skills/human-ton/"]
        J[".kiro/agents/human-ton.json"]
    end
    I --> C
    I --> A
    I --> K
    I --> J
```

The diagram shows `--target all`. A single target installs only its skill copy;
Kiro also receives its agent configuration. The base is the user's home for
`--scope user`, or the selected project for `--scope project`.

| Component | Responsibility |
| --- | --- |
| [SKILL.md](../skills/human-ton/SKILL.md) and [references](../skills/human-ton/references) | Editing scope, meaning preservation, language guidance, review, and output |
| [openai.yaml](../skills/human-ton/agents/openai.yaml) | Codex display metadata and default prompt |
| [Kiro template](../integrations/kiro/human-ton.json) | Named agent, skill resource, and read/write tool configuration |
| [Installer](../scripts/install.py) | Preflight, full-package copying, staging, backup, and replacement |
| [Literal checker](../skills/human-ton/scripts/check_literals.py) | Read two UTF-8 files and report counted literal differences as JSON |
| [Tests](../tests) and [evaluations](../evals) | Deterministic tool checks and stored prose-editing evidence |

### Editing flow

```mermaid
flowchart LR
    A["Request and draft"] --> B["Host reads SKILL.md"]
    B --> C["Relevant references"]
    C --> D["Edit within scope"]
    D --> E["Compare meaning and readability"]
    E --> F["Requested output"]
```

The literal checker can assist when before/after files already exist. It is
outside the required editing path and does not judge meaning or readability.
The skill asks the host to write files only when the user requests saving.

### Boundaries and decisions

The installer copies the complete `skills/human-ton/` directory except Python
bytecode caches. Package references resolve relative to `SKILL.md`. Root
documentation, tests, and evaluation results are repository resources and are
not installed. Kiro's template is handled separately, with its resource changed
to the home path for user installations.

Python 3.9+ is required for the tools and tests, but not for reading and following
the skill. The scripts use the standard library and make no network requests.
The host provides model execution; the package chooses no model or API.

Installation checks all selected paths before writing and stages all changes
before replacing destinations. Differing content requires `--replace`, which
retains backups of replaced paths outside discovery paths. On an ordinary
failure, the installer attempts rollback and reports any recovery errors.
Renames are atomic per path, with no cross-path crash guarantee or locking
against concurrent writers.

See the existing [design decisions](design.md), [installer reference](reference/installer.md),
[checker reference](reference/literal-checker.md), and [evaluation limits](evaluation.md).

<a id="korean"></a>

## 한국어

### 구성 요소

Human-ton은 공통 스킬 원본, 로컬 설치 도구, 선택적으로 쓰는 문자열 대조 도구로
구성됩니다. 실제 편집은 호스트 에이전트가 스킬 지침에 따라 수행합니다.

```mermaid
flowchart TB
    subgraph Repository
        P["skills/human-ton/"] --> I["scripts/install.py"]
        T["integrations/kiro/human-ton.json"] --> I
    end
    subgraph Installation["Selected installation scope"]
        C[".agents/skills/human-ton/"]
        A[".claude/skills/human-ton/"]
        K[".kiro/skills/human-ton/"]
        J[".kiro/agents/human-ton.json"]
    end
    I --> C
    I --> A
    I --> K
    I --> J
```

그림은 `--target all` 기준입니다. 대상을 하나만 선택하면 해당 스킬 사본만 설치하며,
Kiro에는 에이전트 설정도 설치합니다. 기준 폴더는 `--scope user`일 때 사용자 홈,
`--scope project`일 때 선택한 프로젝트입니다.

| 구성 요소 | 역할 |
| --- | --- |
| [SKILL.md](../skills/human-ton/SKILL.md)와 [참고 문서](../skills/human-ton/references) | 편집 범위, 의미 보존, 언어별 지침, 검수와 출력 |
| [openai.yaml](../skills/human-ton/agents/openai.yaml) | Codex 표시 정보와 기본 프롬프트 |
| [Kiro 템플릿](../integrations/kiro/human-ton.json) | 전용 에이전트, 스킬 리소스, 읽기·쓰기 도구 설정 |
| [설치 도구](../scripts/install.py) | 사전 검사, 전체 패키지 복사, 임시 준비, 백업과 교체 |
| [문자열 대조 도구](../skills/human-ton/scripts/check_literals.py) | UTF-8 파일 두 개를 읽고 문자열 출현 횟수 차이를 JSON으로 출력 |
| [테스트](../tests)와 [평가 자료](../evals) | 도구의 동작 검사와 보관된 윤문 근거 |

### 편집 흐름

```mermaid
flowchart LR
    A["Request and draft"] --> B["Host reads SKILL.md"]
    B --> C["Relevant references"]
    C --> D["Edit within scope"]
    D --> E["Compare meaning and readability"]
    E --> F["Requested output"]
```

원문과 수정본 파일이 이미 있으면 문자열 대조 도구로 보조 점검할 수 있습니다.
편집에 반드시 필요한 단계는 아니며, 의미나 가독성을 판단하지 않습니다.
스킬은 사용자가 저장을 요청했을 때만 호스트가 파일을 쓰도록 안내합니다.

### 범위와 설계 결정

설치 도구는 Python 바이트코드 캐시를 제외한 `skills/human-ton/` 전체를 복사합니다.
패키지의 참고 경로는 `SKILL.md` 기준으로 읽습니다. 루트 문서와 테스트, 평가 결과는
저장소 자료로 남고 설치되지 않습니다. Kiro 템플릿은 별도로 처리하며 개인 설치일
때 리소스를 홈 경로로 바꿉니다.

도구와 테스트에는 Python 3.9 이상이 필요하지만, 스킬을 읽고 따르는 데는 필요하지
않습니다. 스크립트는 표준 라이브러리만 쓰고 네트워크 요청을 하지 않습니다.
모델 실행은 호스트가 담당하며 패키지가 모델이나 API를 선택하지 않습니다.

설치 전에 선택한 경로를 모두 검사하고, 변경할 항목을 모두 준비한 뒤 대상 경로를
교체합니다. 기존 내용과 다르면 `--replace`가 필요하며, 교체한 경로의 백업은 스킬
탐색 경로 밖에 남깁니다. 일반 오류에는 복구를 시도하고 복구 중 생긴 오류도
보고합니다. 이름 변경은 경로별로 원자적이지만, 여러 경로에 걸친 장애 복구나 동시
작성자를 막는 잠금은 보장하지 않습니다.

기존 [설계 결정](design.md), [설치 도구 참고](reference/installer.md),
[대조 도구 참고](reference/literal-checker.md), [평가 한계](evaluation.md)를 함께 확인하세요.
