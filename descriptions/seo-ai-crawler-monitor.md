## Who it's for
Site owners, marketers and agencies who want to know when a deploy quietly breaks SEO basics or starts blocking AI crawlers such as GPTBot and ClaudeBot.

## How it works
1. Every Monday at 08:00 UTC, one Apify run audits your sites: title, meta description, canonical, H1, Open Graph, structured data, robots.txt rules for AI bots, sitemap and llms.txt.
2. Each site gets an SEO score and an AI-readiness score from 0 to 100.
3. The scores are saved in workflow static data and compared with the previous run.
4. Slack only hears about regressions: a lower score, a new SEO issue, a newly blocked AI crawler, a missing llms.txt, or a site that failed to load. The first run only saves a baseline.

## Setup
1. Add a Bearer Auth credential with your Apify API token to **Audit sites on Apify**.
2. Edit the URL list in **Sites to watch**.
3. Connect Slack in **Post regressions to Slack** and pick a channel.
4. Activate the workflow. n8n saves static data only on production runs, so manual test runs always behave like a first run.

## Requirements
- Apify account. Pay per event: $0.0015 per site per run.
- Slack workspace.

## Example
`• example.com: SEO score 100 -> 61` and `• example.com: llms.txt disappeared`

## How to customize
- Run it daily for important landing pages.
- Send the report by email or Telegram instead of Slack.
