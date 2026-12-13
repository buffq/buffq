# buffq

**Pure-HTTP Data Engineering · Model Context Protocol (MCP) Servers & UI Apps · Lightweight Node.js Systems**

Building fast, dependency-minimal open-source tooling for structured data extraction, AI agent protocols, and automated operational workflows.

---

## Featured Open-Source Projects

| Project | Description | Highlights |
| :--- | :--- | :--- |
| [**`buffq/prediction-markets-mcp`**](https://github.com/buffq/prediction-markets-mcp) | Pure-HTTP Polymarket & Kalshi prediction markets CLI, ESM SDK, and zero-key local MCP server (`npx -y @buffq/prediction-markets-mcp serve`). | Published on [npm](https://www.npmjs.com/package/@buffq/prediction-markets-mcp) · Zero WAF Gamma/CLOB & Kalshi v2 APIs · 129 offline tests · unified L2 orderbooks & `$1k` slippage · deterministic cross-venue arbitrage spread radar · < 150 MB RSS |
| [**`buffq/substack-mcp`**](https://github.com/buffq/substack-mcp) | Pure-HTTP Substack newsletters, full Markdown posts, comments & 35 category leaderboards CLI, ESM SDK, and zero-key local MCP server (`npx -y @buffq/substack-mcp serve`). | Published on [npm](https://www.npmjs.com/package/@buffq/substack-mcp) · Zero WAF cursor-paginated JSON APIs · 116 offline tests · streaming `htmlparser2` Markdown + outbound links · SSRF-hardened custom domain support · ~90 MB RSS |
| [**`buffq/ats-jobs-mcp`**](https://github.com/buffq/ats-jobs-mcp) | Pure-HTTP Greenhouse, Lever & Ashby ATS jobs CLI, ESM SDK, and zero-key local MCP server across 166 verified AI/tech companies (`npx -y @buffq/ats-jobs-mcp serve`). | Published on [npm](https://www.npmjs.com/package/@buffq/ats-jobs-mcp) · Zero WAF official JSON APIs · 190 offline tests · salary/equity extraction & P25/P50/P75 benchmarks · < 170 MB RSS |
| [**`buffq/luma-mcp`**](https://github.com/buffq/luma-mcp) | Pure-HTTP Luma (`lu.ma` / `luma.com`) event & organizer CLI, ESM SDK, and zero-key local MCP server (`npx -y @buffq/luma-mcp serve`). | Published on [npm](https://www.npmjs.com/package/@buffq/luma-mcp) · 78 MB peak RAM · 180 offline tests · streaming HTML email hygiene · ProseMirror AST walker |
| [**`buffq/mcp-app-dashboard-starter`**](https://github.com/buffq/mcp-app-dashboard-starter) | Zero-framework, single-file `SEP-1865` MCP App UI starter for interactive host-embedded telemetry dashboards. | Single-file `esbuild` bundle · pure SVG charts · dark/light host theme sync · multi-tier fallback telemetry |
| [**`buffq/clearbid-toolkit`**](https://github.com/buffq/clearbid-toolkit) | Zero-dependency stdio MCP server, deterministic procurement Bid/No-Go scoring engine, auction Buyer's Premium arbitrage math & n8n workflow templates. | Zero npm dependencies · offline RFP & ROI calculators · 7-tool JSON-RPC 2.0 MCP server · 5 n8n JSON pipelines |

---

## Engineering Focus

- **Pure-HTTP streaming over headless browser bloat** — Direct JSON/HTML ingestion with bounded concurrency, streaming parsers (`htmlparser2`), and V8 heap governance instead of multi-gigabyte Chromium containers.
- **Deterministic `node:test` verification** — Offline fixture-driven unit suites (150+ tests), strict schema boundaries, and CI verification across Node.js 20 & 22 LTS.
- **Zero-dependency protocol implementations** — Raw JSON-RPC 2.0 stdio MCP servers and zero-framework, CSP-safe single-file `SEP-1865` MCP App UIs built for low startup latency and clean portability.
- **Open-Core architecture** — Core extraction engines, deterministic scoring/pricing math, CLIs, SDKs, and local MCP servers run 100% offline with zero vendor lock-in; hosted cloud execution stays strictly opt-in.

---

## Links

- **Technical Writing:** [DEV.to (`@clearbid`)](https://dev.to/clearbid)
- **Workflow Engineering:** [n8n Community (`@buffq`)](https://community.n8n.io/u/buffq)
- **Optional Hosted Cloud Actors:** [Apify Store (`clearbid-data`)](https://apify.com/clearbid-data)
