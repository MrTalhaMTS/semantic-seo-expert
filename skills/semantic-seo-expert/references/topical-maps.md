# Website Structure and Topical Maps

A topical map is the plan of every page a site needs to be the most useful resource on its subject, how those pages are grouped, and how they link. Done well, search engines can see the site covers its subject thoroughly ("topical authority") and users can find the next answer they need.

## 1. Inputs
- Business model: products/services, revenue source, conversion actions.
- Audience: segments, problems, knowledge level, buying stage.
- Market and language; competitors (direct and content competitors).
- Existing site: URLs, traffic, rankings, gaps, duplicates.
If these are unknown, write explicit assumptions at the top of the map.

## 2. Define the scope
- **Main subject** - the entity the site is about (e.g., "electric bikes").
- **Commercial core** - the attribute of that subject the business monetises (selling e-bikes → models, prices, buying guides, comparisons).
- **Supporting coverage** - wider topics the audience needs that build trust and lead back to the core (maintenance, laws, commuting tips).
- **Out of scope** - topics that would attract the wrong audience or dilute focus. Write them down.

## 3. Generate topics
Combine several lenses so nothing important is missed:
1. **Attributes** of the main entity (see `entities-and-intent.md` §2).
2. **Sub-types / categories** (city, cargo, folding…).
3. **Tasks** people perform (choose, buy, charge, repair, ride in winter).
4. **Audiences** (commuters, seniors, delivery riders).
5. **Comparisons and alternatives**.
6. **Problems and questions** from PAA, forums, support.
7. **Context** (laws, incentives, locations, seasons).
8. **Commercial pages** (category, product, brand, pricing, service, location pages).

## 4. Cluster and assign URLs
- Cluster by shared SERPs (one cluster = one page).
- Decide page vs section: distinct intent and enough demand → its own page; a sub-question of another page → a section there.
- Avoid near-duplicate pages ("best e-bikes 2026" and "top electric bikes" belong together).

## 5. Architecture
- **Hub (pillar) pages** cover a sub-topic broadly and link to every spoke in it; spokes link back to the hub and sideways to close siblings.
- **Money pages** sit close to the homepage (low click depth) and receive links from relevant supporting content.
- **URL design**: short, readable, lowercase, hyphenated; reflect hierarchy only where it helps (`/e-bikes/cargo/`, `/guides/e-bike-battery-life/`); don't repeat the domain's words; keep URLs stable.
- **Breadcrumbs** that mirror the hierarchy.
- **Navigation**: main menu for top sections only; contextual links in body copy do most of the work.

## 6. Internal-link plan
For each page list: parent hub, 2-5 most related pages, the money page it supports, and the anchor text (descriptive, matching the target page's topic, varied naturally). Link from new pages to older relevant pages and update older pages to link to new ones.

## 7. Prioritisation
Score each page (1-5) on business value, demand, current ranking potential (competition vs your site's strength), effort, and support value (how much it strengthens other pages). Typical order:
1. Money pages and their most direct supporting content.
2. Hubs for the main sub-topics.
3. High-demand informational spokes in the core area.
4. Long-tail and broader supporting content.
New sites: publish a solid first batch covering one sub-topic deeply before spreading out. Established sites: improve and consolidate weak existing pages before adding many new ones.

## 8. Deliverable format
| Section | Page | Type | Primary query | Variants | Intent | Format | URL | Parent hub | Links to | Priority | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|

Add: a site-tree diagram (text), a 90-day publishing plan, and notes on templates for repeating page types.

## 9. Example (abridged) - online plant shop
- Main subject: houseplants. Commercial core: buying houseplants and plant supplies.
- Hubs: Indoor plants by type · Plant care · Plants by room/condition · Pots & supplies.
- Spokes (care hub): watering guide, light levels explained, repotting, pests, yellow leaves causes, winter care.
- Money pages: category pages (low-light plants, pet-safe plants, large plants), product pages, gift guide.
- Links: "low light plants" guide → low-light category; pest articles → care hub + product pages for remedies.

## 10. Maintaining the map
- Review quarterly: new queries in Search Console, pages losing impressions, new competitor topics.
- Keep facts consistent across pages; refresh dated content; merge cannibalising pages (301 the weaker one).
- Adding a new product line? Build bridge content that connects it to existing topics instead of publishing unrelated pages.
