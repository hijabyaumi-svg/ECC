---
name: programmatic-seo
description: Design and ship programmatic SEO pages generated from structured data, such as location, integration, comparison, template, and glossary pages, with quality thresholds that avoid thin or doorway content. Use when the user wants to build hundreds of search landing pages from a dataset, audit existing programmatic pages, or decide whether a keyword pattern is worth templating.
metadata:
  origin: ECC
---

# Programmatic SEO

Scale pages only when each page answers a real query with data that is genuinely unique to it.

## When to Activate

- building location, integration, alternative/comparison, use-case, template, or glossary page sets
- turning a database, catalog, or API into indexable landing pages
- evaluating whether a keyword pattern (`[tool] + [integration]`, `[service] in [city]`) justifies a template
- auditing an existing programmatic section for thin content, duplication, or index bloat

## Non-Negotiables

1. Start from a repeatable search pattern with real demand, not from the data you happen to have.
2. Each page needs unique, useful data. Swapping a city name into the same paragraph is a doorway page.
3. Ship a small batch, measure indexing and engagement, then scale.
4. Pages that fail the quality threshold are `noindex` or not generated at all.
5. Internal linking and sitemaps are part of the build, not an afterthought.

## Workflow

### Step 1: Find the Pattern

- define the head term and modifier: `[head] + [modifier]` (for example `CRM for [industry]`, `[app] [integration]`, `[product] alternatives`)
- sample 20-50 modifier combinations and check intent and demand
- confirm the SERP for sample queries shows dedicated pages, not just one big list
- estimate the number of pages with meaningful demand; long tail is fine, zero demand is not

### Step 2: Data Model

For every page, list the fields that make it unique:

| Field | Source | Unique per page? | Required? |
| --- | --- | --- | --- |
| entity name | database | yes | yes |
| key stats / specs | API or first-party data | yes | yes |
| examples, reviews, or use cases | users, support, manual | yes | preferred |
| shared explanation | template | no | yes |

Rule of thumb: if the unique fields would fit in one sentence, the page is too thin.

### Step 3: Template Design

- H1, title, and meta generated from fields, readable by humans
- above the fold: the direct answer for the specific modifier
- unique data blocks (tables, stats, maps, lists, screenshots)
- conditional sections that only render when data exists; never render empty headings
- related-pages module linking siblings and the parent hub
- structured data that matches the visible content

### Step 4: Quality Threshold

Define and enforce before generation:

- minimum count of populated unique fields
- minimum distinct content compared to sibling pages (spot-check similarity)
- no placeholder text, null values, or "N/A" blocks
- canonical to itself unless a variant should consolidate into another page
- below threshold: do not publish, or publish with `noindex` until enriched

### Step 5: Architecture and Indexing

- hub pages per category that link every child page
- breadcrumb trail from hub to child
- XML sitemap segments per page type, with accurate `lastmod`
- crawl budget awareness: avoid infinite filter and parameter combinations
- server-rendered or statically generated HTML so content is in the initial response

### Step 6: Launch and Iterate

1. Launch a pilot batch (for example 50-200 pages).
2. Track indexed count, impressions, clicks, and engagement per template.
3. Fix or prune templates where pages are crawled but not indexed.
4. Enrich data for top performers; scale the pattern only after the pilot proves out.

## Example: Page Generation Guard

```typescript
interface IntegrationPage {
  slug: string;
  appName: string;
  partnerName: string;
  useCases: string[];
  setupSteps: string[];
  reviewCount: number;
}

// Only generate pages that clear the quality threshold.
function isPublishable(page: IntegrationPage): boolean {
  return (
    page.useCases.length >= 3 &&
    page.setupSteps.length >= 3 &&
    page.partnerName.trim().length > 0
  );
}

export function buildPages(rows: IntegrationPage[]) {
  return rows.map((page) => ({
    ...page,
    robots: isPublishable(page) ? 'index,follow' : 'noindex,follow',
  }));
}
```

## Anti-Patterns

| Anti-pattern | Fix |
| --- | --- |
| city or keyword swapped into identical copy | require unique data per page |
| generating every combination in the database | publish only combinations with demand and data |
| thousands of pages launched at once | pilot, measure, then scale |
| AI-spun paragraphs to fake uniqueness | add real data, examples, or do not publish |
| orphan pages reachable only via sitemap | hub pages and sibling links |
| empty sections rendered with headings | conditional rendering |
| faceted URLs creating infinite crawl space | canonicals, parameter control, robots rules |

## Quality Gate

- search pattern validated with real queries and SERP check
- unique-field threshold defined and enforced in code
- pilot batch metrics reviewed before scaling
- every page reachable through internal links
- no page renders placeholders or empty sections

## Related Skills

- `seo` for technical checks, schema, and Core Web Vitals
- `seo-content-brief` for hub and pillar page content
- `data-scraper-agent` for collecting source data responsibly
- `frontend-patterns` and `nextjs-turbopack` for rendering the templates
