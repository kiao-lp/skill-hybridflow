---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Copying workflows and cards

## Copy a workflow

Call `workflow_copy` with the source board `handle` and workflow `id` from `board_get`.
Pass the returned object as `clipboard` to `workflow_paste` with the destination board
`handle`. The optional `spot` gives the preferred top-left canvas position. Paste below
the existing cards by omitting it. The same JSON works with Dashboard's **Copy workflow as
JSON** and **Paste here**.

Paste returns the new workflow and its cards in one write. It preserves the name, saved
workflow values, folder, file references, all members including archived cards, and relative layout.
The shared values travel under `workflow.values` and the copy gets a new workflow ID.
Internal successor links, ordered routes and schema references follow the new card IDs.
Keep schemas and both limiter branches
in the copied group to carry those bindings. The copy starts with fresh execution state
and limiter counters. Draft and blocked statuses carry over, and unavailable managed
agent and runner selections are cleared. Review the result through `board_get`.

## Copy individual cards

Read when transferring cards between boards or KIAO installations, or preparing JSON for a
person to paste. Clipboard paste performs remapping; a direct `board_add_cards` call takes
creation fields and does not perform the clipboard transformation.

## Clipboard format

```json
{"kind":"kiao-flow-node","version":1,"flowNode":{"id":"…","title":"…","type":"human","body":"…"}}
```

```json
{"kind":"kiao-flow-nodes","version":1,"flowNodes":[{"id":"…","title":"…","type":"human"}]}
```

A bare flow-node object or array is also accepted. The legacy `kiao-workflow-flow-node` wrapper
is still accepted. Offering clipboard JSON lets a person choose the destination and placement;
creating cards directly is appropriate when the requested board is already known.

## Fill copied templates

In Dashboard, **Instantiate here** fills description templates before creating the copied cards
or workflow. See [templates](templates.md).

## What paste preserves

- Paste always mints new card ids. Links travel only when both ends are copied together, and
  are rewritten to the new ids. Never assume source ids identify pasted cards.
- Routes follow the same rule. Paste preserves their order and remaps each retained `flowNode`.
- Description, multi-part template setting, criteria, complexity and status travel. An AI `chat` never travels: it belongs
  to a conversation in the source installation. Successful `output` is never copied.
- `valueType` schema references and task `outputType` travel only when the schema card is in
  the copied set; paste remaps internal references and clears external ones. Copy the schema
  with its users or select a destination schema afterward.
- Unknown managed agent ids and runner pins are cleared. Choose valid destination settings
  and check completeness before Play. Review placement against existing destination cards.

Within one installation, `board_instantiate` reads the source directly. `cards` selects exact IDs. `chain` includes the root and all reachable successors, once per card. `workflow` includes all members. Omit the selector and supply a new `name` to create a whole board with its contexts, empty groups, members, relative geometry and links across workflows. Choose `destination` for a workflow or card selection, and optionally `destinationWorkflow` for a selection of cards. Card selections start AI and Human copies in draft. Whole boards and workflow instances preserve draft and blocked states and reset other work states to ready.

Board and card instances, like workflow paste, write their graph atomically. A duplicate active role ID on the destination can prevent a copy. After an uncertain response, search the destination before retrying. [Template inputs](templates.md)
