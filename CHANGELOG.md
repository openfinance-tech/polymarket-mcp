# Changelog

Notable changes to these docs and examples. The server itself is hosted at `https://api.openfinance.tech/agent/mcp`; nothing in this repo runs. Dates are UTC.

## 1.0.1 (2026-12-18)

Documents server changes live since 30 Nov 2026.

- Winnings from new Polymarket markets arrive as pUSD. Older markets (and some bridged-in funds) still pay USDC.e, which `wrap_collateral` converts.
- `search` takes only `query`: Polymarket decides how many results come back. The example scripts no longer send `limit`.
- API keys are shown only once, when they're made. A **Read only** key is enough for the example scripts; writes with it are refused with `403 read_only_key`.

## 1.0.0 (2026-11-25)

- First release: README with setup for each AI app, per-app guides in `docs/`, AGENTS.md, llms.txt, example configs and read-only TypeScript and Python scripts.
