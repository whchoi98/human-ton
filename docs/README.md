# Documentation

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

Start with the [project README](../README.md) for installation and editing examples.
Use the guides below when developing or maintaining Human-ton.

| Document | Purpose |
| --- | --- |
| [Onboarding](onboarding.md) | Prerequisites, tests, and an isolated installation check |
| [Architecture](architecture.md) | Package boundary, host integrations, and data flow |
| [Implementation references](reference/INDEX.md) | Installer and literal-checker behavior |
| [Installation runbook](runbooks/installation.md) | Install, update, restore, and troubleshoot |
| [Contributing](../CONTRIBUTING.md) | Validation and review preparation |
| [Changelog](../CHANGELOG.md) | Unreleased changes and published history |

### Design and evaluation records

The existing [design](design.md) records the chosen approach and its tradeoffs.
It serves as the current decision record. The completed
[implementation plan](implementation-plan.md) describes the original build;
its machine-specific validation path is historical.

The [evaluation record](evaluation.md) links to stored outputs and distinguishes
Python tests, explicit CLI calls, and manual meaning checks. Its historical
results are not a claim that every later change has been rerun.

<a id="korean"></a>

## 한국어

설치와 편집 예시는 [프로젝트 README](../README.md)에서 확인할 수 있습니다.
Human-ton의 개발과 유지보수에는 아래 안내를 사용합니다.

| 문서 | 용도 |
| --- | --- |
| [시작 안내](onboarding.md) | 준비 사항, 테스트, 임시 설치 확인 |
| [아키텍처](architecture.md) | 패키지 범위, 호스트 연동, 데이터 흐름 |
| [구현 참고](reference/INDEX.md) | 설치 도구와 문자열 대조 도구의 동작 |
| [설치 운영 안내](runbooks/installation.md) | 설치, 업데이트, 복원, 문제 해결 |
| [기여 안내](../CONTRIBUTING.md) | 검증과 리뷰 준비 |
| [변경 이력](../CHANGELOG.md) | 미배포 변경과 기존 배포 이력 |

### 설계와 평가 기록

기존 [설계 문서](design.md)는 선택한 접근과 장단점을 기록하며, 현재의 결정 기록
역할을 합니다. 완료된 [구현 계획](implementation-plan.md)은 최초 제작 과정을 담고
있습니다. 그 안의 특정 환경 검증 경로는 당시 기록입니다.

[평가 기록](evaluation.md)은 보관된 결과로 연결되며 Python 테스트, 명시적인 CLI
호출, 수동 의미 대조를 구분합니다. 이 과거 결과가 이후의 모든 변경을 재검증했다는
뜻은 아닙니다.
