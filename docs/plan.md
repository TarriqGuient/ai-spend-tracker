# AI Spend Tracker — Long-term plan

## Idea in one line
A simple dashboard for SMBs to see AI spend by model, team, and project, with budget alerts and a plain-English weekly summary.

## Target customer
5–50 person SMBs, owner or ops manager, using ChatGPT / Claude / Bedrock, spending $500–$5,000/mo on AI, no FinOps person, no engineering team.

## MVP scope
- CSV upload from OpenAI, Anthropic, Bedrock
- Dashboard: cost by model, team, project
- Budget alerts by email at 80% and 100%
- Weekly summary in plain English

Out of scope for v1: live API keys, request blocking, SSO, GPU tracking, enterprise allocation.

## Stack and costs
- Claude Pro $20/mo (building), Zapier/Make not needed for the tool itself
- Hosting: Vercel (free tier to start), Supabase, Stripe
- Running cost while small: ~$20–$60/mo + Claude API usage

## Pricing (planned, not published)
- Starter $25/mo
- Pro $49/mo with live connectors

Math for a $1,550/mo gap: 62 users at $25, or 32 users at $49.

## Phases and gates
1. Validate Dec 2026–Jan 2027, 30 min/week — 5 chats, need 3+ to say they'd pay $25/mo
2. MVP Feb–Mar 2027, 2–3 hrs/week — CSV only
3. Beta Spring 2027 — free for 3–5 S.Y.T. contacts
4. Charge — $25 / $49 tiers

## Priority
Long-term, alongside other work. Full-time job search first. S.Y.T. closes the $1,550/mo income-target gap now. Tracker capped at 30 min/week to validate, 2 hrs/week max overall.
