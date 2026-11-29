---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Task description templates

Read when authoring or filling a task description template. [Structured data](../structured-data.md)
defines placeholders evaluated when an AI task runs.

## Editor description templates

Dashboard loads `.temp.md` files from the store's flat `kiao-user-config/flow-node-templates/`
folder. They use the template-lang format; consult that skill when editing template syntax.
Selecting and instantiating a template **replaces** the task description with the result.

`AI.temp.md` and `Human.temp.md` are recognized by task type. When missing, Dashboard seeds them
on first opening a board: AI wraps the description with the default standing wording (be concise,
work at the strategic level, commit without pushing), while Human keeps the description alone.
Existing store templates can differ; inspect them when matching the editor's wording.

| Variable | Value |
|---|---|
| `${flowNodeDescription}` | Current task description, so the template can wrap it. |
| `${flowNodeTitle}` | Task title. |

Templates are applied by the **editor**, not by Play. Cards created through MCP or HTTP keep the
body sent by the caller. To produce the same wording as the editor, read the relevant store
template and compose the intended body before creating or patching the card.

## Instantiate a board, workflow or selection

Call `board_instantiate` with a source handle and `preview:true`. Select a `workflow`, exact `cards`, a `chain` root, or supply the `name` for a whole-board copy. The preview reports shared variable expressions, per-field optional sections, and missing inputs. Request `includeRendered:true` to inspect filled fields. Supply `answers` once for the selection. A string answers a plain variable. A typed answer such as `{"type":"file","value":"/docs/review.md","object":{"name":"review.md"}}` also supplies named fields.

```json
{"source":"patterns","workflow":"<workflow-id>","destination":"release","answers":{"project":"Atlas"},"preview":true}
```

Pass the chosen section IDs per field, for example `"sections":{"node-0-1":["checkLinks"]}`, using the keys from the preview. Optional sections default to their fallback text. Shared answers apply across titles, executable-node tags, task descriptions, criteria, task folders, notes, role descriptions and people, and workflow names, folders and file paths. Whole-board copies also fill the board name, folder and file paths. A multipart body uses its Root and sub-templates. The filled copy contains the rendered Markdown and clears the multipart switch. Prefix a literal template expression with a backslash to keep it literal.

Repeat with the same selection and answers, `preview:false` and optionally pass the returned `fingerprint` as `ifSource`. An unresolved expression prevents the write. `setValues` supplies top-level shared values on the copied board or workflow. Runtime expressions such as `{{context.project}}` stay in the copy until execution. [Context groups](workflows.md)

Dashboard's **Instantiate here** presents one form for the selection. A raw `workflow_paste` imports the clipboard text as supplied. [Copy rules](copying.md)
