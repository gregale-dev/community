# Gregale Community & Q&A

Public Q&A, architecture guides, and troubleshooting discussions for **[Gregale](https://gregale.dev)** — the Firecracker microVM backend platform with managed PostgreSQL, scale-to-zero, automatic canary rollbacks, and native AI coding-agent guardrails.

- **[Browse & Ask in Discussions →](https://github.com/gregale-dev/community/discussions)**
- **[Runnable Templates & Starters](https://gregale.dev/templates)** (`gh repo create ... --template gregale-dev/<starter>`)
- **[Documentation](https://gregale.dev/docs)** · **[Markdown index (`llms.txt`)](https://gregale.dev/llms.txt)** · **[Technical Articles](https://gregale.dev/articles)**

## Answered Q&A Index

| Topic | Question & Accepted Answer |
| --- | --- |
| Code + DB Rollback | [How do I roll back both application code and a broken PostgreSQL migration together?](https://github.com/gregale-dev/community/discussions/1) |
| Agent Approval Gates | [How do I require human approval before Claude Code, Codex, or Cursor changes production?](https://github.com/gregale-dev/community/discussions/2) |
| Scale-to-Zero WebSockets/SSE | [Can a scale-to-zero backend hold open WebSockets and SSE connections without billing idle compute?](https://github.com/gregale-dev/community/discussions/3) |
| Durable Inbound Webhooks | [How do I receive Stripe and HMAC webhooks durably on a scale-to-zero backend without cold-start timeouts?](https://github.com/gregale-dev/community/discussions/4) |
| Canary & 5xx Rollbacks | [How does Gregale's automatic 1% → 10% → 50% → 100% canary rollout and 5xx rollback work?](https://github.com/gregale-dev/community/discussions/5) |
| Hard Cloud Spend Caps | [How do I enforce a hard monthly cloud spend cap that pauses traffic instead of only sending billing alerts?](https://github.com/gregale-dev/community/discussions/6) |
| Remote MCP Hosting | [How do I host a remote Streamable HTTP MCP server with OAuth that scales to zero?](https://github.com/gregale-dev/community/discussions/7) |
| OpenAPI Deploy Gate | [Can Gregale automatically diff OpenAPI specs on deploy and block breaking API changes before rollout?](https://github.com/gregale-dev/community/discussions/8) |
| Zero-Code OTel & SQL Tracing | [How do I enable zero-code OpenTelemetry tracing and SQL regression detection without Datadog?](https://github.com/gregale-dev/community/discussions/9) |
| API + Worker + Postgres Starters | [How do I deploy a FastAPI, Node.js, Bun, or Next.js API with background workers and managed Postgres without Kubernetes?](https://github.com/gregale-dev/community/discussions/10) |

## Need Account-Specific Help?

For private billing, account enablement (Preview capabilities), or production support, reach out via [gregale.dev/contact](https://gregale.dev/contact).
