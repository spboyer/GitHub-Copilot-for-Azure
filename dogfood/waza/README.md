# Waza release dogfood

This directory is the conversion baseline for Waza release dogfooding. Its
upstream source is `microsoft/GitHub-Copilot-for-Azure` commit
`762baa85eb1cf0e88dca0718ddbb56f39bdc864a`. Future updates should compare that
commit with upstream before changing the converted cases.

## Release and scope

- Release: [Waza v0.42.2](https://github.com/microsoft/waza/releases/tag/v0.42.2).
- Tested asset: `waza-windows-amd64.exe`, asset ID `819879661`, reported version
  `0.42.2`, SHA-256
  `8ca9c3acd2f4069101ee5d52176172fdb11551735e9b75101953d912d52df6d8`.
  The published checksum matched.
- The matching `azd-ext-microsoft-azd-waza_0.42.2` release was not used.
- This is the first dogfood baseline; no earlier Waza version was compared.

The upstream inventory contained 111 suites and 963 stimuli. The five
directories here convert the 30 single-prompt, skill-invocation-only cases
whose assertions and execution settings could be mapped directly. Each
converted task identifies its upstream file and stimulus in its description.
The other 933 stimuli were not converted or run. They need additional work to
preserve multi-turn behavior, custom execution or grading, fixtures, or other
requirements; Azure resource provisioning and deployment were out of scope.
Individual blockers for every unconverted stimulus were not established.

## Execution

Use the exact verified release binary and an isolated, run-owned home,
configuration, temporary directory, and output directory. The live executor
requires already-available GitHub authentication; do not initiate an
interactive sign-in. From the repository root, preflight a suite with:

```powershell
$waza = 'C:\path\to\waza-windows-amd64.exe'
& $waza --no-telemetry --no-update-check preflight 'dogfood\waza\observability\eval.yaml'
```

Replace the suite path as needed. Run a specific case with:

```powershell
& $waza --no-telemetry --no-update-check run 'dogfood\waza\observability\eval.yaml' --task connect-observability --no-cache
```

The shared `dogfood-router.agent.md` permits only the `skill` tool. All 120
recorded trials reported an `allow_list` policy, and a separate canary did not
perform a requested shell action. This restriction prevents comparison with
the upstream runner's unrestricted tool policy and is not a general-purpose
execution sandbox.

## Observed results

The table aggregates individually executed cases on Windows 11 using the
Copilot SDK executor and `claude-sonnet-5`. Case pass counts use Waza's exit
status: a case fails if any trial fails. Scores are the arithmetic mean of the
individual Waza task scores, not an independently run suite-level score. Time
is the sum of case wall times, excluding setup and separate controls.

| Converted suite | Waza cases passed | Trials passed | Mean task score | Wall time (s) | Input / output tokens | Premium requests | AI credits |
|---|---:|---:|---:|---:|---:|---:|---:|
| observability | 4/4 | 4/4 | 1.0000 | 64.05 | 72,260 / 2,100 | 4 | 12.7996 |
| cost-routing | 2/2 | 6/6 | 0.9167 | 187.09 | 137,924 / 4,838 | 6 | 16.5296 |
| kusto-graph-routing | 2/3 | 10/15 | 0.8333 | 259.41 | 234,313 / 8,356 | 15 | 43.1958 |
| local-routing | 4/5 | 12/15 | 0.9000 | 379.05 | 287,802 / 14,917 | 15 | 43.9020 |
| foundry-iq-routing | 8/16 | 64/80 | 0.9000 | 1,363.73 | 1,213,227 / 69,275 | 80 | 219.0396 |
| **Total** | **20/30** | **96/120** | unavailable | **2,253.33** | **1,945,526 / 99,486** | **120** | **335.4666** |

USD cost was not available. No trial reported an execution error; the nonzero
case exits above reflect failed routing assertions. These observations are
restricted-runner routing mismatches, not established Waza defects.

The source reporting wrapper defaults to a 0.75 trial pass-rate threshold;
using that threshold on these results would classify 24 of 30 cases as passing,
but does not make the restricted runs equivalent to upstream runs. The source
suite's `scoring.threshold` is a separate setting. Waza also includes an
implicit tool-constraint grade, and its `skill_invocation` F1 score can be
below 1 even when `allow_extra: true` and the invocation assertion passes.
Consequently, a passing assertion can have a lower numeric score.

Waza v0.42.2's required-skill validation did not find a skill in a child
directory when its parent was supplied as `skill_directories`; directly
listing each skill directory was the successful workaround used here.
