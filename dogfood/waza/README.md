# Waza release dogfood

This directory is the conversion baseline for Waza release dogfooding. Its
upstream source is `microsoft/GitHub-Copilot-for-Azure` commit
`339d24bc8e4f74dcf101d7b386d57e014a919790` (v0.42.5 run). Previous baselines:
`7c548624e5056e42365cd01166d2ab7c010e2f04` (v0.42.4 run),
`82c49035a09f67d61ea3bc3a5f088b13c595a52a` (v0.42.3 run) and
`762baa85eb1cf0e88dca0718ddbb56f39bdc864a` (v0.42.2 run). Future updates should
compare the current source commit with upstream before changing the converted
cases.

## Release and scope

- Release: [Waza v0.42.5](https://github.com/microsoft/waza/releases/tag/v0.42.5)
  (source commit `c63dc2efcc545063297347a1e1e3052a6f878337`).
- Tested asset: `waza-windows-amd64.exe`, asset ID `862390294`, reported version
  `0.42.5`, SHA-256
  `612c6894cf542447a414fb4585ee6c3565168d6cc96ea077954868ff5f08934a`.
  The published checksum (`checksums.txt`, asset ID `862389384`) and the
  per-asset `.sha256` sidecar matched.
- Comparison: Waza v0.42.4 (`waza-windows-amd64.exe`, asset ID `852399138`,
  SHA-256 `21b78a12358f0a6954d4be41a5f7bba4be99d5a73b2e1a4c4baf4749c5056290`,
  checksum matched), run on the same inputs for all six suites.
- The matching `azd-ext-microsoft-azd-waza_0.42.5` release was not used.
- The only functional v0.42.5 change is `waza check` validation of the Agent
  Skills `compatibility` field as a 1-500 code-point string
  (microsoft/waza#1265). No eval schema, runner or grader code changed, so the
  converted suites needed no format changes. See "Release-specific
  verification" below.

### Upstream changes since the previous baseline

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

Six directories convert 33 single-prompt, skill-invocation-only cases whose
assertions and execution settings could be mapped directly. Each converted
task identifies its upstream file and stimulus in its description. The
remaining ~930 upstream stimuli were not converted or run. They need
additional work to preserve multi-turn behavior, custom execution or grading,
fixtures, or other requirements; Azure resource provisioning and deployment
were out of scope.

Upstream `max_turns` and `earlyTerminate` settings have no equivalent in the
Waza v0.42.5 eval schema and are unmapped.

## Execution

Use the exact verified release binary and an isolated, run-owned home,
configuration, temporary directory, and output directory. From the repository
root, preflight a suite with:

```powershell
$waza = 'C:\path\to\waza-windows-amd64.exe'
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

The shared `observability/dogfood-router.agent.md` permits only the `skill`
tool. When the model calls another tool (for example `view`), Waza records the
trial as `error` with a tool-policy violation. This restriction prevents
comparison with the upstream runner's unrestricted tool policy and is not a
general-purpose execution sandbox.

## Observed results (Waza v0.42.5, 2026-12-10)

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
