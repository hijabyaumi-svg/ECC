---
name: ugc-creator-brief
description: Plan and run user-generated content (UGC) programs end to end, including creator selection, product seeding, creator briefs, usage rights, paid-ad whitelisting, disclosure, and review rounds. Use when the user wants to brief UGC creators, source customer or creator videos for ads or organic social, or set up a repeatable UGC pipeline.
metadata:
  origin: ECC
---

# UGC Creator Brief

Get authentic, usable creator content on the first round by briefing the outcome and the constraints, not by scripting every word.

## When to Activate

- writing a brief for UGC creators, micro-influencers, or customers recording testimonials
- planning a UGC batch for paid social (Meta, TikTok, YouTube Shorts) or organic channels
- choosing between creators, deciding deliverables, or pricing a UGC order
- defining usage rights, whitelisting / Spark Ads access, and disclosure requirements
- reviewing submitted UGC and writing revision notes
- turning ad-hoc creator requests into a repeatable pipeline

## Non-Negotiables

1. Brief the problem, the proof, and the must-say facts. Leave delivery to the creator.
2. Every claim a creator makes must be true, supportable, and approved in the brief.
3. Paid partnerships are disclosed. No exceptions for "it looks more organic without it".
4. Usage rights, duration, and channels are written down before production starts.
5. One brief tests one angle. Several angles means several briefs or clearly labelled variants.
6. Never fabricate testimonials, results, or customer identities.

## Program Workflow

### Phase 1: Define the Job

Answer before writing the brief:

- **Goal**: paid ad creative, organic social, product page video, or review/testimonial library
- **Audience**: who should watch it and what they already believe
- **Angle**: the single problem, desire, or objection this batch addresses (pull it from `customer-voice-mining` when available)
- **Proof**: what the creator will show on camera (unboxing, before/after, live demo, side-by-side)
- **Volume**: number of creators x concepts x hooks per concept
- **Success metric**: hook rate, hold rate, CTR, CPA, or qualitative approval

### Phase 2: Creator Selection

Score each candidate on:

| Criterion | What to check |
| --- | --- |
| Audience fit | Does the creator look and talk like the buyer? |
| On-camera skill | First 3 seconds of their past videos: do they stop the scroll? |
| Product truth | Can they genuinely use the product (skin type, device, use case)? |
| Brand safety | Scan recent content for conflicts, competitor deals, risky topics |
| Reliability | Turnaround history, revision responsiveness |
| Rights flexibility | Willing to grant paid usage and whitelisting? |

Mix creator types: real customers (highest trust), niche micro-creators (relatability), and professional UGC creators (speed and polish).

### Phase 3: Write the Brief

Use the brief template below. Keep it to one page. Creators skim.

### Phase 4: Seeding and Logistics

- ship product early enough for real usage (skincare and fitness need days or weeks, not hours)
- include a written usage guide, not just the box
- confirm delivery date, file specs, and payment terms in writing

### Phase 5: Review and Revisions

- review against the brief checklist, not personal taste
- limit to one consolidated revision round per video; list every note at once
- reject anything with false or unapproved claims, regardless of performance potential

### Phase 6: Handoff

- rename files with a consistent convention: `brand_creator_concept_hook-##_v#.mp4`
- log rights expiry dates in a tracker
- send top performers to `ad-creative-testing` for structured testing

## Brief Template

```markdown
# UGC Brief: [Product] - [Angle name]

## About the product (2-3 sentences, plain language)

## Who you are talking to
[Audience in one line + the frustration they have today]

## The one idea
[Single sentence the viewer should walk away with]

## Must show on camera
- [Specific action, e.g. "apply on half your face, show both halves in daylight"]
- [Product in hand, label visible at least once]

## Must say (facts, verbatim or close)
- [Approved claim 1 with substantiation source noted internally]
- [Offer / price / CTA if required]

## Do NOT say or show
- [Unapproved claims: medical, "best", "guaranteed", competitor names]
- [Off-brand settings, music with copyright issues]

## Hook ideas (pick or write your own)
1. [Problem hook]
2. [Result-first hook]
3. [Objection hook]

## Deliverables
- [N] videos, [length] seconds, 9:16, 1080x1920, no burned-in captions
- [N] alternate hooks per video (first 3-5 seconds only)
- raw B-roll clips: [list]

## Disclosure
Use the platform's paid-partnership label and say or caption #ad / sponsored as required.

## Rights and timing
Usage: [organic / paid], channels: [list], duration: [months], whitelisting: [yes/no]
Draft due: [date] | Revisions: 1 round | Payment: [terms]
```

## Usage Rights Checklist

- [ ] organic repost rights (brand accounts)
- [ ] paid usage rights with explicit channel list and duration
- [ ] whitelisting / Spark Ads / partnership ads access and its duration
- [ ] right to edit, cut, and add captions or music
- [ ] raw footage ownership
- [ ] exclusivity window (no competitor content for N days), if paid for
- [ ] renewal terms and price

## Disclosure Rules

- follow the advertising regulator where the content runs (for example FTC in the US, ASA/CAP in the UK, and local consumer-protection rules elsewhere)
- use native platform branded-content tools when available
- disclosure must be visible without clicking "more"
- gifted product also counts as a material connection in most jurisdictions

Disclosure rules change. Check the current guidance for the target market before launch.

## Anti-Patterns

| Anti-pattern | Fix |
| --- | --- |
| word-for-word scripts read off-camera | give talking points and let creators speak naturally |
| brief lists ten benefits | pick one idea per brief |
| no rights terms until after delivery | agree rights before production |
| "make it go viral" as the goal | define the metric and the angle |
| creators who never used the product | seed early and require real use |
| hiding the sponsorship to look organic | disclose; trust is the asset |
| editing a creator's claim into something they did not say | re-record or drop the clip |

## Quality Gate

Before sending a brief:

- the one idea fits in one sentence
- every "must say" claim is approved and substantiated
- deliverables include file specs and alternate hooks
- rights, disclosure, and deadlines are explicit

Before approving content:

- hook lands in the first 3 seconds without sound
- product is visible and used, not just held
- no prohibited claims, no missing disclosure
- audio is clear; captions can be added in post

## Related Skills

- `ugc-video-scripts` for hook banks and script structures to include in briefs
- `customer-voice-mining` for angles and real customer language
- `ad-creative-testing` for testing the delivered videos
- `brand-voice` for tone guardrails
- `short-video-distribution` for organic publishing
