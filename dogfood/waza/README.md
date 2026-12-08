# Waza release dogfood

This directory is the conversion baseline for Waza release dogfooding. Its
upstream source is `microsoft/GitHub-Copilot-for-Azure` commit
`82c49035a09f67d61ea3bc3a5f088b13c595a52a` (v0.42.3 run). The previous
baseline (v0.42.2 run) was `762baa85eb1cf0e88dca0718ddbb56f39bdc864a`. Future
updates should compare the current source commit with upstream before changing
the converted cases.

## Release and scope

- Release: [Waza v0.42.3](https://github.com/microsoft/waza/releases/tag/v0.42.3).
- Tested asset: `waza-windows-amd64.exe`, asset ID `847989610`, reported version
  `0.42.3`, SHA-256
  `0817e6336e4f3ddad83352ed0965b4aa7ed642f9258d84bb6ad2a4929077d3e9`.
  The published checksum (`checksums.txt`, asset ID `847989210`) matched.
- Comparison: Waza v0.42.2 (`waza-windows-amd64.exe`, asset ID `819879661`,
  SHA-256 `8ca9c3acd2f4069101ee5d52176172fdb11551735e9b75101953d912d52df6d8`,
  checksum matched), run on the same inputs where time allowed.
- The matching `azd-ext-microsoft-azd-waza_0.42.3` release was not used.

### Upstream changes since the previous baseline

Ten upstream commits landed between `762baa85` and `82c49035`:

- New `evals/azure-support/azure-support/eval.yaml` and the
  `plugins/azure-support` skill. Its three single-prompt routing stimuli are
  converted in `azure-support-routing/`. Its three evidence/output stimuli
  (AllocationFailed diagnosis, Storage 403 diagnosis, injected-key handling)
  need output-quality grading and fixtures and were not converted.
- New App Service deployment evals. They require Azure deployment and are out
  of scope.
- A one-line change to the foundry `e2e.eval.yaml`, which is not converted.
- `.mcp.json` version bumps, which do not affect converted cases.

No source stimulus of an already converted case changed.

### Converted coverage

Six directories convert 33 single-prompt, skill-invocation-only cases whose
assertions and execution settings could be mapped directly. Each converted
task identifies its upstream file and stimulus in its description. The
remaining ~930 upstream stimuli were not converted or run. They need
additional work to preserve multi-turn behavior, custom execution or grading,
fixtures, or other requirements; Azure resource provisioning and deployment
were out of scope.

Upstream `max_turns` and `earlyTerminate` settings have no equivalent in the
Waza v0.42.3 eval schema and are unmapped.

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

## Observed results (Waza v0.42.3, 2026-12-08)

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

### Release-specific verification

Waza v0.42.3 fixes required-skill discovery in parent directories
(microsoft/waza#1179). With `skill_directories` pointing at a parent `skills`
directory, v0.42.2 preflight fails with "required skills not found" and
v0.42.3 passes; the observability suite then passed 4/4 at runtime. The
v0.42.2 workaround of listing each skill directory is no longer required,
but the converted suites keep explicit directories for compatibility.

Remaining failures are model routing mismatches under the restricted runner
(and tool-policy denials when the model tries `view`), consistent across both
versions; they are not established Waza defects.
