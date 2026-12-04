---
name: ad-creative-testing
description: Plan, structure, and read paid social and search ad creative tests, covering angle and hook matrices, test budgets, naming conventions, metrics like hook rate, hold rate, CTR, CPA, and ROAS, and iterate-or-kill decisions. Use when the user wants to test ad creatives or UGC on Meta, TikTok, YouTube, or Google, diagnose creative fatigue, or build a creative testing roadmap.
metadata:
  origin: ECC
---

# Ad Creative Testing

Find winning ads by testing one variable at a time with enough spend to learn, then iterating on what the data says.

## When to Activate

- planning a creative test for Meta, TikTok, YouTube, Google, or LinkedIn ads
- deciding which UGC videos, hooks, or angles to launch first
- reading results and deciding what to scale, iterate, or kill
- diagnosing creative fatigue or rising CPA
- setting up naming conventions and a creative test log

## Non-Negotiables

1. Test one variable per test: angle, hook, format, creator, offer, or landing page.
2. Write the hypothesis before launching: "We believe [change] will improve [metric] because [insight]."
3. Set the decision rule and minimum spend before seeing results.
4. Judge creatives on the metric that matches the funnel stage, not on vanity metrics.
5. Log every test, winner or loser. The log is the asset.
6. Never change budget, audience, and creative at the same time.

## Testing Hierarchy

Test bigger levers first. Small tweaks on a weak angle waste budget.

1. **Angle / message**: which problem, desire, or objection resonates
2. **Format**: UGC talking head, demo, static, carousel, founder video, meme
3. **Hook**: first 3 seconds or headline
4. **Creator / talent**: who delivers it
5. **Body and CTA**: proof sections, offer framing, button text
6. **Landing page match**: message continuity from ad to page

## Test Design

### Creative Matrix

Build variants as a matrix, not one-offs:

| | Hook A (result) | Hook B (callout) | Hook C (objection) |
| --- | --- | --- | --- |
| Angle 1 | 1A | 1B | 1C |
| Angle 2 | 2A | 2B | 2C |

Phase 1 tests angles with one strong hook each. Phase 2 tests hooks on the winning angle.

### Budget and Duration

- give each variant enough spend to collect a meaningful number of conversions or, for upper-funnel tests, enough impressions to read hook and hold rates
- a practical floor many teams use is spend of 1-3x the target CPA per variant before judging conversion metrics
- run at least a few days to cover daily variance; avoid judging on the first 24 hours
- keep audience and placement settings constant within a test

These are starting heuristics. Adjust to the account's volume and statistical needs.

### Naming Convention

```text
[date]_[angle]_[format]_[hook]_[creator]_[version]
2026-03-14_price-objection_ugc-talking_hookC_maya_v1
```

Consistent names make results sortable without opening each ad.

## Metrics by Stage

| Metric | Formula | Tells you |
| --- | --- | --- |
| Hook rate (thumb-stop) | 3-second views / impressions | Does the opening stop the scroll? |
| Hold rate | ThruPlays or 15s views / 3s views | Does the body keep attention? |
| CTR (link) | link clicks / impressions | Does the message drive action? |
| CPC | spend / link clicks | Cost of traffic |
| CVR | conversions / link clicks | Does the page match the ad promise? |
| CPA | spend / conversions | Cost to acquire |
| ROAS | revenue / spend | Return on spend |
| Frequency | impressions / reach | Fatigue risk |

## Diagnosis Guide

| Symptom | Likely cause | Next test |
| --- | --- | --- |
| low hook rate | weak opening | new hooks, same body |
| good hook, low hold | body loses attention | tighten proof, faster pacing |
| good hold, low CTR | weak CTA or offer | new CTA or offer framing |
| good CTR, low CVR | ad-page mismatch or page issue | align landing page message |
| CPA rising, frequency high | creative fatigue | new hooks or fresh creators on winning angle |

## Decision Rules

Write them before launch, for example:

- **Scale**: CPA at or below target after minimum spend, with stable results across days
- **Iterate**: one metric strong, another weak; keep the strong part, test the weak one
- **Kill**: minimum spend reached with CPA well above target and no strong leading metric

## Test Log Template

```markdown
| Test ID | Date | Hypothesis | Variable | Variants | Spend | Primary metric | Result | Decision | Learning |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
```

Summarize learnings monthly into an "angles that work" list and feed it back to `ugc-creator-brief`.

## Anti-Patterns

| Anti-pattern | Fix |
| --- | --- |
| changing several variables at once | isolate one variable |
| killing ads after a few hours | respect minimum spend and duration |
| picking winners by likes or comments | use the stage-appropriate metric |
| endless hook tweaks on a losing angle | go back up the hierarchy |
| no naming convention | adopt one before launch |
| scaling a winner by 5x budget overnight | scale gradually and watch CPA |
| no record of losing tests | log everything |

## Quality Gate

- hypothesis, variable, decision rule, and minimum spend written before launch
- naming convention applied to every variant
- results read on the right metric for the funnel stage
- learning recorded and next test proposed

## Related Skills

- `ugc-video-scripts` and `ugc-creator-brief` for producing the next variants
- `customer-voice-mining` for new angles
- `marketing-campaign` for campaign-level planning
- `benchmark-methodology` for rigor in comparisons
