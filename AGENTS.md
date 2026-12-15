# User context

## omp reference

Designated source of truth for anything about the omp harness itself (tools, config,
skills, rules, extensions, internals, bug reports, contributions):

- https://github.com/mvid/oh-my-pi — fork of upstream `can1357/oh-my-pi`. Use this one.

Rules:

- Any question or task touching omp behavior: consult this repo (read the URL, or
  `read pr://mvid/oh-my-pi/<N>` / `issue://mvid/oh-my-pi/<N>`) rather than guessing.
- Bundled docs (`omp://<file>.md`) mirror that repo's `docs/` and are cheaper — read
  them first, then go to the repo for source-level detail.
- Cite repo paths (e.g. `packages/coding-agent/...`) when explaining omp behavior.

## Shared configs from mvid

No `~/.omp/agent/models.yml` here by design — the bundled catalog is correct.
Rechecked 2026-09-01 under omp 18.0.11; the downloaded `models.yml` was not adopted:

- `synthetic` modelOverrides: stale. The catalog absorbed his 2026-07-27 fixes; the
  block now only mis-prices two re-pointed aliases (`syn:large:text` 6.7x input,
  `syn:small:vision` output) and names two dead model ids. Don't copy it — re-derive
  from the live API if Synthetic pricing ever drifts.
- `mtplx`: his machine only (local launchd router, reachable only over his tailnet).
- `burnt` gateway (OpenAI-compatible endpoint on `ai-gateway.burnt.com`): the slug is known,
  but no `BURNT_API_KEY` is configured and the endpoint 401s without one. If a key
  turns up, gate it with `apiKey: "!printenv BURNT_API_KEY"`, never a bare env name
  (a missing bare env falls back to sending its literal name as the bearer), and keep
  `maxTokens` under the 128k context.

## Models, providers, quota, advisor

Current state as of 2026-09-01 (omp 18.0.11). Runtime configuration is authoritative:

- roles: `omp config get modelRoles`
- active model catalog: `omp models --json`
- stored-account quota: `omp usage`
- fallbacks: `omp config get retry.fallbackChains`

`omp usage` may list credentials for a disabled provider; that is an auth inventory,
not proof that its models are selectable.

| role | primary model |
| --- | --- |
| `default`, `slow`, `plan` | `openai-codex/gpt-5.6-sol:max` |
| `task`, `designer` | `openai-codex/gpt-5.6-terra:high` |
| `advisor`, `smol`, `tiny`, `commit` | `openai-codex/gpt-5.6-luna:low` |
| `vision` | `openai-codex/gpt-5.6-sol:high` |

Provider policy:

- OpenAI Codex is the primary execution pool. Two OAuth accounts are currently
  authenticated (Plus and Pro); their quotas are separate and change continuously.
- Anthropic is the cross-provider fallback pool: Opus 5 for heavyweight work,
  Sonnet 5 for task/designer work, and Haiku 4.5 for lightweight work.
- Google Antigravity is explicitly disabled in `disabledProviders`. Do not route any
  role, fallback, or advisor to it unless the user explicitly reverses that decision.
- Synthetic has no active credential. Do not add its models to role chains merely
  because cached catalog metadata exists.
- Background session titles, memory, and auto-thinking classification use local
  `providers.tinyModel: lfm2-350m` (ONNX, CPU, q4). `modelRoles.tiny` is the online
  fallback, not the normal background path.

This is intentionally a multi-provider, multi-model system: Sol/Terra/Luna split work
by depth and frequency; Opus/Sonnet/Haiku provide independent quota and failure
domains. Provider declarations belong to the bundled catalog and auth store. Role
selection, provider disablement, and retry policy belong in `config.yml`; do not create
`models.yml` just to represent subscription models already bundled by omp.

Retry policy:

- `retry.usageAwareFallback: true`, `usageReservePct: 10`, and
  `usageReservePolicy: auto` move work before a supported subscription pool is fully
  depleted.
- Every role has an explicit chain. Its first fallback crosses from OpenAI Codex to
  Anthropic; the next entry uses another GPT-5.6 tier; the final entry returns to a
  different Anthropic tier.
- `slow` and `plan` stay explicit so their Anthropic fallback preserves `:max` rather
  than inheriting the default role's `:high`.
- Validate every selector and thinking suffix against `omp models --json` before
  adding it. Unknown or unavailable hops are skipped and destroy quota redundancy.
- Before a large fan-out, run `omp usage`; refresh catalog metadata with
  `omp models refresh` only when model availability appears stale.

Current routes were smoke-tested directly on 2026-09-01: GPT-5.6 Luna, GPT-5.6 Terra,
Claude Haiku 4.5, and Claude Opus 5 all completed noninteractive requests. The active
primary session exercises GPT-5.6 Sol.

Advisor is enabled globally (`advisor.enabled: true`), with `syncBacklog: off` and
`immuneTurns: 3`. Review priorities live in `~/.omp/agent/WATCHDOG.md`; the roster
lives in `~/.omp/agent/WATCHDOG.yml` (both advisor-only, never injected into primary
context). `Reviewer` uses `modelRoles.advisor` (GPT-5.6 Luna low). `Deep` uses
`anthropic/claude-opus-5:high` and is disabled by default; enable it only for
high-stakes work. `/advisor off` disables review per session; `/advisor status` reports
the active reviewer.

An advisory is advice to weigh, not an order — the rendered element says so
(`guidance="weigh, don't blindly obey"`). Refuse reviewer demands unsupported by
evidence regardless of severity.

## Known environment issues

- Anthropic auth is OAuth (subscription), and grants expire periodically. `omp usage`
  surfaces re-login warnings. Loss of Anthropic auth removes the first cross-provider
  fallbacks and the optional Deep reviewer; OpenAI Codex primaries remain available.
- MCP is clean. Only `MongoDB` is denylisted in `~/.omp/agent/mcp.json`; `node_repl`
  connects. `computer-use` and `cua_repl` suppress themselves via `enabled = false` in
  `~/.codex/config.toml` — they used to start anyway because omp ≤17.2.7 imported codex
  MCP entries ignoring that flag (fixed in 17.2.8, "Fixed Codex config.toml discovery
  incorrectly importing MCP servers that are configured with enabled = false"). Do not
  re-add them to the denylist. If `computer-use` is ever wanted, its `command` in the
  codex config is a relative path that ENOENTs from any cwd and needs an absolute one.
- **`~/.cursor/mcp.json` holds a plaintext MongoDB Atlas password** (`mongodb+srv://burnt:…`).
  Rotate it in Atlas. The file is now mode 600 and gitignored, and it is untracked — but
  `$HOME` is a real git repo (719 tracked files, commits, no remote), so a `git add -A`
  from `~` would have swept it in. Never edit that file's contents from omp; it's Cursor's.
- Running omp 18.0.11. Note 18.0.9 flipped `extendedContext` to default **off**: models
  with premium 1M tiers stay at their standard window unless `/extended-context on`.
  Pre-18 config backup: `~/.omp/agent/backup-pre-18-185247/`.
- No `models.yml` exists — see "Shared configs from mvid" before adding one.
