---
title: Brand hires or re-titles for AI search
description: A company posting a GEO / AI-search / answer-engine role has named the problem, funded it and given it an owner.
confidence: hypothesis
---

## Source

Job boards, read programmatically: the company's own ATS (Ashby, Greenhouse,
Lever, SmartRecruiters board APIs) first, aggregators only as discovery.

## Definition

_Operational. How to detect this signal programmatically._

Fire when a company in `[[icp/brands-with-ai-search-exposure]]` publishes a role
whose title or description matches:

- Title contains: `AI search`, `GEO`, `generative engine optimi`, `answer engine`,
  `LLM visibility`, `AI visibility`
- Or an SEO/organic title whose body mentions ChatGPT, Gemini, Claude, Perplexity
  or AI Overviews

Read the date from the employer's own board, never the aggregator. Aggregator
"created" dates are re-crawl dates and run months behind the real posting date -
a mistake that silently poisons any freshness filter built on them.

Dedupe by company plus title. Hold the signal 60 days from the employer-board
posting date, then expire it.

## Weight

medium

Rationale for not claiming high: it evidences budget and ownership, which is
more than intent data gives you, but says nothing about timing or authority.
A posted role can sit unfilled for a quarter.

## ICP fit

- `[[icp/brands-with-ai-search-exposure]]`

## Recommended play

- `[[motion/enrich-brands-hiring-for-ai-search]]` - scores and enriches first
- `[[motion/outreach-the-answer-they-dont-own]]` - touches the buyer once enriched

## Why it matters

Hiring is the most expensive thing an organisation can do about a problem. A
funded, titled role means the problem survived a headcount conversation - a far
stronger commitment than a whitepaper download. It also hands you the buyer: the
hiring manager on that requisition owns the number.

## False positives

- **Agencies and consultancies** hiring to sell the service onward. Different
  buyer, different economics - filter them out
- **Keyword-stuffed generalist posts** that list every buzzword without funding
  any of them
- **Backfills** re-advertising an existing seat; nothing new was funded
- **Stale reposts.** Watch the employer-board `first_published` date, not
  `updated_at` - boards touch old records routinely
- Already-a-customer. Check CRM before the signal reaches a rep
