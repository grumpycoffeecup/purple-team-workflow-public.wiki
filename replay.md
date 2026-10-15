# Replay saved source and peer designs

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home) · Prerequisite: [Getting started](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/getting-started), with `$repo` and `$python` set

These are two independent offline examples. Each consumes its existing saved inputs. The design replay pins the portfolio in `design-inputs.json`; it does not consume the new output of the first example.

## Replay 55 source-linked cases

Run from the repository root in Windows PowerShell 5.1:

```powershell
& $python examples/sra-portfolio/build.py --output output/wiki/portfolio
if ($LASTEXITCODE -ne 0) { throw 'Portfolio replay failed.' }
& $python -m modules.scenario_portfolio.receive output/wiki/portfolio/portfolio.json --handoff-directory output/wiki/portfolio
if ($LASTEXITCODE -ne 0) { throw 'Detached portfolio validation failed.' }
```

Expected console excerpts:

```text
Accepted 55 authored cases and all detached handoffs.
Default success applied without human-response gates. No peer plans, scenario execution or detection results produced.
Accepted portfolio: 55 source-linked cases
```

Open `output/wiki/portfolio/portfolio.json`, then a case folder's material, Attack Flow and success records. The builder checks retained source integrity and the calling agent's saved interpretations through the real receivers. It neither retrieves new source nor interprets arbitrary new prose.

The default success criterion is behavior fidelity, with a **Medium target**: source reviewed against described behavior. A target is not attained confidence. A custom override uses the existing actual-response path; the default does not invent missing scope or execution approval.

## Replay complete peer designs

```powershell
& $python examples/sra-portfolio/design.py --output output/wiki/peer-designs
if ($LASTEXITCODE -ne 0) { throw 'Peer design replay failed.' }
```

Expected console output:

```text
Saved 55 cases / 60 peer records. Original chains retained; no scenario code produced or executed.
```

The replay retains six earlier peer references and adds 54 design peers across the remaining 52 cases. Peers are independent complete specifications; revisions describe changes to a peer. The six-peer cap applies **per case**, not to the whole portfolio.

Inspect the new `prepared-chains.json` and each new case's `plan.json` / `experiment.json`. The broad design pass stops before **Write code**. Missing runtime values stay explicit; an accepted design is not code or an execution result. Later code preparation remains separate: the [current viewer index](https://github.com/grumpycoffeecup/purple-team-workflow/blob/34c9469e4c5089744662cf08b342aadc4a647f5f/planning/evidence/sra-directory-credential-2026-10-15/prepared/prepared-chains.json) retains all original chains and later authored peers. [The current breadth replay](https://github.com/grumpycoffeecup/purple-team-workflow/blob/34c9469e4c5089744662cf08b342aadc4a647f5f/examples/sra-breadth/README.md) covers 20 cases with 27 checked direct outputs; execution is assessed separately.

[Original example and inputs](https://github.com/grumpycoffeecup/purple-team-workflow/blob/34c9469e4c5089744662cf08b342aadc4a647f5f/examples/sra-portfolio/README.md) · [Fresh verification records](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Evidence) · Next: [Prepare files](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/prepare-files)
