# list_account_subscriptions

Channels and groups the account is a member of now, as in the «Channels» tab of the account card (cached up to 30 min, fresh=true reads Telegram).

## Input

| field | type | | notes |
|---|---|---|---|
| `account_id` | integer | **required** |  |
| `filter` | `all` \| `channels` \| `groups` |  | default `"all"` |
| `search` | string |  | Substring of the title. |
| `fresh` | boolean |  | default `false` |
| `offset` | integer |  | default `0`, min `0` |
| `limit` | integer |  | default `100`, min `1`, max `200` |
