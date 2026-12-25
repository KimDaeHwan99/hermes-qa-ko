# The QA sheet and diagrams as data

[한국어](README.md) | English

Everything in the [sheet and the 23 diagrams](../README.en.md), in files that programs and AI tools can read directly. The English and the Korean files have the same structure and the same numbers; only the words differ.

| File | Content |
|---|---|
| [hermes-qa.en.json](hermes-qa.en.json), [hermes-qa.ko.json](hermes-qa.ko.json) | Everything in one file: areas, test cases, problems, changes in 1.1.0, diagrams |
| [hermes-qa.schema.json](hermes-qa.schema.json) | [JSON Schema](https://json-schema.org/) that describes and checks every field |
| [cases.en.csv](cases.en.csv), [cases.ko.csv](cases.ko.csv) | The 526 test cases as a table |
| [problems.en.csv](problems.en.csv), [problems.ko.csv](problems.ko.csv) | The 158 problems as a table |
| [changes.en.csv](changes.en.csv), [changes.ko.csv](changes.ko.csv) | The 48 changes in 1.1.0 as a table |

Fixed address: `https://kimdaehwan99.github.io/hermes-qa-ko/data/` followed by the file name.

## Structure of the JSON file

| Key | Content |
|---|---|
| `about` | How the data was made and what its limits are. Please read it first |
| `counts` | Number of records, to check that a download is complete |
| `codes` | The words for all codes such as `core` or `not_tried` |
| `areas` | 11 areas with 108 groups and the numbers of their cases |
| `cases` | 526 test cases: preconditions, steps, expected results, priority, result of the pre-check |
| `problems` | 158 problems: steps, actual and expected result, severity, status, links to the Hermes repository |
| `changes` | 48 changes in 1.1.0 with steps to check them |
| `diagrams` | 23 diagrams. Drawings are given as `nodes` (boxes) and `edges` (arrows), the rest as lists and tables |

Diagram 1 (feature tree), diagram 6 (problems per area) and the lists of changes in diagram 23 are not repeated under `diagrams`. Use `areas`, `problems` and `changes` for them; a problem belongs to the area of the first number in its `case_ids`.

## Numbers

Every record has a fixed number (`id`), and the records point to each other with `case_ids`, `problem_ids`, `change_ids` and `diagram_ids`. `id_ko` is the number of the same record in the Korean sheet.

| Number | Korean sheet | Area |
|---|---|---|
| `INP-01` | `입력-01` | Message input |
| `RPL-01` | `답변-01` | Replies and tasks |
| `CHT-01` | `목록-01` | Chat list and files |
| `AGT-01` | `에이전트-01` | Agents and models |
| `EXT-01` | `확장-01` | Connections and extensions |
| `RTN-01` | `루틴-01` | Routines and automation |
| `MSG-01` | `메신저-01` | Chat apps |
| `REM-01` | `원격-01` | Other machines and web access |
| `WIN-01` | `화면-01` | Windows and appearance |
| `SYS-01` | `시스템-01` | Installation and system |
| `TRM-01` | `터미널-01` | Terminal |
| `BUG-001` | `문제-001` | Problems |
| `NEW-01` | `새버전-01` | Changes in 1.1.0 |

## Example

The core checks that need nothing special, and the known problems of each:

```python
import json, urllib.request

url = "https://kimdaehwan99.github.io/hermes-qa-ko/data/hermes-qa.en.json"
qa = json.load(urllib.request.urlopen(url))
problems = {p["id"]: p for p in qa["problems"]}

for case in qa["cases"]:
    if case["priority"] == "core" and not case["needs"]:
        print(case["id"], case["title"])
        for i in case["problem_ids"]:
            print("   known problem:", problems[i]["title"])
```

## Good to know

- `precheck` is what came out when an AI tried the case beforehand, with the Korean interface and a fake model. It is for orientation and is not a test result.
- Read `preconditions` and `caution` before running `steps` with a program. Some cases delete data, change settings, use paid services or send messages.
- The CSV files are UTF-8 with a byte order mark, so that Excel shows them correctly. In Python, open them with `encoding="utf-8-sig"`. Several steps in one cell are separated by line breaks, several numbers by spaces.

Released under the [MIT license](../LICENSE).
