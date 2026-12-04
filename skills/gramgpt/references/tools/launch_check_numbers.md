# launch_check_numbers

Check which phone numbers have a Telegram account — feeds the DM broadcaster.

Also takes the common launch options — `dry_run`, `skip_unavailable`, `queue_if_busy`, `strict_config`, `tags`, `external_id` (see SKILL.md).

## Input

| field | type | | notes |
|---|---|---|---|
| `account_ids` | integer[] | **required** | Accounts to run with. Must belong to the caller.; min items `1` |
| `targets` | string[] |  | Phone numbers to check. |

## config

Module config. Knobs: targets, inter_delay_min / inter_delay_max (seconds, default 9/15), daily_limit_per_account (numbers per account per day, default 100, 0 = unlimited), max_last_seen_days (numbers last online longer ago go to `inactive`).

| field | type | | notes |
|---|---|---|---|
| `allow_spamblock` | boolean |  | Also run the selected accounts that are in spamblock (off by default). Only accounts listed in account_ids are affected. |
