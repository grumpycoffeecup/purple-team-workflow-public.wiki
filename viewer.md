# Explore cases and their exact files

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) · Prerequisite: [Getting started](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/getting-started)

The viewer reads saved work. Portfolio, Project view and Scenario detail offer different levels of the same records. It does not run scenarios or replan when you click a node.

## Start the viewer

From the repository root in your Windows PowerShell 5.1 session:

```powershell
Set-Location (Join-Path $repo 'modules\path_planning\viewer')
npm.cmd ci --ignore-scripts --no-audit --no-fund
if ($LASTEXITCODE -ne 0) { throw 'Viewer dependency installation failed.' }
npm.cmd run build
if ($LASTEXITCODE -ne 0) { throw 'Viewer build failed.' }
```

The dependency install uses the npm registry. The built viewer bundles its libraries and needs no CDN. For this portfolio walkthrough, use the existing static listener and your repository's [port registry](https://github.com/grumpycoffeecup/purple-team-workflow/blob/34c9469e4c5089744662cf08b342aadc4a647f5f/modules/path_planning/viewer/README.md#open-on-another-device-on-the-lan):

```powershell
$portRegistry = 'C:\Users\coffee\OneDrive\Documents\ChatGPT\LOCALHOST-PORT-ALLOCATIONS.JSON'
npm.cmd run serve -- --registry $portRegistry --portfolio '../../../planning/evidence/default-success-2026-10-14/data/sra-2026-portfolio.json' --artifact-root '../../..' --preparations '../../../planning/evidence/sra-directory-credential-2026-10-15/prepared/prepared-chains.json'
```

The registry path above is the owner's host path. On another host, supply its valid repository port registry. The current allocation is TCP **8766**. Omitting `--host` binds **127.0.0.1**. The server prints its actual URL; open that URL with `?portfolio=sra-2026-portfolio.json&view=executive&scope=project` appended.

Leave this terminal open. **Ctrl+C stops the viewer**; it has no automatic restart or login trigger. It serves a bounded startup snapshot of selected files. Restart the same command when those files change. If a viewer already owns the port, use it or coordinate its stop; do not kill an unidentified listener. Portfolio startup validation and module-source inspection require the workflow Python at the exact repository path `output/docling-venv/Scripts/python.exe`, as described in the [module README](https://github.com/grumpycoffeecup/purple-team-workflow/blob/34c9469e4c5089744662cf08b342aadc4a647f5f/modules/path_planning/viewer/README.md). Setting `$python` to an external environment does not configure the viewer; provision its expected local path too.

## Start with the Portfolio

Select **Portfolio** or the **Capability portfolio** breadcrumb. The five-part diagram shows the selected project's checked source, behavior, success, design and code handoffs. The [Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) shows the overview. Scroll to **After code: run, observe, report** to see module availability and unfinished connections, then use **Open project** to drill down.

![Actual Portfolio execution and platform connections with the project directory](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/portfolio-connections.jpg)

The bounded Windows Download executor and historical run evidence remain separate from SafeBreach file preparation and unfinished API, Splunk and reporting work. Source availability does not establish a successful run.

## 1. Read Project view

Select **Project view**. Follow **Read source → Describe behavior → Define success → Design variants → Write code → Code**. Select a stage for its Input, Process and Output. The case grid beneath it searches the supplied cases and retains each case's own progress.

![Actual Project view](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/project-view.png)

These fractions count cases with checked handoffs in the supplied snapshot. They are preparation counts, including receiver-validated authored content. They do not count successful executions or detected attacks.

Select **Write code** to read its **Input, Process, Output** handoff and the current checked code count. This October 15 snapshot shows 20 of 55 cases with checked code; each case can contain several independent peers.

![Actual Project view with the Write code handoff selected](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/project-stage-detail.jpg)

## 2. Open the download case and compare six peers

In **Find a case**, search for `Download`. Open **Remote tool download over HTTP** using its **Open work** button. Scenario detail shows the six download peers together. Select a branch to highlight that peer; the other branches remain visible. The branch controls keep HTTP/HTTPS, PowerShell/Python and the Python request-API alternatives independent.

![Actual Download scenario with all six independent peers](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/download-six-peers.jpg)

Use **Jump to a step or file** to select **Write code**. Its inspector exposes the exact selected variant and file links. **Show files** expands artifact nodes; **Original handoffs** exposes the detailed engineering chain. A checked preparation label establishes that saved handoff, not runtime behavior.

With files shown, choose **File: Download-Http.ps1 · Variant 1 · revision 2** in the same control. The inspector identifies that peer's exact artifact and preparation status. Scroll below the graph to read its details.

![Actual expanded Download workflow and selected Download-Http.ps1 artifact inspector](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/scenario-files.jpg)

## 3. Inspect original bytes

Open an available implementation file from the selected step. The file reader shows the exact filename, saved path and source. **Original file** opens the raw response. The return link preserves the case and selected peer.

![Actual saved PowerShell source in the file reader](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/source-reader.png)

The screenshot proves that the viewer opened the saved source. It does not prove that the script ran. Missing/unsafe files remain unavailable instead of acquiring a fabricated preview.

## 4. Move between levels

Use **Capability portfolio → SRA Threat Index 2026 → Scenario detail** breadcrumbs to move between levels. **Executive / Engineering** changes presentation while preserving scope and peer. **Dark / Cream** changes the current neutral charcoal/stone palette. A selection outline is independent of outcome color.

Exported graph PNGs are presentation artifacts. For proof, retain actual screenshots and the underlying records, with [capture provenance](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Evidence). [Viewer reference](https://github.com/grumpycoffeecup/purple-team-workflow/blob/34c9469e4c5089744662cf08b342aadc4a647f5f/modules/path_planning/viewer/README.md) covers controls, file bounds, LAN policy and validation details.
