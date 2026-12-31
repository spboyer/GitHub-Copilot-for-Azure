# Waza release dogfood

This directory is the conversion baseline for Waza release dogfooding. Its
upstream source is `microsoft/GitHub-Copilot-for-Azure` commit
`92a006f2adbd0a301ffadf81cf14a1f2722b1492` (v0.43.0 run). Previous baselines:
`b2fc2feb176fd31107d6cb3ee52ab9f0d8c055eb` (v0.42.9 run),
`cdf1a5445b038ae81a1d893aefcbd23418de48f9` (v0.42.8 run),
`d71f7a7c5718183ed5e4d00e54954df45e054258` (v0.42.6 run),
`339d24bc8e4f74dcf101d7b386d57e014a919790` (v0.42.5 run),
`7c548624e5056e42365cd01166d2ab7c010e2f04` (v0.42.4 run),
`82c49035a09f67d61ea3bc3a5f088b13c595a52a` (v0.42.3 run) and
`762baa85eb1cf0e88dca0718ddbb56f39bdc864a` (v0.42.2 run). Future updates should
compare the current source commit with upstream before changing the converted
cases.

## Release and scope

- Release: [Waza v0.43.0](https://github.com/microsoft/waza/releases/tag/v0.43.0)
  (published 2026-12-30). A matching `azd-ext-microsoft-azd-waza_0.43.0`
  release exists; it was not tested.
- Tested asset: `waza-windows-amd64.exe`, asset ID `974781093`, reported version
  `0.43.0`, SHA-256
  `6a98dfc05afd16f4c49e20733004c72773c2c79d1294c3e3ab57b983429b59b0`
  (API asset digest and release sidecar matched).
- Comparison: Waza v0.42.9 (asset ID `908643040`, SHA-256
  `a81c27239c066a21786e50e5920bcd50534e6ddfe81906ca3b7fc1e8c8b81927`), run on
  the same inputs for all six suites concurrently with the v0.43.0 run.
- v0.43.0 changes no eval schema used by these suites. Its user-facing changes
  checked here are the error fault classification and the separated per-trial
  transcripts. See "Release-specific verification (v0.43.0)".

### Upstream changes since the previous baseline

Seven upstream commits landed between `b2fc2feb` and `92a006f2` and were
merged into this branch:

- `harborDependencies` tags on azure-deploy, azure-prepare and azure-validate
  evals, used only by the upstream Harbor export (no Waza equivalent needed).
- Two new azure-advisor-actionability stimuli and a new microsoft-foundry
  brownfield LangGraph E2E stimulus (fixtures, shell tool-call graders). None
  are converted; they're counted in the backlog below.
- Harbor early-terminate hooks, skill script hardening (upgrade_bom, Foundry
  capacity ranking, Azure SQL scripts) and azure-advisor multi-resource
  guidance. None changes a converted stimulus or a converted skill's
  frontmatter.

### Tool parity with upstream built plugins

Upstream Copilot SDK runs load built plugins, including each plugin's MCP
servers (microsoft/GitHub-Copilot-for-Azure#3645). Waza v0.43.0 has no
plugin-directory option, but its `config.mcp_servers` accepts stdio and HTTP
servers, so each suite now declares its plugin's `.mcp.json` servers
explicitly:

| Suite | Plugin | MCP servers mapped |
|---|---|---|
| azure-support-routing | azure-support | `azure` (`@azure/mcp@4.0.0-beta.14`, stdio) |
| cost-routing | azure-cost | `azure-resource-manager-mcp` (HTTP, `CostManagement` toolset) |
| kusto-graph-routing | azure-kusto-graph-skills | `azure` (stdio) |
| local-routing | azure-local-skills | `azure` (stdio) |
| foundry-iq-routing, foundry-iq-routing-backlog | foundry-iq-skills | `azure` (stdio) |
| observability | azure-observability | none declared |

Remaining tool drift:

- `foundry-iq-graph` is blocked: its launcher path uses
  `${CLAUDE_PLUGIN_ROOT}`, which Waza doesn't expand, and Waza has no
  built-plugin directory option to supply it.
- Plugin hooks aren't loaded (no Waza plugin equivalent).
- No tool allowlist is applied (`tools` defaults to `["*"]`), matching the
  plugin `.mcp.json` files. The shared router agent still permits only the
  `skill` tool, so MCP tool calls are denied as tool-policy errors. Runs use an
  isolated home with no Azure sign-in, so MCP servers can't act on Azure
  resources.
- Transcripts show `session.mcp_server_status_changed`, `mcp_servers_loaded`
  and `mcp_server_tools_loaded` events, but Waza strips their payloads, so
  per-server connection status isn't recorded.

## Previous release and scope (v0.42.9 run)

- Release: [Waza v0.42.9](https://github.com/microsoft/waza/releases/tag/v0.42.9)
  (source commit `1240a175e7caeefc20451eef396fbafc8f8172b6`). A matching
  `azd-ext-microsoft-azd-waza_0.42.9` release exists; it was not tested.
- Tested asset: `waza-windows-amd64.exe`, asset ID `908643040`, reported version
  `0.42.9`, SHA-256
  `a81c27239c066a21786e50e5920bcd50534e6ddfe81906ca3b7fc1e8c8b81927`.
  The published `checksums.txt`, the per-asset `.sha256` sidecar and the API
  asset digest matched; the `.source-sha.txt` sidecar names the tag commit.
- Comparison: Waza v0.42.8 (asset ID `901878012`, SHA-256
  `95d374338737f3cf0e196a83ad74347522904d012c4d9ecc41cd0772a725f7f3`,
  checksum matched), run on the same inputs for all six suites in parallel
  with the v0.42.9 run.
- v0.42.9 changes no eval schema used by these suites, so the converted suites
  needed no format changes. Most of its changes are CI, release and planner
  workflow changes. The user-facing fixes checked here are listed under
  "Release-specific verification (v0.42.9)".

### Upstream changes in the v0.42.9 run

Four upstream commits landed between `cdf1a544` and `b2fc2feb` and were merged
into this branch. None changes an upstream eval file or a skill's frontmatter:

- The upstream Copilot SDK eval runner now loads built plugins (with their
  MCP servers) rather than bare skill directories
  (microsoft/GitHub-Copilot-for-Azure#3645). The converted
  suites still load skills through `skill_directories` without plugin MCP
  servers, so this widens the gap between the two runners' tool surfaces.
  There's no released Waza equivalent to map it to.
- Azure MCP allowlists refreshed to `4.0.0-beta.14`, gh-aw workflow lock
  updates and a script that updates Azure plugins in awesome-copilot.

## Previous release and scope (v0.42.8 run)

- Release: [Waza v0.42.8](https://github.com/microsoft/waza/releases/tag/v0.42.8)
  (source commit `99cf71b00a2296a52635ac71668aa9bb5740e9e8`).
- Tested asset: `waza-windows-amd64.exe`, asset ID `901878012`, reported version
  `0.42.8`, SHA-256
  `95d374338737f3cf0e196a83ad74347522904d012c4d9ecc41cd0772a725f7f3`.
  The published `checksums.txt`, the per-asset `.sha256` sidecar and the API
  asset digest matched; the `.source-sha.txt` sidecar names the tag commit.
- Comparison: Waza v0.42.6 (`waza-windows-amd64.exe`, asset ID `898400974`,
  SHA-256 `1bdc0b13c0993c3cb1d955a6316c9e287ba06a4362849d932e98b822885838b5`,
  checksum matched), run on the same inputs for all six suites in parallel
  with the v0.42.8 run.
- v0.42.7 was skipped as a dogfood target because v0.42.8 was already
  published when this run started. v0.42.7 changed only CI and release
  workflows. Its azd extension release failed
  (`fork/exec /usr/bin/gh: argument list too long` from the full CHANGELOG
  release notes), so there is no `azd-ext-microsoft-azd-waza_0.42.7`; this was
  fixed by microsoft/waza#1439 and `azd-ext-microsoft-azd-waza_0.42.8` exists.
- v0.42.8 changes no eval schema used by these suites, so the converted suites
  needed no format changes. The user-facing change exercised here is the new
  `--workspace-root` / `WAZA_WORKSPACE_ROOT` option (microsoft/waza#1278). See
  "Release-specific verification (v0.42.8)" below.

### Upstream changes in the v0.42.8 run

Two upstream commits landed between `d71f7a7c` and `cdf1a544` and were merged
into this branch. Neither changes a converted source eval file or a converted
skill's frontmatter:

- microsoft-foundry LangGraph hosting tracing and dependency guidance
  (reference docs under `foundry-agent/create`).
- CODEOWNERS entries for the Azure App Service skill.

### Upstream changes in the v0.42.6 run

Eleven upstream commits landed between `339d24bc` and `d71f7a7c` and were
merged into this branch. None change a converted source eval file:

- `evals/azure-app-onboard` moved under `evals/azure-skills`; the
  `azure-prepare` routing eval reweighted its graders; a new
  `microsoft-foundry` LangChain hosting eval and fixtures. None are converted.
- microsoft-foundry LangGraph hosting guidance, a new Azure Device Provisioning
  plugin, Azure MCP allowlist and plugin MCP pins moved to
  `@azure/mcp@4.0.0-beta.14`, Cursor telemetry hook fixes, an eval export
  script and dependency bumps. Converted suites load skills through
  `skill_directories` without plugin MCP servers, and no converted skill's
  frontmatter changed.

### Upstream changes in the v0.42.5 run

Four upstream commits landed between `7c548624` and `339d24bc` and were merged
into this branch:

- azure-support skill: new "Step 8 - Close" outcome step and outcome reference
  files. The skill body changed but not its frontmatter description, so
  routing stimuli are unchanged.
- `evals/azure-skills/microsoft-foundry/langchain-hosting.eval.yaml` grader
  relaxation. That suite is not converted.
- azure-storage Rust SDK reference and Cursor telemetry hook edits. None
  affect converted stimuli.

### Upstream changes in the v0.42.4 run

Five upstream commits landed between `82c49035` and `7c548624`:

- `evals/azure-support/azure-support/eval.yaml` dropped the explicit support
  ask ("Help me get Azure support.") from the "Is this Azure's fault" routing
  prompt. Ported to `azure-support-routing/support-azure-fault-02.task.yaml`.
- azure-support ticket naming, README, skill cost-text edits and a CI action
  bump. None affect converted stimuli.

### Converted coverage

Seven directories convert 81 single-prompt, skill-invocation-only cases whose
assertions and execution settings could be mapped directly. Each converted
task identifies its upstream file and stimulus in its description, except the
four observability tasks, which match their upstream stimulus by name.

The v0.43.0 run added `foundry-iq-routing-backlog`: all 48 remaining
foundry-iq routing-only stimuli (the largest routing-only group). Each keeps
its `skill-invocation` grader as `skill_invocation` and maps
`output-not-matches` to a `text` grader with `regex_not_match`. To stay within
the run-time budget the suite runs one trial per task instead of the upstream
five, so a single miss fails a case.

At upstream `92a006f2`, 118 eval files define 1,020 stimuli (three more than
at `cdf1a544`: two azure-advisor-actionability stimuli, one with an
`output-matches` grader, and one microsoft-foundry E2E stimulus with fixtures
and shell tool-call graders). 81 are converted and 939 remain. The table below
is the per-blocker inventory measured at `cdf1a544` (984 unconverted); the
v0.43.0 run converted the 48 foundry-iq routing stimuli from its last row and
added the three new stimuli above, which it didn't classify. Each stimulus is
counted once, under the first blocker that applies, in this order:

| Blocker | Stimuli | Why it was not converted |
|---|---|---|
| Live Azure (`cost: azure`, `e2e-deployment`, `live-diagnostics`, `foundry-e2e`) | 21 | Needs real Azure resources, deployment or sign-in. Dogfood runs don't provision or deploy. |
| Per-stimulus setup commands (`environment.commands`, `agent_environment.commands`) | 72 | Task `inputs.environment` is unsupported in v0.42.8: its values aren't applied. The v0.42.9 release notes list no change here (not re-tested). Hooks are eval-level only (`before_task` runs in the eval file's folder by default), so each command set needs its own eval. It's not yet confirmed that a hook can prepare the task workspace. |
| Multi-turn (`turns` with more than one prompt) | 76 | Can map to `inputs.follow_up_prompts`. Not converted yet. |
| Fixture files (`environment.files`) | 47 | Can map to `inputs.files` or a `context.fixture`. Not converted yet. |
| Graders other than skill-invocation, output-not-matches and completed | 467 | Uses tool-calls (249), prompt/LLM judge (183), output-matches (174), shell-command-invoked (36), output-contains (27), file-exists (11), file-matches (10) or diff-empty (5). Needs a grader-by-grader semantic mapping. |
| Single-prompt routing only | 301 | Could be converted directly. Skipped to stay within the run-time budget. |

Measured run time: the 33 converted cases took 2,115 s on v0.42.8. At that
rate, the 301 routing-only stimuli alone would take about 5.4 hours per Waza
version. That's well past the roughly 90-minute dogfood bound.

Unconverted stimuli by upstream area:

| Area | Total | Converted | Live Azure | Setup cmds | Multi-turn | Fixtures | Graders | Routing (budget) |
|---|---|---|---|---|---|---|---|---|
| aks-skills | 66 | 0 | 0 | 0 | 2 | 0 | 41 | 23 |
| azure-advisor | 92 | 0 | 0 | 1 | 3 | 0 | 84 | 4 |
| azure-cost | 69 | 2 | 0 | 0 | 0 | 0 | 28 | 39 |
| azure-device-provisioning | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 5 |
| azure-kusto-graph-skills | 15 | 3 | 0 | 0 | 0 | 0 | 0 | 12 |
| azure-local-skills | 18 | 5 | 0 | 0 | 0 | 0 | 2 | 11 |
| azure-observability | 4 | 4 | 0 | 0 | 0 | 0 | 0 | 0 |
| azure-skills (28 skills) | 678 | 0 | 21 | 71 | 71 | 47 | 309 | 159 |
| azure-support | 6 | 3 | 0 | 0 | 0 | 0 | 3 | 0 |
| foundry-iq-skills | 64 | 16 | 0 | 0 | 0 | 0 | 0 | 48 |

The largest unconverted azure-skills groups are microsoft-foundry (135, mostly
graders), azure-ai (82), azure-diagnostics (62), azure-prepare (62),
azure-appservice-deploy (49) and azure-deploy (40, mostly live Azure and setup
commands). Earlier runs estimated the gap at "~930" without a per-stimulus
inventory. Use this table instead.

Upstream `max_turns` and `earlyTerminate` settings have no equivalent in the
Waza v0.42.5 eval schema and are unmapped.

## Execution

Pinned Waza version: **v0.43.0** (`waza-windows-amd64.exe`, asset ID
`974781093`, SHA-256
`6a98dfc05afd16f4c49e20733004c72773c2c79d1294c3e3ab57b983429b59b0`). This
branch has no Waza workflow, action or installer, so this is the only pin.
Download that asset from the
[v0.43.0 release](https://github.com/microsoft/waza/releases/tag/v0.43.0),
verify its SHA-256 against the release's `checksums.txt`, and confirm that
`waza --version` reports `0.43.0`. Don't use a global install, the latest
installer or a source build. A later dogfood run updates this pin on its own
branch.

Use the exact verified release binary and an isolated, run-owned home,
configuration, temporary directory, and output directory. From the repository
root, preflight a suite with:

```powershell
$waza = 'C:\path\to\waza-v0.43.0\waza-windows-amd64.exe'
$expected = '6a98dfc05afd16f4c49e20733004c72773c2c79d1294c3e3ab57b983429b59b0'
if ((Get-FileHash $waza -Algorithm SHA256).Hash.ToLower() -ne $expected) { throw 'Waza binary is not the pinned v0.43.0 asset' }
& $waza --no-telemetry --no-update-check preflight 'dogfood\waza\observability\eval.yaml'
```

Run a suite with:

```powershell
& $waza --no-telemetry --no-update-check run 'dogfood\waza\observability\eval.yaml' --no-cache -o results.json --reporter junit:results.junit.xml --transcript-dir transcripts
```

Isolate the actor from the operator's personal configuration. Before running,
point `USERPROFILE`, `HOME`, `APPDATA`, `LOCALAPPDATA`, `XDG_CONFIG_HOME`,
`COPILOT_HOME`, `TEMP`, and `TMP` at fresh run-owned directories and supply an
existing token through `COPILOT_GITHUB_TOKEN` (never print it). Without this,
personal and plugin skills from the default home appear in the actor's
available skills and are invoked even though `skill_directories` is explicit,
which inflates duration and tool-policy error trials (see below).

Even with an isolated home, actors in the v0.43.0 and v0.42.9 runs invoked
skills that aren't in the suite's `skill_directories` (for example
`azure-diagnostics`, `azure-quotas`, `azure-kusto` and `budget-health`),
and the `skill` tool reported them as loaded. A one-task A/B run showed the same
with and without `mcp_servers`, so the MCP mapping doesn't cause it. Their source
isn't identified: they're not in the isolated home or the bundled Copilot SDK
cache, and Waza strips `session.skills_loaded` payloads from transcripts.
The `skill_invocation` graders score these calls correctly (`allow_extra`).

The shared `observability/dogfood-router.agent.md` permits only the `skill`
tool. When the model calls another tool (for example `view`), Waza records the
trial as `error` with a tool-policy violation. This restriction prevents
comparison with the upstream runner's unrestricted tool policy and is not a
general-purpose execution sandbox.

## Observed results (Waza v0.43.0, 2026-12-30)

Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home per suite,
whole-suite runs with the plugin `mcp_servers` mapping above. v0.43.0 and
v0.42.9 each ran their six suites sequentially, the two versions ran
concurrently on the same inputs, and the backlog suite ran alongside them on
v0.43.0 only, so durations include shared host load. A case passes only if all
of its trials pass. Duration is Waza's reported suite duration. USD cost was
not reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 206.4 | 529,809 / 7,561 | 15 | 76.26 |
| cost-routing | 0/2 | 1/6 (0) | 0.56 | 87.3 | 294,571 / 5,675 | 6 | 30.03 |
| kusto-graph-routing | 2/3 | 14/15 (1) | 0.98 | 277.3 | 450,042 / 8,011 | 15 | 65.54 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 465.4 | 1,640,288 / 24,626 | 15 | 140.07 |
| observability | 4/4 | 4/4 (0) | 1.00 | 33.6 | 111,030 / 2,238 | 4 | 18.18 |
| foundry-iq-routing | 16/16 | 80/80 (0) | 1.00 | 1,768.8 | 5,202,561 / 103,965 | 80 | 603.33 |
| **Total** | **28/33** | **121/135 (1)** | n/a | **2,838.8** | **8,228,301 / 152,076** | **135** | **933.41** |
| foundry-iq-routing-backlog (new, 1 trial) | 37/48 | 37/48 (1) | 0.86 | 1,517.8 | 4,561,785 / 84,235 | 48 | 492.03 |

### Comparison with Waza v0.42.9 (same inputs, same session, isolated home)

| Converted suite | Cases | Trials (errors) | Score | Duration (s) | Input / output tokens | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 221.1 | 560,705 / 8,087 | 15 | 77.85 |
| cost-routing | 1/2 | 3/6 (0) | 0.63 | 101.0 | 340,543 / 7,009 | 6 | 33.23 |
| kusto-graph-routing | 2/3 | 12/15 (2) | 0.93 | 292.2 | 460,387 / 9,314 | 15 | 67.02 |
| local-routing | 3/5 | 11/15 (1) | 0.89 | 447.0 | 1,206,078 / 24,447 | 15 | 128.67 |
| observability | 4/4 | 4/4 (0) | 1.00 | 35.4 | 111,083 / 2,528 | 4 | 18.49 |
| foundry-iq-routing | 16/16 | 80/80 (0) | 1.00 | 1,832.6 | 5,118,413 / 108,115 | 80 | 616.44 |
| **Total** | **28/33** | **120/135 (3)** | n/a | **2,929.3** | **7,797,209 / 159,500** | **135** | **941.70** |

Premium requests are identical (135). On v0.43.0 total duration is 3.1% lower,
AI credits 0.9% lower, input tokens 5.5% higher (mostly local-routing, 1.64M vs
1.21M) and output tokens 4.7% lower. That's within the run-to-run variance seen
in earlier runs. No Waza performance regression was observed.

`waza gate --on-task-regression warn` (v0.43.0 against v0.42.9) passed five
suites and failed cost-routing (50% to 0% case pass rate):
cost-cost-estimation-14 went from p/p/p to f/p/f, a `cost-governance` routing
miss. An earlier pass of the same inputs in this session, interrupted before
its results were kept, had v0.43.0 at 4/6 trials and v0.42.9 at 3/6 for this
suite, so this is model routing variance. support-azure-fault-02,
cost-cost-governance-15 and local-azure-local-multi-rack-08 fail every trial
on both versions, as in earlier runs. Every failing trial on both versions is
a skill-routing miss and every error trial a router tool-policy denial.

The backlog suite's 11 failing cases are 10 `foundry-iq` routing misses
(entity-graph-build 01/02, entity-graph-provision-01, graph-guide-01,
grounding-build-02, grounding-provision-03, ontology-consume-03, search
02/03/08) and one tool-policy error (grounding-build-03, `view` and `bash`
denied). Every `regex_not_match` grader passed.

### Release-specific verification (v0.43.0)

- Per-trial transcripts (microsoft/waza#1553): with five trials, each
  `--transcript-dir` file holds a `trials` array with each trial's own status,
  transcript, validations, output and session. v0.42.9 still writes the mixed
  per-task file.
- Fault classification (#1632): a verdict exit 1 (failed graders) prints no
  fault line. A missing eval spec prints
  `waza: setup problem (run_spec_not_found), not a waza bug.` and exits 2;
  `WAZA_ERROR_FORMAT=json` prints the same as one JSON object with
  `fault: user`. A run whose only errors are tool-policy denials exits 2 and
  prints `setup problem (run_tool_policy_denied)`.
- In that tool-policy case, v0.43.0's final summary line repeats the denial
  text. `results.json` stores it once, and v0.42.9 prints it once:

  ```text
  Negative: generic security query without IRQL (run 3): tool policy violation: 1 tool call(s) denied by .agent.md `tools:` policy: tool policy violation: 1 tool call(s) denied by .agent.md `tools:` policy
  ```

  The tagged source's `BenchmarkError.Error()` appends the classified cause,
  which has the same text as the last detail line. Cosmetic; not filed in this
  run.
- `waza gate` stray positional operands (#1651) now fail as usage errors with
  exit 2 (v0.42.9: exit 3). Unknown flags exit 2 on both versions, although
  `waza gate --help` lists exit 3 for bad flags.

## Previous results (Waza v0.42.9, 2026-12-19)

Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home per suite,
whole-suite runs. v0.42.9 and v0.42.8 each ran their suites sequentially, and
the two versions ran concurrently on the same inputs, so durations are
comparable but include shared host load. A case passes only if all of its
trials pass. Duration is Waza's reported suite duration. USD cost was not
reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 130.5 | 549,194 / 8,053 | 15 | 76.35 |
| cost-routing | 0/2 | 2/6 (0) | 0.58 | 102.6 | 343,870 / 7,017 | 6 | 33.93 |
| kusto-graph-routing | 2/3 | 12/15 (1) | 0.92 | 130.1 | 528,356 / 8,621 | 15 | 71.15 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 284.8 | 924,935 / 20,511 | 15 | 105.88 |
| observability | 4/4 | 4/4 (0) | 1.00 | 34.3 | 110,854 / 2,231 | 4 | 18.16 |
| foundry-iq-routing | 15/16 | 79/80 (0) | 0.99 | 1,244.9 | 6,465,365 / 95,890 | 80 | 660.37 |
| **Total** | **27/33** | **119/135 (1)** | n/a | **1,927.2** | **8,922,574 / 142,323** | **135** | **965.84** |

### Comparison with Waza v0.42.8 (same inputs, same session, isolated home)

| Converted suite | Cases | Trials (errors) | Score | Duration (s) | Input / output tokens | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 132.8 | 581,511 / 8,331 | 15 | 79.70 |
| cost-routing | 1/2 | 4/6 (1) | 0.64 | 106.1 | 319,965 / 7,342 | 6 | 31.39 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 137.8 | 413,219 / 9,021 | 15 | 64.80 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 314.3 | 916,174 / 23,304 | 15 | 105.69 |
| observability | 4/4 | 4/4 (0) | 1.00 | 36.0 | 110,877 / 2,439 | 4 | 18.86 |
| foundry-iq-routing | 14/16 | 77/80 (2) | 0.99 | 1,223.4 | 5,003,174 / 93,366 | 80 | 597.33 |
| **Total** | **28/33** | **122/135 (3)** | n/a | **1,950.4** | **7,344,920 / 143,803** | **135** | **897.77** |

Premium requests are identical (135). Total duration is 1.2% lower on
v0.42.9, and AI credits are 7.6% higher, driven by input tokens (+21.5%),
mostly in foundry-iq-routing (6.5M vs 5.0M). The same suite on the same
version has ranged from 3.9M to 6.6M input tokens across earlier runs, so this
is within observed model variance. Output tokens are flat (-1.0%).

`waza gate --on-task-regression warn` (v0.42.9 against v0.42.8) passed four
suites and flagged two, each caused by one or two trials:

- cost-cost-estimation-14 (trials f/p/p): one routing miss (`cost-governance`
  not invoked). v0.42.4 had the same single miss in this case.
- kusto-azure-kusto-irql-05 (trials p/p/f/e/f): two trials invoked the
  forbidden `azure-kusto-irql` skill, and one trial called
  `azure-resource-lookup` directly as a tool and was denied by the router
  agent's `tools: [skill]` policy. v0.42.5 had a single miss in this case.

In the other direction, foundry-iq-routing went from 14/16 to 15/16 cases with
no error trials (v0.42.8 had two tool-policy errors in
foundry-topic-graph-build-04 and a miss in foundry-search-12; v0.42.9 missed
one foundry-search-10 trial). support-azure-fault-02,
cost-cost-governance-15 and local-azure-local-multi-rack-08 fail every trial
on both versions. Every failing trial on both versions was a skill-routing
miss and every error trial a tool-policy denial, which isn't a Waza fault. No
Waza correctness or performance regression was observed.

### Release-specific verification (v0.42.9 run)

- `waza run --help` (microsoft/waza#1492): v0.42.8 printed
  `--snapshot waza replay` because backticks in the usage text were parsed as
  the argument name; v0.42.9 prints `--snapshot string`.
- `waza telemetry status` (microsoft/waza#1483), isolated home: with
  `DO_NOT_TRACK=1` set, v0.42.8 listed both "WAZA_TELEMETRY_OPTOUT requests
  opt-out" and the hosting-tool reason, although `WAZA_TELEMETRY_OPTOUT` wasn't
  set; v0.42.9 lists only the hosting-tool reason. With `--no-telemetry`,
  v0.42.8 also listed the unset `WAZA_TELEMETRY_OPTOUT`; v0.42.9 lists only
  `--no-telemetry`.
- Cached outcome in run progress (microsoft/waza#1484) wasn't exercised. With
  `--cache`, both versions print "Scenario caching disabled because external
  workflow dependencies are not fully fingerprinted; each task executes again."
  for the observability suite and rerun every task.
- Container usage metrics after a runner timeout (microsoft/waza#1490) weren't
  exercised: these suites don't use a container runner.

### Known issue found in the v0.42.9 run

With more than one trial per task, the `--transcript-dir` file for a task
concatenates every trial's events but keeps only the last trial's
`validations`, `final_output` and `session`, the last non-empty `error_msg`,
and the aggregate `status`. For kusto-azure-kusto-irql-05 the file showed
`status: error` with trial 4's tool-policy error message next to trial 5's
passing tool-constraint result. This also happens on v0.42.8, so it isn't a
regression. Use per-trial `runs` in `results.json` when triaging. Filed as
microsoft/waza#1553.

## Previous results (Waza v0.42.8, 2026-12-18)

Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home per suite,
whole-suite runs. v0.42.8 and v0.42.6 each ran their suites sequentially, and
the two versions ran concurrently on the same inputs, so durations are
comparable but include shared host load. A case passes only if all of its
trials pass. Duration is Waza's reported suite duration. USD cost was not
reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 11/15 (0) | 0.90 | 136.8 | 707,155 / 8,356 | 15 | 87.79 |
| cost-routing | 1/2 | 3/6 (0) | 0.62 | 123.9 | 409,110 / 8,600 | 6 | 36.57 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 122.0 | 413,344 / 7,385 | 15 | 63.16 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 307.0 | 1,024,924 / 20,547 | 15 | 114.96 |
| observability | 4/4 | 4/4 (0) | 1.00 | 41.7 | 110,832 / 2,773 | 4 | 19.19 |
| foundry-iq-routing | 13/16 | 77/80 (2) | 0.99 | 1,383.9 | 6,377,812 / 103,371 | 80 | 645.71 |
| **Total** | **27/33** | **122/135 (2)** | n/a | **2,115.3** | **9,043,177 / 151,032** | **135** | **967.38** |

### Comparison with Waza v0.42.6 (same inputs, same session, isolated home)

| Converted suite | Cases | Trials (errors) | Score | Duration (s) | Input / output tokens | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 143.5 | 696,767 / 9,093 | 15 | 87.07 |
| cost-routing | 1/2 | 3/6 (0) | 0.61 | 116.0 | 357,862 / 7,900 | 6 | 34.87 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 131.0 | 503,848 / 7,737 | 15 | 68.47 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 289.9 | 1,394,525 / 19,753 | 15 | 126.69 |
| observability | 4/4 | 4/4 (0) | 1.00 | 37.4 | 110,740 / 2,597 | 4 | 18.50 |
| foundry-iq-routing | 14/16 | 78/80 (2) | 1.00 | 1,385.0 | 5,601,032 / 102,913 | 80 | 628.27 |
| **Total** | **28/33** | **122/135 (2)** | n/a | **2,102.8** | **8,664,774 / 149,993** | **135** | **963.87** |

Trial totals, error counts and premium requests are identical (122/135, 2
errors, 135). Duration differs by +0.6% and AI credits by +0.4%. `waza gate`
(v0.42.8 against v0.42.6) passed five suites and flagged foundry-iq-routing
for two single-trial flips: foundry-search-10 (one routing miss in five
trials) and foundry-topic-graph-build-04 (one tool-policy error). The
v0.42.6 run had equivalent single-trial errors in foundry-graph-guide-04 and
foundry-grounding-provision-04, and foundry-search-10 flipped on earlier
versions too. Every failing trial was a skill-routing miss and every error
trial a tool-policy denial, so neither is a Waza fault.
support-azure-fault-02 passed 1/5 on v0.42.8 and 0/5 on v0.42.6;
cost-cost-governance-15 and local-azure-local-multi-rack-08 fail every trial
on both. No Waza correctness or performance regression was observed.

### Release-specific verification (v0.42.8)

All checks used the observability suite with an isolated home.

- `--workspace-root` pointing at a missing directory: the run passed 4/4,
  the directory was created lazily, and no per-task workspace remained after
  the run (Waza-owned cleanup).
- `WAZA_WORKSPACE_ROOT` set instead of the flag: same result (4/4, root
  created, empty afterwards).
- A root inside the repository was rejected before execution (exit 2,
  `workspace root overlaps skill discovery working directory`), and no
  directory was created.
- A root that is a regular file was rejected before execution (exit 2,
  `invalid workspace root: ... is not a directory`).
- On Windows PowerShell 5.1, Waza writes its `level=INFO msg="using Copilot
  CLI"` line to stderr. A wrapper script that sets
  `$ErrorActionPreference = 'Stop'` and redirects with `*>` aborts on that
  line before any task runs. Relax the preference around the native call (as
  the run scripts now do) or use PowerShell 7.

## Previous results (Waza v0.42.6, 2026-12-17)

Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home per suite,
whole-suite runs. Each version ran its suites sequentially; the v0.42.6
observability through local-routing runs overlapped the v0.42.5 foundry-iq
run, so treat small duration differences as noise. A case passes only if all
of its trials pass. Duration is Waza's reported suite duration. USD cost was
not reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 11/15 (0) | 0.90 | 129.4 | 643,591 / 8,348 | 15 | 83.02 |
| cost-routing | 0/2 | 3/6 (0) | 0.62 | 114.8 | 361,177 / 8,270 | 6 | 35.39 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 118.7 | 465,843 / 7,556 | 15 | 66.70 |
| local-routing | 3/5 | 11/15 (1) | 0.88 | 308.1 | 1,113,855 / 23,082 | 15 | 119.53 |
| observability | 4/4 | 4/4 (0) | 1.00 | 37.3 | 110,796 / 2,585 | 4 | 18.50 |
| foundry-iq-routing | 13/16 | 77/80 (2) | 0.99 | 1,136.4 | 3,939,413 / 90,111 | 80 | 511.08 |
| **Total** | **25/33** | **121/135 (3)** | n/a | **1,844.7** | **6,634,675 / 139,952** | **135** | **834.22** |

### Comparison with Waza v0.42.5 (same inputs, same session, isolated home)

| Converted suite | Cases | Trials (errors) | Score | Duration (s) | Input / output tokens | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 151.6 | 648,399 / 9,427 | 15 | 84.88 |
| cost-routing | 1/2 | 4/6 (0) | 0.69 | 98.7 | 290,057 / 7,200 | 6 | 30.70 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 165.9 | 466,131 / 8,272 | 15 | 67.46 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 391.6 | 1,440,327 / 24,494 | 15 | 141.63 |
| observability | 4/4 | 4/4 (0) | 1.00 | 32.6 | 110,806 / 2,163 | 4 | 18.57 |
| foundry-iq-routing | 14/16 | 77/80 (1) | 0.99 | 1,268.1 | 6,570,865 / 101,729 | 80 | 637.94 |
| **Total** | **27/33** | **122/135 (1)** | n/a | **2,108.6** | **9,526,585 / 153,285** | **135** | **981.17** |

Trial totals are within one trial (121 vs 122), and premium-request counts
match in every suite. `waza gate --on-task-regression warn` (v0.42.6 against
v0.42.5) reported every pair comparable and flagged four case-level flips,
each caused by one trial: cost-cost-estimation-14 (one routing miss),
local-azure-local-08, foundry-entity-graph-provision-04 and
foundry-grounding-provision-04 (one tool-policy error each). The same cases
pass in other trials, and v0.42.5 shows the same patterns in other cases
(foundry-search-10 and foundry-search-12 flipped the other way). Every failing
trial on both versions was a skill-routing miss and every error trial was a
tool-policy denial (the model called a non-`skill` tool), so neither is a Waza
fault. support-azure-fault-02 passed 1/5 on v0.42.6 and 0/5 on v0.42.5, and
local-azure-local-multi-rack-08 still fails 0/3 on both.

Total duration was 12.5% lower and AI credits 15.0% lower on v0.42.6, mostly
from foundry-iq-routing input tokens (3.9M vs 6.6M). The v0.42.5 foundry-iq
input tokens were also 6.6M here but 4.9M on 2026-12-10, so this is
run-to-run model variance rather than a Waza change. No Waza correctness or
performance regression was observed.

### Release-specific verification (v0.42.6 run)

- JUnit: testcase names are now stable identities, for example
  `eval=azure-observability-routing;skill=dogfood-router;task=assess-observability-health`
  (v0.42.5 used the task display name, `Invoke assess-observability-health`).
  These evals declare a `skill`, so `classname` stays `dogfood-router`.
- `waza gate`: human, JSON and exit-code output list per-task regressions; the
  JSON `comparability` block reported `eval_name`, `skill`, `model_id` and
  `runs_per_test` as matches for every pair. Gating observability against
  cost-routing reported `eval_name` and `runs_per_test` mismatches as
  warnings, as documented.
- `waza run --format bogus` fails before any task runs with
  `unknown output format: bogus (supported: default, github-comment)`.
- Transcripts from both versions contain `session.start`, so the v0.42.6
  transcript-subscription fix is not distinguishable in these single-session
  runs.

## Previous results (Waza v0.42.5, 2026-12-10)
Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home per suite,
whole-suite runs, executed sequentially and interleaved per suite with the
v0.42.4 comparison run (v0.42.5 first). A case passes only if all of its
trials pass. Duration is Waza's reported suite duration. USD cost was not
reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 142.1 | 605,330 / 8,882 | 15 | 82.55 |
| cost-routing | 1/2 | 4/6 (0) | 0.69 | 105.0 | 306,780 / 7,301 | 6 | 31.91 |
| kusto-graph-routing | 2/3 | 14/15 (0) | 0.97 | 125.0 | 452,866 / 7,849 | 15 | 66.21 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 322.3 | 1,043,961 / 23,492 | 15 | 114.52 |
| observability | 4/4 | 4/4 (0) | 1.00 | 35.0 | 111,510 / 2,342 | 4 | 18.35 |
| foundry-iq-routing | 14/16 | 78/80 (1) | 0.99 | 1,356.7 | 4,886,353 / 109,173 | 80 | 570.88 |
| **Total** | **27/33** | **122/135 (1)** | n/a | **2,086.1** | **7,406,800 / 159,039** | **135** | **884.42** |

### Comparison with Waza v0.42.4 (same inputs, same session, isolated home)

| Converted suite | Cases | Trials (errors) | Score | Duration (s) | Input / output tokens | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 142.6 | 627,499 / 8,975 | 15 | 82.76 |
| cost-routing | 1/2 | 4/6 (0) | 0.67 | 86.9 | 341,373 / 5,631 | 6 | 31.79 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 137.9 | 468,224 / 8,743 | 15 | 67.54 |
| local-routing | 3/5 | 10/15 (2) | 0.88 | 305.6 | 1,124,562 / 22,055 | 15 | 116.73 |
| observability | 4/4 | 4/4 (0) | 1.00 | 34.8 | 111,429 / 2,328 | 4 | 18.31 |
| foundry-iq-routing | 13/16 | 77/80 (2) | 0.99 | 1,206.4 | 6,118,313 / 92,777 | 80 | 622.38 |
| **Total** | **26/33** | **120/135 (4)** | n/a | **1,914.2** | **8,791,400 / 140,509** | **135** | **939.51** |

All six suites were rerun on v0.42.4 with the same inputs. Per suite (v0.42.5
vs v0.42.4):

- azure-support-routing: same cases and trials; duration and credits flat;
  input tokens -3.5%, output tokens -1.0%.
- cost-routing: same cases and trials; duration +21%, credits flat; input
  tokens -10.1%, output tokens +29.7%.
- kusto-graph-routing: one fewer passing trial (a single miss in
  kusto-azure-kusto-irql-05); duration -9%, credits -2%; input tokens -3.3%,
  output tokens -10.2%.
- local-routing: two more passing trials (v0.42.4 had two tool-policy errors
  in local-azure-local-08); duration +5%, credits -2%; input tokens -7.2%,
  output tokens +6.5%.
- observability: same cases and trials; duration +1%, credits flat; input
  tokens +0.1%, output tokens +0.6%.
- foundry-iq-routing: one more passing trial; duration +12%, credits -8%;
  input tokens -20.1%, output tokens +17.7%.

Totals: input tokens -15.7% (7,406,800 vs 8,791,400), output tokens +13.2%
(159,039 vs 140,509). Waza reports token, premium-request and AI-credit usage
but not USD cost, so USD cost is unavailable for both versions.

Premium-request counts matched in every suite. Every failing trial on both
versions was a skill-routing miss (expected skill not invoked) and every error
trial was a tool-policy denial (the model called `bash` or `view`, which the
restricted runner does not allow); neither is a Waza fault. The foundry-iq and
cost-routing duration increases occur alongside equal or lower credits and
lower input tokens, but higher model output tokens (+17.7% and +29.7%), and
the v0.42.4 foundry-iq duration itself varied from 1,108.3 s (2026-12-08) to
1,206.4 s here. They are attributed to model response-length and latency
variance rather than the Waza version, which changed only `waza check`
compatibility validation. No Waza correctness or performance regression was
observed.

The "Is this Azure's fault" case (support-azure-fault-02) still routes to
`azure-support` in 0/5 trials on both versions after the upstream skill
change.

### Release-specific verification (v0.42.5)

Three repository skills declare `compatibility` as a string
(`azure-observability/assess-observability-health`,
`azure-skills/azure-aigateway`, `azure-skills/azure-upgrade`). With
`waza check <skill-dir>`, v0.42.4 reports `[spec-compatibility] Compatibility
field must be a map` and 8/9 spec checks for each; v0.42.5 reports 9/9 and
"Meets agentskills.io specification." Other advisory output was unchanged.
This matches the release notes for microsoft/waza#1265.

## Previous results (Waza v0.42.4, 2026-12-08)

- v0.42.4 changes are limited to removing retired model defaults (including
  `waza dev --copilot` now defaulting to `auto`). Every converted suite sets
  `model: claude-sonnet-5` explicitly, so the change does not affect these runs
  and the new defaults were not exercised.
- Tested asset: `waza-windows-amd64.exe`, asset ID `852399138`; comparison
  against Waza v0.42.3 asset ID `847989610`. Both checksums matched.

Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home per suite,
whole-suite runs, executed sequentially. A case passes only if all of its
trials pass. Duration is Waza's reported suite duration. USD cost was not
reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 129.4 | 523,802 / 6,965 | 15 | 74.33 |
| cost-routing | 0/2 | 3/6 (0) | 0.62 | 108.7 | 367,883 / 7,334 | 6 | 34.99 |
| kusto-graph-routing | 2/3 | 14/15 (0) | 0.97 | 118.2 | 472,583 / 6,756 | 15 | 66.79 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 293.7 | 1,002,205 / 18,886 | 15 | 109.99 |
| observability | 4/4 | 4/4 (0) | 1.00 | 38.5 | 111,614 / 2,441 | 4 | 18.46 |
| foundry-iq-routing | 16/16 | 80/80 (0) | 1.00 | 1,108.3 | 4,070,480 / 80,360 | 80 | 516.13 |
| **Total** | **28/33** | **123/135 (0)** | n/a | **1,796.8** | **6,548,567 / 122,742** | **135** | **820.69** |

### Comparison with Waza v0.42.3 (same inputs, same session, isolated home)

| Converted suite | Cases | Trials (errors) | Score | Duration (s) | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 10/15 (0) | 0.89 | 135.3 | 15 | 78.99 |
| cost-routing | 1/2 | 4/6 (0) | 0.69 | 89.5 | 6 | 28.81 |
| kusto-graph-routing | 2/3 | 14/15 (1) | 0.98 | 132.7 | 15 | 64.43 |
| local-routing | 4/5 | 12/15 (0) | 0.90 | 334.6 | 15 | 126.81 |
| observability | 4/4 | 4/4 (0) | 1.00 | 36.0 | 4 | 18.19 |
| foundry-iq-routing | not rerun (earlier v0.42.3 run below: 15/16, 1,539.8 s, 597.44 credits) | | | | | |

Only the five smaller suites were rerun on v0.42.3 with the same inputs; the
parity statement below covers those five suites only. Per suite (v0.42.4 vs
v0.42.3):

- azure-support-routing: same cases and trials; duration -4%, credits -6%.
- cost-routing: one fewer passing trial (3/6 vs 4/6), so 0/2 vs 1/2 cases;
  duration +21%, credits +21%. Six trials is too small to separate this from
  model variance; every failing trial on both versions was a skill-routing miss
  (expected skill not invoked), and the extra v0.42.4 miss was in
  cost-estimation-14.
- kusto-graph-routing: same passing trials (14/15); v0.42.3 had one error,
  v0.42.4 none; duration -11%, credits +4%.
- local-routing: same cases and trials; duration -12%, credits -13%.
- observability: same cases and trials; duration +7%, credits +1%.

Premium-request counts matched in every rerun suite. No Waza correctness or
performance regression was observed in those five suites. The single v0.42.3
kusto error was a tool-policy denial (the model called a tool other than
`skill`), not a Waza fault.

foundry-iq-routing was not rerun on v0.42.3 in this session, so it has no
same-session baseline. Its v0.42.4 result (16/16, 1,108.3 s, 516.13 credits)
can only be compared informally with the earlier v0.42.3 run below (15/16,
1,539.8 s, 597.44 credits), which ran at a different time and is not a
controlled comparison.

The ported "Is this Azure's fault" case now routes to `azure-support` in 0/5
trials on both versions. This
reflects the upstream prompt change and the skill's routing behavior under the
restricted runner, not Waza.

## Previous results (Waza v0.42.3, 2026-12-08)

Windows 11, Copilot SDK executor, `claude-sonnet-5`, isolated home, whole-suite
runs. A case passes only if all of its trials pass. Duration is Waza's
reported suite duration. USD cost was not reported.

| Converted suite | Cases passed | Trials passed (errors) | Score | Duration (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| azure-support-routing (new) | 2/3 | 13/15 (0) | 0.94 | 160.8 | 651,813 / 9,184 | 15 | 83.59 |
| cost-routing | 1/2 | 4/6 (0) | 0.69 | 95.9 | 305,089 / 5,833 | 6 | 30.10 |
| kusto-graph-routing | 3/3 | 15/15 (0) | 1.00 | 154.2 | 509,240 / 7,240 | 15 | 67.99 |
| local-routing | 3/5 | 11/15 (1) | 0.89 | 565.1 | 1,318,253 / 25,894 | 15 | 135.09 |
| observability | 4/4 | 4/4 (0) | 1.00 | 39.2 | 111,653 / 2,060 | 4 | 18.08 |
| foundry-iq-routing | 15/16 | 79/80 (1) | 1.00 | 1,539.8 | 5,425,212 / 87,743 | 80 | 597.44 |
| **Total** | **28/33** | **126/135 (2)** | n/a | **2,555.0** | **8,321,260 / 137,954** | **135** | **932.29** |

### Comparison with Waza v0.42.2 (same inputs, same day, isolated home)

| Converted suite | Cases | Trials | Score | Duration (s) | Premium | AI credits |
|---|---:|---:|---:|---:|---:|---:|
| azure-support-routing | 2/3 | 11/15 | 0.91 | 158.3 | 15 | 75.07 |
| cost-routing | 0/2 | 1/6 | 0.56 | 115.5 | 6 | 34.86 |
| kusto-graph-routing | 3/3 | 15/15 | 1.00 | 167.7 | 15 | 67.96 |
| local-routing | 4/5 | 12/15 | 0.90 | 502.8 | 15 | 122.43 |
| observability | 4/4 | 4/4 | 1.00 | 43.2 | 4 | 18.29 |
| foundry-iq-routing | unavailable (time budget) | | | | | |

Differences between versions are within model variance; no Waza performance
or correctness regression was observed. The foundry-iq credit figure is much
higher than the 2026-12-02 v0.42.2 baseline (219.04 credits, run per case with
the default home). Same-day v0.42.2 small-suite credits match v0.42.3, so the
increase is attributed to the runtime/model environment rather than the Waza
version; a same-day v0.42.2 foundry comparison was not run.

### Default home versus isolated home

Running the same five smaller suites with the operator's default home
(ambient personal and plugin skills present) on v0.42.3 took 1,440 s and
produced 7 error trials; with an isolated home it took 1,015 s with 1 error
trial. v0.42.2 showed the same pattern. This is tracked as a Waza
configuration-isolation gap, not a converted-suite defect.

### Release-specific verification (v0.42.3)
Waza v0.42.3 fixes required-skill discovery in parent directories
(microsoft/waza#1179). With `skill_directories` pointing at a parent `skills`
directory, v0.42.2 preflight fails with "required skills not found" and
v0.42.3 passes; the observability suite then passed 4/4 at runtime. The
v0.42.2 workaround of listing each skill directory is no longer required,
but the converted suites keep explicit directories for compatibility.

Remaining failures are model routing mismatches under the restricted runner
(and tool-policy denials when the model tries `view`), consistent across both
versions; they are not established Waza defects.
