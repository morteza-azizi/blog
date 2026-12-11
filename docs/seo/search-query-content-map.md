# PB-032 — Search query to content map

Source: `mortezaazizi.com-Performance-on-Search-2026-10-02.zip` (exported 2026-10-02).

Files used: `Chart.csv`, `Queries.csv`, `Pages.csv`, `Countries.csv`, `Devices.csv`, `Search appearance.csv`, `Filters.csv`.

This is an evidence record. It does not rewrite articles, titles, or URLs.

## Data limits

These limits apply to every section below.

1. **Query and page reports are not joined.** The export has no query-to-page table. A query and a page can share a theme. That does not mean the query produced the page's impressions. Where a relationship is not in the file, it is marked **not joined**.
2. **Named queries cover only part of search traffic.** `Queries.csv` contains 161 queries, **2 clicks**, and **892 impressions**. The property chart contains **13 clicks** and **2,393 impressions**. About 63% of impressions, and 11 of 13 clicks, are not attached to a named query in this export.
3. **Dimension totals do not match each other.** Chart, countries, and devices all total 13 clicks and 2,393 impressions. `Pages.csv` totals 13 clicks and **2,531** impressions. Page shares below use the page-report total. Property totals use the chart.
4. **The filter label is wider than the chart file.** `Filters.csv` says search type Web and date range "Last 16 months". `Chart.csv` contains 262 daily rows from **2026-01-11** through **2026-09-29** only. There are no earlier rows in the file. Days with zero impressions are included.
5. **`Search appearance.csv` has a header and no rows.** No rich-result type is recorded.
6. **Absence from `Pages.csv` means no recorded impressions in this export**, down to pages that have a single impression. It does not by itself prove a page is unindexed.

## A. Executive summary

| Measure | Value | Source |
|---|---:|---|
| Clicks | 13 | `Chart.csv` |
| Impressions | 2,393 | `Chart.csv` |
| CTR | 0.54% (13 / 2,393) | calculated from chart totals |
| Average position | 39.4 | impression-weighted from daily chart positions |
| Date span in the chart | 2026-01-11 to 2026-09-29 | `Chart.csv` |
| Named-query clicks / impressions | 2 / 892 | `Queries.csv` |

The site is being shown, and it is rarely clicked. An average position of 39 is roughly page 4 of Google results. Thirteen clicks across nine months is the entire measured return.

### Monthly trend

| Month | Clicks | Impressions | CTR | Weighted position | Days with impressions |
|---|---:|---:|---:|---:|---:|
| 2026-01 | 1 | 109 | 0.92% | 44.5 | 20 |
| 2026-02 | 0 | 176 | 0% | 43.4 | 24 |
| 2026-03 | 0 | 53 | 0% | 51.1 | 24 |
| 2026-04 | 0 | 211 | 0% | 19.6 | 27 |
| 2026-05 | 3 | 163 | 1.84% | 21.7 | 28 |
| 2026-06 | 4 | 162 | 2.47% | 22.8 | 30 |
| 2026-07 | 2 | 549 | 0.36% | 30.5 | 30 |
| 2026-08 | 1 | 726 | 0.14% | 56.3 | 31 |
| 2026-09 | 2 | 244 | 0.82% | 41.7 | 29 |

May and June are the only months with both a page-2 average position and a CTR above 1%. July and August produce most of the impressions (1,275 of 2,393) and a worse average position. August is the peak impression month and the weakest CTR month. The export has no page-by-date split, so this document does not assign the August spike to a specific article.

### Where the clicks and impressions sit

Clicks, from `Pages.csv` (these 13 clicks match the chart):

- Azure Service Bus testing: **5**
- About: **4**
- Mermaid: **2**
- GitHub Copilot features: **1**
- Homepage: **1**

Impressions are a different story. Of 2,531 page-report impressions:

- Four AI-tool articles account for **1,511** (60%): Copilot features 942, generic AI coding assistant 426, Copilot vs Cursor 102, Cursor features 41.
- Mermaid accounts for **384** (15%).
- The Service Bus testing article accounts for **320** (13%) and is the only core Azure/messaging article with meaningful volume.
- About plus the www homepage account for **212** (8%).

The only named query with clicks is `morteza azizi` (2 clicks, 77 impressions, position 6.87). Those 2 clicks are **not joined** to About or the homepage. About has 4 clicks and the homepage has 1, so at least some identity clicks are on queries missing from `Queries.csv`.

### Major clusters

Among the 892 named-query impressions:

| Cluster | Queries | Clicks | Impressions | Weighted position |
|---|---:|---:|---:|---:|
| GitHub Copilot | 60 | 0 | 331 | 42.0 |
| AI coding assistants (generic) | 31 | 0 | 252 | 69.2 |
| Mermaid | 35 | 0 | 105 | 56.2 |
| Personal identity | 5 | 2 | 83 | 9.0 |
| Cursor vs GitHub Copilot | 11 | 0 | 80 | 75.0 |
| Azure Service Bus / messaging | 10 | 0 | 18 | 34.8 |
| Cursor | 5 | 0 | 11 | 69.1 |
| Wine / Vivino | 1 | 0 | 9 | 50.4 |
| Unrelated noise | 2 | 0 | 2 | 2.5 |
| .NET | 1 | 0 | 1 | 11.0 |

No named query in this export is about software architecture, distributed systems, resilience, APIs, event-driven architecture, or competing consumers.

### Strategic observations

- Google currently associates the property mainly with GitHub Copilot, generic AI coding assistants, Mermaid, and the name Morteza Azizi.
- The desired positioning (Software Architect, Azure integration, distributed systems, .NET, messaging) is not what the impression volume shows.
- The click volume tells a narrower story: the Service Bus article and the About page produce 9 of 13 clicks.
- The Architecture Through Engineering series is published and in the live sitemap. Its posts do not appear in `Pages.csv` at all.
- This export does not justify a new article. It justifies investigating the one core page that already receives impressions and clicks. That investigation is PB-033.

Devices: desktop 2,141 impressions and 10 clicks (position 40.4); mobile 251 impressions and 3 clicks (position 31.2); tablet 1 impression. Countries: the United States has 962 impressions and 2 clicks (position 39.3). Belgium (3 clicks / 11 impressions), the Netherlands (2 / 42), and Germany (2 / 39) produce more clicks from much smaller impression counts. That is reported as context, not as a reason to retarget the site.

## B. Search topic clusters

Clusters are mutually exclusive and were assigned from the query text only. They describe the query export, not page traffic.

### GitHub Copilot — 331 impressions, 0 clicks, position 42.0

Largest named cluster. Representative queries with at least 8 impressions:

| Query | Impressions | Position |
|---|---:|---:|
| github copilot features | 64 | 44.2 |
| github copilot capabilities | 59 | 38.0 |
| "github copilot capabilities | 30 | 31.6 |
| github copilot new features | 16 | 36.1 |
| "github copilot features | 15 | 41.4 |
| github copilot features official | 11 | 11.7 |
| github copilot use cases | 9 | 40.6 |
| github copilot features list | 8 | 40.1 |
| github copilot latest features | 8 | 40.8 |
| github copilot features 2025 | 8 | 47.1 |
| github copilot supported ides | 8 | 63.1 |

A long tail of feature, benefit, and "what can it do" queries makes up the rest. One odd row is a pasted chatbot prompt that mentions Copilot Kit (6 impressions, position 10.3). It is included here because of the wording. It is not a publishing brief.

The live page with the matching topic is `/posts/15-essential-github-copilot-features-to-enhance-your-coding-workflow/` (942 impressions, 1 click, position 38.1). **Not joined.**

### AI coding assistants (generic) — 252 impressions, 0 clicks, position 69.2

| Query | Impressions | Position |
|---|---:|---:|
| code readable for ai assistants | 69 | 74.7 |
| ai assistant developer | 55 | 66.7 |
| ai developer assistant | 21 | 75.2 |
| ai assistant code | 17 | 69.1 |
| ai code optimization assistant | 14 | 69.9 |
| ai developer assistant performance | 11 | 73.3 |
| how to boost productivity with ai coding assistants | 10 | 79.4 |
| ai coding assistant productivity metrics | 8 | 88.0 |
| ai coding assistant | 7 | 53.1 |
| features of popular ai coding assistants | 6 | 8.5 |

Positions are mostly deep. A few short queries sit near the first page (`features of popular ai coding assistants` at 8.5, `key features of ai coding assistants` at 3.5) but each has 6 or fewer impressions.

The live page with the matching topic is `/posts/15-essential-ai-coding-assistant-features-that-boost-developer-productivity/` (426 impressions, 0 clicks, position 61.2). **Not joined.**

### Mermaid — 105 impressions, 0 clicks, position 56.2

Almost all of these are definitional: `what is mermaid diagram` (20, position 62.7), `mermaid diagram` (12, 57.8), `what is a mermaid diagram` (11, 53.6), `what are mermaid diagrams` (10, 51.6), `mermaid diagrams` (8, 48.4). The best-ranked named row is `mermaid diagram definition` (3 impressions, position 32).

The live page is `/posts/why-use-mermaid-for-diagrams/` (384 impressions, 2 clicks, position 40.0). **Not joined.** The page title is "why use Mermaid", while the named queries ask "what is a Mermaid diagram". That intent difference is visible in the wording. It is not proof that this page received those queries.

### Personal identity — 83 impressions, 2 clicks, position 9.0

| Query | Clicks | Impressions | Position |
|---|---:|---:|---:|
| morteza azizi | 2 | 77 | 6.9 |
| mansoor azizi | 0 | 2 | 21.0 |
| michael azizi | 0 | 2 | 44.5 |
| moshe azizi | 0 | 1 | 40.0 |
| mustafa azizi | 0 | 1 | 45.0 |

Only `morteza azizi` is the author. The other surnames are lookalikes, not brand demand. About (`/about/`, 138 impressions, 4 clicks, position 7.5) and the homepage (74 impressions, 1 click, position 10.0) are the identity URLs. **Not joined** to the query.

### Cursor vs GitHub Copilot — 80 impressions, 0 clicks, position 75.0

| Query | Impressions | Position |
|---|---:|---:|
| cursor ai vs github copilot comparison | 22 | 59.2 |
| cursor vs copilot | 19 | 83.3 |
| copilot vs cursor | 10 | 77.8 |
| cursor ai vs copilot | 8 | 84.8 |
| github copilot vs cursor roi | 6 | 77.8 |
| cursor vs github copilot | 6 | 79.2 |

The comparison article is still requested by Google at `/posts/comparing-github-copilot-vs-cursor-ai-performance-analysis/` (102 impressions, 0 clicks, position 61.6). **Not joined.** In the repository that file is `draft: true` (set 2026-03-15) and it is absent from the current production sitemap. See the technical findings for the localhost canonical on the live URL.

### Azure Service Bus / messaging — 18 impressions, 0 clicks, position 34.8

Every named query in this cluster:

| Query | Impressions | Position |
|---|---:|---:|
| azure service bus emulator | 6 | 45.5 |
| azure service bus local development | 3 | 31.7 |
| testcontainers azure service bus | 2 | 13.0 |
| rockset azure service bus integration | 1 | 7.0 |
| azure service bus docker | 1 | 28.0 |
| service bus docker | 1 | 34.0 |
| azure service bus test container | 1 | 35.0 |
| azure service bus local | 1 | 36.0 |
| azure service bus locally | 1 | 36.0 |
| azure service bus emulator docker | 1 | 57.0 |

These 18 impressions do **not** account for the Service Bus page's 320 impressions. The page report and the query report cannot be added together or treated as the same visits. `rockset azure service bus integration` is a single impression and is a weak topical match.

There is no named query for competing consumers, wire tap, storage queues, or messaging architecture.

### Cursor — 11 impressions, 0 clicks, position 69.1

`cursor ai features` (7, position 79), plus four single-impression feature queries. The live Cursor features article has 41 impressions and 0 clicks (position 36.1). **Not joined.**

### Wine / Vivino — 9 impressions, 0 clicks

One query: `vivino api`, position 50.4. The wine-library article has 46 impressions and 0 clicks (position 41.5). **Not joined.**

### .NET — 1 impression, 0 clicks

One query: `"dotnet new webapi" "-au individual"`, position 11. One impression is not demand. The NetArchTest article does not appear in `Pages.csv`.

### Unrelated noise — 2 impressions

`fietsenmaker eerste oosterparkstraat` (1 impression, position 1) and `give full` (1 impression, position 4). Ignored.

### Clusters with no supporting queries

No named query matched architecture, distributed systems, resilience, APIs, event-driven architecture, or Software Architect. Those themes are not missing from the classification. They are missing from the export.

## C. Page-level search performance

Related themes below are inferred from the URL and title. They are **not** a query-to-page join.

| Page | Clicks | Impressions | CTR | Position | Related theme | Strategic relevance |
|---|---:|---:|---:|---:|---|---|
| `/posts/azure-service-bus-testing-without-the-drama/` | 5 | 320 | 1.56% | 19.16 | Azure Service Bus, local testing | Core. Only core article with real search volume. |
| `/about/` | 4 | 138 | 2.90% | 7.47 | Personal identity | Supports the architect profile. Best rank among pages with more than 100 impressions. |
| `/posts/why-use-mermaid-for-diagrams/` | 2 | 384 | 0.52% | 39.95 | Mermaid, technical diagrams | Supporting documentation topic. |
| `/posts/15-essential-github-copilot-features-to-enhance-your-coding-workflow/` | 1 | 942 | 0.11% | 38.13 | GitHub Copilot | Largest impression count. Not the desired future center. |
| `/` | 1 | 74 | 1.35% | 10.01 | Homepage, identity | Positioning is visible on the page. Search snippet uses a generic site description. |
| `/posts/15-essential-ai-coding-assistant-features-that-boost-developer-productivity/` | 0 | 426 | 0% | 61.17 | Generic AI coding tools | Large, deep, no clicks. |
| `/posts/comparing-github-copilot-vs-cursor-ai-performance-analysis/` | 0 | 102 | 0% | 61.56 | Copilot vs Cursor | Draft in source. Still the URL Google reports. |
| `/posts/from-6000-vivino-reviews-to-public-wine-library-building-wine-inquiry-with-static-site-toolchain/` | 0 | 46 | 0% | 41.54 | Wine, static sites | Outside the professional positioning. |
| `/posts/15-essential-cursor-ai-features-to-supercharge-your-development/` | 0 | 41 | 0% | 36.10 | Cursor | Small, no clicks. |
| `/posts/` | 0 | 23 | 0% | 7.39 | Post index | Navigation, not a topic. |
| `/posts/competing-consumers-how-many-do-we-actually-need/` | 0 | 3 | 0% | 5.67 | Messaging, competing consumers | Core topic. Volume is too small to treat the rank as a result. |
| `/series/architecture-through-engineering/` | 0 | 2 | 0% | 6.00 | Architecture series | Core series landing page. Two impressions. |
| `https://mortezaazizi.com/` | 0 | 7 | 0% | 2.43 | Apex host | Not the canonical blog host. See technical findings. |
| `http://mortezaazizi.com/` | 0 | 3 | 0% | 3.67 | Apex host | HTTP apex serves a lander, not this blog. |

Tag, series-index, and one-impression taxonomy URLs (`/tags/comparison/`, `/tags/`, `/series/`, `/tags/essential-systems/`, `/tags/leadership/`, `/tags/ai/`, `/tags/code-generation/`, `/tags/integration-testing/`, `/tags/manifesto/`) add 20 impressions and 0 clicks. They are index noise, not topics.

### Published pages with no row in `Pages.csv`

These URLs are in the current production sitemap and returned HTTP 200 on 2026-10-02. They have no recorded impressions in this export.

Older than the Service Bus article, or old enough that absence is informative:

- `/posts/understanding-wire-tap-pattern-in-messaging-systems/` (2025-06-17)
- `/posts/netarchtest-enforce-architectural-rules-with-tests/` (2025-06-28)
- `/posts/building-service-bus-wiretap-middleware-nuget-package/` (2025-07-12)
- `/posts/azure-storage-queue-testing-journey/` (2025-10-12)
- `/posts/hard-terraform-lesson-terraform-refactor-tried-destroy-production/` (2026-03-15)

Published in the chart window, so some of the newer ones have had little time:

- `/posts/ai-first-architecture-for-essential-systems-what-actually-changes/` (2026-07-04)
- `/posts/architecture-through-engineering-00-manifesto/` (2026-07-28)
- parts 01, 02, 03 (2026-08-03 to 2026-08-26)
- part 04 (2026-09-13) and part 06 (2026-09-27), which are inside the last weeks of the chart

Drafts that correctly return 404, including Architecture Through Engineering parts 05 and 07–12, are unpublished and are not treated as search failures.

## D. Strategic classification

Classification uses the desired positioning: Software Architect, Azure integration, distributed systems, .NET, messaging, APIs, resilience, event-driven architecture, and engineering experiments.

| Topic or page | Class | Why |
|---|---|---|
| Azure Service Bus testing article | **CORE** | Azure integration and messaging. Highest click count on the property. |
| Named Service Bus local/emulator/testcontainers queries | **CORE** as subject matter. Volume is low and **not joined** to the page. Input to PB-033, not a brief for a second article. |
| Competing consumers article | **CORE**, low search evidence | Messaging and distributed systems. 3 impressions. |
| Wire Tap article, WireTap NuGet article, storage-queue article | **CORE**, no search evidence in this export | Messaging and Azure. Published long enough to have appeared if Google were showing them. |
| Architecture Through Engineering series | **CORE**, no search evidence in this export | This is the current architecture body of work. Posts are absent from the page report. |
| NetArchTest article | **CORE** for .NET architecture practice, no search evidence | The single .NET query is unrelated (`dotnet new webapi`). |
| About page, `morteza azizi` | **SUPPORTING** | Identity. Already near page 1. It does not by itself establish the architect/Azure association. |
| Homepage | **SUPPORTING** | The page states Software Architect and .NET / Azure / distributed systems. Search volume is modest. |
| Mermaid article | **SUPPORTING** | Useful technical-documentation topic. 2 clicks. Not the positioning center. |
| Terraform article | **SUPPORTING**, no search evidence | Azure infrastructure lesson. 0 impressions. |
| AI-first architecture article | **SUPPORTING**, no search evidence | Architecture adjacent to AI. Not the Copilot-features cluster, and not yet visible in search. |
| GitHub Copilot features article | **LEGACY / SECONDARY** | 942 impressions, 1 click, position 38. Keep it. Do not make it the optimization target. |
| Generic AI coding-assistant article | **LEGACY / SECONDARY** | 426 impressions, 0 clicks, position 61. |
| Cursor features article and Copilot-vs-Cursor article | **LEGACY / SECONDARY** | Small or stale. The comparison URL has a separate technical defect. |
| Wine / Vivino article and `vivino api` | **LEGACY / SECONDARY** | Real page, small search footprint, outside the professional focus. |
| Tag and series index URLs | **LOW PRIORITY** | Incidental impressions. |
| Apex `mortezaazizi.com` rows | **LOW PRIORITY** for content. Host hygiene is recorded separately. |
| .NET query demand | **LOW PRIORITY** as an SEO target | One impression. No content gap follows from it. |
| New article for a query the blog does not cover | **CONTENT GAP: none met the bar** | See below. |

### Content gap

A content gap here means named search demand exists and the blog has no relevant article.

That bar is not met.

- Service Bus emulator, local, Docker, and Testcontainers queries have a relevant article already: "Azure Service Bus Testing Without the Drama". Whether the article matches that intent is an investigation question for PB-033, not a reason to commission a new post from this file.
- Copilot, Cursor, Mermaid, and the author name already have pages.
- Architecture, distributed systems, APIs, resilience, and event-driven architecture have **no named queries**. Writing new articles to chase those phrases would be an assumption, not a response to this export.
- `vivino api` (9 impressions) is strategically low priority. The wine article exists. The query is not joined to it.

## E. Opportunity matrix

Labels are qualitative. There is no numeric SEO score.

| Opportunity | Search evidence | Current ranking | Current clicks | Strategic relevance | Likely opportunity | Recommended action |
|---|---|---|---|---|---|---|
| Service Bus testing page | HIGH (320 impressions) | MEDIUM (position 19.2) | HIGH for this property (5, the largest count) | HIGH | HIGH as an investigation | Start PB-033. Do not rewrite the article in PB-032. |
| Named Service Bus queries (18 impressions) | LOW | LOW to MEDIUM (weighted 34.8; `testcontainers azure service bus` is position 13 on 2 impressions) | LOW (0) | HIGH | MEDIUM as a question list for PB-033 | Compare article intent with these phrases. Do not treat them as the source of the 320 impressions. |
| About and the name query | MEDIUM | HIGH (about position 7.5; name query position 6.9, not joined) | HIGH (4 page clicks; 2 query clicks, not joined) | MEDIUM | LOW | Leave it. It already ranks. |
| Mermaid article | HIGH (384 impressions) | LOW (position 40.0) | MEDIUM (2) | MEDIUM | LOW | Keep. Do not prioritize over the Service Bus investigation. |
| Copilot features article | HIGH (942 impressions) | LOW (position 38.1) | LOW (1) | LOW for the future positioning | LOW as a brand investment | Leave published. Do not optimize this into the main narrative. |
| Generic AI assistant article | HIGH (426 impressions) | LOW (position 61.2) | LOW (0) | LOW | LOW | No rewrite from this export. |
| Cursor and comparison URLs | MEDIUM | LOW (positions 36 and 62) | LOW (0) | LOW | LOW for content, separate technical issue on the comparison URL | Do not undraft the comparison. Confirm the host is not keeping a stale file. |
| Architecture Through Engineering | LOW (2 impressions on the series URL, 0 on the posts) | Not established | LOW (0) | HIGH | LOW as an SEO project | No keyword pass and no new article justified by this file. The series is a positioning asset that search is not showing yet. |
| Competing consumers | LOW (3 impressions) | Position 5.7 is not meaningful at this volume | LOW (0) | HIGH | LOW | Watch the next export. |
| Other messaging articles (wire tap, NuGet, storage queue) | LOW (no page row) | None recorded | LOW (0) | HIGH | LOW | Do not refresh them for search until there is query or page evidence. |
| .NET / NetArchTest | LOW (1 query impression; page absent) | Not established | LOW (0) | HIGH as positioning, LOW as demand | LOW | No new .NET article from this export. |
| Wine / Vivino | LOW | LOW (position 41.5) | LOW (0) | LOW | LOW | Leave published. |
| Apex host (`mortezaazizi.com`) | LOW (10 impressions) | Not a ranking opportunity | LOW (0) | LOW | LOW for traffic | Host configuration, outside this repository. Recorded in the technical findings. |

## F. Azure Service Bus — evidence for PB-033

PB-033 should start from the page row, which was checked against `Pages.csv` rather than copied from memory.

| Field | Export value |
|---|---|
| URL | `https://www.mortezaazizi.com/posts/azure-service-bus-testing-without-the-drama/` |
| Clicks | 5 |
| Impressions | 320 |
| CTR | 1.56% |
| Average position | 19.16 |

The figures in the task brief (about 320 impressions, 5 clicks, 1.56% CTR, position about 19) match this row. CTR 1.56% is 5 / 320.

### Why this is a real investigation

- It is the only page that is both core to Azure integration / messaging and responsible for a large share of clicks (5 of 13).
- Position 19 is page 2, not page 1. There is room to ask why a page that already earns the site's best article CTR is not closer to the first page.
- Its CTR (1.56%) is higher than the other high-impression articles: Copilot features 0.11%, Mermaid 0.52%, generic AI assistant 0%.
- The article is specifically about testing Azure Functions and Service Bus locally, including why the emulator was not the chosen path, and it is tagged `azure`, `service bus`, `testing`, `testcontainers`, `azure functions`, `integration testing`, `local development`.

### What PB-033 must not assume

The named Service Bus queries total **18 impressions and 0 clicks**. The page row is **320 impressions and 5 clicks**. This export does not say which queries produced those 320 impressions. Most property impressions are not in `Queries.csv` at all.

The named phrases are still a useful question list, because they describe a narrower intent than the title "Testing Without the Drama":

- emulator
- emulator docker
- local / locally / local development
- docker
- testcontainers / test container

`testcontainers azure service bus` is the closest phrase to the article's method, and it is only 2 impressions at position 13. That is a hint, not a traffic source.

### Decision

Proceed to PB-033. Do not change the article, its title, or its URL as part of PB-032.

PB-033 should answer, from the article itself and from this table:

1. What promise the current title and opening make.
2. Whether that promise matches emulator / local / docker / Testcontainers wording, without pretending those queries are the 320 impressions.
3. Whether any change is justified once that comparison is written down.

## G. Current Google discovery vs desired positioning

Desired path:

Software Architect → Azure Integration → Distributed Systems → .NET → Messaging → APIs → Resilience → Event-driven architecture → engineering experiments.

| Desired step | What this export shows |
|---|---|
| Software Architect | No named query. The homepage states the role. The homepage has 74 impressions and 1 click (position 10.0). About ranks for identity (position 7.5) more clearly than for the role. **Not joined.** |
| Azure Integration | The Service Bus testing page is the evidence. 320 impressions, 5 clicks, position 19.2. Other Azure articles (storage queue, Terraform, wire tap) have no page row. |
| Distributed Systems | No named query. Competing consumers has 3 impressions. The architecture series posts have none. |
| .NET | One unrelated query impression. NetArchTest has no page row. |
| Messaging | Service Bus page, as above. Wire tap, the NuGet package, storage queue, and competing consumers are not a search cluster. |
| APIs | No named query and no page row. |
| Resilience | No named query and no page row. |
| Event-driven architecture | No named query and no page row. |
| Engineering experiments | The series is the on-site expression of this. Search is not showing it yet. |

What Google is showing instead:

- AI coding tools, especially GitHub Copilot feature queries and the Copilot features article (942 impressions, 1 click).
- Generic "AI assistant" queries and the matching list article (426 impressions, 0 clicks, position 61).
- "What is a Mermaid diagram" style queries and the Mermaid article (384 impressions, 2 clicks).
- The personal name.

Aligned: the Service Bus article, the About page, and the fact that the homepage can appear around position 10 for a small number of impressions.

Not aligned: impression share. AI-tool URLs are about 60% of page-report impressions and 1 of 13 clicks. Core messaging URLs in the page report are the Service Bus article plus 3 competing-consumer impressions.

This is not a reason to delete the Copilot, Cursor, AI-assistant, Mermaid, or wine articles. They are already published, the Copilot article is the property's largest impression source, and removing them would not create architecture demand that this export does not contain. It is a reason not to spend the next SEO effort making those articles rank higher.

## H. What was deliberately not done

- No article title, body, slug, or description was rewritten.
- No new article was added.
- No keyword list was inserted into pages.
- No visual or layout change was made.
- The Service Bus article was not edited.
