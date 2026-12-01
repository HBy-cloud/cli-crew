<h1 align="center">cli-crew</h1>

<p align="center"><b>Get a second opinion from a different AI model, inside the CLI you already use,<br>with a record of what was checked.</b></p>

<p align="center">
  <a href="https://github.com/HBy-cloud/cli-crew/actions/workflows/test.yml"><img src="https://github.com/HBy-cloud/cli-crew/actions/workflows/test.yml/badge.svg" alt="tests"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.12%2B-3776ab.svg" alt="Python 3.12+">
  <img src="https://img.shields.io/badge/platform-Windows-0078d4.svg" alt="Platform: Windows">
  <img src="https://img.shields.io/badge/version-0.1.1-informational.svg" alt="Version 0.1.1">
</p>

<p align="center"><b>English</b> · <a href="README.ko.md">한국어</a></p>

<p align="center">
  <img src="docs/assets/demo.gif" width="880" alt="A crew session: Claude fixes a pricing bug, Codex reviews the fix and finds an overflow, Claude fixes it, Codex passes it, and the main agent runs the tests and accepts the review.">
</p>
<p align="center"><sub>A real session, shortened. A different model caught what the first fix missed.</sub></p>

cli-crew is a skill and a small Python CLI (`crew`). The AI CLI you are working in (the *main* agent) stays in charge. When a step is worth handing off, it writes a short contract and gives it to another CLI. `crew` launches that worker in a restricted mode, checks what it changed, and records the run. The main agent verifies the result against the source and makes the final call.

**Workers:** Codex, Claude Code, Antigravity, Cursor CLI, and GitHub Copilot CLI (opt-in, for small single-file edits).

<p align="center">
  <a href="#why-cli-crew">Why</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#what-you-get">What you get</a> ·
  <a href="#supported-workers">Workers</a> ·
  <a href="#evidence-so-far">Evidence</a> ·
  <a href="#limitations">Limits</a> ·
  <a href="#reference">Reference</a> ·
  <a href="crew/README.md">CLI guide</a>
</p>

## Why cli-crew

An AI agent that reviews its own work shares its own blind spots. Models from different providers are trained differently, so a second model can catch what the first one missed. Doing this by hand means copying context between tools, and afterwards nothing shows what the second model was asked, what it changed, or why its answer was trusted.

cli-crew turns that into a routine step:

- **A different model checks the work.** The plan calls for a reviewer on a different model for each deliverable, and `crew` warns when the reviewer may be the same model. If a review is skipped, the plan records why (cost, no other model available, or your choice).
- **Workers get a bounded task, not your whole session.** A contract names the question, the file paths, the completion criteria and, for edits, the exact paths that may change.
- **Nothing is trusted on the worker's word.** Exit code 0 is not success. `crew` enforces a timeout, classifies the run from CLI diagnostics and the worker's result block, and compares file snapshots. The main agent checks the claims and runs the tests itself.
- **The evidence stays in your project.** Contracts, prompts, logs, results and verdicts are kept under `.agent-runs/`, so a later session, or another CLI, can see what happened.

<a name="what-the-skill-does"></a>

## How it works

<p align="center"><img src="docs/assets/workflow.svg" width="880" alt="How a delegated step runs: main plans and writes a contract, crew launches the worker in a restricted mode, the worker does the task, crew checks the run, main verifies and decides, and a reviewer on a different model checks the work. Evidence stays in .agent-runs, Crew Runs, and crew handoff."></p>

The skill (`skill/cli-crew/SKILL.md`) is the set of instructions the main agent follows. `crew` does the mechanics, and the skill tells the main agent how to judge:

1. **Read the project first.** It runs `crew detect` and reads the project's instruction files. If they restrict external agents and delegation is on the table, it stops to ask.
2. **Plan the whole goal.** For anything with two or more steps, any file change, or work that may continue in another session, it writes a *cplan*. Each step names who does it (the main agent, its own subagents, or a crew worker), what it depends on, and how it will be verified. Plan changes are recorded with a reason.
3. **Choose who does each step.** Tightly coupled edits, shell commands and tests stay with the main agent. Independent reads can go to helpers in parallel. A worker is used for a different model's review, a scoped edit with a boundary check, or a result that should be recorded.
4. **Delegate with a contract.** It writes the contract, picks the CLI, model and effort, and launches it with `crew run`, which enforces the timeout. Approvals for cost and for sharing sensitive data come from you.
5. **Verify, then decide.** It reads the worker's result, follows up unverified citations, checks claims against the source, runs the tests, and records `crew accept ID --verified "<what it checked>"` or `crew reject ID --reason "<reason>"`.
6. **Hand off.** When files changed, workers ran, or work may continue, `crew handoff` drafts a note with the runs and the active or linked plans so the next session can pick up.

The main agent always decides whether to delegate at all. Small tasks are usually done directly.

<details>
<summary><b>The session in the demo, as text</b></summary>
<br>
<p align="center"><img src="docs/assets/demo-terminal.svg" width="880" alt="Terminal excerpt of the demo session: four crew run commands, the FAIL and PASS review verdicts, the test run, and crew accept."></p>

Some output lines are left out. Each step was a real worker run on a small throwaway project.
</details>

<a name="inspecting-a-run"></a><a name="using-kanban"></a>

### See every run

<p align="center"><img src="docs/assets/crew-runs.png" width="880" alt="Crew Runs in a browser: runs grouped by plan on the left, and the timeline of a Codex review on the right, ending with the main agent's ACCEPTED verdict."></p>

Run `crew trace view` from the project and open the printed `127.0.0.1` URL.

- Select a run in the left list. **Timeline** shows live activity and available subagent details. **Output** loads the worker's result, and **Verification** shows recorded verdicts and runs `check` for that task.
- **Kanban** (beside **List**) shows runs as cards. Use **Plan** to show one cplan or **All plans**. Select a **Not run** card to preview its saved contract. Check the task, worker and mode, then select **Confirm run** if you want to start it. Select a run card to open its details; for a run in **Needs review**, check **Output** and **Verification**. The card moves to **Complete** when the main agent records acceptance.
- **New run** previews a saved contract before launch. **Cancel run** appears beside an active task and asks you to confirm the worker identity. Contracts that require approval follow the CLI workflow. A started run continues after you close the viewer.
- **Project status** runs `status`. **Command history** keeps recent command output and exit codes available after reload.
- On Windows, a shared Codex session mirrors output and accepts input in both your terminal and Crew Runs. See [Shared CLI session](crew/README.md#shared-cli-session).

More in the [trace viewer guide](crew/README.md#live-trace-viewer) and [Kanban in the CLI guide](crew/README.md#kanban) (the four columns and how to cancel a run).

## Quick start

<a name="installation"></a>

### 1. Install

cli-crew is currently verified on **Windows 11** only. You need Git, PowerShell 7 (`pwsh`), Python 3.12 or later, [uv](https://docs.astral.sh/uv/), and at least one installed and signed-in worker CLI: [Codex CLI](https://github.com/openai/codex), Claude Code, Antigravity (`agy`), Cursor CLI (`cursor-agent`), or a dedicated GitHub Copilot CLI profile for single-file edits.

```powershell
git clone https://github.com/HBy-cloud/cli-crew.git
cd cli-crew
uv tool install ./crew
$env:Path = "$(uv tool dir --bin);$env:Path"
pwsh -File scripts/install-skill.ps1
crew --version
```

- The installer registers the skill for Claude Code, Codex, and agy. To choose clients, pass `-Agents`, for example `pwsh -File scripts/install-skill.ps1 -Agents claude,codex`. Claude Code and Codex use directory junctions to the clone, and agy registers the skill directory in `~/.gemini/config/skills.json`, so keep the clone where it is.
- If a new terminal cannot find `crew`, run `uv tool update-shell` and reopen the terminal.
- The base installation has no third-party Python runtime dependencies. To enable the shared Codex session on Windows, use `uv tool install "./crew[terminal]"` in place of `uv tool install ./crew`. The browser assets ship with Crew. There is no separate npm or Docker installation. [Shared CLI session setup](crew/README.md#shared-cli-session)

<details>
<summary><b>macOS and Linux (not verified)</b></summary>
<br>

The skill installer and the shared CLI session are Windows only. Install `crew` with `uv tool install ./crew`, then link the skill by hand from the clone (`ln -sn` fails instead of nesting a link if one already exists):

```sh
mkdir -p ~/.claude/skills "${CODEX_HOME:-$HOME/.codex}/skills"
ln -sn "$PWD/skill/cli-crew" ~/.claude/skills/cli-crew
ln -sn "$PWD/skill/cli-crew" "${CODEX_HOME:-$HOME/.codex}/skills/cli-crew"
```

For agy, add `{"path": "<clone>/skill"}` to the `entries` list in `~/.gemini/config/skills.json`. Use `python3` where this guide shows `py -3`. On macOS, `crew cancel` cannot confirm a worker's identity, so stop an orphaned worker yourself.
</details>

<a name="using-the-skill"></a>

### 2. Ask for the outcome

Open your **target project** in a new AI CLI session and invoke the skill with your goal:

```text
/cli-crew Fix the CSV export bug, then have another model review the change.
```

| Main CLI | How to invoke | Status |
| --- | --- | --- |
| Claude Code | `/cli-crew <your goal>` or `c- <your goal>` | Verified in interactive and headless sessions |
| Codex | `$cli-crew <your goal>` or `c- <your goal>` | Follows the skill as main. See the sandbox note below |
| Antigravity (`agy`) | Mention `cli-crew` in your request, or start it with `c-` | Skill loading verified. Use it interactively as main. See the sandbox note below |

- **Invoke it by name when you want cli-crew.** The skill loads on its own only when a request matches its description, for example "get an independent review from another model". In our tests a plain goal such as "fix this bug and add a test" did not load it, while requests that asked for another model's review did.
- **Codex sandbox.** Commands inside the Codex sandbox have no network, so `crew run` stops there with exit 3 and `crew detect` warns. Approve the main's request to run `crew run` outside the sandbox (escalated permissions); Codex can remember that approval.
- **agy.** Headless `agy --print` denies the shell commands crew needs. Its default command sandbox denied access to `~/.crew` in testing, so approve running `crew run` outside the sandbox. For parallel runs use agy's own background mode: it stops `crew run --detach` when the command returns.
- Even when invoked, the main agent still decides what to delegate. Small tasks are usually done directly. Run `crew detect` in the project to see which workers are available. After updating cli-crew, start a new CLI session: a session that is already open keeps the skill text it loaded at the start.

For a request like "The CSV export drops the last row. Reproduce the bug, fix it, and add a regression test", the main agent may fix a small bug directly. If an independent check helps, it can give a read-only worker one focused question, such as how the exporter handles a missing final newline, while it owns the fix and the regression test itself. The worker gets a contract with the question, the relevant paths, and the completion criteria. It does not get the whole conversation.

**Project instructions.** When you ask for project setup, or invoke the skill by name with a request that permits edits, the main agent runs `crew init`. Existing root-level `AGENTS.md`, `CLAUDE.md`, or `GEMINI.md` files are used as they are. Otherwise a starter `AGENTS.md` is created and the main agent fills in the purpose, conventions, and test commands it can verify from the repository. If the main agent loads the skill on its own during other work, or the request is read-only, no instruction file is created. Instead, the final report notes once that the guide is missing and offers to set it up.

## What you get

| | |
| --- | --- |
| **Plans for multi-step goals** | Runs are linked to plan steps, so progress survives a handoff. |
| **Independent review** | `crew` records the reviewer's verdict (`PASS`, `FAIL` or `PARTIAL`) and the number of criteria lines; the evidence per criterion stays in the saved response. A skipped review needs a recorded reason in the plan. `crew plan check` warns when a reviewer may run on the same model as the author and, once both steps have runs, when they reported the same model. A run summary shows `MODEL WARNING` when a worker reports a different model than the contract requested. |
| **Verification before acceptance** | `crew` checks for detectable out-of-scope changes and subagent use. Accepting a run that cannot be confirmed (`DONE_UNVERIFIED`, `PARTIAL`) requires `--verified` with the main agent's own check, and a run with a violation can only be accepted with an explicit override and a reason. |
| **Guardrails by default** | Read-only mode is the default, writes run one at a time, credential-like environment variables are stripped from worker processes, and bypass flags are never used. Higher-cost runs and delegation when project instructions hint at sensitive data require your approval. |
| **Routing from your own history** | `crew routing` and `crew compare` show which workers were accepted, rejected, how long they took and their reported worker cost (when the CLI reports it) on similar work. |
| **Crew Runs** | See worker progress, saved results, and review verdicts in a local List or Kanban view. On Windows, the optional CLI session shares a new Codex session between your terminal and Crew Runs. |

## Supported workers

| Worker | Read and review | Edit files | Read access |
| --- | --- | --- | --- |
| Codex (`codex`) | Yes | Paths named in the contract | Any file the user can read |
| Claude Code (`claude`) | Yes | Paths named in the contract | Project and listed directories only |
| Antigravity (`agy`) | Yes | Paths named in the contract. See [boundary checks](#limitations). | Any file the user can read |
| Cursor CLI (`cursor`) | Yes | Paths named in the contract, checked after the run only. See [boundary checks](#limitations). | Any file the user can read |
| GitHub Copilot CLI (`copilot`) | — | One existing non-secret file | Files in the project |

Adapters were verified with codex-cli 0.172.0, agy 1.5.18, Claude Code 2.1.332, GitHub Copilot CLI 1.0.112, and Cursor CLI 2026.11.22-e9042b2. Re-check after upgrading a CLI. See [worker adapters and Copilot setup](skill/cli-crew/references/adapters.md#github-copilot-cli-setup).

## Evidence so far

cli-crew is young, and its main claim, that a review by a different model improves results, is not yet measured.

- **Benchmark round 1 (2026-11-21).** Six small synthetic tasks (bug fixes, a planted-defect review, an investigation, a feature), with Claude Opus 5.5 as main, once with the skill disabled and once with it available. Both scored full marks on every task, so the tasks were too easy to show any benefit. With these goal-only prompts the skill never loaded, so delegation itself was not measured. Four harder pilot tasks were also solved in full by a single main (Opus 5.5, and Sonnet 5.5 at low effort).
- **Skill loading and delegation.** In our tests a plain goal such as "fix this bug and add a test" did not load the skill, while requests that asked for another model's review did. Even when invoked by name, the main agent may decide a task is small enough to do itself: in a planted-defect review it loaded the skill and reviewed the 77-line file without delegating.
- **Anecdotal.** In cli-crew's own development, reviews by other models found defects that were then fixed. For example, before v0.1.1 a Codex review found that the manual macOS and Linux link step would nest a second link if it was run twice. The demo at the top is another example: Codex found that Claude's first fix still overflowed for very large totals. These are examples, not measurements.

Measuring real use cases is the first item on the [roadmap](#roadmap).

## Limitations

- **Benefit not yet measured.** See [Evidence so far](#evidence-so-far). Contracts, serial writes and independent verification add time and token cost, which small tasks a main agent can finish alone do not repay.
- **Windows first.** Only Windows 11 is verified. The skill installer and the shared CLI session are Windows only, and on macOS `crew cancel` cannot confirm a worker's identity.
- **Automatic loading is not reliable.** Whether the skill loads depends on the CLI and the prompt; in our tests plain goals did not load it. Invoke it by name (see [Ask for the outcome](#2-ask-for-the-outcome)).
- **One-shot workers.** A worker gets one contract and returns one result. There is no multi-turn conversation with a worker, and writes never run in parallel.
- **Worker CLIs change.** Adapters are verified against specific CLI versions. A different version prints a `VERSION WARNING`, and its results may be misclassified until the adapter is re-checked.
- **Concurrency.** Up to five independent read tasks can run at once by default (`max_concurrent`). The skill hands independent reads to parallel helpers by default, because main's own tokens are a cost; `crew plan check` warns when independent steps all stay on main. Start parallel runs with the main CLI's own background mode, or with `crew run --detach` and then `crew wait` when it has none. A write task always runs alone. Reservations take an OS file lock on `.agent-runs/locks/reserve.lock`, which is released if the holder dies; do not run an older `crew` version on the same project at the same time.
- **Shell commands, builds, and tests.** The workflow assigns these to the main agent. Codex uses its filesystem sandbox and a worker instruction to use file tools. Shell restrictions depend on the CLI and environment. [Worker adapter restrictions](skill/cli-crew/references/adapters.md#known-behaviour)
- **Boundary checks.** `crew` reports detectable changes inside the project. Writes outside the project escape this check.
  - agy write tasks use per-session settings that block writes outside the project and changes to the existing files and folders beside the write paths. agy can still create new files elsewhere in the project, such as its root or inside a write folder, and the Git boundary check skips ignored files except those with secret-like names.
  - In testing Cursor's edit tool rejected an edit outside the project (shell commands that a user or project `cli.json` allows are not covered by that), and its file-permission rules did not stop edits to other project files in testing (and its sandbox is unavailable on Windows), so out-of-scope Cursor edits are only reported after the run.
- **Web access.** Workers may search and read the public web, but their instructions forbid sending project content, secrets or personal data. `crew` does not block the network. In read-mode tests (2026-11-26) only Codex opened pages; Claude Code and Antigravity workers could search but not fetch pages, and Cursor was not tested.
- **Data leaves your machine.** Workers use their own provider accounts, so delegated content goes to OpenAI, Anthropic, Google, GitHub Copilot, or Cursor (and the model provider it routes to). If project instructions mention sensitive data, `crew run` requires explicit approval. If they restrict external agents, the main agent asks before delegating.
- **Cost approval.** High reasoning effort, or models matching an entry you list in `~/.crew/config.toml` (case-insensitive prefix, so `claude-opus-5-5` also covers `claude-opus-5-5-high`), require approval before launch. While that list is set, a run whose model cannot be resolved (for example the default model of Claude Code or agy, or Copilot or Cursor Auto) also needs approval; name a model in the contract to avoid that.
- **No automatic rollback.** `crew` reports violations but does not revert changes.

The full rules are in the [verification and approval protocol](skill/cli-crew/references/protocol.md).

<a name="how-cli-crew-differs-from-other-orchestrators"></a>

<details>
<summary><b>How cli-crew differs from other orchestrators</b></summary>
<br>

Built-in subagents and native swarms (such as Claude Code subagents or Antigravity `/swarm`) and autonomy-first orchestrators (such as [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)) optimize for **speed and throughput**. cli-crew is a **cross-model audit and handoff harness** that optimizes for **control, independent verification, and verifiable records**:

| | Native subagents / swarms | Autonomy-first orchestrators (e.g. oh-my-claudecode) | cli-crew |
| --- | --- | --- | --- |
| Primary goal | Fast parallel exploration and edits inside one CLI | Run teams of agents until tests/build pass | Cross-provider audit, bounded delegation, and multi-CLI handoffs |
| Providers & models | Same CLI / provider ecosystem | Claude Code driving external CLIs | Claude Code, Codex, or Antigravity as main or worker, Cursor CLI as worker, plus GitHub Copilot CLI for small edits |
| Worker permissions | Shares session tools or isolated workspace branches | Headless workers can run with auto-approve flags | Restricted launch modes and contract-scoped edits. Shell restrictions vary by adapter. |
| Edit & test loop | Workers can edit files and run tests directly | Automated verify/fix loops until tests, build, and lint pass | Write tasks run one at a time. The main agent runs tests and builds. |
| Communication | Interactive multi-turn or shared message board | Automated multi-stage loop | One-shot contract execution (`codex exec`, `claude -p`, `agy --print`, `copilot -p`) |
| Audit & boundaries | Session transcript only | Shared filesystem (listed as a known limitation in their SECURITY.md) | Per-task `write_paths`, before/after file snapshots, `## REVIEW` verdicts, and recorded acceptance reasons under `.agent-runs/` |

**When to use what:**
- **Routine coding and implementation speed:** use the main agent alone or its built-in subagents. Serial writes, contracts, and independent verification add time and token cost for small tasks a main agent can finish on its own.
- **Cross-provider review and defect detection:** this is what cli-crew is built for. A worker from a different provider checks deliverables against explicit criteria (`## REVIEW`) without trusting the author's claims. The aim is to catch blind spots that single-model self-review misses; how often it does is not yet measured (see [Evidence so far](#evidence-so-far)).
- **Strict governance and cross-CLI handoffs:** choose cli-crew when you cannot allow `--yolo` / bypass flags, need credential-like environment variables stripped, want detective file-boundary checks, or need to hand off an active plan (`cplan` + `handoffs/`) when switching between Claude Code, Codex, and Antigravity.

The oh-my-claudecode comparison reflects its README and SECURITY.md as read on 2026-11-21.
</details>

## Reference

### Commands

The main agent normally runs these for you. You can also use them directly in PowerShell. Start with `crew --help`.

| Stage | Commands |
| --- | --- |
| Prepare the project | `crew init`, `crew detect` |
| Plan a multi-step goal | `crew plan new`, `crew plan check`, `crew plan show` |
| Choose a worker | `crew routing`, `crew compare` |
| Define the task | `crew contract new`, `crew contract check` |
| Run and monitor | `crew run` (`--detach`), `crew wait`, `crew status`, `crew cancel`, `crew trace view` |
| Verify and decide | `crew result`, `crew check`, `crew accept`, `crew reject` |
| Hand off and clean up | `crew handoff`, `crew clean` |

See the [command reference](crew/README.md#command-reference) for full syntax and options.

<a name="inspecting-from-the-cli"></a>

### Inspecting a run from the CLI

Suppose the main agent ran a review as task `T-01`. From the same project:

```powershell
crew status
crew result T-01
crew check T-01 --recheck
```

| Question | Where to look |
| --- | --- |
| What was the worker asked to do? | `.agent-runs/contracts/T-01.md`: scope, completion criteria, and permitted paths for write tasks. |
| What did it report? | `crew result T-01` shows the saved result. Add `--raw` for the full response. |
| Did it stay in scope? | `crew check T-01 --recheck` recomputes the boundary and subagent checks from saved evidence. |

Example: a worker can report success even when the final file-boundary check fails. `crew` then records `DONE_UNVERIFIED`, and the work cannot be accepted until the main agent records its own verification. The [regression tests](crew/tests/test_crew.py) cover this case. They also cover a read-only worker that modifies a file and a cancellation right after the worker starts.

### Use GitHub Copilot CLI for a small edit

In PowerShell on Windows, set up a dedicated Copilot profile outside the target project. Sign in and disable hooks once for that profile.

```powershell
$env:COPILOT_HOME = Join-Path $env:LOCALAPPDATA 'crew-copilot-profile'
copilot login
copilot config disableAllHooks true
```

From the project directory, create a contract with one existing non-secret file and leave `effort: low`. Replace `src/example.py` with your file.

```powershell
crew contract new T-EDIT --agent copilot --kind implement --mode write --write src/example.py
```

Fill in **Objective**, **Context**, and **Done when** in the generated contract. Then check and run it in the same terminal.

```powershell
crew contract check .agent-runs/contracts/T-EDIT.md
crew run --contract .agent-runs/contracts/T-EDIT.md --with-result
```

Review the diff and run the relevant tests before accepting the edit. [Copilot profile restrictions and file permissions](skill/cli-crew/references/adapters.md#github-copilot-cli-setup)

### Handing off to another CLI

Before ending a session, run this from the project. Replace `codex` and `csv-export` with your agent and task name:

```powershell
crew handoff --agent codex --task csv-export --status "In progress" --lang en
```

This creates a dated Markdown draft under `handoffs/`, or under an existing `handoff/` directory. The draft includes the selected runs and the main agent's recorded verification. Complete the remaining work and next steps, then open the **same working copy** in the next CLI and ask it to read the latest handoff and compare it with the current Git state. Handoff is manual for now. Automatic main-agent switching is planned future work.

### Updating

From your cli-crew clone, run:

```powershell
git pull --ff-only && uv tool install --reinstall ./crew && crew --version
```

- If you use the shared CLI session, keep the extra when reinstalling with `uv tool install --reinstall "./crew[terminal]"`.
- Use `crew --version` to confirm the command runs. For the shared CLI session, also check `crew trace view --help` for `--interactive`. Start a new AI CLI session to load the updated skill.
- An editable development installation reads Python code from the checkout. After pulling, changes to that code are available on the next `crew` invocation. Dependency changes still require an install. See [updating and recovering an editable install](crew/README.md#updating-an-editable-install).

> **Tip:** In File Explorer, open the clone folder (it contains `crew` and `scripts`), type `pwsh` in the address bar, and press Enter to open PowerShell there.

### Uninstalling

From the original clone, unregister the skill first, then remove the command. The package is named `cli-crew`. The executable is named `crew`.

```powershell
pwsh -File scripts/install-skill.ps1 -Uninstall
uv tool uninstall cli-crew
```

To remove the skill from one client only, for example Codex:

```powershell
pwsh -File scripts/install-skill.ps1 -Uninstall -Agents codex
```

The script removes only junctions and entries that point to this clone. Other agy settings and backups are preserved. Your project files (`AGENTS.md`, `.agent-runs/`, handoffs) and the clone itself are left in place. After a full uninstall, `uv tool list` should no longer show `cli-crew`. If `crew` still runs, `Get-Command crew -All` shows which executable PowerShell finds.

## Roadmap

cli-crew is an early release (0.1.1). Windows installation, reinstallation, and removal are tested in disposable home directories. macOS and Linux have not been verified. The next work, in order:

1. **Prove the core claim with real use cases.** Run realistic tasks that a single model gets wrong, with and without a review by a different model, and publish what was caught, what was missed, and the extra cost and time.
2. **A first-run demo.** A sample project and a short walk-through from installation to a first accepted review, so a new user can see the whole loop in a few minutes.
3. **Real-CLI integration tests and wider compatibility.** Repeatable smoke tests against the installed worker CLIs to catch provider updates early, and verification on macOS and Linux.

Later: handoff-based file ownership, switching the main agent, parallel writes in isolated git worktrees, and structured output and cost limits where the CLIs support them.

## Development

### Run tests

The base `crew` installation uses the Python standard library. The test suite uses local fake workers and makes no provider calls.

```powershell
cd crew
py -3 -m unittest discover -s tests
```

GitHub Actions runs the same suite on Windows with Python 3.12 and 3.13 for every push to `main` and every pull request ([workflow](.github/workflows/test.yml)).

### Safely remove local files

From the repository root, preview the move with [`scripts/trash.py`](scripts/trash.py). Review the listed paths and destinations before adding `--yes`.

```powershell
py -3 scripts/trash.py path\to\file
py -3 scripts/trash.py path\to\file --yes
```

On Windows, the script uses the Recycle Bin when it can verify that recycling is available for the item. Otherwise it moves the item to a dated backup folder on the same volume, under `<volume>\cli-crew-trash` by default. If the script refuses any path during the preview checks, it moves nothing. See [the repository's deletion rules](AGENTS.md) for exceptions.

| Document | Contents |
| --- | --- |
| [crew/README.md](crew/README.md) | CLI command reference |
| [skill/cli-crew/SKILL.md](skill/cli-crew/SKILL.md) | Instructions the main agent follows |

This project was built with AI assistance from Claude Code, Codex, and agy. They helped with specification drafting, implementation, cross-review, testing, and documentation.

## License

Released under the [MIT License](LICENSE).

cli-crew is an independent project and is not affiliated with, endorsed by, or sponsored by Anthropic, OpenAI, Google, or GitHub. Claude, Claude Code, Codex, Antigravity, and GitHub Copilot are trademarks of their respective owners and identify the tools cli-crew works with.
