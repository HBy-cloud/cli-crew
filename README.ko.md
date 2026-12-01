<h1 align="center">cli-crew</h1>

<p align="center"><b>지금 쓰는 CLI 안에서 다른 AI 모델의 두 번째 의견을 받고,<br>무엇을 확인했는지 기록으로 남깁니다.</b></p>

<p align="center">
  <a href="https://github.com/HBy-cloud/cli-crew/actions/workflows/test.yml"><img src="https://github.com/HBy-cloud/cli-crew/actions/workflows/test.yml/badge.svg" alt="tests"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.12%2B-3776ab.svg" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/platform-Windows-0078d4.svg" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/version-0.1.1-informational.svg" alt="Version 0.1.1">
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b></p>

<p align="center">
  <img src="docs/assets/demo.ko.gif" width="880" alt="crew 세션: Claude가 가격 계산 버그를 고치고, Codex가 수정을 리뷰해 오버플로를 찾고, Claude가 다시 고치고, Codex가 통과시킨 뒤 메인이 테스트를 실행하고 리뷰를 수락합니다.">
</p>
<p align="center"><sub>실제 세션을 줄인 것입니다. 첫 수정이 놓친 문제를 다른 모델이 잡았습니다.</sub></p>

cli-crew는 스킬과 작은 Python CLI(`crew`)로 이루어져 있습니다. 지금 작업 중인 AI CLI(*메인*)가 계속 주도권을 가집니다. 맡길 만한 단계가 있으면 메인은 짧은 계약서를 써서 다른 CLI에 넘깁니다. `crew`는 워커를 제한된 모드로 실행하고, 무엇을 바꿨는지 검사하고, 실행을 기록합니다. 메인은 결과를 원본과 대조해 검증하고 최종 판단을 내립니다.

**워커:** Codex, Claude Code, Antigravity, Cursor CLI, GitHub Copilot CLI(선택 기능, 작은 단일 파일 수정용).

<p align="center">
  <a href="#왜-cli-crew인가">왜 필요한가</a> ·
  <a href="#동작-방식">동작 방식</a> ·
  <a href="#빠른-시작">빠른 시작</a> ·
  <a href="#얻는-것">얻는 것</a> ·
  <a href="#지원-워커">워커</a> ·
  <a href="#지금까지의-근거">근거</a> ·
  <a href="#한계">한계</a> ·
  <a href="#참고">참고</a> ·
  <a href="crew/README.ko.md">CLI 안내</a>
</p>

## 왜 cli-crew인가

자기 작업을 스스로 리뷰하는 AI 에이전트는 자신의 맹점도 그대로 공유합니다. 제공업체가 다른 모델은 학습 방식이 달라서, 첫 모델이 놓친 것을 두 번째 모델이 잡을 수 있습니다. 이걸 손으로 하려면 도구 사이에 맥락을 복사해야 하고, 끝나고 나면 두 번째 모델에게 무엇을 물었는지, 무엇을 바꿨는지, 왜 그 답을 믿었는지 남는 것이 없습니다.

cli-crew는 이 과정을 일상적인 단계로 만듭니다.

- **다른 모델이 작업을 확인합니다.** 계획에는 산출물마다 다른 모델의 검증 단계를 두고, 검증자가 같은 모델일 수 있으면 `crew`가 경고합니다. 검증을 생략하면 그 이유(비용, 다른 모델 없음, 사용자 선택)를 계획에 기록합니다.
- **워커는 세션 전체가 아니라 범위가 정해진 작업만 받습니다.** 계약서에는 질문, 파일 경로, 완료 조건, 그리고 수정 작업이면 바꿔도 되는 정확한 경로가 들어갑니다.
- **워커의 말만 믿지 않습니다.** exit code 0은 성공이 아닙니다. `crew`는 시간 제한을 적용하고, CLI 진단과 워커의 결과 블록으로 실행을 분류하고, 파일 스냅샷을 비교합니다. 메인은 주장을 직접 확인하고 테스트를 직접 실행합니다.
- **근거가 프로젝트에 남습니다.** 계약, 프롬프트, 로그, 결과, 판정이 `.agent-runs/` 아래에 남아서, 나중 세션이나 다른 CLI도 무슨 일이 있었는지 볼 수 있습니다.

<a name="스킬이-하는-일"></a>

## 동작 방식

<p align="center"><img src="docs/assets/workflow.ko.svg" width="880" alt="위임된 단계가 실행되는 방식: 메인이 계획하고 계약서를 쓰면 crew가 워커를 제한 모드로 실행하고, 워커가 작업하고, crew가 실행을 검사하고, 메인이 검증해 판정하며, 다른 모델의 리뷰어가 작업을 확인합니다. 근거는 .agent-runs, Crew Runs, crew handoff에 남습니다."></p>

스킬(`skill/cli-crew/SKILL.md`)은 메인이 따르는 지침입니다. 기계적인 일은 `crew`가 하고, 판단하는 방법은 스킬이 알려 줍니다.

1. **먼저 프로젝트를 읽습니다.** `crew detect`를 실행하고 프로젝트 지침 파일을 읽습니다. 지침이 외부 에이전트 사용을 제한하는데 위임을 고려 중이면 멈추고 묻습니다.
2. **목표 전체를 계획합니다.** 단계가 둘 이상이거나, 파일을 바꾸거나, 다른 세션에서 이어질 수 있는 작업이면 *cplan*을 씁니다. 단계마다 누가 할지(메인, 메인의 서브에이전트, crew 워커), 무엇에 의존하는지, 어떻게 검증할지를 적습니다. 계획이 바뀌면 이유와 함께 기록합니다.
3. **단계마다 실행자를 고릅니다.** 서로 얽힌 수정, 셸 명령, 테스트는 메인이 맡습니다. 독립적인 읽기는 도우미에게 병렬로 맡길 수 있습니다. 워커는 다른 모델의 리뷰, 경계 검사가 필요한 범위 지정 수정, 기록으로 남겨야 할 결과에 씁니다.
4. **계약서로 위임합니다.** 계약서를 쓰고 CLI, 모델, 추론 수준을 고른 뒤 `crew run`으로 실행하며, `crew run`이 시간 제한을 적용합니다. 비용과 민감 데이터 공유에 대한 승인은 사용자가 합니다.
5. **검증한 뒤 판단합니다.** 워커의 결과를 읽고, 확인되지 않은 인용을 따라가 보고, 주장을 원본과 대조하고, 테스트를 실행한 뒤 `crew accept ID --verified "<확인한 내용>"` 또는 `crew reject ID --reason "<이유>"`를 기록합니다.
6. **인계합니다.** 파일이 바뀌었거나, 워커가 실행됐거나, 작업이 이어질 수 있으면 `crew handoff`로 실행 목록과 진행 중이거나 연결된 계획이 담긴 인계 초안을 만들어 다음 세션이 이어받게 합니다.

위임 여부는 언제나 메인이 정합니다. 작은 작업은 보통 직접 처리합니다.

<details>
<summary><b>데모 세션을 텍스트로 보기</b></summary>
<br>
<p align="center"><img src="docs/assets/demo-terminal.ko.svg" width="880" alt="데모 세션의 터미널 발췌: crew run 명령 네 번, FAIL과 PASS 리뷰 판정, 테스트 실행, crew accept."></p>

일부 출력 줄은 생략했습니다. 각 단계는 작은 임시 프로젝트에서 실제 워커를 실행한 것입니다.
</details>

<a name="실행-결과-확인"></a><a name="칸반-사용하기"></a>

### 모든 실행 보기

<p align="center"><img src="docs/assets/crew-runs.png" width="880" alt="브라우저의 Crew Runs: 왼쪽에는 계획별로 묶인 실행 목록, 오른쪽에는 Codex 리뷰의 타임라인이 있고 마지막에 메인의 ACCEPTED 판정이 보입니다."></p>

프로젝트에서 `crew trace view`를 실행하고 표시된 `127.0.0.1` 주소를 엽니다.

- 왼쪽 목록에서 작업을 고릅니다. **Timeline**은 실행과 서브에이전트 활동을 실시간으로 보여 줍니다. **Output**에서 워커 결과를 불러오고, **Verification**에서 기록된 판정을 확인하거나 선택한 작업의 `check`를 실행합니다.
- **List** 옆의 **Kanban**은 실행을 카드로 보여 줍니다. **Plan**에서 특정 cplan을 고르거나 **All plans**로 전체를 봅니다. **Not run** 카드를 눌러 저장된 계약을 미리 봅니다. 작업, 워커, 실행 모드를 확인하고 시작하려면 **Confirm run**을 누릅니다. 실행 카드를 누르면 작업 상세가 열리며, **Needs review**에 있는 작업은 **Output**과 **Verification**에서 결과와 검증 근거를 확인할 수 있습니다. 메인 에이전트가 수락을 기록하면 카드는 **Complete**로 이동합니다.
- **New run**에서 저장된 계약을 미리 본 뒤 실행합니다. 실행 중인 작업의 **Cancel run**에서는 취소할 워커를 확인합니다. 승인이 필요한 계약은 CLI 절차를 따릅니다. 시작한 실행은 뷰어를 닫아도 계속됩니다.
- **Project status**는 `status`를 실행합니다. **Command history**에서 최근 명령의 출력과 종료 코드를 다시 볼 수 있습니다.
- Windows에서는 Codex 세션의 출력과 입력을 로컬 터미널과 Crew Runs에서 공유할 수 있습니다. [CLI 세션 공유](crew/README.ko.md#cli-세션-공유)를 참고하세요.

자세한 내용은 [트레이스 뷰어 안내](crew/README.ko.md#실시간-트레이스-뷰어)와 [CLI 가이드의 칸반 안내](crew/README.ko.md#칸반)(각 열의 의미와 취소 방법)에 있습니다.

## 빠른 시작

<a name="설치"></a>

### 1. 설치

현재 cli-crew는 **Windows 11**에서만 검증했습니다. Git, PowerShell 7(`pwsh`), Python 3.12 이상, [uv](https://docs.astral.sh/uv/)와 설치하고 로그인한 워커 CLI 하나 이상이 필요합니다. 워커로는 [Codex CLI](https://github.com/openai/codex), Claude Code, Antigravity(`agy`), Cursor CLI(`cursor-agent`) 또는 단일 파일 수정용 GitHub Copilot CLI 전용 프로필을 사용합니다.

```powershell
git clone https://github.com/HBy-cloud/cli-crew.git
cd cli-crew
uv tool install ./crew
$env:Path = "$(uv tool dir --bin);$env:Path"
pwsh -File scripts/install-skill.ps1
crew --version
```

- 설치 스크립트는 Claude Code, Codex, agy에 스킬을 등록합니다. 일부만 고르려면 `-Agents`를 지정하세요. 예: `pwsh -File scripts/install-skill.ps1 -Agents claude,codex`. Claude Code와 Codex는 복제한 폴더로 연결되는 디렉터리 정션을 쓰고, agy는 `~/.gemini/config/skills.json`에 스킬 경로를 등록합니다. 그래서 복제한 폴더는 같은 위치에 그대로 두어야 합니다.
- 새 터미널에서 `crew`를 찾지 못하면 `uv tool update-shell`을 실행하고 터미널을 다시 여세요.
- 기본 설치에는 별도 Python 런타임 패키지가 필요 없습니다. Windows에서 Codex 세션 공유를 쓰려면 `uv tool install ./crew` 대신 `uv tool install "./crew[terminal]"`을 실행하세요. 브라우저 파일은 Crew 패키지에 포함되므로 npm이나 Docker 설치는 필요 없습니다. [CLI 세션 공유 설정](crew/README.ko.md#cli-세션-공유)

<details>
<summary><b>macOS와 Linux(검증 안 됨)</b></summary>
<br>

스킬 설치 스크립트와 CLI 세션 공유는 Windows 전용입니다. `uv tool install ./crew`로 `crew`를 설치한 뒤, 복제한 폴더에서 스킬을 직접 연결하세요(`ln -sn`은 링크가 이미 있으면 중첩하지 않고 실패합니다).

```sh
mkdir -p ~/.claude/skills "${CODEX_HOME:-$HOME/.codex}/skills"
ln -sn "$PWD/skill/cli-crew" ~/.claude/skills/cli-crew
ln -sn "$PWD/skill/cli-crew" "${CODEX_HOME:-$HOME/.codex}/skills/cli-crew"
```

agy는 `~/.gemini/config/skills.json`의 `entries` 목록에 `{"path": "<복제 폴더>/skill"}`을 추가합니다. 이 문서의 `py -3`은 `python3`로 바꿔 실행하세요. macOS에서는 `crew cancel`이 워커 프로세스를 확인하지 못하므로, 남은 워커는 직접 종료하세요.
</details>

<a name="스킬-사용법"></a>

### 2. 원하는 결과 요청하기

**작업할 프로젝트**에서 새 AI CLI 세션을 열고 목표와 함께 스킬을 호출하세요.

```text
/cli-crew CSV 내보내기 버그를 고치고, 수정한 내용은 다른 모델에게 리뷰받아 줘.
```

| 메인 CLI | 호출 방법 | 검증 상태 |
| --- | --- | --- |
| Claude Code | `/cli-crew <목표>` 또는 `c- <목표>` | 대화형·헤드리스 세션에서 검증 |
| Codex | `$cli-crew <목표>` 또는 `c- <목표>` | 메인으로 스킬을 따름. 아래 샌드박스 안내 참고 |
| Antigravity (`agy`) | 요청에 `cli-crew`를 포함하거나 `c-`로 시작 | 스킬 로드는 검증. 메인으로는 대화형에서 쓰세요. 아래 샌드박스 안내 참고 |

- **cli-crew를 쓰고 싶을 때는 이름으로 직접 호출하세요.** 스킬은 요청이 스킬 설명과 맞을 때만 저절로 로드됩니다. 예를 들어 "다른 모델의 독립 리뷰를 받아 줘" 같은 요청입니다. 시험에서 "이 버그 고치고 테스트 추가해 줘" 같은 평범한 요청으로는 로드되지 않았고, 다른 모델의 리뷰를 요청하면 로드됐습니다.
- **Codex 샌드박스.** Codex 샌드박스 안의 명령은 네트워크가 없어서 `crew run`은 거기서 exit 3으로 멈추고 `crew detect`는 경고합니다. main이 `crew run`을 샌드박스 밖(권한 상승)으로 실행하겠다고 요청하면 승인하세요. Codex가 그 승인을 기억할 수 있습니다.
- **agy.** 헤드리스 `agy --print`는 crew에 필요한 셸 명령을 거부합니다. 시험에서 기본 명령 샌드박스가 `~/.crew` 접근을 거부했으니 `crew run`을 샌드박스 밖에서 실행하도록 승인하세요. 병렬 실행은 agy 자체 백그라운드 실행을 쓰세요. agy는 명령이 끝나면 `crew run --detach`로 띄운 실행도 종료합니다.
- 직접 호출해도 무엇을 맡길지는 메인이 판단합니다. 작은 작업은 대개 직접 처리합니다. 프로젝트에서 `crew detect`를 실행하면 사용할 수 있는 워커가 표시됩니다. cli-crew를 업데이트한 뒤에는 새 CLI 세션을 여세요. 이미 열려 있는 세션은 시작할 때 불러온 스킬 내용을 계속 씁니다.

"CSV를 내보내면 마지막 행이 빠져. 원인을 재현하고 수정한 뒤 회귀 테스트까지 추가해줘." 같은 요청이라면, 작은 버그는 메인이 직접 고칠 수 있습니다. 독립 확인이 도움이 된다면 "파일 끝에 줄바꿈이 없을 때 내보내기가 어떻게 동작하는지"처럼 질문 하나를 읽기 전용 워커에 맡길 수 있습니다. 이때 수정과 회귀 테스트는 메인이 직접 맡습니다. 워커에게는 대화 전체가 아니라 질문, 관련 경로, 완료 조건을 담은 계약만 전달됩니다.

**프로젝트 지침.** 프로젝트 설정을 요청하거나, 파일 수정이 허용된 요청에서 스킬을 이름으로 직접 호출하면 메인이 `crew init`을 실행합니다. 루트에 `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`가 있으면 그대로 씁니다. 없으면 기본 `AGENTS.md`를 만들고, 메인이 저장소에서 확인한 목적, 작업 규칙, 테스트 명령을 채웁니다. 메인이 다른 작업 중에 스스로 스킬을 불러왔거나 읽기 전용 요청이면 지침 파일을 만들지 않습니다. 대신 최종 보고에서 지침이 없다는 사실을 한 번 알리고 설정을 제안합니다.

## 얻는 것

| | |
| --- | --- |
| **여러 단계 목표를 위한 계획** | 실행 기록이 계획 단계에 연결되므로 인계 후에도 진행 상황이 이어집니다. |
| **독립 검증** | `crew`는 검증자의 판정(`PASS`, `FAIL`, `PARTIAL`)과 완료 조건 줄 수를 기록하고, 조건별 근거는 저장된 응답에 남습니다. 검증을 생략하려면 계획에 이유를 기록해야 합니다. 검증 단계가 저자와 같은 모델로 실행될 수 있으면 `crew plan check`가 경고하고, 두 단계에 실행 기록이 생기면 보고된 실제 모델도 비교합니다. 워커가 계약과 다른 모델을 보고하면 실행 요약에 `MODEL WARNING`이 나옵니다. |
| **수락 전 검증** | `crew`는 감지 가능한 범위 밖 변경과 서브에이전트 사용을 검사합니다. 확인할 수 없는 실행(`DONE_UNVERIFIED`, `PARTIAL`)을 수락하려면 메인이 직접 확인한 내용을 `--verified`로 적어야 하고, 위반이 있는 실행은 명시적 override와 이유가 있어야만 수락할 수 있습니다. |
| **기본 안전장치** | 기본은 읽기 전용이고, 쓰기는 한 번에 하나씩 실행하며, 자격 증명처럼 보이는 환경변수는 워커 프로세스에서 제거하고, 우회 플래그는 쓰지 않습니다. 비용이 큰 실행과, 프로젝트 지침에 민감 데이터 단서가 있을 때의 위임은 사용자 승인이 필요합니다. |
| **내 기록에 기반한 워커 선택** | `crew routing`과 `crew compare`는 비슷한 작업에서 어떤 워커가 수락·반려됐는지, 시간과 보고된 워커 비용(CLI가 보고하는 경우)이 얼마였는지 보여 줍니다. |
| **Crew Runs** | 워커 진행 상황, 저장된 결과, 리뷰 판정을 로컬 목록이나 칸반에서 봅니다. Windows에서는 선택 기능인 CLI 세션으로 새 Codex 세션을 터미널과 Crew Runs에서 함께 쓸 수 있습니다. |

## 지원 워커

| 워커 | 조사·리뷰 | 파일 수정 | 읽기 범위 |
| --- | --- | --- | --- |
| Codex (`codex`) | 지원 | 계약에 지정한 경로 | 사용자가 읽을 수 있는 모든 파일 |
| Claude Code (`claude`) | 지원 | 계약에 지정한 경로 | 프로젝트와 지정한 디렉터리만 |
| Antigravity (`agy`) | 지원 | 계약에 지정한 경로. [경계 검사](#한계)를 참고하세요. | 사용자가 읽을 수 있는 모든 파일 |
| Cursor CLI (`cursor`) | 지원 | 계약에 지정한 경로. 실행 후에만 검사합니다. [경계 검사](#한계)를 참고하세요. | 사용자가 읽을 수 있는 모든 파일 |
| GitHub Copilot CLI (`copilot`) | — | 기존 비밀 아닌 파일 하나 | 프로젝트 안의 파일 |

어댑터는 codex-cli 0.172.0, agy 1.5.18, Claude Code 2.1.332, GitHub Copilot CLI 1.0.112, Cursor CLI 2026.11.22-e9042b2에서 검증했습니다. CLI를 업그레이드하면 다시 확인하세요. [워커 어댑터 및 Copilot 설정](skill/cli-crew/references/adapters.md#github-copilot-cli-setup)

## 지금까지의 근거

cli-crew는 아직 초기 단계이며, 다른 모델의 리뷰가 결과를 개선한다는 핵심 주장은 아직 측정되지 않았습니다.

- **벤치마크 1차(2026-11-21).** 작은 합성 과제 6개(버그 수정, 결함을 심어 둔 리뷰, 조사, 기능 구현)를 Claude Opus 5.5 메인으로, 스킬을 막은 조건과 쓸 수 있게 둔 조건을 비교했습니다. 두 조건 모두 모든 과제에서 만점이라, 과제가 너무 쉬워 효과를 보여 줄 수 없었습니다. 목표만 적은 이 프롬프트에서는 스킬이 한 번도 로드되지 않아 위임 자체는 측정되지 않았습니다. 더 어려운 파일럿 과제 4개도 단일 메인(Opus 5.5, 그리고 추론 수준 low의 Sonnet 5.5)이 모두 풀었습니다.
- **스킬 로드와 위임.** 시험에서 "이 버그를 고치고 테스트를 추가해" 같은 평범한 목표로는 스킬이 로드되지 않았고, 다른 모델의 리뷰를 요청하면 로드됐습니다. 이름으로 호출해도 메인이 작은 작업이라고 판단하면 직접 처리할 수 있습니다. 결함을 심어 둔 리뷰 과제에서는 스킬을 로드했지만 77줄 파일을 위임 없이 직접 리뷰했습니다.
- **사례.** cli-crew 자체를 개발하면서 다른 모델의 리뷰가 결함을 찾아 고친 일이 있습니다. 예를 들어 v0.1.1 전에 Codex 리뷰가, macOS·Linux 수동 링크 단계를 두 번 실행하면 링크가 중첩된다는 것을 찾았습니다. 맨 위 데모도 한 예입니다. Claude의 첫 수정이 아주 큰 금액에서 여전히 오버플로한다는 것을 Codex가 찾았습니다. 이는 사례일 뿐 측정 결과가 아닙니다.

실제 사용 사례 측정이 [로드맵](#로드맵)의 첫 번째 항목입니다.

## 한계

- **효과가 아직 측정되지 않았습니다.** [지금까지의 근거](#지금까지의-근거)를 보세요. 계약 작성, 직렬 쓰기, 독립 검증에는 시간과 토큰 비용이 들며, 메인이 혼자 끝낼 수 있는 작은 작업에서는 그 비용을 회수하지 못합니다.
- **Windows 우선.** Windows 11만 검증했습니다. 스킬 설치 스크립트와 CLI 세션 공유는 Windows 전용이고, macOS에서는 `crew cancel`이 워커를 확인하지 못합니다.
- **자동 로드는 믿을 수 없습니다.** 스킬이 로드되는지는 CLI와 프롬프트에 따라 다르며, 시험에서는 평범한 목표로 로드되지 않았습니다. 이름으로 호출하세요([원하는 결과 요청하기](#2-원하는-결과-요청하기) 참고).
- **워커는 단발성입니다.** 워커는 계약 하나를 받아 결과 하나를 돌려줍니다. 워커와 여러 번 대화할 수 없고, 쓰기는 병렬로 실행하지 않습니다.
- **워커 CLI는 바뀝니다.** 어댑터는 특정 CLI 버전으로 검증했습니다. 다른 버전이면 `VERSION WARNING`이 나오고, 어댑터를 다시 확인하기 전까지 결과 분류가 틀릴 수 있습니다.
- **동시 실행.** 서로 독립적인 읽기 작업은 기본적으로 최대 5개까지 동시에 실행합니다(`max_concurrent`). 메인의 토큰도 비용이므로 스킬은 독립적인 읽기를 기본으로 병렬 도우미에게 맡기며, 독립된 단계를 모두 메인이 맡으면 `crew plan check`가 경고합니다. 병렬 실행은 메인 CLI 자체 백그라운드 실행으로 시작하고, 그 기능이 없으면 `crew run --detach`로 시작한 뒤 `crew wait`로 기다립니다. 쓰기 작업은 항상 단독으로 실행합니다. 예약할 때 `.agent-runs/locks/reserve.lock`에 OS 파일 잠금을 걸며, 잠금을 가진 프로세스가 죽으면 잠금이 풀립니다. 같은 프로젝트에서 이전 버전 `crew`를 동시에 실행하지 마세요.
- **셸 명령·빌드·테스트.** 워크플로에서는 메인이 실행합니다. Codex는 파일시스템 샌드박스로 실행하며, 워커에게 파일 도구를 쓰도록 지시합니다. 셸 제한은 CLI와 실행 환경에 따라 달라집니다. [워커 어댑터의 제한](skill/cli-crew/references/adapters.md#known-behaviour)
- **경계 검사.** `crew`는 프로젝트 안에서 감지할 수 있는 변경을 보고합니다. 프로젝트 밖의 쓰기는 검사 범위 밖입니다.
  - agy 세션별 설정은 프로젝트 밖 쓰기와, 쓰기 경로 옆에 이미 있는 파일·폴더의 변경을 막습니다. agy는 프로젝트 루트나 쓰기 폴더 안처럼 그 밖의 위치에는 새 파일을 만들 수 있으며, Git 경계 검사는 비밀 파일 이름에 해당하는 경우를 제외하고 Git이 무시하는 파일을 건너뜁니다.
  - 테스트에서 Cursor 편집 도구는 프로젝트 밖 수정을 거부했지만(사용자나 프로젝트 `cli.json`이 허용한 셸 명령은 해당하지 않음), 파일 권한 규칙이 다른 프로젝트 파일 수정을 막지 못했고 Windows에서는 샌드박스를 쓸 수 없습니다. 따라서 범위 밖 Cursor 수정은 실행 후에 보고만 됩니다.
- **웹 사용.** 워커는 공개 웹을 검색하고 읽을 수 있지만, 프로젝트 내용·비밀·개인정보를 보내는 것은 지침으로 금지합니다. `crew`가 네트워크를 차단하지는 않습니다. 읽기 모드 시험(2026-11-26)에서는 Codex만 페이지를 열었고, Claude Code와 Antigravity 워커는 검색만 가능하고 페이지는 가져오지 못했습니다. Cursor는 시험하지 않았습니다.
- **데이터가 외부로 전송됩니다.** 워커는 각자의 계정을 쓰므로 위임한 내용은 OpenAI, Anthropic, Google, GitHub Copilot 또는 Cursor(그리고 Cursor가 연결하는 모델 제공업체)로 전송됩니다. 프로젝트 지침에 민감한 데이터가 언급돼 있으면 `crew run`은 명시적인 승인을 요구합니다. 지침이 외부 에이전트 사용을 제한하면 메인이 위임하기 전에 묻습니다.
- **비용 승인.** 높은 추론 수준이나 `~/.crew/config.toml`에 등록한 모델(대소문자 무시 앞부분 일치라서 `claude-opus-5-5`는 `claude-opus-5-5-high`도 포함)은 실행 전에 승인이 필요합니다. 목록이 설정돼 있으면 모델을 확정할 수 없는 실행(예: Claude Code나 agy의 기본 모델, Copilot·Cursor Auto)도 승인이 필요합니다. 계약서에 모델을 명시하면 피할 수 있습니다.
- **자동 되돌리기 없음.** `crew`는 위반을 보고하지만 변경을 되돌리지는 않습니다.

전체 규칙은 [검증·승인 규칙](skill/cli-crew/references/protocol.md)에 있습니다.

<a name="다른-오케스트레이터와의-차이"></a>

<details>
<summary><b>다른 오케스트레이터와의 차이</b></summary>
<br>

내장 서브에이전트·네이티브 스웜(Claude Code 서브에이전트, Antigravity `/swarm` 등)이나 [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) 같은 자율형 멀티 에이전트 오케스트레이터는 **구현 속도와 처리량**을 높이는 데 맞춰져 있습니다. 반면 cli-crew는 **통제, 이종 모델 교차 검증, 검증 가능한 기록**에 초점을 맞춘 **교차 모델 감사·인수인계 하네스(Harness)**입니다.

| | 내장 서브에이전트 / 네이티브 스웜 | 자동화 우선 오케스트레이터 (예: oh-my-claudecode) | cli-crew |
| --- | --- | --- | --- |
| 핵심 목적 | 한 CLI 안에서 빠른 병렬 탐색과 구현 | 테스트·빌드가 통과할 때까지 에이전트 팀을 자율 실행 | 타사 모델 교차 감사, 범위가 제한된 위임, CLI 간 작업 인수인계 |
| 제공업체·모델 | 현재 CLI의 모델 생태계 내부 | Claude Code가 외부 CLI를 호출 | Claude Code, Codex, Antigravity를 메인·워커로 사용. Cursor CLI는 워커, GitHub Copilot CLI는 작은 수정용 워커 |
| 워커 권한 | 세션 도구를 공유하거나 격리된 브랜치에서 실행 | 무인 실행을 위해 자동 승인 플래그를 쓸 수 있음 | 제한된 모드로 실행하고 계약으로 수정 범위를 정함. 셸 제한은 어댑터별로 다름. |
| 수정·테스트 루프 | 워커가 직접 파일을 고치고 테스트까지 실행 가능 | 테스트·빌드·린트가 통과할 때까지 자동 검증·수정 루프 | 쓰기 작업은 한 번에 하나씩 실행. 테스트·빌드는 메인이 실행. |
| 소통 방식 | 다회성 대화 또는 공유 메시지 보드 | 자동화된 다단계 루프 | 계약서 기반 단발성 실행 (`codex exec`, `claude -p`, `agy --print`, `copilot -p`) |
| 감사·경계 확인 | 세션 대화 로그 중심 | 에이전트가 파일 시스템을 공유 (해당 SECURITY.md의 알려진 한계) | 작업별 `write_paths`, 실행 전후 스냅샷 비교, `## REVIEW` 판정, `.agent-runs/` 아래 수락 근거 기록 |

**언제 무엇을 쓸 것인가:**
- **일상적인 코딩과 구현 속도:** 메인 혼자 또는 내장 서브에이전트를 쓰세요. 메인이 혼자 끝낼 수 있는 작은 작업에는 직렬 쓰기, 계약 작성, 독립 검증에 드는 시간과 토큰 비용이 추가됩니다.
- **이종(Cross-Provider) 모델 리뷰와 결함 검출:** cli-crew가 만들어진 목적입니다. 저자와 다른 회사의 모델이 저자의 주장을 믿지 않고 완료 조건별로 근거를 대조(`## REVIEW`)합니다. 단일 모델 자기 리뷰가 놓치는 맹점을 잡는 것이 목표이며, 얼마나 자주 잡는지는 아직 측정하지 않았습니다([지금까지의 근거](#지금까지의-근거) 참고).
- **엄격한 권한 통제와 멀티 CLI 인수인계:** `--yolo` 같은 우회 플래그를 허용할 수 없거나, 자격 증명 환경변수 제거와 파일 경계 스냅샷 검사가 필요할 때, 또는 Claude Code ↔ Codex ↔ Antigravity 사이에서 진행 중인 계획(`cplan` + `handoffs/`)을 그대로 넘겨받아야 할 때 적합합니다.

oh-my-claudecode 비교는 2026-11-21에 읽은 README와 SECURITY.md를 기준으로 합니다.
</details>

## 참고

### 명령어

보통은 메인이 대신 실행하지만, PowerShell에서 직접 써도 됩니다. 먼저 `crew --help`부터 보세요.

| 단계 | 명령 |
| --- | --- |
| 프로젝트 준비 | `crew init`, `crew detect` |
| 여러 단계 계획 | `crew plan new`, `crew plan check`, `crew plan show` |
| 워커 선택 | `crew routing`, `crew compare` |
| 계약 작성·검사 | `crew contract new`, `crew contract check` |
| 실행·조회·취소 | `crew run`(`--detach`), `crew wait`, `crew status`, `crew cancel`, `crew trace view` |
| 검증·판정 | `crew result`, `crew check`, `crew accept`, `crew reject` |
| 인수인계·정리 | `crew handoff`, `crew clean` |

전체 문법과 옵션은 [명령어 안내](crew/README.ko.md#전체-명령어)에 있습니다.

<a name="cli에서-확인하기"></a>

### CLI에서 실행 확인하기

메인이 리뷰를 `T-01` 작업으로 실행했다면, 같은 프로젝트에서 다음 명령으로 확인합니다.

```powershell
crew status
crew result T-01
crew check T-01 --recheck
```

| 확인할 내용 | 확인 방법 |
| --- | --- |
| 무엇을 맡겼나? | `.agent-runs/contracts/T-01.md`에 범위와 완료 조건이 있고, 쓰기 작업이면 허용 경로도 있습니다. |
| 워커가 뭐라고 보고했나? | `crew result T-01`로 저장된 결과를 봅니다. 응답 전문은 `--raw`로 봅니다. |
| 범위를 지켰나? | `crew check T-01 --recheck`가 저장된 근거로 경계 검사와 서브에이전트 검사를 다시 계산합니다. |

예를 들어 워커가 성공을 보고해도 마지막 파일 경계 검사가 실패할 수 있습니다. 그러면 `crew`는 `DONE_UNVERIFIED`로 기록하고, 메인이 직접 확인한 내용을 남기기 전에는 수락할 수 없습니다. [회귀 테스트](crew/tests/test_crew.py)가 이 경우를 검사합니다. 읽기 전용 워커가 파일을 수정한 경우와 워커가 시작한 직후에 취소된 경우도 함께 검사합니다.

### 작은 수정에 GitHub Copilot CLI 쓰기

Windows PowerShell에서 대상 프로젝트 밖에 Copilot 전용 프로필을 지정합니다. 이 프로필에 한 번 로그인하고 훅을 끕니다.

```powershell
$env:COPILOT_HOME = Join-Path $env:LOCALAPPDATA 'crew-copilot-profile'
copilot login
copilot config disableAllHooks true
```

프로젝트 디렉터리에서 계약을 만듭니다. `src/example.py`를 실제 수정할 기존 파일 하나로 바꾸고, 계약의 `effort: low`를 사용합니다. 비밀 파일은 지정할 수 없습니다.

```powershell
crew contract new T-EDIT --agent copilot --kind implement --mode write --write src/example.py
```

생성된 계약의 **Objective**, **Context**, **Done when**을 채운 뒤 같은 터미널에서 검사하고 실행합니다.

```powershell
crew contract check .agent-runs/contracts/T-EDIT.md
crew run --contract .agent-runs/contracts/T-EDIT.md --with-result
```

수정 결과를 수락하기 전에 diff를 확인하고 관련 테스트를 실행합니다. [Copilot 프로필 제한과 파일 권한](skill/cli-crew/references/adapters.md#github-copilot-cli-setup)

### 다른 CLI에서 이어서 작업하기

세션을 마치기 전에 프로젝트에서 다음 명령을 실행하세요. `codex`와 `csv-export`는 지금 쓰는 에이전트와 작업 이름으로 바꾸세요.

```powershell
crew handoff --agent codex --task csv-export --status "In progress" --lang ko
```

이 명령은 `handoffs/` 아래에 날짜별 Markdown 초안을 만듭니다. 이미 `handoff/` 폴더를 쓰고 있다면 그 폴더에 만듭니다. 초안에는 선택한 실행 기록과 메인이 남긴 검증 내용이 들어갑니다. 남은 작업과 다음 단계를 채운 뒤, 다음 CLI에서 **같은 작업 폴더**를 열고 최신 인수인계 기록을 읽어 현재 Git 상태와 대조하라고 요청하세요. 지금은 인수인계를 수동으로 합니다. 메인 에이전트 자동 전환은 후속 과제입니다.

### 업데이트

복제한 cli-crew 폴더에서 실행하세요.

```powershell
git pull --ff-only && uv tool install --reinstall ./crew && crew --version
```

- CLI 세션 공유를 쓰고 있다면 업데이트할 때도 `uv tool install --reinstall "./crew[terminal]"`으로 선택 기능을 함께 설치하세요.
- `crew --version`으로 명령이 실행되는지 확인합니다. CLI 세션 공유를 쓰려면 `crew trace view --help`에 `--interactive`가 표시되는지도 확인하세요. 바뀐 스킬은 새 AI CLI 세션부터 적용됩니다.
- 개발용 편집 가능 설치는 복제본에서 Python 코드를 직접 읽습니다. 코드를 받아온 뒤 다음 `crew` 실행부터 변경이 적용되고, 의존성이 바뀌면 설치가 필요합니다. [개발용 설치 업데이트와 복구](crew/README.ko.md#개발용-설치-업데이트와-복구)

> **팁:** 파일 탐색기에서 복제한 폴더(`crew`와 `scripts`가 들어 있는 폴더)를 열고 주소창에 `pwsh`를 입력한 뒤 Enter를 누르면 그 위치에서 PowerShell이 열립니다.

### 제거

처음 복제한 폴더에서 스킬 등록을 먼저 해제한 뒤 명령을 제거하세요. 패키지 이름은 `cli-crew`이고, 실행 명령 이름은 `crew`입니다.

```powershell
pwsh -File scripts/install-skill.ps1 -Uninstall
uv tool uninstall cli-crew
```

한 클라이언트에서만 제거하려면 대상을 지정하세요. 다음은 Codex에서만 제거하는 예입니다.

```powershell
pwsh -File scripts/install-skill.ps1 -Uninstall -Agents codex
```

스크립트는 이 복제본을 가리키는 정션과 등록 항목만 제거합니다. agy의 다른 설정과 백업은 그대로 둡니다. 프로젝트 파일(`AGENTS.md`, `.agent-runs/`, 인수인계 기록)과 복제한 폴더도 그대로 남습니다. 전체 제거 후 `uv tool list`에 `cli-crew`가 나오지 않아야 합니다. 그래도 `crew`가 실행되면 `Get-Command crew -All`로 PowerShell이 어떤 실행 파일을 찾는지 확인하세요.

## 로드맵

cli-crew는 초기 릴리스(0.1.1)입니다. Windows에서 설치, 재설치, 제거를 임시 홈 디렉터리로 테스트했습니다. macOS와 Linux는 아직 검증하지 않았습니다. 다음 작업 순서는 이렇습니다.

1. **실제 사용 사례로 핵심 주장 증명.** 단일 모델이 틀리는 현실적인 과제를 다른 모델의 리뷰가 있을 때와 없을 때로 실행하고, 무엇을 잡았고 무엇을 놓쳤는지, 추가 비용과 시간은 얼마였는지 공개합니다.
2. **처음 쓰는 사람을 위한 데모.** 예제 프로젝트와 짧은 안내로 설치부터 첫 리뷰 수락까지 전체 흐름을 몇 분 안에 볼 수 있게 합니다.
3. **실제 CLI 통합 테스트와 호환성 확대.** 설치된 워커 CLI로 반복 실행할 수 있는 스모크 테스트를 만들어 제공업체 업데이트를 빨리 잡고, macOS와 Linux를 검증합니다.

그다음: 인계 기반 파일 소유권, 메인 에이전트 전환, git worktree로 격리한 병렬 쓰기, CLI가 지원하는 범위에서 구조화 출력과 비용 한도.

## 개발

### 테스트 실행

기본 `crew` 설치에는 Python 표준 라이브러리만 필요합니다. 테스트는 로컬 가짜 워커를 쓰고 제공업체를 호출하지 않습니다.

```powershell
cd crew
py -3 -m unittest discover -s tests
```

GitHub Actions가 `main` 푸시와 모든 PR마다 Windows의 Python 3.12·3.13에서 같은 테스트를 실행합니다([워크플로](.github/workflows/test.yml)).

### 로컬 파일 안전하게 삭제하기

저장소 루트에서 [`scripts/trash.py`](scripts/trash.py)로 이동 계획을 미리 봅니다. 표시된 대상과 이동 위치를 확인한 뒤 `--yes`를 붙여 실행합니다.

```powershell
py -3 scripts/trash.py path\to\file
py -3 scripts/trash.py path\to\file --yes
```

Windows에서 해당 항목을 휴지통으로 보낼 수 있다고 확인되면 휴지통을 사용합니다. 그 외에는 같은 볼륨에 날짜별 백업 폴더를 만들어 옮깁니다. 기본 백업 위치는 `<볼륨>\cli-crew-trash` 아래입니다. 이동 전 검사에서 경로 하나라도 거부되면 아무 항목도 옮기지 않습니다. 예외는 [저장소의 삭제 규칙](AGENTS.md)을 참고하세요.

| 문서 | 내용 |
| --- | --- |
| [crew/README.ko.md](crew/README.ko.md) | CLI 명령 안내 |
| [skill/cli-crew/SKILL.md](skill/cli-crew/SKILL.md) | 메인이 따르는 스킬 지침 |

이 프로젝트는 Claude Code, Codex, agy의 도움을 받아 개발했습니다. 명세 초안 작성, 구현, 교차 리뷰, 테스트, 문서 작성에 AI를 활용했습니다.

## 라이선스

[MIT 라이선스](LICENSE)로 배포합니다.

cli-crew는 독립 프로젝트이며 Anthropic, OpenAI, Google, GitHub와 제휴하거나 그들의 보증·후원을 받지 않았습니다. Claude, Claude Code, Codex, Antigravity, GitHub Copilot은 각 소유자의 상표이며, 여기서는 연동 도구를 가리킵니다.
