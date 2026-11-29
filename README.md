# Semantic SEO Expert

A Claude plugin with one skill that turns Claude into an entity-first, intent-driven SEO strategist and writer. It produces finished deliverables rather than generic advice.

## What it does
- **Website structure and topical maps**: hubs, clusters, URL hierarchy, internal-link plans and a prioritised publishing plan.
- **Content briefs**: titles, H1s, meta descriptions, question-led outlines, the opening answer for each section, entities to cover, sources, links and schema.
- **Writing and rewriting**: publish-ready articles, landing pages, category and product pages that answer first and stay specific and well-sourced.
- **Audits**: page and site audits with prioritised fixes and rewritten copy.
- **Traffic-drop diagnosis**: a step-by-step playbook against updates, site changes and competitors.
- **E-E-A-T and AI search**: author and brand signals, and passages that AI Overviews and chat assistants can quote.

## How to use
Install the plugin, then ask Claude in plain language, for example:
- "Build a topical map for an online houseplant shop."
- "Write a content brief for 'how long do e-bike batteries last'."
- "Rewrite this page to rank for 'best standing desk for small spaces'."
- "Audit https://example.com/pricing for SEO."

The skill loads automatically when the request is about SEO, content strategy or site structure.

## Contents
- `skills/semantic-seo-expert/SKILL.md`: principles and workflows
- `skills/semantic-seo-expert/references/`: entities and intent, topical maps, content briefs, writing guidelines, on-page and technical SEO, audits and diagnostics, E-E-A-T and AI search

## Data and behaviour
The plugin contains only instructions and reference text. It runs no code, calls no external services, and collects or stores no data. If Claude has web search or browsing enabled, it may use them to look at live search results when you ask for research.

## License
MIT. See `LICENSE`.
