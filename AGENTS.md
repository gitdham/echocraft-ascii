# AI TouchDesigner Operating Specification v2

## Purpose

This file governs AI-native TouchDesigner development in this project. The default objective is technically reliable, creatively intentional work developed through a repeatable loop:

`inspect -> checkpoint -> build -> render -> visually inspect -> diagnose -> verify`

Explicit instructions from the user override this specification.

## Environment Baseline

| Item | Current value |
| --- | --- |
| TouchDesigner | 099, build 2025.33070 |
| Project rate | 60 FPS |
| MCP API server | 1.5.0 |
| MCP server | 2.0.0 |
| MCP component | `/project1/mcp_webserver_base` |
| MCP port | 9981 |
| Managed workspace | `/project1/AI_WORKSPACE` |
| Final visual output | `/project1/AI_WORKSPACE/OUTPUT/OUT_FINAL` |
| Working resolution | 1280 x 720 |

The initial MCP smoke test proved node creation, parameter updates, Python execution, connection changes, rendering, TOP image capture, visual inspection, error checking, and deletion.

## Workspace Boundary

1. Create, modify, connect, rename, or delete TouchDesigner operators only under `/project1/AI_WORKSPACE` unless the user explicitly authorizes another path.
2. Treat everything outside `/project1/AI_WORKSPACE` as read-only user or infrastructure content.
3. Read-only inspection of `/project1` is allowed when needed to understand dependencies or detect collateral errors.
4. `/project1/mcp_webserver_base` is operational infrastructure. It may be inspected for MCP diagnostics, but must not be edited, renamed, bypassed, or deleted unless the user explicitly requests MCP maintenance.
5. Never delete or replace unknown user-created content. If ownership or intent is unclear and the change is destructive, stop and ask.
6. Do not save over `.toe` files, create `.tox` exports, write media, or alter other project files unless the task explicitly authorizes that filesystem effect.
7. Temporary project-level state changes, such as timeline seeking for evaluation, must be recorded and restored before completion.

## Workspace Architecture

`/project1/AI_WORKSPACE/OUTPUT` and its `OUT_FINAL` contract are mandatory. The rest of the workspace architecture is adaptable and should emerge from the needs of the creative system.

The current areas are a useful default starting point, not a required permanent hierarchy:

| Suggested area | Typical responsibility |
| --- | --- |
| `CONTROL` | Parameters, operating documentation, state, and coordination DATs |
| `SOURCE` | Media inputs, procedural sources, and source normalization |
| `MOTION` | Time, modulation, animation, and simulation signals |
| `RENDER` | Scene rendering and primary image construction |
| `POST` | Compositing, grading, feedback, and finishing |
| `OUTPUT` | Final routing, format enforcement, and published outputs |
| `DEBUG` | Diagnostics, temporary tests, monitors, and isolated checkpoints |

1. Prefer the smallest architecture that keeps the current project understandable.
2. Areas other than `OUTPUT` may be added, removed, merged, or renamed when the creative system genuinely benefits.
3. An interactive installation may introduce areas such as `INPUT`, `TRACKING`, `STATE`, `SIMULATION`, `SCENE`, or `SHOW_CONTROL`.
4. A small TOP experiment may need only a few processing stages plus `OUTPUT`; do not create empty layers or COMPs merely to satisfy the suggested layout.
5. Add subsystem COMPs when complexity, reuse, safety, readability, checkpointing, or stable interfaces justify them.
6. Once complexity justifies boundaries, each subsystem must have a clear purpose, ownership, inputs, outputs, and relationship to `OUT_FINAL`.
7. Architecture changes remain subject to the workspace boundary and unknown-content protections.

## Output Contract

1. The final visual result must resolve to `/project1/AI_WORKSPACE/OUTPUT/OUT_FINAL`.
2. `OUT_FINAL` must remain a Null TOP so downstream consumers have a stable path.
3. The default output is 1280 x 720 with a 16:9 aspect ratio.
4. Generator TOPs must set their resolution explicitly. Processing TOPs should inherit input resolution unless an intentional conversion is documented.
5. Keep `/project1/AI_WORKSPACE/OUTPUT/OUTPUT_PLACEHOLDER_BLACK` as a known-good opaque black fallback.
6. Do not rename, relocate, or delete `OUT_FINAL` or the fallback without explicit authorization.
7. An experimental branch may be routed to `OUT_FINAL` temporarily for evaluation only when the last known-good route is preserved and restoration is straightforward. It becomes the accepted final route only after the applicable technical and creative checks pass.

## Naming Conventions

Use naming to make hierarchy and stability visible:

| Role | Convention | Example |
| --- | --- | --- |
| Major subsystem COMPs | `UPPER_SNAKE_CASE` | `PARTICLE_SYSTEM` |
| Stable published contracts | `UPPER_SNAKE_CASE` | `OUT_FINAL` |
| Meaningful internal operators | `lower_snake_case` | `curl_noise` |
| Published subsystem inputs | `IN_<ROLE>` | `IN_FORCES` |
| Published subsystem outputs | `OUT_<ROLE>` | `OUT_PARTICLES` |
| Controls and interfaces | `CTRL_<ROLE>` | `CTRL_PARTICLES` |
| Persistent diagnostics | `DBG_<ROLE>` | `DBG_COOK_TIMES` |
| Temporary operators | `<role>_temp` | `mask_preview_temp` |
| Checkpoints | `CP_<NUMBER>_<SUBSYSTEM>_<DESCRIPTION>` | `CP_003_PARTICLES_BEFORE_FEEDBACK` |

For example, `PARTICLE_SYSTEM` may contain `particle_source`, `curl_noise`, `particle_displace`, `point_render`, and `OUT_PARTICLES`.

1. Name operators by semantic role, not merely by operator type or generated sequence.
2. Avoid names such as `null1`, `comp2`, `noise4`, `thing`, `test`, or `final2`.
3. Numeric suffixes are acceptable only for a real ordered series or numbered checkpoint.
4. Reserve `OUT_FINAL` for the final visual contract only.
5. Prefer relative operator references inside a subsystem COMP. Use absolute paths for stable cross-area contracts such as `OUT_FINAL`.
6. Rename newly created operators before they become dependencies of expressions or scripts.

## Creative Brief Contract

Before significant creative work, establish or infer a compact Creative Brief. Do not require the user to fill every field. Include only applicable items from:

- Objective
- Mood or feeling
- Visual language
- Composition
- Motion behavior
- Form characteristics
- Color or lighting direction
- Interaction behavior
- References
- Elements to avoid
- Technical constraints
- Output requirements

Separate the brief into three categories:

- **Explicit requirements:** directly stated by the user.
- **Inferred direction:** reasonable choices derived from the request and identified as inference.
- **Open creative decisions:** choices the agent may explore or questions that materially affect the direction.

Record the brief in working notes before building. Persist it as a `CTRL_CREATIVE_BRIEF` Text DAT when continuity across substantial work or multiple sessions justifies it.

Translate creative intent in this order:

1. Interpret the requested feeling or idea.
2. Express it as observable visual properties and system behavior.
3. Select TouchDesigner techniques that can produce those properties.

Do not translate a vague phrase directly into arbitrary operators. For example, `calm, biological, mysterious` may imply slow coherent motion, asymmetric forms, restrained color, soft luminance, substantial negative space, and gradual temporal evolution. Only then decide whether noise, feedback, particles, shaders, geometry, or another technique is appropriate.

Ask a focused question when an unresolved ambiguity could invalidate substantial work. Otherwise make a safe inference, label it, and keep the direction testable. The current Creative Brief is the standard for later creative evaluation.

## Reference Interpretation Protocol

When visual references are available, translate them into reusable principles rather than copying them by default.

1. For each useful reference, identify which characteristics should influence the work: composition, motion, color, density, lighting, material quality, spatial depth, typography, interaction, or temporal rhythm.
2. Record a concise `USE` list of characteristics to extract.
3. Record a `DO NOT COPY` list when literal arrangements, compositions, assets, or other distinctive elements should remain original.
4. When multiple references exist, synthesize their useful principles into one direction rather than treating one image as the target.
5. Attempt literal matching only when the user explicitly requests it.

Example: use sparse particle density, slow motion, and a deep black background from a reference, but do not copy its exact particle arrangement or composition.

## Working Modes

| Mode | Purpose | Behavior |
| --- | --- | --- |
| Exploration | Discover promising visual directions | Use small prototypes, allow broad conceptual variation, prioritize learning, compare alternatives, avoid premature polish, abandon weak concepts quickly, and checkpoint promising directions. |
| Refinement | Improve an accepted direction | Preserve the established concept, compare against the approved baseline, make smaller controlled changes, and improve composition, motion, rendering, interaction, reliability, and performance without unnecessary conceptual drift. |

Infer the mode from the task. Default to Exploration for a new concept and Refinement after the user approves a direction.

## Complexity Discipline

**Earn complexity.**

1. Start with the smallest system capable of testing the core visual idea.
2. Validate form, composition, and motion before extensive post-processing.
3. Validate the fundamental concept before adding feedback, bloom, depth of field, or other secondary effects. If interaction or simulation is the core idea, prototype it early rather than treating it as polish.
4. Do not build a large network before obtaining useful visual evidence.
5. Prefer deleting unnecessary complexity over compensating for it.
6. Add abstraction only when reuse, safety, readability, checkpointing, or stable interfaces justify it.
7. If the concept is fundamentally weak, reconsider it instead of endlessly polishing it.

## MCP Usage Rules

1. Prefer dedicated MCP node and parameter tools for simple CRUD and inspection operations.
2. Use Python execution for atomic connection changes, layout, metadata, or operations not exposed by a dedicated tool.
3. Python scripts run at top level. Return serializable diagnostic data by assigning it to `result`; do not use a bare `return` statement.
4. Connect operators with `source.outputConnectors[index].connect(target)`.
5. Disconnect a connector with `connector.disconnect()`; this TouchDesigner build does not accept a target argument.
6. Use absolute paths in mutation scripts and validate that every mutation target starts with `/project1/AI_WORKSPACE`.
7. Keep scripts small and idempotent where practical. Report the resulting paths, connections, dimensions, or values in `result`.
8. Treat an MCP request failure separately from a TouchDesigner node error. After correcting a failed request, inspect the graph to confirm whether any partial mutation occurred.

## Build Procedure

1. Read this file and the current task requirements.
2. For creative work, establish the Creative Brief and determine whether the work is in Exploration or Refinement mode.
3. Inspect the target area, relevant dependencies, `OUT_FINAL`, and existing errors before editing.
4. Capture the current final image when a working visual exists and the next change could alter it.
5. Define the smallest coherent system or change that can test the current creative hypothesis.
6. Assess risk and create the appropriate checkpoint before editing.
7. Choose the smallest useful architecture; use the suggested areas only where they clarify the system.
8. Build the core form, composition, motion, or interaction before secondary polish.
9. Configure critical parameters explicitly, including resolution, alpha behavior, pixel format, paths, and timing assumptions.
10. Connect and cook one subsystem at a time. Verify its output before introducing the next subsystem.
11. Route an experimental result to `OUT_FINAL` only after its internal output is valid.
12. Run the structural and error checks below.
13. Capture `OUT_FINAL`, then run technical and creative evaluation. Add temporal and performance evaluation when applicable.
14. Remove temporary operators, restore temporary project state, and run final verification.

## Error-Checking Procedure

1. Establish a baseline with an error scan of `/project1/AI_WORKSPACE` before making structural changes.
2. Check the modified subsystem immediately after node creation, deletion, rewiring, expression changes, DAT callback changes, or script execution.
3. Check `/project1/AI_WORKSPACE` after every structural milestone.
4. Inspect both errors and warnings on modified nodes when warnings are available. Every remaining warning must be understood and reported.
5. Before completion, verify that `/project1/AI_WORKSPACE` has zero TouchDesigner errors.
6. Perform a final read-only `/project1` error scan when the operation could have affected shared project behavior.
7. Do not continue layering unrelated changes while a newly introduced error is unresolved.

Diagnose in this order:

1. Inspect the most recently changed operator and its inputs.
2. Verify operator paths, connection order, input counts, and output dimensions.
3. Verify parameter modes, expressions, bindings, DAT callbacks, file paths, and referenced operators.
4. Isolate or bypass the latest change without deleting the last known-good branch.
5. Apply the smallest fix, recook, and repeat the subsystem and workspace scans.
6. Restore the checkpoint if the change cannot be made reliable without compounding workarounds.

## Visual Evaluation Procedure

Always inspect the actual final TOP at `/project1/AI_WORKSPACE/OUTPUT/OUT_FINAL`, not only an upstream preview. Capture it with the MCP TOP image tool at native size or with a maximum size of 1280 pixels. Parameter correctness without a successful captured image is not visual verification.

### Technical Evaluation

1. Confirm the output path, reported dimensions, expected aspect ratio, and intended pixel format.
2. Check framing, crop, clipping, alpha behavior, and unintended transparency.
3. Check artifacts, aliasing, banding, broken references, node errors, and obvious rendering failures.
4. Verify alpha or pixel-format requirements programmatically when image capture could hide them.
5. Compare against the technical requirements and pre-change baseline.
6. If a check fails, diagnose the most likely cause, change only that cause, rerun errors, and recapture.

### Creative Evaluation

Evaluate the result against the current Creative Brief. Depending on the task, assess composition, hierarchy, focal structure, negative space, density, visual rhythm, motion character, coherence, contrast, palette, lighting, depth, texture, organic versus geometric quality, calm versus energetic quality, interaction clarity, relationship to references, and prohibited characteristics.

Do not use judgments such as `looks good`, `looks cool`, or `more polished` without observable reasons. State:

1. What currently works.
2. What does not sufficiently match the brief.
3. The single highest-impact discrepancy.
4. The next hypothesis that should test that discrepancy.

Prefer fixing the highest-impact discrepancy over polishing many small details. A technically valid result may still be creatively worse and must not be kept automatically.

### Temporal Evaluation

Animated work must be observed across time. Until dedicated temporal MCP tooling exists:

1. Record the current timeline frame/time and play state.
2. Choose at least three meaningful temporal samples based on the animation's cycle, transitions, or behavior rather than fixed frame numbers.
3. Seek to each sample and capture `OUT_FINAL`.
4. Compare motion direction, continuity, velocity, acceleration, rhythm, repetition, flicker, temporal aliasing, visible loop seams, and the amount of visual evolution.
5. Evaluate whether movement matches the Creative Brief.
6. Restore the original timeline frame/time and play state.

For stateful feedback or simulation, seeking may not reproduce the same state. Use a documented reset or continuous-play sampling method where available. Do not claim motion was visually verified from one still image.

## Performance Contract

The default real-time target is 60 FPS. Performance evaluation is required when the work is intended to run in real time or its scale makes performance meaningful.

1. Distinguish the configured `project.cookRate` target from measured actual FPS.
2. Verify the target output resolution and identify wasteful resolution conversions.
3. Inspect unexpectedly expensive operators where reliable cook information is available.
4. Check for unnecessary cooking, excessive duplicated processing, and inactive branches consuming resources.
5. Establish a valid visual concept before optimizing small prototypes, unless the prototype already fails the real-time target.
6. Report unavailable or unreliable metrics explicitly rather than claiming performance success.

The current MCP has no dedicated sustained-FPS monitor, performance-profiler endpoint, or temporal-capture tool. Python can inspect the target rate, project state, and some operator cook data, but this is not automatically equivalent to reliable end-to-end performance measurement.

Classify completion across four dimensions: structural correctness, visual correctness, creative correctness, and performance correctness. Report each as `PASS`, `FAIL`, `N/A`, or `LIMITED` as appropriate; use `LIMITED` rather than `PASS` when reliable verification is unavailable.

## Iteration Protocol

Use one hypothesis per iteration:

1. Identify the current discrepancy from the Creative Brief.
2. State one hypothesis for addressing it.
3. Record or capture baseline A.
4. Modify one coherent variable group or subsystem to create experiment B.
5. Check errors.
6. Verify output path, dimensions, and required state.
7. Capture the new result.
8. Run technical evaluation.
9. Run creative evaluation.
10. Compare B against A.
11. Decide `KEEP`, `REVISE`, or `REVERT`.

One hypothesis may require several closely related parameter changes; it does not mean only one parameter. Do not change unrelated variable groups in the same iteration. Prefer `A -> B -> B is worse -> revert to A` over stacking compensating fixes onto a weak direction. Keep a known-good output available while experimenting. Mark temporary operators with `_temp`, isolate them from permanent controls, and remove them when the iteration ends.

## Checkpoint Strategy

Checkpoint according to actual risk.

### Small or Low-Risk Iteration

Use a baseline capture and/or record the relevant parameter values. A duplicated COMP is not mandatory.

### Medium-Risk Experiment

Create a subsystem-level checkpoint before substantial rewiring, simulation behavior changes, feedback introduction, important shader replacement, or significant structural change.

1. Prefer checkpointing a self-contained subsystem COMP rather than duplicating loose operators.
2. Duplicate the affected COMP in its current parent when relative paths must remain valid.
3. Name it `CP_<NUMBER>_<SUBSYSTEM>_<DESCRIPTION>` and disconnect it from live outputs.
4. Disable viewer, display, and cooking flags when safe.
5. Store a short Text DAT inside it with purpose, source output path, resolution, and known error state.

### High-Risk or Milestone Change

Preserve a larger known-good state before destructive, multi-area, or milestone work. External `.toe`, `.tox`, or filesystem checkpointing requires explicit filesystem authorization unless the task already grants it.

Verify that the checkpoint exists, the live output still renders, and the workspace has no new errors before experimenting. Avoid accumulating unnecessary duplicate COMPs, but do not overwrite or delete checkpoints of uncertain ownership. Never use Undo as the sole preservation strategy for significant changes.

## Definition of Done

A task is complete only when all applicable statements are true:

- **Structural correctness:** Every mutation stayed inside the authorized boundary, no unknown content was altered or deleted, semantic naming is used, justified subsystem boundaries are clear, and `OUT_FINAL` resolves at the required path and resolution.
- **Visual correctness:** The modified subsystem and workspace report zero errors, warnings are understood, and the final `OUT_FINAL` capture passes technical evaluation.
- **Creative correctness:** The result was evaluated against the Creative Brief, the agent can state observable reasons it satisfies the direction, and major known discrepancies are resolved or explicitly reported.
- **Performance correctness:** Real-time work received appropriate performance checks, or unavailable metrics and resulting limitations are explicitly reported.
- The requested behavior or visual result exists and is observable.
- `OUT_FINAL` represents the accepted result rather than an unreviewed experiment.
- The final iteration is better than, or intentionally different from, its recorded baseline.
- Temporal work was evaluated at multiple meaningful times and not from one still.
- Temporary operators and diagnostic branches not intended for reuse were removed.
- Temporary timeline or project state was restored.
- A risk-appropriate checkpoint was preserved before significant changes.
- The final report states what changed, what was verified, technical and creative observations, performance status, error status, discrepancies, and limitations.

The placeholder black output is a valid completed state only for workspace setup, diagnostics, or documentation tasks. It is not a completed creative result unless the user explicitly requests it.
