# Getting started

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) · Next: [Viewer](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/viewer) or [Prepare files](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/prepare-files)

Use a local Windows checkout. The examples were checked with Windows AMD64, Python 3.14 and Windows PowerShell 5.1. You need Node.js/npm only for the viewer, and the separate planner environment only for the planning tutorial. No platform credentials or VM are needed for these preparation examples.

## Open the right shell

Launch Windows PowerShell explicitly, then run the remaining snippets in that console:

```powershell
& 'C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe' -NoProfile
$PSVersionTable.PSVersion
```

Check that the major/minor version is **5.1**. Change to your checkout, then save its path:

```powershell
Set-Location 'C:\path\to\purple-team-workflow'
$repo = (Get-Location).Path
```

Replace the example checkout path. Run tutorial commands from this repository root unless a guide explicitly changes directory.

## Select the workflow Python

For an already provisioned checkout:

```powershell
$python = Join-Path $repo 'output\docling-venv\Scripts\python.exe'
if (-not (Test-Path -LiteralPath $python)) { throw 'Provision the workflow environment first.' }
& $python --version
if ($LASTEXITCODE -ne 0) { throw 'Workflow Python could not start.' }
```

`output/` is ignored by Git. A fresh clone does **not** contain that runtime. To provision a new environment, first select an installed Python 3.14 executable, check its version, and install the existing intake requirements:

```powershell
$bootstrapPython = 'C:\path\to\Python314\python.exe'
& $bootstrapPython --version
if ($LASTEXITCODE -ne 0) { throw 'Selected Python is unavailable.' }
& $bootstrapPython -m venv output/docling-venv
if ($LASTEXITCODE -ne 0) { throw 'Environment creation failed.' }
$python = Join-Path $repo 'output\docling-venv\Scripts\python.exe'
& $python -m pip install -r modules/material_intake/requirements.txt
if ($LASTEXITCODE -ne 0) { throw 'Dependency installation failed.' }
```

Choose a new environment path if that directory already exists. Package installation uses the network. The tutorials themselves use checked-in source and authored inputs; they do not need PDF models or retrieve the SRA repository again. [Intake setup details](https://github.com/grumpycoffeecup/purple-team-workflow/blob/41af96f93129e3aaeff151dcbfdc86d603f424ac/modules/material_intake/README.md) explain the separate model provisioning and conversion capabilities. On the owner's host the existing runtime is stored outside the checkout with a local junction; that layout is not a clone prerequisite.

## Keep outputs and evidence

Each replay below uses a new folder under `output/wiki/`. If a tutorial says the destination exists, choose another name and update the later commands to match. Keep the original inputs and outputs; do not relabel old evidence as a new run.

These guides stop at preparation or symbolic planning. The generated `Download-File.ps1` is an artifact to inspect. Running a download, scan, compiler, VM or vendor operation requires the separately scoped invocation and its prerequisites. A historical case agreement does not authorize a new execution.

## Common setup failures

| Symptom | Action |
| --- | --- |
| Python path does not exist | Provision the environment, or set `$python` to your existing compatible environment |
| `No module named …` | Check the selected executable and install the guide's requirements into that environment |
| Output directory already exists | Use a new tutorial output name; preserve earlier results |
| Planner package/version failure | Use the [separate locked planner environment](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/path-planning); do not mix it with the workflow runtime |
| Viewer port already in use | Reuse the existing viewer if it serves the required snapshot, or stop it from its owning terminal |
| `8766` differs from your allocation | Use the actual registered repository port; do not take another product's port |
