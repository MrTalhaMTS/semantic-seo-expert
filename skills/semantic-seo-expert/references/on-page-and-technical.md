# On-Page, Technical, E-commerce and Local

## 1. Titles
- ~50-60 characters; main entity and intent near the start; one clear promise.
- Add a qualifier that earns the click (year, audience, number, benefit) only when true.
- Unique per page; no keyword stuffing; brand at the end if used. Search engines may rewrite titles that don't match the content.

## 2. Meta descriptions
- ~140-155 characters summarising what the page delivers; include the main entity and a key detail or benefit.
- Not a ranking factor, but influences clicks; write one for important pages.

## 3. Headings
- One H1; H2s for main sections, H3s for sub-points; headings describe content, not decoration.

## 4. URLs
- Short, lowercase, hyphenated, descriptive; no dates unless content is inherently dated; avoid changing them (301 if you must).

## 5. Internal links
- Link where it genuinely helps the reader, mostly from body copy.
- Descriptive anchors that match the destination's topic; vary them naturally.
- Important pages: few clicks from the homepage and many relevant internal links.
- Fix orphan pages; avoid huge footer/menu link blocks that add little.
- Audit: pages with many internal links but no traffic may be poorly matched to intent.

## 6. Images and media
- Original images where possible; descriptive filenames; alt text that describes the image in context.
- Compress, serve modern formats, set dimensions; lazy-load below the fold.
- Video: transcript or summary on the page; VideoObject schema.

## 7. Structured data (JSON-LD)
- Use types that match visible content: Organization, WebSite, BreadcrumbList, Article/BlogPosting (with author Person), Product (+ Offer, AggregateRating only for genuine reviews), LocalBusiness, HowTo, FAQPage, Event, Recipe, VideoObject.
- Connect entities with `@id` (e.g., Article → author → Person; WebPage → isPartOf → WebSite; publisher → Organization) and `sameAs` links to official profiles.
- Validate with Google's Rich Results Test and the Schema.org validator. Rich results are never guaranteed.

## 8. Technical health
- Crawl and index: clean robots.txt, XML sitemaps of canonical URLs only, correct canonicals, no accidental noindex, reasonable crawl depth.
- Status codes: fix internal 404s and redirect chains; use 301 for moved content, 410 for permanently removed.
- Duplication: consolidate near-duplicates; handle parameters and faceted navigation (canonical, noindex or disallow as appropriate).
- Page experience: Core Web Vitals (LCP, INP, CLS) in the "good" range; mobile-friendly; HTTPS; no intrusive interstitials.
- Rendering: important content and links in the HTML or reliably rendered; don't hide primary content behind interactions.
- International: hreflang for language/region variants.
- Semantic HTML (`header`, `nav`, `main`, `article`, `aside`, `footer`) helps assistive tech and parsers.

## 9. E-commerce
- Category pages: unique intro copy, useful filters, clear product grid, buying advice, FAQs; avoid indexing thin filter combinations.
- Product pages: unique descriptions, full specs (attributes buyers compare), real photos, price/availability, shipping and returns, reviews, Product schema.
- Variants: one canonical product page for colour/size variants unless variants have distinct demand.
- Supporting content: buying guides, comparisons, how-to-use, care guides - linked to categories and products.
- Trust: clear policies, secure checkout, genuine reviews, contact details.

## 10. Local
- Google Business Profile complete and accurate (categories, hours, services, photos, reviews and replies).
- Consistent name, address, phone across the site and directories.
- One page per location or service area with genuinely local content (team, projects, directions, local FAQs); avoid doorway pages with swapped city names.
- LocalBusiness schema; reviews strategy; local links and mentions.
