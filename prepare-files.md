# Prepare a script without running it

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) · Prerequisite: [Getting started](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/getting-started), with `$repo` and `$python` set

This example replays one maintained PowerShell download case through real handoffs and registered preparation modules. It produces inspectable files. It does not invoke the generated script or perform a download.

## See the installed operations

From the repository root in Windows PowerShell 5.1:

```powershell
& $python -m modules.composition.paths catalog
if ($LASTEXITCODE -ne 0) { throw 'Preparation catalog failed.' }
```

The catalog gives each installed operation's accepted input, produced output and additional parameters. Names alone do not prove compatibility; each consumer checks its own input.

## Prepare the example

```powershell
New-Item -ItemType Directory -Force -Path 'output/wiki' | Out-Null
& $python -m examples.powershell-download.case output/wiki/download-case
if ($LASTEXITCODE -ne 0) { throw 'Download-case preparation failed.' }
```

Expected paths:

```text
PowerShell syntax -> Direct file preparation
PowerShell syntax -> SafeBreach PowerShell download preparation
```

The final output reports that PowerShell 5.1 syntax passed and no download or lab execution occurred. The parser checks syntax without executing the authored code. The case retains its original request and recorded human response; that response belongs to the saved case, not a future invocation.

## Inspect the result

| File under `output/wiki/download-case/` | What to inspect |
| --- | --- |
| `material.json`, `attack-flow.json` | Retained source and source-linked authored behavior |
| `plan.json`, `experiment.json` | The complete selected peer and its declared requirements |
| `authored-implementation.json`, `implementation.json` | Authored source versus the checked source record |
| `selection.json`, `paths.json` | Enabled modules, actual preparation endpoints and gaps |
| `deliverable/Download-File.ps1` | Directly exported source bytes |
| `safebreach/` | Local package files and metadata for the supported wrapper profile |

The direct file and SafeBreach package are sibling consumers of inspected source. They are not an upload, tenant acceptance or a platform run. The optional wrapper has its own narrower requirements; it does not redefine the source behavior.

The current download peer uses process receipts and destination presence/size metadata. Its downloaded-content digest remains `not_provided`; this preparation does not download, reopen, hash or scan downloaded content. Artifact/source integrity checks are a separate concern.

To inspect the exported code as text:

```powershell
Get-Content -LiteralPath 'output/wiki/download-case/deliverable/Download-File.ps1' -TotalCount 35
```

Stop here for this tutorial. [The module example](https://github.com/grumpycoffeecup/purple-team-workflow/blob/49dfead4369753f37a5fe31fa6f75ff793c3213e/examples/powershell-download/README.md) documents separately authorized runtime testing and its required observations. [Composition](https://github.com/grumpycoffeecup/purple-team-workflow/blob/49dfead4369753f37a5fe31fa6f75ff793c3213e/modules/composition/README.md) defines discovery and individual module calls.

[Fresh verification records](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Evidence) · Next: [Plan compatible paths](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/path-planning)
