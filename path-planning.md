# Plan compatible paths

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) · Prerequisite: [Getting started](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/getting-started), with `$repo` set

The planner asks whether declared operations can satisfy a goal given jointly required inputs. It preserves unknown facts and assumptions. It never invokes the modeled scenario, compiler, VM or vendor operation.

## Select the separate planner runtime

Use a Windows AMD64 Python 3.14 environment with the [locked dependencies](https://github.com/grumpycoffeecup/purple-team-workflow/blob/87c3d10ef04ed61cd44f3272641ac1ab1b79d554/modules/path_planning/requirements.lock.txt). If it is not already provisioned, create it separately from the workflow environment:

```powershell
$bootstrapPython = 'C:\path\to\Python314\python.exe'
& $bootstrapPython -m venv output/planner-venv
if ($LASTEXITCODE -ne 0) { throw 'Planner environment creation failed.' }
$plannerPython = Join-Path $repo 'output\planner-venv\Scripts\python.exe'
& $plannerPython -m pip install -r modules/path_planning/requirements.lock.txt
if ($LASTEXITCODE -ne 0) { throw 'Planner dependency installation failed.' }
```

Replace the bootstrap path and use a new environment directory. Installation uses the network; the replay below is local. For an existing compatible environment, set `$plannerPython` directly to its executable. The solver owns a bounded child process for the current call and cleans it up; this is not a recurring worker.

## Generate and check twelve requests

From the repository root in Windows PowerShell 5.1:

```powershell
& $plannerPython examples/path-planning/cases.py output/wiki/planning-inputs
if ($LASTEXITCODE -ne 0) { throw 'Planning request generation failed.' }
& $plannerPython examples/path-planning/verify.py output/wiki/planning-inputs output/wiki/planning-results
if ($LASTEXITCODE -ne 0) { throw 'Planning verification failed.' }
Get-Content -LiteralPath 'output/wiki/planning-results/summary.json'
```

The summary should report `cases: 12`, `consequence_checks: "passed"`, `scope: "symbolic_planning_only"` and `mode: "fresh_planning"`. Native plan selection can vary; a valid witness need not be the shortest or unique one.

| Compare | What the saved result explains |
| --- | --- |
| `document-report` / `document-runtime-absent` | Removing a shared runtime prevents an accepted witness under the checked model; the incomplete solver result remains unresolved |
| `document-report` / `document-template-supplied` | Supplying the template can enable the slides alternative |
| `download-current` / `download-environment-supplied` | Prepared files remain achieved while future runtime/trust requirements stay unknown or explicitly assumed |
| `scan-current` / `scan-tools-only` | Assuming tools and driver alone does not supply privilege, isolated topology or an executor |

`model_ready` is readiness inside the explicit symbolic model. `conditional` uses an assumption or declared work. `unresolved` keeps missing knowledge or unfinished search. None is new runtime evidence. The document/PDF/slides capabilities are hypothetical fixtures, not installed report producers.

## Inspect the same saved records visually

Build the viewer as in [the walkthrough](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/viewer), then open `modules/path_planning/viewer/dist/index.html` in a browser and choose **Open plan**. Multi-select both `output/wiki/planning-results/document-report.json` and `document-runtime-absent.json`. Under **Files & comparison**, choose `document-report.json` in **Saved plan** and `document-runtime-absent.json` in **Compare with**. Comparison selects an already loaded record; it does not open a second file picker. The file picker needs no listener.

![Actual viewer comparing saved report plans](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/planning-comparison.png)

The capture uses the checked-in saved report pair named in [provenance](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Evidence). The tutorial produces fresh results with the same consequence checks. **Requirements** exposes AND inputs and alternative methods; selecting a module shows exact saved facts. Expanding a display does not solve again. To change a condition, change a request and invoke the planner explicitly into a new result path.

[Planner contract and standalone calls](https://github.com/grumpycoffeecup/purple-team-workflow/blob/87c3d10ef04ed61cd44f3272641ac1ab1b79d554/modules/path_planning/README.md) · [Example definitions](https://github.com/grumpycoffeecup/purple-team-workflow/blob/87c3d10ef04ed61cd44f3272641ac1ab1b79d554/examples/path-planning/README.md) · [Fresh verification records](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Evidence)
