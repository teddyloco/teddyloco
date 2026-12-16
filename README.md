<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/masthead-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/masthead-light.svg">
  <img alt="Teddy Loco — Independent Founder, AI Agent Software" src="assets/masthead-light.svg" width="100%">
</picture>

<br/>

I'm an independent founder building small, inspectable tools for AI agents. Most of what I build stays private while products mature. The projects below stand on their own.

| Project | Summary | Distribution |
| :--- | :--- | :--- |
| [**deepsea-agent-memory**](https://github.com/teddyloco/deepsea-agent-memory) | Encrypted, single-file SQLite memory with signed citations and hybrid recall. | [npm](https://www.npmjs.com/package/deepsea-memory) · Apache-2.0 |
| [**vibe-design-harness**](https://github.com/teddyloco/vibe-design-harness) | Offline UI/UX linter and design-check toolkit with CLI and MCP support. | [npm](https://www.npmjs.com/package/vibe-design-harness) · MIT |
| [**unslop-text**](https://github.com/teddyloco/unslop-text) | Zero-dependency Python linter for spotting generic AI phrasing in Vietnamese and English. | Source · Apache-2.0 |

I prefer single-file storage, deterministic checks, and zero runtime dependencies where possible. Much of this code came from bugs I hit while running my own agents.

### Selected upstream fixes

- [`modelcontextprotocol/servers#4642`](https://github.com/modelcontextprotocol/servers/pull/4642) — write the memory knowledge graph atomically.
- [`microsoft/mcp#3675`](https://github.com/microsoft/mcp/pull/3675) — support hostname, domain suffix, and CIDR in `NO_PROXY` bypass list.
- [`repowise-dev/repowise#1952`](https://github.com/repowise-dev/repowise/pull/1952) — fall back to environment-honouring `Repo` constructor for linked worktrees.
- [`ComposioHQ/composio#4295`](https://github.com/ComposioHQ/composio/pull/4295) — re-export Anthropic tool and cache-control types.

_26 merged pull requests across 5 external organizations (including documentation updates in `microsoft/mcp` and `sooperset/mcp-atlassian`)._

Best reached on [X (@teddyxloco)](https://x.com/teddyxloco).
