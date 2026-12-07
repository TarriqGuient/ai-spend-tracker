# AI Spend Tracker

A simple, no-code FinOps tool for small businesses to see what they're spending on AI — by model, team, and project — and get alerted before the bill spikes.

Built by Tarriq Guient ([@TarriqGuient](https://github.com/TarriqGuient)) — FinOps Certified Practitioner, AWS Solutions Architect Associate, AWS AI Practitioner. Founder of S.Y.T. — See Your Tangibles LLC (sytfinops.com).

## The problem

AI spend is exploding, but visibility hasn't caught up.

- Gartner forecasts worldwide AI spending at $2.59 trillion in 2026, up 47% year over year.
- 79% of enterprises had AI cost overruns in the past 12 months, and only 26% have full, real-time visibility into AI costs.
- 98% of FinOps practitioners now manage AI costs, up from 31% in 2024.

For a 5- to 50-person SMB spending $500–$5,000/month on ChatGPT, Claude, and Amazon Bedrock, there is no simple answer to: "What did we spend, on what model, for which team, and was it worth it?"

Enterprise tools (CloudZero, Finout, PointFive) start around $1,000–$1,500/month and are built for large cloud bills. Developer tools (Helicone, Langfuse, Portkey) need code / a proxy / SDK. Native dashboards only show one provider at a time.

## Who it's for

- SMB owners / ops managers with no FinOps person and no engineering team
- Teams using OpenAI, Anthropic, and Amazon Bedrock
- Monthly AI spend: $500–$5,000 to start

## What it does (MVP)

1. Upload a CSV export from OpenAI / Anthropic / Bedrock — no API keys, no code in v1
2. See cost by model, team, and project in plain English
3. Set a monthly budget and get an email alert at 80% and 100%
4. Get a weekly summary: what changed, what drove it, what to check next

## What it does NOT do (v1)

- No live API connections, no storing API keys
- No blocking requests, no auto-optimization
- No enterprise SSO, multi-cloud allocation, or GPU tracking

Those come later, only if validation proves them out. See `docs/growth-map.md`.

## Tech stack (planned)

- Frontend / hosting: Next.js on Vercel
- Data / auth: Supabase
- Payments: Stripe
- AI summaries: Claude API
- Build approach: Built with Claude Code, in small increments

## Roadmap

- **Phase 1 — Validate (Dec 2026–Jan 2027):** 5 customer chats, 30 min/week. Go / no-go: 3+ SMBs say they'd pay $25/mo.
- **Phase 2 — MVP (Feb–Mar 2027):** CSV upload, dashboard, budget alerts. 2–3 hrs/week.
- **Phase 3 — Beta (Spring 2027):** Free beta with 3–5 S.Y.T. contacts.
- **Phase 4 — Charge:** $25/mo Starter, $49/mo Pro with live connectors.

Full plan, competitor scan, and growth map are in `docs/`.

## Pricing (planned)

- Starter: $25/mo — CSV upload, dashboard, budget alerts
- Pro: $49/mo — live OpenAI / Anthropic / Bedrock connectors, team showback

To close a $1,550/mo gap: 62 users at $25, or 32 users at $49.

## Status

Long-term project, alongside full-time job search and S.Y.T. — See Your Tangibles LLC. Job search first, S.Y.T. to close the income gap now, tracker built slowly in the background.

## Related

- S.Y.T. website: https://sytfinops.com
- S.Y.T. LinkedIn: https://linkedin.com/company/sytfinops

## License

MIT — see `LICENSE`.
