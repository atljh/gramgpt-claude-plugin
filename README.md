<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="GramGPT for Claude Code" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/gramgpt/gramgpt-claude-plugin/actions/workflows/validate.yml"><img src="https://github.com/gramgpt/gramgpt-claude-plugin/actions/workflows/validate.yml/badge.svg" alt="validate"></a>
  <a href="https://github.com/gramgpt/gramgpt-claude-plugin/releases"><img src="https://img.shields.io/github/v/release/gramgpt/gramgpt-claude-plugin?color=0088cc&label=version" alt="version"></a>
  <a href="https://code.claude.com/docs/en/plugins"><img src="https://img.shields.io/badge/Claude_Code-plugin-0088cc?logo=anthropic&logoColor=white" alt="Claude Code plugin"></a>
  <a href="https://gramgpt.io/api/v1/docs/"><img src="https://img.shields.io/badge/MCP-gramgpt.io%2Fmcp-0088cc" alt="MCP"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/gramgpt/gramgpt-claude-plugin?color=555" alt="license"></a>
</p>

<p align="center">
  <b>Run your <a href="https://gramgpt.io">GramGPT</a> Telegram accounts from Claude Code — in plain words.</b><br>
  Check account health, run parsers and checkers, warm accounts up, launch modules, follow tasks.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#what-to-ask">What to ask</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#safety">Safety</a> ·
  <a href="skills/gramgpt/references/tools/README.md">Tool reference</a> ·
  <a href="#codex">Codex</a> ·
  <a href="#other-mcp-clients">Cursor / VS Code</a> ·
  <a href="#по-русски">По-русски</a>
</p>

<p align="center">
  <img src="assets/demo.svg" alt="Example Claude Code session with GramGPT" width="88%">
</p>

## Install

You need a GramGPT API key: **gramgpt.io → Settings → API keys**.

**Option A — terminal, one line**

```bash
claude plugin install gramgpt --marketplace gramgpt/gramgpt-claude-plugin
```

Then open Claude Code and run `/plugin configure gramgpt@gramgpt` — paste the key there.

**Option B — inside Claude Code, two commands one after another**

```text
/plugin marketplace add gramgpt/gramgpt-claude-plugin
```

```text
/plugin install gramgpt@gramgpt
```

The second command asks for the key. If you go through the `/plugin` menu instead,
paste **only** `gramgpt/gramgpt-claude-plugin` into the *Add Marketplace* field.

Restart Claude Code — the `gramgpt` tools show up in every project. The key is kept in
Claude Code's secure storage, never in a file.

<details>
<summary>Update, change the key, remove</summary>

| to | run |
|---|---|
| update | `/plugin marketplace update gramgpt` |
| new key | `/plugin configure gramgpt@gramgpt` |
| remove | `/plugin uninstall gramgpt@gramgpt` |

Connected GramGPT before with `claude mcp add`? Remove that one
(`claude mcp remove gramgpt -s user`) so the tools don't show up twice.
</details>

## Codex

The same skill works in OpenAI Codex (CLI, IDE extension, app). Two steps.

**1. The skill.** In Codex, type:

```text
$skill-installer install https://github.com/gramgpt/gramgpt-claude-plugin/tree/main/skills/gramgpt
```

<details>
<summary>Or by hand</summary>

```bash
git clone --depth 1 https://github.com/gramgpt/gramgpt-claude-plugin /tmp/gramgpt-skill
mkdir -p ~/.agents/skills && cp -R /tmp/gramgpt-skill/skills/gramgpt ~/.agents/skills/
```
</details>

**2. The connection.** Add to `~/.codex/config.toml`, with your key:

```toml
[mcp_servers.gramgpt]
url = "https://gramgpt.io/mcp/"
http_headers = { "Authorization" = "Bearer ggk_live_YOUR_KEY", "X-Client" = "gramgpt-codex" }
```

Restart Codex and ask *"How are my GramGPT accounts doing?"* (or call the skill
explicitly with `$gramgpt`). The `/gramgpt:*` commands are Claude Code only — in Codex
just say what you want.

<details>
<summary>Keep the key out of the file</summary>

```toml
[mcp_servers.gramgpt]
url = "https://gramgpt.io/mcp/"
bearer_token_env_var = "GRAMGPT_API_KEY"
http_headers = { "X-Client" = "gramgpt-codex" }
```

Then `export GRAMGPT_API_KEY=ggk_live_...` in your shell profile. Works for the CLI;
an app started from the Dock doesn't see shell variables.
</details>

## What to ask

| You say | Claude does |
|---|---|
| *How are my accounts doing?* | balance, accounts by status, what needs attention |
| *Warm up 10 fresh accounts for two hours* | picks healthy accounts, checks GGR, dry-runs `launch_warming`, asks, starts |
| *Find crypto channels with open comments, drop the dead ones* | `launch_parsing` → `launch_check_channels` → shows the list |
| *Start NeuroCommenting on these channels with the "crypto" project* | reads the module's config reference, dry-run, plan, your yes, launch |
| *How should I set up NeuroCommenting so accounts don't get frozen?* | `search_help` — answers from GramGPT's help center, the same one the panel assistant uses |
| *What's unread in the inbox of accounts 12 and 15?* | `read_inbox`, transcribes voice notes, drafts replies for you to approve |
| *Follow task 3f2c… and tell me when it's done* | polls progress, summarises results or the failure reason |

## Commands

| command | what it does |
|---|---|
| `/gramgpt:status` | balance, account health, running tasks — read-only |
| `/gramgpt:launch <what>` | pick accounts → dry-run → plan → your yes → launch |
| `/gramgpt:task <task_id>` | follow a task to the end and summarise it |

## Safety

- **Dry-run first.** Every launch is checked with `dry_run` (free) and shown as a plan before it starts.
- **Asks before anything irreversible** — deleting, cancelling, buying, or sending in your name.
- **Your key stays yours** — asked once at install, kept in secure storage, sent only to `gramgpt.io`.
- **Account-friendly defaults** — prefers warmed accounts, checks GGR before heavy tasks, keeps module defaults.
- **Guides from GramGPT's server** — before launching a module Claude pulls GramGPT's own guide for it (`get_module_guide`): accounts, settings, known problems, what gets accounts frozen. Always current, for active subscribers.

The GramGPT MCP server also sends these rules on connect, so any MCP client follows them.

## What's inside

```
.claude-plugin/            plugin + marketplace manifests, icon
.mcp.json                  https://gramgpt.io/mcp/ with your key
skills/gramgpt/
  SKILL.md                 rules, tool map, REST-only endpoints (Claude Code and Codex)
  references/recipes.md    tested call chains
  references/tools/        one page per tool — inputs, config keys, defaults, limits
commands/                  /gramgpt:status · /gramgpt:launch · /gramgpt:task
scripts/gen_reference.py   rebuilds references/tools from the public OpenAPI (stdlib only)
```

The [tool reference](skills/gramgpt/references/tools/README.md) is generated from the live
API schema and refreshed by CI every Monday, so new tools and options show up on their own.

## Other MCP clients

Server `https://gramgpt.io/mcp/`, header `Authorization: Bearer ggk_live_…`.

[![Install in Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=gramgpt&config=eyJ1cmwiOiJodHRwczovL2dyYW1ncHQuaW8vbWNwLyIsImhlYWRlcnMiOnsiQXV0aG9yaXphdGlvbiI6IkJlYXJlciBnZ2tfbGl2ZV9ZT1VSX0tFWSJ9fQ%3D%3D)
— then replace `ggk_live_YOUR_KEY` with your key in Cursor's MCP settings.

<details>
<summary>VS Code (<code>.vscode/mcp.json</code>) — asks for the key</summary>

```json
{
  "servers": {
    "gramgpt": {
      "type": "http",
      "url": "https://gramgpt.io/mcp/",
      "headers": { "Authorization": "Bearer ${input:gramgpt_key}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "gramgpt_key", "description": "GramGPT API key", "password": true }
  ]
}
```
</details>

<details>
<summary>Claude Desktop, n8n and others</summary>

Configs for every client are in the [API docs](https://gramgpt.io/api/v1/docs/) → MCP.
</details>

## По-русски

Плагин подключает Claude Code к вашему кабинету GramGPT: все инструменты через MCP, скилл с
правилами и справочником, команды `/gramgpt:status`, `/gramgpt:launch`, `/gramgpt:task`.
Как настраивать модули, Claude берёт из справки GramGPT (`search_help`) — той же, по
которой отвечает ассистент в панели, — так что отдельный промпт с курсами не нужен.

Ключ: **gramgpt.io → Настройки → API-ключи**.

**Вариант А — в терминале одной строкой:**

```bash
claude plugin install gramgpt --marketplace gramgpt/gramgpt-claude-plugin
```

Потом в Claude Code: `/plugin configure gramgpt@gramgpt` — вставьте ключ.

**Вариант Б — в Claude Code, две команды по очереди:**

```text
/plugin marketplace add gramgpt/gramgpt-claude-plugin
```

```text
/plugin install gramgpt@gramgpt
```

Вторая спросит ключ. Через меню `/plugin` в поле *Add Marketplace* вставляйте **только**
`gramgpt/gramgpt-claude-plugin`. Перезапустите Claude Code. Ключ хранится в защищённом
хранилище. Перед каждым запуском Claude делает dry-run и спрашивает подтверждение, перед
удалением, покупкой или отправкой от вашего имени тоже.

**Codex.** Тот же скилл работает в OpenAI Codex. В Codex напишите:

```text
$skill-installer install https://github.com/gramgpt/gramgpt-claude-plugin/tree/main/skills/gramgpt
```

и добавьте в `~/.codex/config.toml` свой ключ:

```toml
[mcp_servers.gramgpt]
url = "https://gramgpt.io/mcp/"
http_headers = { "Authorization" = "Bearer ggk_live_ВАШ_КЛЮЧ", "X-Client" = "gramgpt-codex" }
```

Перезапустите Codex и спросите «как дела у моих аккаунтов в GramGPT?». Команды
`/gramgpt:*` есть только в Claude Code — в Codex просто пишите словами.

## Links

[API & MCP docs](https://gramgpt.io/api/v1/docs/) ·
[API changelog](https://gramgpt.io/api/v1/changelog/) ·
[Changelog](CHANGELOG.md) ·
[Security](SECURITY.md) ·
[Privacy](https://gramgpt.io/privacy)
