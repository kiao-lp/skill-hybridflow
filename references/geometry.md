---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# Measure and arrange a board over HTTP

The store reads one board snapshot per request. Coordinates, sizes and gaps are integer canvas pixels at any zoom. Use `cards` for an explicit list of IDs or `workflow` for one group's ID. An empty request measures the whole unarchived board. An explicit empty card list measures an empty selection.

## Measure, compare and apply

Run this Bash example with `curl` and `jq`. Set `STORE_URL` to the direct hybridflow-store address and `BOARD_HANDLE` to an existing board slug or UUID. Set `CARD_IDS` to a JSON array containing the cards of one chain, or set `WORKFLOW_ID` to a workflow containing one chain. With neither variable set, the example arranges the entire board. For a secured store, supply its service token and your actor identity. The example runs with Dashboard closed and MCP disabled.

```bash
set -euo pipefail
base="${STORE_URL:-${KIAO_WORKER_HYBRIDFLOW_URL:?set STORE_URL}}/boards/${BOARD_HANDLE:?set BOARD_HANDLE}"
headers=(-H 'Content-Type: application/json')
if [[ -n "${KIAO_WORKER_HYBRIDFLOW_TOKEN:-}" ]]; then
    headers+=(-H "Authorization: Bearer $KIAO_WORKER_HYBRIDFLOW_TOKEN"
              -H "X-Kiao-Actor: ${KIAO_ACTOR:?set your actor identity}")
fi
request() {
    curl --fail-with-body --silent --show-error "${headers[@]}" -X "$1" "$base/$2" --data-binary "$3"
}
scope='{}'
if [[ -n "${CARD_IDS:-}" ]]; then
    scope=$(jq -cn --argjson cards "$CARD_IDS" '{cards:$cards}')
elif [[ -n "${WORKFLOW_ID:-}" ]]; then
    scope=$(jq -cn --arg workflow "$WORKFLOW_ID" '{workflow:$workflow}')
fi
request POST geometry "$scope" | jq '.before'
plan=$(request POST layout/plan "$scope")
jq '{moves,estimated,geometry}' <<<"$plan"
proposed=$(jq -c --argjson scope "$scope" '$scope + {proposed:(.moves | map({key:.id,value:.spot}) | from_entries)}' <<<"$plan")
request POST geometry "$proposed" | jq '{before:.before.freeSpace,after:.after.freeSpace,overlaps:.after.overlaps}'
if jq -e '.moves | length > 0' <<<"$plan" >/dev/null; then
    request PATCH layout "$(jq -c '{moves}' <<<"$plan")"
fi
request POST layout/plan "$scope" | jq -e '.moves | length == 0'
```

The plan starts at the upper right and reverses direction on each row. External succession links are allowed. A branch, convergence, cycle or disconnected path returns HTTP 400 with the affected cards. A stale `ifMatch` returns HTTP 409 and rolls back the complete batch. Read a fresh plan after a conflict.

## Geometry and grid parameters

- Each card has a revision, nullable `spot`, width `w`, height `h` and `heightSource`. Unplaced card IDs appear in `unplaced` and contribute no area. For automatic heights, pass a `measuredHeights` object keyed by card ID, including external obstacles when available. Otherwise the store estimates the height by card type. The card, frame, bounds, intersection, free space and plan identify estimates. `estimatedCards` also lists obstacles whose height could affect clearance or the absence of a collision.
- `bounds` encloses the positioned cards in scope. Workflow frames enclose all positioned members with a 32 px title margin and 16 px side and bottom margins. Each overlap gives its two IDs, kind, scope, intersection rectangle and area. The three kinds are `card-card`, `frame-frame` and `card-frame`. A card's own frame is excluded. Edge contact has zero area. `freeSpace.area` is the envelope area minus the union of the selected card rectangles. Its percentage is rounded to one decimal place.
- `POST /layout/plan` accepts `origin:{x,y}`, `columns`, `columnGap` and `rowGap`. Defaults are the selection's upper left (the canvas origin if every selected card is unplaced), the ceiling of the square root of its card count, 72 px and 56 px. At most one column per card is needed. The store centres each card in its cell and moves the block down to the first height clear of outside cards. The returned `moves` carry only changed positions and their expected revisions.
- With MCP, use `board_layout` with `mode:"serpentine"`, `action:"plan"`, a board handle and the same scope, measurements and grid parameters. It calls the store planner. To apply the reviewed positions, use `action:"apply"` with its exact `moves` array.
