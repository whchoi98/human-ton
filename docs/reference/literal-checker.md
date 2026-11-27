# Literal checker

<a href="#english">English</a> · <a href="#korean">한국어</a>

<a id="english"></a>

## English

### Overview

The optional checker reads two UTF-8 files and compares extracted literal
counts. Run it with Python 3.9+; it uses the standard library and writes no files.
From the repository root, with an existing original and revision:

```bash
python3 skills/human-ton/scripts/check_literals.py original.md revised.md \
  --protect "제품명" --protect "p95"
```

### Components and output

`extract_code()` collects fenced and inline code and masks it in prose.
`collect()` then finds URLs, numbers/units/dates, and quoted contents.
Numbers inside URLs are excluded from number extraction. `--protect` counts
exact, case-sensitive, non-overlapping substrings throughout each input,
including code and quoted passages. Repeat the option for multiple nonempty
strings; duplicate values are deduplicated.

| JSON field | Meaning |
| --- | --- |
| `status` | `no_literal_changes` or `needs_review` |
| `semantic_equivalence` | Always `not_checked` |
| `categories` | `numbers`, `urls`, `quotes`, `code`, `protected`; each contains `missing` and `added` count maps |
| `limitations` | Describes extraction and comparison limits |
| `error` | Present on input/argument errors; `status` is `needs_review` and `categories` is `{}` |

`missing` and `added` map exact literal contents to positive decreases and
increases in occurrence counts, respectively. Unchanged literals are omitted;
an unchanged category has two empty maps. For example, changing `12명 12명` to
`12명 13명` produces this `categories.numbers` value and exits `1`:

```json
{"missing": {"12명": 1}, "added": {"13명": 1}}
```

Comparisons and input/argument errors emit JSON to stdout with empty stderr.
`--help` exits `0`, prints help to stderr, and emits no JSON.

| Exit code | Meaning |
| --- | --- |
| `0` | No differences among collected literals |
| `1` | Collected literals differ and need review |
| `2` | Invalid arguments (including an empty `--protect` string), unreadable file, or invalid UTF-8 |

### Key decisions

Comparison uses counts, not positions or semantic roles. Swapping the numbers
in “A has 10; B has 20” can still exit `0`. Changes in negation or certainty
also need manual review. Names and terms are not inferred; add them with
`--protect` when needed.

Quoted passages use straight double quotes or paired curly single/double
quotes; straight single quotes and prose apostrophes are not collected as
quotation delimiters. Code extraction recognizes backtick/tilde fences with
up to three leading spaces and inline code with matching backtick lengths.
An unclosed fence extends to the end of the file.

Extraction is heuristic, not a complete Markdown parser. Code and quote
contents preserve whitespace, but quote/fence delimiters and fence information
strings are not compared. Inline-code whitespace is not Markdown-normalized.
Complex Markdown and uncommon number/unit forms may be missed. URL extraction
recognizes URLs beginning with `http://`, `https://`, or `www.` and trims trailing
sentence punctuation and excess closing brackets. Literal URL-ending punctuation
can be ambiguous; use `--protect` for an exact URL when needed.

### Code pointers

- [check_literals.py](../../skills/human-ton/scripts/check_literals.py): `extract_code()`, `trim_url()`, `collect()`, `main()`, and `LIMITATIONS`.
- [Checker tests](../../tests/test_check_literals.py): changed and repeated literals, parsing boundaries, input errors, and read-only behavior.

### Cross-references

See the bundled [user guide](../../skills/human-ton/references/literal-checks.md),
the [editing workflow](../../skills/human-ton/SKILL.md), and
the separate [evaluation evidence](../evaluation.md).

<a id="korean"></a>

## 한국어

### 개요

선택적으로 사용하는 대조 도구는 UTF-8 파일 두 개를 읽고 추출한 문자열의 출현 횟수를
비교합니다. Python 3.9 이상과 표준 라이브러리만 사용하며 파일을 쓰지 않습니다.
원문과 수정본이 준비되어 있다면 저장소 루트에서 다음처럼 실행합니다.

```bash
python3 skills/human-ton/scripts/check_literals.py original.md revised.md \
  --protect "제품명" --protect "p95"
```

### 구성과 출력

`extract_code()`는 코드 블록과 인라인 코드를 수집하고 본문에서 가립니다.
`collect()`는 URL, 수치·단위·날짜, 인용 내용을 찾습니다. URL 안의 숫자는
수치 추출에서 제외합니다. `--protect`는 코드와 인용문을 포함한 각 입력 전체에서
대소문자를 구분하며 겹치지 않는 정확한 부분 문자열의 횟수를 셉니다. 여러 문자열을
지정하려면 옵션을 반복하고, 빈 문자열은 사용할 수 없습니다. 중복 지정한 값은
하나로 처리합니다.

| JSON 필드 | 의미 |
| --- | --- |
| `status` | `no_literal_changes` 또는 `needs_review` |
| `semantic_equivalence` | 항상 `not_checked` |
| `categories` | `numbers`, `urls`, `quotes`, `code`, `protected`. 각 항목에 `missing`과 `added` 횟수 맵 포함 |
| `limitations` | 추출과 비교의 한계 |
| `error` | 입력·인자 오류에 포함. 이때 `status`는 `needs_review`, `categories`는 `{}` |

`missing`과 `added`는 정확한 문자열 내용을 키로 하고, 각각 줄어든 횟수와 늘어난
횟수를 양의 정수로 담습니다. 횟수가 같은 문자열은 생략하며, 변동이 없는 범주의
두 맵은 모두 비어 있습니다. 예를 들어 `12명 12명`을 `12명 13명`으로 바꾸면
`categories.numbers` 값은 다음과 같고 종료 코드는 `1`입니다.

```json
{"missing": {"12명": 1}, "added": {"13명": 1}}
```

비교 결과와 입력·인자 오류는 표준 출력에 JSON으로 보내며 표준 오류는 비어 있습니다.
`--help`는 종료 코드 `0`으로 도움말을 표준 오류에 출력하며 JSON은 출력하지 않습니다.

| 종료 코드 | 의미 |
| --- | --- |
| `0` | 수집한 문자열 사이에 차이가 없음 |
| `1` | 수집한 문자열에 차이가 있어 검토 필요 |
| `2` | 잘못된 인자(빈 `--protect` 문자열 포함), 읽을 수 없는 파일, 유효하지 않은 UTF-8 |

### 주요 결정

비교는 위치나 의미상의 역할 대신 횟수를 사용합니다. “A has 10; B has 20”에서
두 숫자를 바꿔도 종료 코드가 `0`일 수 있습니다. 부정이나 확신의 정도가 달라졌는지도
직접 검토해야 합니다. 고유명사와 용어는 자동으로 추론하지 않으므로 필요하면
`--protect`로 추가합니다.

인용문은 곧은 큰따옴표 또는 짝을 이룬 굽은 작은따옴표·큰따옴표로 찾습니다.
곧은 작은따옴표와 일반 문장의 아포스트로피는 인용 경계로 수집하지 않습니다.
코드는 앞에 공백이 세 개까지 있는 백틱·물결표 코드 블록과 양끝 백틱 개수가 같은
인라인 코드를 인식합니다. 닫히지 않은 코드 블록은 파일 끝까지 이어집니다.

문자열 추출은 경험적 규칙을 사용하며 Markdown 전체를 해석하지 않습니다. 코드와
인용 내용의 공백은 비교하지만, 인용·코드 경계 기호와 코드 블록의 언어 표시는
비교하지 않습니다. 인라인 코드의 공백도 Markdown 규칙에 따라 정규화하지 않습니다.
복잡한 Markdown이나 드문 수치·단위 형식을 놓칠 수 있습니다. URL 추출은
`http://`, `https://`, `www.`로 시작하는 URL을 인식하고 끝의 문장 구두점과 짝이
맞지 않는 닫는 괄호를 제거합니다. 구두점이 URL 자체의 일부인지 모호할 수 있으므로
필요하면 정확한 URL을 `--protect`로 지정합니다.

### 코드 위치

- [check_literals.py](../../skills/human-ton/scripts/check_literals.py): `extract_code()`, `trim_url()`, `collect()`, `main()`, `LIMITATIONS`.
- [대조 테스트](../../tests/test_check_literals.py): 문자열 변경과 중복, 구문 경계, 입력 오류, 읽기 전용 동작.

### 관련 문서

패키지의 [사용자 안내](../../skills/human-ton/references/literal-checks.md),
[편집 절차](../../skills/human-ton/SKILL.md), 별도로 보관한
[평가 근거](../evaluation.md)를 함께 확인하세요.
