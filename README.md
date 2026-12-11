# free-search for Antigravity

[![npm](https://img.shields.io/npm/v/free-mcp-search?label=mcp%20server)](https://www.npmjs.com/package/free-mcp-search)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![engines](https://img.shields.io/badge/keyless%20engines-25-blue)](https://github.com/terry2010/free-search-core)
[![llms.txt](https://img.shields.io/badge/llms.txt-agent--readable-purple)](llms.txt)


**Zero-config web search for Google Antigravity.** 25 keyless engines with failure-aware fallback, cross-engine consensus verification, page fetching, and live engine health probes. No API key. No account. Works with any model. *(Unofficial community plugin, not affiliated with Google.)*

## Install

From the Antigravity Marketplace (submission pending), or install from this repository directly — the `.antigravity-plugin/plugin.json` manifest is in place. Requires Node.js: the MCP server runs via `npx -y free-mcp-search`.

## What you get

| Tool | What it does |
|---|---|
| `free_search` | Web search across 25 keyless engines. Default: failure-aware fallback chain. Pin one with `engine`, or `engine: "all"` for **parallel fan-out with consensus-ranked results** — URLs confirmed by multiple independent engines rank higher. |
| `free_fetch` | Fetch any URL → clean markdown of the main content. |
| `free_search_test` | Live probe: per-engine latency, result counts, failure classes (quota/bot-wall/region). |

Plus a bundled **consensus-search skill** teaching the agent when multi-engine verification matters — and when it doesn't (breaking news favors single-engine freshness).

## Why use this alongside Antigravity's browser?

- **Consensus** — the browser fetches pages you point it at; it can't answer "how many independent engines agree on this result?" Consensus ranking surfaces URLs confirmed across multiple independent indexes — the strongest cheap trust signal for API signatures, version facts, security-sensitive answers.
- **Failure transparency** — `free_search_test` shows which engines are rate-limited/bot-walled/healthy right now.
- **Zero keys forever** — no account, no quota, no vendor relationship.

## Honest limitations

Consensus favors established pages; index freshness is inherited (all search engines lag reality); keyless engines get soft-banned routinely — the fallback chain routes around it, but paid dedicated indexes win on hard queries.

Part of the [free-search family](https://github.com/terry2010/free-search). MIT licensed.
