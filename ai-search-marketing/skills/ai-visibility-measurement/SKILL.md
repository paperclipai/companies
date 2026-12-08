---
name: ai-visibility-measurement
description: Measure whether ChatGPT, Gemini, Perplexity, Claude and Grok recommend a product, see who they name instead and which sites they cite, get next steps with evidence, and re-check after changes. Use for any AI visibility, GEO, AEO or "AI SEO" measurement, competitor research in AI answers, or before-and-after proof.
metadata:
  paperclip:
    tags:
      - marketing
      - ai-visibility
---

# AI visibility measurement (with Opazu)

Opazu asks AI assistants the questions buyers ask, **without the product's name in them**, through the official APIs with web search, and counts who gets named. Use it three ways, in this order of preference:

1. **Paperclip plugin tools** (if the board installed the Opazu plugin): `opazu.ai-visibility:check_ai_readiness`, `:who_ai_recommends`, `:check_ai_visibility`, `:get_check`, `:get_next_steps`, `:mark_step_done`, `:recheck`, `:account`. The plugin holds the API key and enforces the company's cost limit.
2. **CLI** (Node 18+): `npx -y opazu readiness <url>`, `npx -y opazu check --name "<name>" --url <site> --what "<buyer words>" --json`. Reads `OPAZU_API_KEY` from the environment and `opazu.json` from the working folder.
3. **REST API**: `https://www.opazu.com/api/v1`, header `Authorization: Bearer $OPAZU_API_KEY`. Docs: https://www.opazu.com/docs/api

## Free (no key, no approval)

- **AI readiness**: `GET /readiness?url=<site>` or `npx -y opazu readiness <site>`. Can AI crawlers read the site: robots.txt rules for AI crawlers, text without JavaScript, title, description, main heading, schema.org, sitemap, llms.txt. Every failed check has a `fix` to paste.
- **Who AI recommends in a category**: `GET /ai-picks?q=<category in buyer words>`. Published counts of which companies five AIs named for real buyer questions. Good for the competitor picture before spending anything.

## Paid (about $2; get approval first)

- **Price first**: `POST /checks` with `"dry_run": true` (or the plugin tool with `dry_run: true`). Tell the Head of Growth the price and the balance.
- **Check**: `POST /checks` with `business_name`, `website`, `business_type` (buyer words), `online: true` for an app or online store, or `online: false` plus `location: "City, ST"` for a local business. Always send `max_cost_cents` and an `Idempotency-Key` header so a retry never charges twice. Default: 7 questions on ChatGPT, Gemini and Perplexity = 21 answers. The first check without a key is free.
- **Poll**: `GET /checks/{report_id}` every 20 to 30 seconds until `status` is `done` (1 to 5 minutes).
- **Next steps**: `GET /checks/{report_id}/tasks`. 3 to 5 steps, each with `why` (the evidence), `what_to_do` and `who`.
- **Mark done**: `POST /checks/{report_id}/tasks/{task_id}/done` with `{"proof": "<url>"}`. Opazu checks the proof.
- **Re-check**: `POST /checks/{report_id}/recheck` 2 to 4 weeks after changes. Same questions and price; `change.verdict` is better, worse or inconclusive.

## How to report

- Counts, never ranks: "named in 3 of 21 answers (14%); ChatGPT 0 of 7, Gemini 1 of 7, Perplexity 2 of 7".
- Who is named instead (top 3 to 5 with counts), and the sites the AIs cited most.
- Link the full report (`report_url`) for people.
- Results vary run to run. Treat a move of one or two answers on a 21-answer check as noise; look for bigger moves or the same direction twice.
- Answers come from the official APIs with web search, which can differ from the consumer apps. Say so when it matters.

## Errors

- `402 over_max_cost`: the check costs more than the limit. Use fewer questions or engines, or ask for a higher limit.
- `402 insufficient_balance`: ask the board to top up (the message has the link).
- `409 busy` or `not_ready`: one check at a time per account; wait and poll.
- `429`: wait for `Retry-After`.
