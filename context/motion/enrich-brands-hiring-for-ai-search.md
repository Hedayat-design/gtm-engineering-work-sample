---
title: Enrich brands hiring for AI search
description: Turn the hiring signal into a scored, deduped, rep-ready row with the hiring manager attached. No outbound touch.
kind: enrichment
---

## Serves

Feeding the outbound motion a queue it can trust, so reps spend their time on
conversations rather than on list hygiene.

## Trigger

- `[[signal/brand-hires-for-ai-search]]`

## Audience

- `[[icp/brands-with-ai-search-exposure]]`
- `[[persona/head-of-organic-growth]]`

## Channel

None. This motion writes data, it does not touch a prospect.

## Sequence

1. Watch the ATS board APIs for matching postings; capture the employer-board
   posting date as the signal timestamp
2. Resolve the posting to a company record; drop agencies, consultancies and
   staffing firms
3. Check ICP fit on headcount, geo and whether an SEO suite is in the tech stack
4. Find the likely owner - the senior-most organic/SEO/growth title at that
   company - and verify a work email
5. Suppress anything already in CRM as an open opportunity or customer
6. Score and write the row, carrying the posting URL and date as evidence so a
   rep can see why it surfaced
7. Expire rows 60 days after the posting date

## Proof

Not applicable. This motion sends nothing, so it cites no claims.

## Success metric

Set in advance: **70% of written rows accepted by a rep as worth a touch**, with
under 5% suppression errors (nobody contacted who is already a customer). Below
that, the fit filter in step 3 is wrong, not the signal.

## Owner

Revenue Operations.

## Implementation

`infra/` - to be authored as a `definePlay` watching the job-posting model.
Not yet built; this file is the specification it will be built against.
