# check_account_ggr

Read an account's GGR rating; it is scored on demand if the account has no rating yet. Returns `score` (1-10, higher is better), `tier` (good / medium / bad), `lot_score` (7-day survival of the account's upload batch, when known), `risk_flags`, `use_cases`, `recommendation` and the lifespan median. `factors` is empty when the score comes from the batch. `available: false` with `unavailable_reason` means it cannot be scored yet. Over API/MCP needs an active subscription; no per-call charge.

## Input

| field | type | | notes |
|---|---|---|---|
| `account_id` | integer | **required** |  |
