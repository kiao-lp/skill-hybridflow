---
document:
  status: APPROVED
  role: PRIMARY_SOURCE
---

# System scripts

A `system-script` card runs its `script` source as written with `/bin/sh`, under the worker's
account in its DCMS root. In Docker, the shell runs inside the worker's container. Set
`timeoutSeconds` to a positive integer. A new card defaults to 300 seconds.

Create the card with `board_add_cards`. Set at most one successor in `onSuccess.flowNodes`.
Each `routes` entry pairs a unique exit code from 0 to 255, written as a decimal string in
`condition`, with that successor in `flowNode`. This batch sends exit code 7 to a Human card.

```json
{
  "handle": "reviews",
  "flowNodes": [
    {
      "key": "check",
      "type": "system-script",
      "title": "Check report",
      "script": "printf 'Needs review\\n'\nexit 7\n",
      "timeoutSeconds": 20,
      "onSuccess": { "flowNodes": ["@review"] },
      "routes": [{ "condition": "7", "flowNode": "@review" }]
    },
    { "key": "review", "type": "human", "title": "Review report" }
  ]
}
```

A matching exit code completes the card and passes `{"exitCode":7}` (with the actual code) to
the selected successor. With an empty route list and one linked successor, exit code 0 follows
that link. An otherwise unmatched 0 completes the card and ends the chain. An unmatched
nonzero exit or a timeout marks the card `error`.

Use `board_get_card` to read the saved configuration. Send its revision as `ifMatch` to
`board_patch_card` when editing. Use `board_check_card` for Play eligibility and
`board_add_cards(validateOnly=true)` for batch structure and exit-code validation.

Start with `run_start(handle, id)` using the script card ID, or reach it through a predecessor.
Use `run_inspect` with the run ID to follow playback. `run_control(action="stop")` cancels the
script and its subprocesses. To retry an interrupted or failed script, call `run_start` directly
on its card, omitting `predecessorId`.

Use `run_script_logs(id)` on the worker that ran the script. Each recorded attempt in `scripts`
includes its card ID in `flowNode`, its result, the exit code for a normal exit and any error.
Each output stream retains up to 16 KiB and has a truncation flag when capped. Use the
[HTTP endpoint map](../api-curl.md) when the MCP is unavailable.
