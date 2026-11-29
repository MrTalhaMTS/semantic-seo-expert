# Entities, Intent and Query Research

## 1. Why entities
Search engines no longer match pages to strings of words alone. They recognise **entities** - people, places, organisations, products, concepts - link them to a knowledge graph, and score how well a page explains an entity and the facts around it. Language models (BERT, MUM and their successors) read sentences in context, so a page that clearly names things and states facts about them is easier to understand and to quote.

Practical consequences:
- Name the main entity explicitly and early (title, H1, first paragraph).
- Use the entity's full name once, then a consistent short form. Avoid pronouns that could point to two different things.
- Mention closely related entities that a knowledgeable writer would naturally include (for "espresso": crema, grind size, extraction time, portafilter, Arabica, Robusta).
- Disambiguate ambiguous names with context words ("Jaguar the car maker", "Mercury the planet").

## 2. Attributes
An **attribute** is a property of an entity; a **value** is the specific fact ("Eiffel Tower" → height → 330 m).

Build an attribute list for every main entity:
| Attribute type | Examples (entity: electric bike) |
|---|---|
| Defining | motor, battery, pedal assist |
| Measurable | range, weight, top speed, charge time, price |
| Classification | city, cargo, folding, mountain |
| Use and audience | commuters, deliveries, older riders |
| Process | how to charge, how to maintain, how to choose |
| Comparison | vs regular bike, vs e-scooter, brand vs brand |
| Problems | battery degradation, legal limits, theft |
| Context | laws by country, insurance, tax incentives |

Prioritise attributes by: (a) how essential they are to understanding the entity, (b) how much searchers ask about them, (c) how close they are to what the business sells. Cover essential ones on the main page; give high-demand, distinct ones their own pages.

## 3. Relationships
State relationships as clear sentences that read like facts: subject - relation - object ("Tesla manufactures the Model 3", "Lisbon is the capital of Portugal"). These are easy for parsers to extract and for AI systems to cite. Structured data can express the same facts in markup (see `on-page-and-technical.md`).

## 4. Search intent
Classify each query:
- **Informational** - learn something ("what is creatine").
- **Commercial investigation** - compare before buying ("best running shoes for flat feet", "X vs Y").
- **Transactional** - act now ("buy", "book", "price", "near me").
- **Navigational** - reach a brand or page ("brand login").
- **Local** - place-bound ("plumber in Leeds").

Also note:
- **Dominant vs secondary intent** - "pizza" usually means order nearby; recipes are secondary. Serve the dominant intent first.
- **Implied modifiers** - year, location, audience, budget, skill level.
- **Action intent** - queries with buy, book, compare, download, calculate need a page that lets the user do it, not just read about it.

## 5. Reading the SERP
For each target query, record:
1. Result types: articles, product pages, category pages, forums, videos, tools, local pack.
2. Features: featured snippet (paragraph/list/table), People Also Ask, image or video packs, knowledge panel, AI overview.
3. Format and angle of the top 5: length, structure, freshness, audience level.
4. Gaps: questions no one answers well, outdated facts, missing comparisons, no first-hand evidence.
Match the dominant format, then win on depth, clarity, evidence and usefulness.

## 6. Query research methods
- Search Console queries and pages (for existing sites: filter by the main entity).
- Autocomplete, alphabet expansion ("best e-bike a…", "b…"), People Also Ask, related searches.
- Keyword tools (volume, difficulty, parent topic) - treat volume as a hint, not a rule.
- Forums, Reddit, Quora, reviews and support tickets for real wording and pain points.
- Competitor and authority-site page inventories (sitemaps, top pages).
- Reference sources (encyclopedia entries, Wikidata) for the entity's attributes and related entities.
- LLM brainstorming for entity lists and question variants - always verify against real data.

## 7. Clustering
Group queries that return largely the same top results: they belong on one page. Queries with different result sets need different pages, even if wording is similar. Record per cluster: primary query, variants, combined demand, intent, format, competing URLs.

## 8. Query patterns
Spot reusable patterns ("best [product] for [use]", "[A] vs [B]", "how to [task] [object]", "[service] in [city]", "is [X] worth it"). A pattern that repeats across many entities can be served with a page template - as long as each page carries unique, useful information, not just swapped words.
