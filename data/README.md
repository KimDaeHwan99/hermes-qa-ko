# QA 시트와 도식을 데이터로

한국어 | [English](README.en.md)

[시트와 도식 23개](../README.md)의 내용을 프로그램과 AI가 바로 읽을 수 있는 파일로 만든 것입니다. 한국어 파일과 영어 파일은 구조와 번호가 같고 글만 다릅니다.

| 파일 | 내용 |
|---|---|
| [hermes-qa.ko.json](hermes-qa.ko.json), [hermes-qa.en.json](hermes-qa.en.json) | 전체를 담은 파일. 영역, 점검 항목, 발견한 문제, 1.1.0에서 달라지는 점, 도식 |
| [hermes-qa.schema.json](hermes-qa.schema.json) | 칸마다 무엇이 들어 있는지 적은 형식 설명서([JSON Schema](https://json-schema.org/)). 파일이 형식에 맞는지 검사할 때도 씀 |
| [cases.ko.csv](cases.ko.csv), [cases.en.csv](cases.en.csv) | 점검 항목 526개 표 |
| [problems.ko.csv](problems.ko.csv), [problems.en.csv](problems.en.csv) | 발견한 문제 158개 표 |
| [changes.ko.csv](changes.ko.csv), [changes.en.csv](changes.en.csv) | 1.1.0에서 달라지는 점 48개 표 |

바뀌지 않는 주소는 `https://kimdaehwan99.github.io/hermes-qa-ko/data/` 뒤에 파일 이름을 붙인 것입니다.

## JSON 파일의 구조

| 이름 | 내용 |
|---|---|
| `about` | 만든 방법과 한계. 먼저 읽어 주세요 |
| `counts` | 종류별 개수. 빠짐없이 받았는지 확인할 때 씀 |
| `codes` | `core`, `not_tried` 같은 값의 뜻 |
| `areas` | 영역 11개, 묶음 108개와 거기에 든 점검 번호 |
| `cases` | 점검 항목 526개. 준비, 순서, 기대 결과, 중요도, 사전 확인 결과 |
| `problems` | 발견한 문제 158개. 다시 해 보는 순서, 실제 결과, 기대 결과, 심각도, 상태, Hermes 저장소 주소 |
| `changes` | 1.1.0에서 달라지는 점 48개와 확인하는 순서 |
| `diagrams` | 도식 23개. 그림은 `nodes`(상자)와 `edges`(화살표)로, 나머지는 목록과 표로 담음 |

1번 도식(기능 구조도), 6번 도식(문제가 몰린 곳), 23번 도식의 변경 목록은 `diagrams`에 다시 담지 않았습니다. 이 내용은 `areas`, `problems`, `changes`에 있습니다. 문제의 영역은 `case_ids`의 첫 번호로 정합니다.

## 번호

항목마다 바뀌지 않는 번호(`id`)가 있고, `case_ids`, `problem_ids`, `change_ids`, `diagram_ids`로 서로 이어집니다. 두 언어가 같은 번호를 쓰도록 영문 번호를 쓰며, 한국어 시트의 번호는 `id_ko`에 있습니다.

| 번호 | 한국어 시트 | 영역 |
|---|---|---|
| `INP-01` | `입력-01` | 대화 입력 |
| `RPL-01` | `답변-01` | 답변과 작업 |
| `CHT-01` | `목록-01` | 대화 목록과 파일 |
| `AGT-01` | `에이전트-01` | 에이전트와 모델 |
| `EXT-01` | `확장-01` | 연결과 확장 기능 |
| `RTN-01` | `루틴-01` | 루틴과 자동화 |
| `MSG-01` | `메신저-01` | 메신저 |
| `REM-01` | `원격-01` | 다른 컴퓨터와 웹 접속 |
| `WIN-01` | `화면-01` | 창과 화면 |
| `SYS-01` | `시스템-01` | 설치와 시스템 |
| `TRM-01` | `터미널-01` | 터미널 |
| `BUG-001` | `문제-001` | 발견한 문제 |
| `NEW-01` | `새버전-01` | 1.1.0에서 달라지는 점 |

## 사용 예

준비물이 필요 없는 핵심 점검과 알려진 문제를 뽑는 Python 코드입니다.

```python
import json, urllib.request

url = "https://kimdaehwan99.github.io/hermes-qa-ko/data/hermes-qa.ko.json"
qa = json.load(urllib.request.urlopen(url))
problems = {p["id"]: p for p in qa["problems"]}

for case in qa["cases"]:
    if case["priority"] == "core" and not case["needs"]:
        print(case["id_ko"], case["title"])
        for i in case["problem_ids"]:
            print("   알려진 문제:", problems[i]["title"])
```

## 알아 둘 점

- `precheck`는 AI가 가짜 모델로 먼저 해 본 결과입니다. 참고용이며 시험 결과가 아닙니다.
- 프로그램으로 `steps`를 실행하기 전에 `preconditions`와 `caution`을 먼저 읽게 하세요. 데이터를 지우거나 설정을 바꾸거나 유료 서비스를 쓰거나 메시지를 보내는 항목이 있습니다.
- CSV 파일은 Excel에서 글자가 깨지지 않도록 BOM이 붙은 UTF-8로 저장했습니다. Python에서는 `encoding="utf-8-sig"`로 엽니다. 한 칸에 든 여러 순서는 줄바꿈으로, 여러 번호는 띄어쓰기로 나뉩니다.

[MIT 라이선스](../LICENSE)로 공개합니다.
