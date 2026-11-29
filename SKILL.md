---
name: hybridflow
description: Design and edit hybridflow boards and workflows, including tasks, workflow groups, agents and runners. Use for AI task completion, human steps, CEL routing, parallel branches, waits, JSON Schema, task handoffs, nested board and workflow contexts, shared values, or retired .workflow.json boards.
---

# Hybridflow

Use this entry point to design the workflow, then read only the references needed to build it.
The references define the same behavior for MCP and HTTP.

A **board** holds **flow nodes**. A **card** is a flow node's representation on the canvas.
AI and Human flow nodes carry **tasks**. Successor links determine execution order.
A board and each **workflow** it contains are nested context groups. Each can supply values, a folder and seed files. A workflow groups flow nodes.
Boards are persisted by hybridflow-store and edited through its API; `.workflow.json` files
are retired.

## Finish the AI task you are executing

Include one fenced `task-status` block in your final reply to choose the task's status. Use
`done` when the work succeeds, `blocked` when a dependency prevents completion, or `error`
when the work fails. Explain the dependency or failure in your prose.

```task-status
blocked
```

The runner records the status directly. An omitted block means `done`. Only `done` validates
the configured output, exports workflow values and allows the chain to advance.

## Design the skeleton

Start with the intended result and what proves it complete. Divide the work into tasks when
responsibility, working folder, required information or completion criteria change. Give each
task a clear request and observable success criteria; its title alone rarely expresses enough.

Choose the capabilities that serve that result:

| Need | Capability and benefit | Constraint or tradeoff |
|---|---|---|
| Delegate work | **AI task**, with a selected agent, effort, permissions and working folder | It needs complete execution settings and an available agent on the runner. |
| Have a person decide or contribute | **Human task**, with instructions, criteria and a submitted result | Reaching it ends the current run. Dashboard can start a ready successor on submission; plan that boundary. |
| Give a chain an explicit entry point | **Start**, played from the board | Passes execution immediately to its optional successor and accepts no predecessor. |
| Delay work | **Scheduler**, for a duration from each start or a particular local datetime | It is a single wait; it does not repeat a workflow. It carries data but no conversation. |
| Wait for a pull request status | **Bitbucket PR Status**, for one PR and target status | The worker needs Bitbucket Cloud credentials. |
| Wait for a commit's build status | **Bitbucket Commit Status**, for one commit and target status | The worker needs Bitbucket Cloud credentials with repository read access. |
| Run independent branches or wait for all results | **Parallel gateway**, which starts all outgoing branches after all incoming branches finish | Every incoming branch must complete successfully. |
| Join paths that can finish independently | **Exclusive gateway** with one linked successor and an empty route list | Each arrival starts the successor with that predecessor's output. |
| Choose a path from task data | **Exclusive gateway**, which follows the first true CEL route | Use predecessor JSON or shared workflow values. A final `true` condition supplies a default path. |
| Use one path a fixed number of times | **Limiter**, which counts down and then uses its second path | Link two successors. The count persists across runs until reset. |
| Turn off the runner machine after successful work | **Shutdown**, as the final step | It needs a configured shutdown command. Failure or interruption earlier in the chain leaves the machine on. |
| Explain the board | **Note**, for Markdown and links | Display only; it does not run or supply task input. |
| Keep JSON or define a shared data contract | **Value**, optionally typed or used as a JSON Schema | Display only; placing it near a task does not transfer its value to that task. |
| Name the people responsible for a role | **Role**, with an ID and one text line per person | Display only. Use `{{role.ID}}` to read the people anywhere on the board. |

Tasks and intermediate events each have at most one predecessor and one successor. Shutdown has at most
one predecessor and no successor. Both gateway types accept several predecessors and successors.
Limiters can split with at most two successors.
Notes, Values and Roles have no links.
Links stay within a board. Do not model repetition with cycles: a run stops at a card it has
already played. Success links are followed after successful completion; define recovery for
errors and interruptions separately from the successful path.

### Design information flow alongside execution order

Identify what each consumer needs from earlier work: artifact paths, exact revisions, decisions
or validation results. Distinguish these results from instructions and files available to every
task independently. Where a later decision depends on a result, use a minimal structured output
contract and consume the required fields explicitly. Independent tasks need no artificial contract.

Trace each required result across Human tasks, waits and joins. A Human task supplies its own
result. Use shared workflow values for fields needed across Human steps or separate plays,
or read the named producer's stored output. Read the
[task data reference](references/structured-data.md) when implementing any such dependency.

Conversation continuity is a separate choice. By default, the next AI task uses its own
conversation. Continuing forks the preceding AI conversation and keeps its context, but requires
the same working folder. Native session continuity depends on the harness. Compaction saves
context at the cost of detail. Neither conversation history nor a shared folder identifies which artifact a
validation approved; structured results can pass even when conversations end.

### Useful patterns and their limits

- **Produce → validate → act:** pass the artifact identity and verdict. Route the verdict through
  an exclusive gateway when approvals and rejections require different successors.
- **Prepare → Human decision → act:** make the requested decision explicit, preserve earlier
  results without asking the person to recopy them, and configure how execution resumes.
- **Split → independent work → join → synthesize:** parallelize only independent work; the join
  waits for every incoming branch. Agree on how the consumer identifies each branch's result.
- **Wait → work → optional Shutdown:** useful for unattended work; it provides neither recurrence
  nor cleanup after failure.
- **Reuse a task or chain** by copying its cards together, or copy the entire workflow. Use
  **Instantiate here** in Dashboard to fill description templates before creating the copies.

## Choose the access method

The skill provides design guidance and shared reference information. The **MCP tools perform
operations**: use `kiao-hybridflow` when its tools are available and working, starting with
`board_list` and `board_get`. Tool names may have a server prefix. Their schemas describe call
arguments; the references below explain the behavior those arguments configure.

If MCP is absent or its transport is unavailable, use the [HTTP fallback](references/api-curl.md)
when its connection and credentials are available. A validation or revision error needs repair,
not another transport. After an uncertain write, read the board before retrying. A missing backend
can affect both access methods. If neither works, report the access problem; a local board file
cannot apply the change.

## Find the implementation detail

Before any write, read [operations](references/operations.md) for identities, revisions,
replacement fields and verification. For other needs, follow the relevant row only.

| Need or trigger | Read | MCP tools to discover |
|---|---|---|
| Find, create, rename or inspect a board; resolve a conflict | [Operations](references/operations.md) | `board_list`, `board_get`, `board_create`, `board_patch` |
| Create, configure, position or mark cards; write task instructions | [Cards](references/cards.md) | `board_add_cards`, `board_get_card`, `board_patch_card` |
| Link tasks, route by CEL, split or join branches, continue context, wait for time or a PR status, or shut down | [Chains](references/chains.md) | `board_chain_card`, `board_patch_card` |
| Transfer results, define schemas, consume inputs or share values within a workflow | [Structured data](references/structured-data.md) | `board_schema_values`, `board_add_cards`, `board_patch_card`, `workflow_get` |
| Select or configure an agent; install, publish, delete or inspect its history | [Agents](references/execution/agents.md) | `agent_list`, `agent_get`, `agent_create`, `agent_patch`, `agent_publish`, `agent_versions`, `agent_delete` |
| Choose the machine that executes an AI task | [Runners](references/execution/runners.md) | `runner_list`, `runner_get`, `board_patch_card` |
| Group cards or configure board and workflow values, folders and seed files | [Workflow groups](references/reuse/workflows.md) | `workflow_*` |
| Author or instantiate description templates | [Templates](references/reuse/templates.md) | `board_add_cards`, `board_patch_card` |
| Copy or instantiate a workflow or cards from the clipboard | [Copying](references/reuse/copying.md) | `workflow_copy`, `workflow_paste`, `board_add_cards` |
| Archive or remove objects | [Lifecycle operations](references/operations/lifecycle.md) | `board_patch`, `board_patch_card`, the relevant `*_delete` tool |
| Inspect changes or usage; diagnose the store version | [Observation](references/operations/observation.md) | `board_changes`, `board_card_usage`, `hybridflow_schema` |
| Diagnose access or operate without working MCP tools | [HTTP fallback and endpoint map](references/api-curl.md) | Tool-to-endpoint map |

Preparing cards and starting them are separate operations. Leave configured cards ready for
Dashboard Play; execution, run claims and completion belong to the runner.
