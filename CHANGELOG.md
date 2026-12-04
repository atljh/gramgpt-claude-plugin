# Changelog

## 1.6.0 — 2026-12-04

- New tools in the skill: `list_account_subscriptions` (what an account is subscribed to)
  and `add_channels_to_blacklist` (NeuroCommenting blacklist); `get_module_guide` reference.
- Tool reference refreshed from the live API schema: BulkJoin folders and stagger,
  story-mention schedule keys, `waiting` status for deferred starts, GGR fields.

## 1.5.0 — 2026-12-02

- Module guides come from GramGPT's server: new tool `get_module_guide` returns, for each
  module, which accounts to give it, recommended settings and why, every `config` key,
  how to read the result, known problems and fixes — plus `account-safety`: what
  actually loses accounts, from GramGPT's own measurements. The guides are updated on
  the server, so there is nothing to reinstall. Needs an active subscription or a
  purchased module.
- Topic guides from the same tool: buying and uploading a batch, the first days of an
  account, account statuses, spam blocks, proxies, the GGR score, AI protection, task
  errors, the marketplace.
- Rule 8 and `/gramgpt:launch`: read the module's guide before its first launch and
  follow it. Rule 7: read `account-safety` before broadcasts, cold DMs and mass joins.

## 1.4.2 — 2026-11-30

- Tool reference refreshed from the live API schema.

## 1.4.1 — 2026-11-23

- Tool reference refreshed from the live API schema.

## 1.4.0 — 2026-11-19

- New tool `search_help` — GramGPT's help center (how modules work, which settings to
  pick, limits, errors), the same articles the panel assistant answers from. Rule 8:
  ask it before setting up a module the user hasn't run, instead of guessing.
  In the tool map, the NeuroCommenting recipe and the README.

## 1.3.0 — 2026-11-16

- The skill works in OpenAI Codex too: setup section covers `~/.codex/config.toml`,
  README has the two-step install (`$skill-installer` + MCP config). Codex connections
  send `X-Client: gramgpt-codex`.

## 1.2.1 — 2026-11-16

- Tool reference refreshed from the live API schema.

## 1.2.0 — 2026-11-12

- New tool `get_account_activity` — what an account did: actions and errors per
  module, PeerFlood days, spamblock / freeze events. In the tool map, the rules and
  the health-check recipe.
- REST section covers the whole API: login by phone, blocklists, avatar library,
  prompts, projects and roles, webhook redelivery, the LZT exchange and selling on
  the marketplace. Buying recipe falls back to the exchange.
- Rules match the MCP server's: `no_subscription`, `read_only_key`, `quota_exceeded`
  are not fixed by retrying.
- Reference refreshed: MassReact never reacts to channel posts; broadcast `chain`
  items take their own `pause_min` / `pause_max`; `list_accounts` and
  `pick_healthy_accounts` no longer skip `pm_aggregation_enabled` accounts.
- The weekly reference refresh bumps the patch version, so installed plugins
  pick it up.

## 1.1.2 — 2026-11-11

- MCP requests carry `X-Client: gramgpt-plugin/<version>`, so GramGPT can tell plugin
  installs from hand-added MCP connections. No key, account or prompt data is in it.

## 1.1.1 — 2026-11-10

- Key field explains what to paste: the full 41-character key shown once at creation,
  not the short prefix from the key list, without `Bearer`.

## 1.1.0 — 2026-11-10

- Tool reference: one page per tool with every input and `config` key, generated from
  the live API schema; refreshed by CI every Monday.
- Recipes: account health check, warming, find → filter → comment, inbox triage,
  buying accounts, following a long task.
- Commands: `/gramgpt:status`, `/gramgpt:launch`, `/gramgpt:task`.
- `launch_account_op` has no dry run — the skill asks before running it instead.

## 1.0.0 — 2026-11-10

- First release: GramGPT MCP server with the API key asked at install
  (secure storage), skill with working rules and a tool map.
