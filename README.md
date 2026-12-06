# Semantic SEO Expert

A Claude plugin with one skill that turns Claude into an entity-first, intent-driven SEO strategist and writer. It produces finished deliverables rather than generic advice.

## What it does
- **Website structure and topical maps**: hubs, clusters, URL hierarchy, internal-link plans and a prioritised publishing plan.
- **Content briefs**: titles, H1s, meta descriptions, question-led outlines, the opening answer for each section, entities to cover, sources, links and schema.
- **Writing and rewriting**: publish-ready articles, landing pages, category and product pages that answer first and stay specific and well-sourced. If you have already connected an article-writing tool such as WriterGPT, the skill can use it, after asking you.
- **Audits**: page and site audits with prioritised fixes and rewritten copy.
- **Traffic-drop diagnosis**: a step-by-step playbook against updates, site changes and competitors.
- **E-E-A-T and AI search**: author and brand signals, and passages that AI Overviews and chat assistants can quote.

## How to use
Install the plugin. Then ask Claude in plain language, for example:
- "Build a topical map for an online houseplant shop."
- "Write a content brief for 'how long do e-bike batteries last'."
- "Rewrite this page to rank for 'best standing desk for small spaces'."
- "Audit https://example.com/pricing for SEO."

The skill loads automatically when the request is about SEO, content strategy or site structure.

## Contents
- `skills/semantic-seo-expert/SKILL.md`: principles and workflows
- `skills/semantic-seo-expert/references/`: entities and intent, topical maps, content briefs, writing guidelines, on-page and technical SEO, audits and diagnostics, E-E-A-T and AI search

## Data and behaviour
The plugin contains only instructions and reference text. It runs no code of its own and declares no MCP servers.

The plugin declares no MCP servers, asks for no credentials and sends nothing anywhere. If you have separately connected an article-writing tool such as [WriterGPT](https://writer-gpt.com/), the skill may use it to write articles from your brief; that tool's own privacy policy and terms apply to what it receives, any quota or credits it uses are yours, and the skill asks for your confirmation before every generation.

If Claude has web search or browsing enabled, the skill may use them to look at live search results when you ask for research.

## Support
Questions or problems: open an issue at https://github.com/MrTalhaMTS/semantic-seo-expert/issues

## License
MIT. See `LICENSE`.
