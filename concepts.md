# Concepts and module map

[Wiki home](https://github.com/grumpycoffeecup/purple-team-workflow-public/wiki/Home)

## Follow the evidence

| Term | Meaning here |
| --- | --- |
| Input / Process / Output | A module's declared input, capability-first work and produced output; each module remains independently usable |
| Source | Selected material with identity and provenance, kept separately from authored interpretation |
| Attack Flow | The common source-linked behavior contract used by intake paths |
| Success | Behavior fidelity by default, with an existing actual-response path for a custom override |
| Peer variant | An independent complete behavior/implementation specification; no inherited base; no count ceiling in the current owner policy; coverage minimums belong to the selected walkthrough |
| Revision | A change to one peer, distinct from another variant |
| Prepared file | An actual exported artifact with its checked preparation records; not proof it ran |
| Runtime observation | Evidence from a specific actual invocation, kept separate from a design or assumption |
| Confidence target | Desired review/validation depth; never automatically attained by a receiver or syntax check |
| `not_provided` / unknown | Missing supplied value or missing evidence, retained explicitly rather than guessed |

The minimal shared envelope has `schema_version`, `type`, and a typed `payload`. All defined keys remain present according to their authoritative schema. Refer to [shared contracts](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/planning/blueprint/contracts/README.md) for field definitions; this wiki does not introduce another schema.

## Read status in context

**Design saved / Code not supplied** is the intentional stopping point for most portfolio peers. **Complete and Validated** in a preparation step means its saved output passed the relevant receiver checks. **Not Attempted** has no declared attempt/output. **Error** identifies a missing, invalid or unverifiable declared result. Selection color is independent of those states.

Planning outcomes belong to another scope: `model_ready`, `conditional`, `unresolved` and `incompatible` describe the saved symbolic model. An unknown fact satisfies neither a positive nor a negative requirement. A witness is one accepted model path, not execution consent or a business preference.

Behavior success, platform acceptance, telemetry collection and detection are separate questions. Public interface evidence can support preparation without proving a tenant call. Historical runtime evidence applies only to its recorded artifact, prerequisites and invocation.

## Find the owning module

| Need | Authoritative documentation |
| --- | --- |
| Read selected files/public references | [Material intake](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/material_intake/README.md) |
| Accept source-linked native behavior | [Behavior description](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/behavior_description/README.md) |
| Define success and complete peers | [Test design](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/test_design/README.md) |
| Check authored source | [Implementation artifact](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/implementation_artifact/README.md) |
| Discover compatible preparation | [Composition](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/composition/README.md) |
| Prepare/export direct files | [Direct delivery](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/direct_delivery/README.md) |
| Build an executable explicitly | [Go](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/go_build/README.md) / [C++](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/cpp_build/README.md) |
| Prepare the supported platform wrapper | [SafeBreach package](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/safebreach_package/README.md) |
| Inspect saved preparation progress | [Preparation status](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/preparation_status/README.md) |
| Model possible operations | [Path planning](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/path_planning/README.md) |
| Inspect saved work visually | [Viewer](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/path_planning/viewer/README.md) |
| Invoke bounded Windows download execution | [Windows executor](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/windows_execution/README.md), requiring its own consent and prerequisites |
| Use caller-invoked MCP interfaces | [Workflow MCP](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/modules/workflow_mcp/README.md) |

The [calling-agent skill](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/.agents/skills/source-to-peer-tests/SKILL.md) coordinates authored interpretation. There is no separate model service. The [checkpoint](https://github.com/grumpycoffeecup/purple-team-workflow/blob/c48c3e1fa63d9ed64325b97c7adc997c0eeb2069/planning/blueprint/checkpoint.md) records decisions and the next traversal. Continue one coordinated lane; cases exercise reusable modules instead of replacing them with special routes.
