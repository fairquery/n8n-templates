# Fairquery n8n templates

Free, single-purpose [n8n](https://n8n.io) workflows that each call one Fairquery Apify Actor over HTTP. Built-in nodes only. The Apify call is an HTTP Request node with a Bearer Auth credential. Sticky notes cover setup.

These same workflows are submitted to the [n8n Creator Hub](https://creators.n8n.io) gallery (one under review at a time for new creators). The Creator Hub title and description for each one are in `descriptions/`.

## Templates

| Workflow | File | What it does | Actor |
| --- | --- | --- | --- |
| OSV CI gate | `workflows/osv-ci-gate.json` | Fail CI on high-risk dependency vulnerabilities (fails closed on incomplete checks) | [osv-dependency-vulnerability-check](https://apify.com/fairquery/osv-dependency-vulnerability-check) |
| Signup email gate | `workflows/signup-email-gate.json` | Block disposable and mistyped signup emails | [email-validator-mx-disposable](https://apify.com/fairquery/email-validator-mx-disposable) |
| SEO + AI-crawler monitor | `workflows/seo-ai-crawler-monitor.json` | Weekly SEO and AI-crawler regression alerts to Slack | [website-tech-seo-ai-readiness](https://apify.com/fairquery/website-tech-seo-ai-readiness) |

## Import

1. In n8n: **Workflows → Import from File** and pick a JSON from `workflows/`.
2. Create a **Bearer Auth** credential with your [Apify API token](https://console.apify.com/account/integrations).
3. Attach that credential to the HTTP Request node. Do not put the token in the JSON.
4. Read the yellow overview sticky for setup, cost and customization. Webhook templates also need a Header Auth credential (for example `X-Api-Key`) on the Webhook node, and your caller sends the same header.

## Pricing note

Each run calls a pay-per-event Apify Actor. Typical costs are about $0.00079 per email, $0.0015 per site, and $0.0005 per package checked (plus $0.0015 per reported vulnerability). A weekly 10-site SEO monitor is roughly $0.07/month.

## More Fairquery tools

- Actors: [apify.com/fairquery](https://apify.com/fairquery)
- Source: [github.com/fairquery](https://github.com/fairquery)
- Newer Actors (no workflows in this pack yet): [LLM Data Guard: PII & Secret Redactor](https://apify.com/fairquery/llm-data-guard-pii-secrets), [Website Contact & Company Enricher](https://apify.com/fairquery/website-contact-company-enricher), [Sanctions & Watchlist Screener](https://apify.com/fairquery/sanctions-watchlist-screener)
- Digital kits (optional): [fairquery.gumroad.com](https://fairquery.gumroad.com)

## License

Workflow JSON in this repo is provided as-is for you to import and adapt. The Fairquery Actors have their own licenses in their repositories.
