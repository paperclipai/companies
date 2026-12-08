---
name: ai-readiness-fixes
description: Fix what stops AI crawlers and AI search from reading a website - robots.txt rules for AI bots, JavaScript-only content, titles, headings, schema.org JSON-LD, sitemap, llms.txt and canonical URLs - and verify with a free readiness check. Use when a readiness check fails or before publishing new pages.
metadata:
  paperclip:
    tags:
      - web
      - ai-visibility
---

# AI readiness fixes

Run the free check first: `npx -y opazu readiness <site> --json` (or the Opazu plugin tool `check_ai_readiness`, or `GET https://www.opazu.com/api/v1/readiness?url=<site>`). Each failed check has `finding`, `why`, `fix` and `fix_file`.

## Common fixes

1. **robots.txt**: allow AI search crawlers (OAI-SearchBot, ChatGPT-User, PerplexityBot, Perplexity-User, Claude-SearchBot, Claude-User, Google-Extended is for training only). Blocking a search crawler keeps the site out of that assistant's live answers. Training crawlers (GPTBot, ClaudeBot, CCBot) are the owner's choice: ask the board.
2. **Text without JavaScript**: AI crawlers mostly do not run JavaScript. Render the main content on the server or pre-render it. Check with `curl -s <url> | grep -c "<a phrase from the page>"`.
3. **Title, meta description, one H1** that say what the product is in buyer words.
4. **schema.org JSON-LD**: Organization (or LocalBusiness), Product or SoftwareApplication with offers, FAQPage on FAQ sections, BreadcrumbList.
5. **sitemap.xml** listing every public page, referenced from robots.txt.
6. **llms.txt** at the root: a short markdown summary of the product and links to the key pages.
7. **Canonical URL** on every page; one host (www or not), https only.

## Done means

- The fix is in a pull request with a short explanation for each change.
- After deploy, the readiness check passes for that item. Paste the before and after score in the task.
- The AI Visibility Analyst is told, so the matching next step can be marked done with the URL as proof.
