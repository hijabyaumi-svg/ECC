---
name: seo-content-brief
description: Turn a target keyword or topic into a search-intent-driven content brief with SERP analysis, topic cluster placement, outline, entities and questions to cover, internal links, E-E-A-T requirements, and on-page metadata. Use when the user wants to plan or write an SEO article, refresh a decaying page, build a topic cluster, or brief writers for search content.
metadata:
  origin: ECC
---

# SEO Content Brief

Write content that deserves to rank: match the intent, cover what searchers need, and add something the current results do not.

## When to Activate

- planning a new article, guide, comparison, or landing page that should rank
- briefing human or AI writers for search content
- building a pillar page and topic cluster
- refreshing a page that lost rankings or traffic
- reviewing a draft for search intent fit and coverage gaps

Use `seo` for technical audits, structured data, and site-wide fixes. This skill is about the content itself.

## Non-Negotiables

1. Classify search intent before outlining. The format must match what already ranks.
2. Look at the actual current results before writing the brief. Do not guess the SERP.
3. Every brief names an information gain: what this page adds that the top results lack.
4. One page targets one primary intent. Related keywords support it; they do not compete with it.
5. Show first-hand experience and real expertise wherever the topic allows.
6. No keyword stuffing, no AI filler, no padding to hit a word count.

## Workflow

### Step 1: Intent and SERP Analysis

For the primary keyword, record:

- **Intent**: informational, commercial investigation, transactional, or navigational
- **Dominant format**: listicle, how-to, comparison, product page, tool, video
- **Top results**: titles, angle, depth, freshness, and content type of the top 5-10
- **SERP features**: featured snippet, People Also Ask, video, images, local pack, AI overview
- **Gaps**: what is outdated, thin, missing, or wrong in the current results

If live search is unavailable, say so and mark SERP observations as assumptions.

### Step 2: Keyword Set

- one primary keyword
- 3-10 secondary keywords and close variants with the same intent
- question keywords (from PAA, forums, support tickets, `customer-voice-mining`)
- check the site for existing pages targeting the same intent to avoid cannibalization

### Step 3: Cluster Placement

- identify the pillar page this piece belongs to, or whether it is the pillar
- list sibling pages it should link to and receive links from
- confirm it does not duplicate an existing URL; if it does, plan a refresh or consolidation instead

### Step 4: Outline

- H1 that matches intent and includes the primary concept
- H2s that mirror the sub-questions searchers have, in a logical order
- a direct answer near the top for snippet-eligible queries (40-60 words)
- sections for the information gain: original data, examples, screenshots, tests, expert quotes
- entities and terms the page must define or mention to be complete

### Step 5: E-E-A-T Requirements

- who should write or review it and their relevant credential or experience
- first-hand evidence to include (photos, test results, process screenshots, case data)
- sources to cite for factual and YMYL claims
- author bio and last-updated date

### Step 6: On-Page Package

- title tag (about 50-60 chars), meta description (about 120-160 chars)
- URL slug: short, descriptive, no dates unless the content is time-bound
- internal links in and out with suggested anchor text
- image alt text plan
- schema type to hand to `seo` (Article, HowTo only if steps are real, FAQPage only if visible Q&A)

## Brief Template

```markdown
# Content Brief: [Working title]

Primary keyword: ...            Intent: ...         Format: ...
Secondary keywords: ...
Target reader: ...              Funnel stage: ...
Cluster: [pillar URL] | Links to: [...] | Linked from: [...]

## SERP snapshot
| # | Result | Angle | Strength | Weakness |
| --- | --- | --- | --- | --- |

## Information gain
[What we add that the top results do not]

## Outline
H1: ...
- H2: ... (answer: ..., include: ...)
  - H3: ...

## Must cover
Entities/terms: ...
Questions: ...

## Evidence and E-E-A-T
Author/reviewer: ...  First-hand proof: ...  Sources: ...

## On-page
Title: ...  Meta: ...  Slug: ...  Schema: ...

## Do not
- [cannibalizing angles, unsupported claims, competitor brand bidding, etc.]
```

## Content Refresh Flow

1. Compare current rankings and clicks with the peak period (Search Console or equivalent).
2. Re-run Step 1: has intent or the dominant format shifted?
3. Update outdated facts, screenshots, prices, and years.
4. Add missing sections that new top results cover.
5. Prune or merge sections that no longer serve the intent.
6. Keep the URL. Update the visible last-updated date only for substantive changes.

## Anti-Patterns

| Anti-pattern | Fix |
| --- | --- |
| outline copied from the top 3 results | add an information gain section |
| word count as the target | cover the intent completely, then stop |
| several pages for near-identical keywords | consolidate into one stronger page |
| FAQ schema on content without visible FAQs | match schema to visible content |
| generic intro paragraphs | answer the query in the first screen |
| "ultimate guide" for a transactional query | match the format searchers want |
| changing dates without changing content | refresh for real or leave the date |

## Quality Gate

- intent and format match the live SERP
- information gain is specific and present in the outline
- no cannibalization with existing URLs
- internal links planned both directions
- every factual claim has a source or first-hand evidence

## Related Skills

- `seo` for technical SEO, schema, and Core Web Vitals
- `programmatic-seo` for template-driven pages at scale
- `article-writing` for drafting the content from the brief
- `customer-voice-mining` for real questions and language
- `brand-voice` for tone
