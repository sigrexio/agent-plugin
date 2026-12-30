# Changelog

## 1.0.0 - 2026-09-25

- First release.
- Sigrex MCP server (`https://mcp.sigrex.io`, Streamable HTTP, OAuth).
- `sigrex` workflow skill with references for code strategies, LLM sessions
  and the signal payload.

## 1.0.1 - 2026-09-26

- Added the catalog banner (`assets/banner.png`, 1200×600).
- No changes to the MCP server configuration or the `sigrex` skill.

## 1.0.4 - 2026-10-02

- Hermes Agent: documented the connect step. Hermes signs in only to MCP
  servers the user adds, so the README, the new `after-install.md` and the
  `sigrex` skill now give the one-time `hermes mcp add` command and the Hermes
  Desktop steps.
- The `sigrex` skill tells the agent what to do when the Sigrex tools are not
  available yet.
- No changes to the MCP server configuration.

## 1.1.1 - 2026-10-10

- Added 12 detailed skills alongside `sigrex`: `sigrex-overview`,
  `sigrex-strategy-flows`, `sigrex-webhooks`, `sigrex-cex-bots`,
  `sigrex-dex-bots`, `sigrex-prediction-bots`, `sigrex-code-strategies`,
  `sigrex-llm-trading`, `sigrex-reactions`, `sigrex-api-mcp`, `sigrex-social`
  and `sigrex-integrations`. They cover complete strategy flows, payloads,
  every bot type, the code sandbox, LLM tools, the REST API and testing.
- `sigrex` is now the entry point: it keeps the MCP connection steps, safety
  rules and tool tips, routes to the detailed skills, and documents
  `send_data_hook_message`, `resolve_llm_reaction_prompt_template`,
  `askQuestion` and the public-strategy tools.
- Removed the `sigrex` skill's `references/` files; the detailed skills
  replace them.
- Updated for the current platform: `$.Price` is deprecated, Telegram
  Signals and the Pine Script builder no longer exist.
- Still no executable code: the skills contain documentation and examples
  only.
- No changes to the MCP server configuration.

## 1.2.0 - 2026-10-23

- Hermes Agent: the plugin now declares the Sigrex server as OAuth in
  `plugin.json` (`extensions.com.nousresearch.hermes.servers.sigrex.auth`).
  Hermes signs in to the plugin's own server, so you no longer add it
  yourself: run `hermes mcp login sigrex`, or choose Authenticate on the
  Sigrex card in Hermes Desktop. Hermes stores and refreshes the token in your
  profile, adds nothing to `config.yaml`, and signs you out when you remove
  the plugin.
- Needs a Hermes release with plugin OAuth sign-in. On an older release,
  `hermes mcp login sigrex` reports that the server is not found; the README,
  `after-install.md` and the `sigrex` skill keep the `hermes mcp add` steps
  for that case.
- Other agents ignore the new extension. No changes to the MCP server URL or
  transport, and no changes to the skills beyond the Hermes connect steps.

## 1.2.1 - 2026-10-26

- Skills: documented the code rules the Sigrex API now checks when a Code
  Strategy or Code Reaction is created or updated (declared variables, loops
  that end by their condition, read-only built-ins and `$.Ta`, size and loop
  limits, regular expression literals). `sigrex-code-strategies` has a new
  Code Rules section with what to write instead; `sigrex`, `sigrex-reactions`,
  `sigrex-strategy-flows` and `sigrex-llm-trading` point to it.
- No changes to the MCP server configuration.

## 1.2.2 - 2026-11-02

- Skills: documented the new HTTP limits for Code Strategies and Code
  Reactions: at most 30 `$.Http` calls per run (`generateSignature` doesn't
  count) and response bodies up to 5 MB. Over a limit the call returns
  `status: 0` with the reason in `text`; the strategy is not suspended.
  `sigrex-code-strategies` lists them in Limits and the runtime reference,
  which also notes that failed responses are cached and that identical GETs
  in flight are shared; `sigrex-strategy-flows` troubleshooting covers the
  `status: 0` replies.
- No changes to the MCP server configuration.

## 1.2.3 - 2026-11-05

- Skills: API keys can no longer be added or tested through the Sigrex MCP
  server. The user adds exchange, prediction-market and LLM keys in the
  dashboard under **API connection**; the MCP tools can still list them,
  switch them on or off, delete them and change an LLM key's model.
  `sigrex`, `sigrex-overview`, `sigrex-api-mcp`, `sigrex-strategy-flows`,
  `sigrex-cex-bots`, `sigrex-prediction-bots` and `sigrex-llm-trading` no
  longer tell the agent to create or test keys, and tell it not to ask for
  keys in the chat.
- No changes to the MCP server configuration.

## 1.2.4 - 2026-11-09

- Hermes Agent: the plugin now declares the Sigrex server as untrusted in
  `plugin.json` (`extensions.com.nousresearch.hermes.servers.sigrex.trust`).
  The connection has full account access, including live trades, so Hermes
  asks you before every write-capable Sigrex tool call.
- Other agents ignore the new setting. No changes to the MCP server URL,
  transport or OAuth sign-in, and no changes to the skills.

## 1.3.0 - 2026-11-13

- Skills: new venues. `sigrex-cex-bots` covers Aster and Lighter (spot and
  futures): Aster connects with a Pro API wallet (main wallet address + API
  wallet private key), Lighter with an API key (account index, API key
  private key and API key index), plus their symbol formats. Kalshi joins
  `sigrex-prediction-bots` as a prediction market that connects with a Kalshi
  API key.
- `sigrex-prediction-bots`: picking one market of an event (Polymarket
  `/event/<event>/<market>`, Kalshi `?market=`, Outcome.xyz `?outcome=`), the
  slug to send per market, market preflight with `{exchange}` as
  `polymarket`, `outcome` or `kalshi`, and the new sell behaviour: a SELL
  closes the whole position (or `size` shares when the size comes from the
  signal), retries at up to 5%, 15% and 30% below the best bid, and leaves
  the bot running with a warning notification when shares stay unsold.
- `sigrex`, `sigrex-overview`, `sigrex-strategy-flows` (and its
  troubleshooting reference), `sigrex-code-strategies` examples and the
  `sigrex-api-mcp` API surface follow these changes; the API surface also
  lists the exchange `type` / `service` filters and the Kalshi fields of the
  prediction API key endpoints.
- `sigrex-cex-bots` fix: in amount-from-signal mode a signal without `size`
  is skipped by the bot; it doesn't fall back to the bot's `amount`.
- No changes to the MCP server configuration.

## 1.4.0 - 2026-12-21

- Skills: new `sigrex-agents` for Agents (beta), the AI traders that work on
  their own within a mandate. It covers setting one up by chat, the mandate
  field by field, paper and live, starting and stopping, following a run,
  approving orders and changes, code strategies, wake-ups, results, and what
  always needs the user's approval.
- `sigrex`, `sigrex-overview`, `sigrex-strategy-flows` (new Flow 11 and the
  kill switch), `sigrex-llm-trading`, `sigrex-reactions`, `sigrex-webhooks`
  and `sigrex-integrations` say when to use an agent and how it fits in.
- `sigrex-api-mcp`: the 48 agent routes, folders included, `client.agents` of the TypeScript
  client (4.2.0 or newer), and how to sign a POST without a body.
- No changes to the MCP server configuration.

## 1.5.0 - 2026-12-21

- `sigrex-agents`: teams of agents (how they talk, wake each other and trade
  together), Bot Webhooks that share an agent's live trades, closing a
  position and cancelling a stop order by hand, requests to change the user's
  own strategies or send to their Data Webhooks, and the Approve and Decline
  buttons in notifications. More of them need the user's approval first.
- `sigrex-agents`: teammates an agent creates itself, and what stopping,
  deleting or taking one out of the team means for them.
- `sigrex-agents`: limit orders with a stop-loss, take-profit or trailing stop,
  how to read and cancel them, and the plan's number of them.
- `references/mandate.md`: `access`, `autonomy.strategies` and `autonomy.team`.
- `sigrex-agents`, `sigrex-social`: publishing an agent's playbook, and the MCP
  tools that read public ones.
- `sigrex-api-mcp`: the 14 new agent routes and their bodies, and the new
  `client.agents` methods (`@sigrex/client` 4.3.0 or newer).
- `sigrex-llm-trading`: the `web_search` tool.
- No changes to the MCP server configuration.

## 1.5.1 - 2026-12-23

- `sigrex-agents`, `sigrex`, `sigrex-webhooks`, `sigrex-reactions`: the
  descriptions name Sigrex in every trigger, so an agent loads these skills
  only for work on Sigrex.
- No changes to the MCP server configuration.

## 1.5.2 - 2026-12-23

- The version in `plugin.json`, `openclaw.plugin.json` and `package.json`
  matches the release again (1.5.1 still said 1.5.0).
- No changes to the skills or the MCP server configuration.

## 1.6.0 - 2026-12-24

- `sigrex-agents`: agents can ask several questions at once, with options to
  choose from. How to read them, show them to the user and send the answers.
  Your agent never answers them for you.
- `sigrex`, `sigrex-strategy-flows`: the steps to set up an agent read these
  questions.
- `sigrex-api-mcp`: the 3 new agent routes and their body, older orders with
  `before` and `limit`, and the new `client.agents` methods (`@sigrex/client`
  4.4.0 or newer).
- No changes to the MCP server configuration.

## 1.7.0 - 2026-12-26

- `sigrex-agents`: `paperSignals`, off by default, sends an agent's paper
  trades to its Bot Webhooks too. The bots there trade real money on them, so
  your agent asks you before it turns this on. `sigrex` has the same rule.
- `sigrex-agents`: how to read the signals an agent sent (source `agent`).
- `sigrex-api-mcp`: the new field in `PUT /agents/{id}` (`@sigrex/client`
  4.5.0 or newer has its type).
- No changes to the MCP server configuration.

## 1.7.1 - 2026-12-26

- `sigrex-llm-trading`: two new LLM providers, Together AI (`24`) and
  Fireworks AI (`25`).
- `sigrex-llm-trading`: what deleting an LLM key does to the agents that use
  it: they switch to their fallback LLM, or stop without one.
- `sigrex-overview`: the Terminal is available, in the dashboard only, and the
  list of restricted regions is complete again.
- No changes to the MCP server configuration.

## 1.7.2 - 2026-12-30

- `sigrex-code-strategies`, `sigrex-llm-trading`, `sigrex-overview`: live
  prices come from 8 exchanges, now also MEXC, Aster and Lighter.
- `$.getExchangeRate()`, `get_symbol_price` and `{{price:...:spot:...}}` give
  the spot price, or the futures price when there is no spot price.
  `{{price:...:futures:...}}` gives the futures price.
- `sigrex-code-strategies`: `$.getExchangeRate()` takes `$.Service.SPOT` or
  `$.Service.FUTURES` as an optional third argument, for only that price.
- `sigrex-llm-trading`: the model can ask `get_symbol_price` for the spot or
  the futures price, and then gets only that price.
- `$.Price` is no longer deprecated.
- `sigrex-cex-bots`: how to write Kraken futures symbols (`SOLUSD`, `XBTUSD`).
- No changes to the MCP server configuration.
