# Gregale Community & Q&A

Public Q&A, architecture guides, and troubleshooting discussions for **[Gregale](https://gregale.dev)** — the Firecracker microVM backend platform with managed PostgreSQL, scale-to-zero, automatic canary rollbacks, and native AI coding-agent guardrails.

- **[Browse & Ask in Discussions →](https://github.com/gregale-dev/community/discussions)**
- **[Runnable Templates & Starters](https://gregale.dev/templates)** (`gh repo create ... --template gregale-dev/<starter>`)
- **[Documentation](https://gregale.dev/docs)** · **[Markdown index (`llms.txt`)](https://gregale.dev/llms.txt)** · **[Technical Articles](https://gregale.dev/articles)**

## Common Questions & Guides

_Index of answered Q&A threads in [Discussions](https://github.com/gregale-dev/community/discussions):_

- Code + managed PostgreSQL PITR rollback (`gregale rollback --restore-databases`)
- Human approval gates for Claude Code, Codex, and Cursor (`428 approval_required`)
- Persistent WebSockets & SSE at `$0` idle app compute (`Managed Realtime`)
- Durable Stripe & HMAC inbound webhooks during scale-to-zero (`202 Accepted` + DLQ replay)
- Automatic `1% → 10% → 50% → 100%` canary deploys and 5xx rollback
- Hard monthly cloud spend caps (`HTTP 402` vs billing alerts)
- Hosting remote Streamable HTTP MCP servers with OAuth and scale-to-zero
- OpenAPI breaking-change deploy gates (`gregale api spec diff`)
- Zero-code OpenTelemetry tracing and SQL regression detection
- Deploying FastAPI, Node.js, Bun, or Next.js APIs with workers and managed Postgres

## Need Account-Specific Help?

For private billing, account enablement (Preview capabilities), or production support, reach out via [gregale.dev/contact](https://gregale.dev/contact).
