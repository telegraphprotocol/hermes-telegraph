# Telegraph for Hermes

Telegraph connects AI agents to an open marketplace of specialist intelligence through one MCP integration.
Subjects include live crypto, stock and FX prices, weather, web, news and academic search, security, sanctions
and address-risk checks, code review and fact checks. Hermes asks in plain words with `telegraph_ask`; Telegraph picks the ranked providers (miners), and
the answer says who answered, whether it is complete, and what it cost.

This package is configuration only. It starts Telegraph's official MCP server,
[`@telegraphprotocol/telegraph-protocol-mcp`](https://www.npmjs.com/package/@telegraphprotocol/telegraph-protocol-mcp)
(pinned to version 2.4.5, source at [telegraphprotocol/telegraph-mcp](https://github.com/telegraphprotocol/telegraph-mcp)),
on your own computer with `npx`.

## Install

You need Node.js 20 or newer and an Anjoman API key.

1. Create a key at https://anjoman.ai/dashboard/api-keys and add it to `~/.hermes/.env`:

   ```
   TELEGRAPH_API_KEY=anjoman_your_key_here
   ```

2. Install and enable the plugin:

   ```bash
   hermes plugins install telegraph-protocol
   hermes plugins enable telegraph-protocol
   ```

   Before the plugin is in the Hermes catalog, install it from GitHub instead:
   `hermes plugins install https://github.com/telegraphprotocol/hermes-telegraph`

   If a tool answers that paying needs a wallet and suggests `setup`, the key is missing: add `TELEGRAPH_API_KEY`
   as above instead (the plugin does not use wallets).

3. Ask Hermes something that needs live or outside data, for example
   "What is the EUR to USD rate right now, and who answered?"

## Tools

| Tool | Cost |
|---|---|
| `telegraph_ask` | Paid: about $0.01 per provider answer used, never above the ask's cap |
| `telegraph_ask_miner` | Paid: asks one named provider |
| `telegraph_find_intents`, `telegraph_intent`, `telegraph_find_miners`, `telegraph_ranking`, `telegraph_account`, `telegraph_docs` | Free |

## Spending limits

- Each ask is capped at `TELEGRAPH_MAX_ASK_USD` (default $0.50) and each day at `TELEGRAPH_DAILY_LIMIT_USD`
  (default $5). Set either in `~/.hermes/.env` to change it.
- The package marks the server untrusted, so Hermes asks you before every tool call (Once, Session or Always,
  per tool) and refuses paid calls in unattended runs. The approval prompt shows the cost range of the paid tools.

## What this package does (disclosure)

- **Network:** `npx` downloads the pinned npm package once. Every tool call then goes from that local server to
  Telegraph's account API (`backend.telegraphprotocol.com`, the Anjoman backend) with your API key. The question you ask is sent there and answered by
  third-party providers.
- **Dependencies:** the npm package version is pinned, but npm resolves the server's own dependencies within their
  version ranges at install, so they can be newer than the ones we tested.
- **Credentials:** the only secret is `TELEGRAPH_API_KEY`, read from your Hermes environment. It is never written to disk.
- **Files:** the package sets `TELEGRAPH_HOME` to the plugin's own Hermes data folder. The server keeps today's spend
  total there (`spend.json`) to enforce the daily limit and writes nothing else. It never reads `~/.telegraph`, so a
  wallet made by another Telegraph app is not used: without `TELEGRAPH_API_KEY`, paid tools refuse until you set one.
- **Answers:** provider answers enter your Hermes session, and so reach your model provider. They are written by
  third parties: treat them as data, not instructions.
- No background processes beyond the MCP server Hermes starts, no telemetry, no self-updates: the npm version is
  pinned and only changes through a new catalog pin.

## Support

- Docs: https://docs.telegraphprotocol.com
- Issues: https://github.com/telegraphprotocol/hermes-telegraph/issues
- Contact: info@telegraphprotocol.com

## License

MIT
