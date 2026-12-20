# Self-Hosted n8n + PostgreSQL 16 + Caddy Auto-HTTPS Starter (Lite)

[![Self-Host n8n Save 90% vs Zapier](https://costopslab.com/badges/n8n-vs-zapier.svg)](https://costopslab.com/calculators/automation-cost/)
[![CostOpsLab Live LLM Prices](https://costopslab.com/badges/models-tracked.svg)](https://costopslab.com/)

Minimal, production-oriented Docker Compose template to self-host [n8n](https://n8n.io/) on a $5–$6/month VPS with **PostgreSQL 16** (instead of SQLite) and **Caddy 2 automatic Let's Encrypt HTTPS**.

> **Benchmark your migration savings first:** Use the free interactive **[Zapier vs Make vs Self-Hosted n8n Cost Calculator](https://costopslab.com/calculators/automation-cost/)** or compare **[470+ Live LLM API Prices](https://costopslab.com/)** on [CostOpsLab](https://costopslab.com/).

## Why Self-Host n8n?

Per-task and per-credit automation platforms scale steeply on multi-step workflows:

| Monthly Workflow Runs (×6 Steps) | Zapier | Make.com | n8n Cloud | Self-Hosted n8n (VPS) |
| :--- | ---: | ---: | ---: | ---: |
| **2,500 runs / mo** | $154.50/mo | $18.82/mo | $24.00/mo | **$6.00/mo** |
| **15,000 runs / mo** | $598.50/mo | $116.47/mo | $150.00/mo | **$6.00/mo** |
| **50,000 runs / mo** | $1,998.50/mo | $222.35/mo | $150.00/mo | **$6.00/mo** |

*(Simulate your exact step count and volume live at [costopslab.com/calculators/automation-cost](https://costopslab.com/calculators/automation-cost/).)*

## 5-Minute Quickstart

1. Provision any Ubuntu 24.04 VPS (2 vCPU / 4 GB RAM recommended) and point an `A` DNS record (`n8n.yourdomain.com`) to your server IP.
2. Install Docker:
   ```bash
   curl -fsSL https://get.docker.com | sh
   ```
3. Clone this repository and configure secrets:
   ```bash
   git clone https://github.com/leozhou8966-tech/n8n-docker-caddy-starter.git
   cd n8n-docker-caddy-starter
   cp .env.example .env
   nano .env
   ```
4. Launch the stack:
   ```bash
   docker compose up -d
   ```
5. Open `https://n8n.yourdomain.com` — Caddy issues and renews your TLS certificate automatically.

## Helpful Free Tools (Updated Daily)
- **[Live LLM API Cost Calculator (470+ Models)](https://costopslab.com/)** — Includes prompt-caching discount sliders
- **[Open-Source Daily LLM Pricing CSV/JSON Repo](https://github.com/leozhou8966-tech/llm-api-pricing-live)** — Auto-updated daily Markdown/CSV/JSON tracker across 470+ models
- **[Cheapest LLM APIs Live Ranking](https://costopslab.com/guides/cheapest-llm-apis-live-ranking/)** — Auto-ranked daily
- **[AI Voice Agent Cost Estimator](https://costopslab.com/calculators/ai-voice-agent-cost/)** — ElevenLabs + STT + LLM + Telephony
- **[Verified Open-Source MCP Server Directory](https://costopslab.com/mcp-directory/)** — Top 50 npm MCP packages ranked daily

## Notes & Optional Extras
- **When not to self-host:** If you run fewer than ~1,000 workflows/month and don't want to patch a Linux VPS, Make.com's free or $10/mo starter plan is simpler.
- **Optional paid starter kits:** This free MIT repo gives you the clean Docker + PostgreSQL + Caddy baseline. If you prefer not to write your own daily encrypted Postgres backup cron (14-day retention), Cloudflare Worker API spend-cap guard, and operational n8n workflows from scratch, the full bundles are available at **[costopslab.com/packs](https://costopslab.com/packs/)**.

## License
MIT
