# Wiki verification and screenshot provenance

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) · [Tracking issue #101](https://github.com/grumpycoffeecup/purple-team-workflow/issues/101)

Verified October 15, 2026 against code at `5125721` in an isolated checkout. The source checkout had unrelated ongoing work; none of those files were included. Documentation and screenshots add no runtime behavior or contract definitions.

## Actual command results

The tutorials were run from the isolated repository root using **Windows PowerShell 5.1.26100.9444** and the existing **Python 3.14.6 Windows AMD64** environments at `D:/CodexRuntimes/purple-team-workflow/docling-venv` and `planner-venv`. Those environments were already provisioned; fresh package installation was not repeated. The tutorial setup paths explain how another checkout is provisioned.

| Check | Actual retained output | Result |
| --- | --- | --- |
| Source/behavior replay | [Portfolio replay](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/portfolio-replay.txt) | 55 authored cases accepted; default success applied |
| Detached receiver | [Receiver output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/portfolio-receiver.txt) | 55 source-linked cases accepted |
| Peer-design replay | [Design output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/design-replay.txt) | 55 cases / 60 peer records; no scenario code produced |
| Installed preparation catalog | [Catalog JSON](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/preparation-catalog.json) | Actual registered module inputs, outputs and parameters |
| PowerShell case preparation | [Preparation output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/file-preparation.txt) | Syntax plus direct-file and SafeBreach preparation paths |
| Request generation | [Generation output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/planning-inputs.txt) | Twelve requests saved without workflow invocation |
| Fresh symbolic replay | [Complete replay output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/planning-replay.txt), [summary](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/planning-summary.json) | All twelve consequence checks passed |

The selected output folders were new `output/wiki/portfolio`, `peer-designs`, `download-case`, `planning-inputs` and `planning-results`. They retain full intermediate records locally under the ignored `output/` directory. The actual preparation output confirms both preparation paths; no generated script was invoked. Logs preserve actual stdout, with text encoding normalized to UTF-8 for repository readers.

Independent documentation review checked instructions against code, including the parent-directory requirement, separate pinned design inputs, exact viewer runtime path and two-file comparison controls. Those findings were corrected before delivery. The wiki's local links and image references were checked separately; [link-check output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/link-check.txt) records the result.

During integration, audit fixes from `d5ea79f` landed on main. Both checkpoint entries were retained. [Combined-code replay](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/integration-replay.txt) repeats source/behavior acceptance, all peer designs and both file-preparation paths into new folders against those fixes. Planning code was unchanged, so the original twelve-case symbolic verification remains its evidence.

## Fresh browser captures

The [capture script](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/capture-viewer.js) was run through the installed Playwright CLI against the **already running, manually owned saved planning result viewer** at `http://192.168.4.180:8766`. This task did not create, restart or change that listener. Its existing command supplied the current portfolio/preparation index and the saved report comparison pair. [Actual browser output](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/browser-capture.txt) records the captured URLs, four peer labels and comparison text. The viewport was 1920 × 1080; element/full-page captures retain the actual page geometry. The timestamps in the browser output use UTC.

| Screenshot | Exact displayed state and proof |
| --- | --- |
| [Project view](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/project-view.png) | Executive Project view over `planning/evidence/default-success-2026-10-14/data/sra-2026-portfolio.json`, checked against `planning/evidence/bring-nmap-2026-10-14/prepared-chains.json`; real five-stage counts |
| [Download scenario](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/download-scenario.png) | Engineering Scenario detail for `remote-tool-download-over-http`; all four revision-2 peers and their own output filenames/statuses |
| [Source reader](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/source-reader.png) | The actual saved `planning/evidence/blank-context-corrected-sra-2026-10-13/prepared/remote-tool-download-over-http/variant-1/delivery/Download-Http.ps1` opened as read-only text |
| [Planning comparison](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/planning-comparison.png) | `planning/evidence/path-planning-2026-10-13/results/document-report.json` compared with `document-runtime-absent.json`, both saved symbolic results; the comparison is expanded |

All four captures were opened and visually inspected. They are browser screenshots of actual saved work, not generated images, reconstructed test output or new scenario-execution evidence. The portfolio/design/preparation tutorials above were freshly replayed separately; these screenshots intentionally inspect the named existing viewer snapshot. The planner comparison likewise uses the named retained result pair rather than relabeling it as the fresh replay.

No authored download/scan, compiler, VM, security-tool install, vendor request, detection assessment or recurring work ran. Fresh runtime installation and a second-machine setup were not tested.

## Additional Portfolio captures — October 15, 2026

Four additional screenshots were captured through Chrome from the existing manually owned viewer on TCP 8766, then opened and visually inspected. Its startup command selected the same saved portfolio plus `planning/evidence/sra-directory-credential-2026-10-15/prepared/prepared-chains.json`. The listener was not restarted or changed. This supplied index exposes 20 of 55 cases with checked code and 27 peers; the Download scenario retains six peers. These are preparation records, not execution results. The displayed portfolio's own provenance remains source revision `aa17fdc72613`, generated October 14; capturing it today does not change that saved provenance.

The documentation checkout began at `4d3707a`. [Capture URLs and UTC times](https://github.com/grumpycoffeecup/purple-team-workflow/blob/1b20d6af53cf7da9b1ff0f36224e9aa32dfcc821/docs/wiki/evidence/portfolio-captures.json) retain the actual browser states. Each unedited browser viewport image is 2883 × 1668 pixels; Portfolio and Project use their existing light presentation, while Scenario detail uses its existing dark presentation. Earlier screenshots and their four-peer snapshot above retain their original provenance.

| Screenshot | Actual displayed state |
| --- | --- |
| [Portfolio overview](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/portfolio-overview.jpg) | Executive Portfolio diagram with five preparation stages, 55 source cases and 20/55 code prepared |
| [Portfolio connections](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/portfolio-connections.jpg) | Direct executor/source availability, historical Download evidence, SafeBreach preparation, unfinished API/Splunk/reporting and the project directory |
| [Write code handoff](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/project-stage-detail.jpg) | Executive Project view with Write code selected, its Input/Process/Output and 20/55 checked count |
| [Download artifact inspector](https://raw.githubusercontent.com/wiki/grumpycoffeecup/purple-team-workflow-public/images/scenario-files.jpg) | Six-peer Download workflow with files expanded and `Download-Http.ps1`, Variant 1 revision 2 selected in the inspector |

These additions change documentation and its public raster copy only. No application behavior, service ownership, authored scenario or execution permission changed.
