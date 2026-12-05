---
title: "Outreach: the answer they don't own"
description: Open with one prompt in the prospect's category where a named competitor is recommended and they are absent. Evidence first, product second.
kind: outreach
hypothesis:
  segment: Head of Organic Growth / SEO at brands with AI-search exposure that posted an AI-search or GEO role in the last 60 days
  angle: One specific prompt in your category recommends a named competitor and does not mention you - here it is
  trigger: signal/brand-hires-for-ai-search, enriched and rep-accepted
  expected_reply_rate: 12%
---

## Serves

Pipeline from a buyer who has already been handed the problem, reached while the
requisition is still open.

## Trigger

Rows accepted from `[[motion/enrich-brands-hiring-for-ai-search]]`. The signal
itself is still `confidence: hypothesis`, so it is named here as the queue this
motion consumes, not cited as a claim to a prospect.

## Audience

- `[[persona/head-of-organic-growth]]`
- `[[icp/brands-with-ai-search-exposure]]`

## Channel

Email first, LinkedIn as the second touch - the persona lives there and the
category argument is already being had in public.

## Sequence

1. **Day 0, email.** Subject names their category, not the product. Body is one
   real prompt, the answer it returns, the competitor named in it, and the fact
   they are absent. One question: is that the answer you expected? No pitch,
   no deck, no calendar link
2. **Day 3, LinkedIn.** Connect without a pitch. If they engaged with the
   evidence, offer the ten-prompt read described in
   `[[objection/already-tracked-in-our-seo-suite]]`
3. **Day 7, email.** Widen from one prompt to share-of-answer across their three
   named competitors. Still no product tour
4. **Day 14, close the loop.** One line, easy to decline, leaving the
   ten-prompt offer behind. Then stop

Hard rule: the first touch must contain evidence specific to them. Without a
real prompt and a real answer, the sequence does not send - a generic version of
this email is indistinguishable from the rest of their inbox.

## Proof

_Validated or proven only, for outreach._

- `[[proof/peec-ai-public-traction]]`

## Success metric

The bar, set in advance, before any copy exists:

- **12% reply rate** on touch 1, measured over at least 100 sends
- **4% meeting-booked** rate across the full sequence
- Qualitative gate: replies should argue with the evidence ("that prompt isn't
  how our buyers search") rather than ask what the product does. Arguing means
  the evidence landed

Below 6% reply, the angle is wrong, not the volume - rewrite the hypothesis
rather than scaling the send.

## Owner

SDR, with Revenue Operations owning the queue that feeds it.

## Implementation

`infra/` - not yet built. Depends on the enrichment motion landing first and on
the reply-rate bar above being wired to something that can actually measure it.
