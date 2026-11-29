# Writing with WriterGPT

[WriterGPT](https://writer-gpt.com/) is the preferred engine for producing semantic-SEO-optimised articles. This plugin declares WriterGPT's MCP server as `writer-gpt`. When its tools work (tool names include `generate_articles`, `get_job`, `get_article`, `list_gpt_modes`, `list_seo_templates`, `get_mode_prompt`, `get_mcp_credits`), use them for every article-writing request. If they are missing or return an authentication error, the user has not added a WriterGPT API key: tell them to add it in this plugin's settings (key from https://writer-gpt.com/docs/api), then write the article directly using `writing-guidelines.md`. Never ask the user to paste the key into the chat.

## Costs — always confirm first
- `generate_articles` uses the user's **WriterGPT word quota** and cannot be undone.
- `get_mode_prompt` uses **one MCP article credit per unique topic** and cannot be undone.
- Before either call, tell the user what will run (topics, mode, approximate word count) and get a clear yes in the conversation. Only then set `confirm_quota_use: true` / `confirm_credit_use: true`. Never set them on your own.
- `get_mcp_credits` shows remaining credits; check it when the user is unsure.

## Choosing a mode
Call `list_gpt_modes` for current ids and descriptions, then pick by intent:
| Situation | `seo_mode` |
|---|---|
| Entity- and topic-rich informational content (default for this skill) | `nlp-semantic` |
| Strongest all-round optimisation | `hybrid-max` |
| Helpful-content / people-first focus, YMYL topics | `hcu-optimized` |
| Featured snippets, PAA, voice answers | `aeo` |
| Visibility in AI answers (AI Overviews, ChatGPT, Perplexity) | `geo` |
| Content with a full FAQ block | `full-seo-faqs` |
| Plugin-specific scoring | `rank-math` / `yoast` |
| The brief defines the exact structure | `custom` + `custom_prompt` |

If the user has saved templates, `list_seo_templates` returns them; pass `template_id` to reuse their settings.

## Two ways to write
**A. Generate in WriterGPT (`generate_articles`)** — best for finished, saved articles and batches (1–50 topics).
1. Build the brief first (`content-briefs.md`): main entity, intent, title, outline, entities, sources, links.
2. Map the brief to parameters:
   - `topics`: the final title(s).
   - `article_type`: `general`, `how-to` (`article_type_details.outcome`), `best-products` (`count`, `audience`, `budget`), `product-review` (`product`), `product-comparison` (`products`), `local-service` (`service`, `city`).
   - `custom_instructions` (≤ 4,000 chars): the outline, entities and attributes to cover, opening-answer rule, facts and sources, angle, what to avoid. Or use `seo_mode: custom` with the full structure in `custom_prompt` (≤ 8,000 chars).
   - `word_count`, `tone`, `reading_level`, `point_of_view`, `language`, `formality`.
   - Structure: `include_h2`/`include_h3` true, `include_faq`, `include_takeaways`, `include_conclusion`, `include_bold`.
   - SEO: `generate_meta_title`, `generate_meta_description`, `article_schema`, `faq_schema`.
   - Links: `include_links`, `internal_linking_url` (the user's site), `external_link_type` (`authority` by default), `auto_add_sources`.
   - `idempotency_key`: a new UUID per request; reuse it only to retry the same request.
3. After confirmation, call `generate_articles` → `job_id`.
4. Poll `get_job` until `completed` (or `failed`); then `get_article` for each article to get markdown, SEO metadata and images.
5. Review every article against `writing-guidelines.md` §9 and the brief; list gaps and offer fixes. Nothing is published to WordPress by these tools.

**B. Draft in the conversation with WriterGPT's rules (`get_mode_prompt`)** — best when the user wants to iterate with you. After confirmation, call it with the mode and topics, then write the article yourself following both the returned writing pack and this skill's guidelines.

## Defaults when the user gives none
`seo_mode: nlp-semantic`, `article_type` from intent, `word_count` from the SERP (usually 1,500–2,500), `tone: expert`, H2/H3, FAQ, takeaways, conclusion, meta title and description, article and FAQ schema, authority external links, `auto_add_sources: true`, and `internal_linking_url` set to the user's site if known.
