# Semantic SEO Expert

A Claude plugin with one skill that turns Claude into an entity-first, intent-driven SEO strategist and writer. It produces finished deliverables rather than generic advice.

## What it does
- **Website structure and topical maps**: hubs, clusters, URL hierarchy, internal-link plans and a prioritised publishing plan.
- **Content briefs**: titles, H1s, meta descriptions, question-led outlines, the opening answer for each section, entities to cover, sources, links and schema.
- **Writing and rewriting**: publish-ready articles, landing pages, category and product pages that answer first and stay specific and well-sourced. With a [WriterGPT](https://writer-gpt.com/) API key set, articles are generated through the bundled WriterGPT MCP server using the brief.
- **Audits**: page and site audits with prioritised fixes and rewritten copy.
- **Traffic-drop diagnosis**: a step-by-step playbook against updates, site changes and competitors.
- **E-E-A-T and AI search**: author and brand signals, and passages that AI Overviews and chat assistants can quote.

## How to use
Install the plugin. To write through WriterGPT, enter your WriterGPT API key when Claude asks for the plugin's settings (you can leave it empty). Then ask Claude in plain language, for example:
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

**WriterGPT MCP server (optional).** The plugin declares one remote MCP server, `writer-gpt`, at `https://npfnholmepecjiepradj.supabase.co/functions/v1/mcp-server` (WriterGPT's hosted MCP endpoint, documented at https://writer-gpt.com/docs/api). When you enable the plugin, Claude asks for your WriterGPT API key; it is optional, is stored in your system's secure credential store, and is sent only to that endpoint as an `Authorization` header. With a key set, the skill writes articles through WriterGPT: it sends WriterGPT the article topics, the content brief, the generation settings and, if you provide it, your site URL for internal links, and reads back the generated articles. Generating articles uses your WriterGPT word quota or MCP article credits, so the skill asks for your confirmation before every generation, and it never publishes anything. WriterGPT's [privacy policy](https://writer-gpt.com/privacy-policy) and [terms of service](https://writer-gpt.com/terms-of-service) apply to that data; the plugin author does not receive or store any of it. Without a key, the server is not used and nothing is sent anywhere.

If Claude has web search or browsing enabled, the skill may use them to look at live search results when you ask for research.

## Support
Questions or problems: open an issue at https://github.com/MrTalhaMTS/semantic-seo-expert/issues

## License
MIT. See `LICENSE`.
