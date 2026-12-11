# PB-032 — Technical SEO findings

Inspection date: 2026-10-02. Production base URL: `https://www.mortezaazizi.com/`.

Repository evidence is from `hugo.toml`, `layouts/`, and `themes/hugo-coder`. Live evidence is from HTTP checks of the production site on the same day. Findings are recorded only where the file or the live response shows the issue.

## What is already in place

- `baseURL` is `https://www.mortezaazizi.com/`.
- The hugo-coder head partial emits `<link rel="canonical">` from `.Permalink` unless a page sets `canonicalUrl`.
- Live canonicals on the homepage, About, the Service Bus article, the Mermaid article, the Copilot features article, the manifesto, and `/posts/` all point at `https://www.mortezaazizi.com/...`.
- Hugo emits `sitemap.xml`. The live sitemap uses the `www` host. A local `public/sitemap.xml` from `hugo server` contains `http://localhost:1313/` and is gitignored. That local file is not the production sitemap.
- `http://www.mortezaazizi.com/` returns 301 to `https://www.mortezaazizi.com/`.
- Draft Architecture Through Engineering parts that were checked return 404.
- Post listings build their summary from raw Markdown and strip heading lines, so the heading-anchor text does not appear on cards.
- Series posts link to the series term and to the previous and next part. The storage-queue article links to the Service Bus article. The WireTap NuGet article links to the Wire Tap article.

## Finding: automatic meta descriptions include "Link to heading"

**Evidence.** `themes/hugo-coder/layouts/_default/_markup/render-heading.html` puts the string "Link to heading" in a `<span class="sr-only">` inside every heading. The theme meta tag uses `.Summary` when a page has no `description`. Hugo's summary keeps that text. Live meta descriptions on 2026-10-02 for the Service Bus, Mermaid, Copilot, About, and manifesto pages all contain "Link to heading". The only post with an explicit `description` is the WireTap NuGet article. The homepage uses the site param `Passionate about building scalable systems`. `/posts/` uses the section intro, which is clean.

**Impact.** Google's snippet for articles starts with the repeated title plus the words "Link to heading", then the opening paragraph. The phrase is visually hidden (`.sr-only`), so this is a metadata defect, not a layout defect.

**Recommended priority.** Medium.

**Change made in PB-032.** A site override at `layouts/_default/_markup/render-heading.html` keeps the same link icon and moves the label to `aria-label` on the anchor. The screen-reader name remains. The visible hover link is unchanged. The string is no longer a text node, so it no longer enters `.Summary`.

Explicit `description` fields are still missing on almost every post. Writing those sentences is a later editorial decision. It was not done here. The automatic summary still repeats the Markdown `h1`, which duplicates the page title.

## Finding: posts render two `h1` elements

**Evidence.** `layouts/posts/single.html` outputs `<h1>` from `.Title`. Article Markdown repeats that title as a top-level heading. Live HTML for the Service Bus, Mermaid, Copilot, and manifesto pages contains both.

**Impact.** The document outline has two level-1 headings. The second one is also what the automatic summary quotes first.

**Recommended priority.** Low. Removing either heading would edit every article or change the post template's visible title. Out of scope for PB-032.

## Finding: a drafted comparison URL is still live with a localhost canonical

**Evidence.** `content/posts/comparing-github-copilot-vs-cursor-ai-performance-analysis.md` has `draft: true`, set in commit `fe931ed` on 2026-03-15. The current production sitemap does not list it. On 2026-10-02 the URL still returned HTTP 200, and its canonical was `http://localhost:1313/posts/comparing-github-copilot-vs-cursor-ai-performance-analysis/`. Search Console reports that URL at 102 impressions, 0 clicks, position 61.56. The draft also links to `/posts/10-essential-cursor-ai-features-to-supercharge-your-development/`. The published file is `15-essential-cursor-ai-features-to-supercharge-your-development.md`.

**Impact.** Google is being told that the preferred URL is localhost. The page is a leftover build artifact, not a page the current source would emit.

**Recommended priority.** Medium, on the host. A clean deploy that deletes files absent from the build would remove it. This repository cannot delete a file the host is keeping. The draft was not republished, and the broken in-draft link was not rewritten.

## Finding: the apex host is not this site

**Evidence.** `https://mortezaazizi.com/` returned Cloudflare error 525. `http://mortezaazizi.com/` returned HTML that redirects the browser to `/lander`. `Pages.csv` lists those two URLs at 7 and 3 impressions, 0 clicks. `www` HTTP redirects to `https://www`.

**Impact.** Ten impressions on a host that does not serve the blog. Canonicals on the real site already prefer `www`.

**Recommended priority.** Low for traffic. The fix is Cloudflare DNS and SSL for the apex, outside this repository. No redirect was added here, because the HTTPS apex fails before the static site is reached.

## Finding: live `robots.txt` does not come from Hugo

**Evidence.** `enableRobotsTXT` is not set in `hugo.toml`, and there is no `static/robots.txt`. The live file is 1,248 bytes of Cloudflare content-signals commentary. It contains no `User-agent`, no `Disallow`, and no `Sitemap` line. Search Console still records impressions, so the file is not blocking crawling.

**Impact.** Crawlers are not forbidden. The sitemap is not advertised from `robots.txt`. Adding a Hugo `robots.txt` may not replace the Cloudflare response.

**Recommended priority.** Low. Left unchanged so this repository does not fight the Cloudflare file.

## Finding: empty keywords meta, and no structured data

**Evidence.** The theme always emits `<meta name="keywords">`. Live pages have `content=""`. No `application/ld+json` block was present on the pages checked. `Search appearance.csv` has no rows.

**Impact.** No evidence in this export that either item explains rankings. Empty keywords are ignored by Google. Article structured data is optional here, not a broken requirement.

**Recommended priority.** Low. No keywords were added. No schema was invented.

## Finding: homepage meta description does not state the role

**Evidence.** The visible homepage says Software Architect and ".NET · Azure · Distributed Systems". The meta description is the site param "Passionate about building scalable systems" (`hugo.toml`).

**Impact.** The snippet understates the positioning the page already shows. Search volume on the homepage is 74 impressions and 1 click.

**Recommended priority.** Low. The sentence was not changed, because choosing replacement copy is an editorial decision for a later task.

## Finding: theme favicon links 404

**Evidence.** The hugo-coder head links to `/images/favicon.svg`, `/images/favicon-32x32.png`, `/images/favicon-16x16.png`, `/images/apple-touch-icon.png`, `/images/safari-pinned-tab.svg`, and `/site.webmanifest`. Those files are not in this site's `static/` directory. A production build reports them as unresolved. Live checks on 2026-10-02 returned 404 for `/images/favicon.svg` and `/site.webmanifest`.

**Impact.** Browsers do not get the theme's icon set. This does not explain the search clusters in the export.

**Recommended priority.** Low. Left unchanged. It is a pre-existing theme default, and replacing the icon set would touch site identity.

## Internal links checked in source

Published cross-links that resolve:

- `/posts/azure-storage-queue-testing-journey/` → `/posts/azure-service-bus-testing-without-the-drama/`
- WireTap NuGet article → `https://www.mortezaazizi.com/posts/understanding-wire-tap-pattern-in-messaging-systems/`

The broken `/posts/10-essential-cursor-ai-features-...` link exists only inside the draft comparison article, which a current build does not publish.

## Changes made in PB-032

| Change | Why |
|---|---|
| `layouts/_default/_markup/render-heading.html` | Stops the hidden "Link to heading" text from entering meta descriptions. The icon, hover behavior, and accessible name stay. |

Not changed: article titles, bodies, URLs, descriptions, `hugo.toml`, robots, sitemap config, and visual CSS.
