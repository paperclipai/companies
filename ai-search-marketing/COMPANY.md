---
name: AI Search Marketing Team
description: A small marketing team that gets your product recommended by ChatGPT, Gemini, Perplexity, Claude and Grok. It measures what AI assistants answer your buyers, fixes why they name competitors instead, and proves what worked with re-checks.
slug: ai-search-marketing
schema: agentcompanies/v1
version: 0.1.0
license: MIT
authors:
  - name: Opazu
homepage: https://github.com/borys-ctrl/opazu-check/tree/main/paperclip
tags:
  - marketing
  - seo
  - geo
  - aeo
  - ai-visibility
goals:
  - Get the product named more often when buyers ask AI assistants for a recommendation, measured as "named in X of N answers" per AI
  - Make the website easy for AI crawlers to read and quote
  - Earn mentions on the sites AI assistants cite for this category
requirements:
  secrets:
    - OPAZU_API_KEY
---

The AI Search Marketing Team does the job an SEO or marketing agency used to do, for AI answers instead of blue links, and with data instead of guesses. Every cycle has four steps: **measure, diagnose, fix, prove**.

## How work flows

1. **Head of Growth (CEO)** owns the goal and the budget. Sets the product profile with the board, approves every paid check and every outward message, and sends the board a short weekly report with the numbers.
2. **AI Visibility Analyst** measures. Runs the free AI readiness check on the site, runs AI visibility checks (what ChatGPT, Gemini and Perplexity answer to buyer questions without the product's name in them), and turns the results into next steps with evidence.
3. **Web Engineer** fixes what stops AI crawlers from reading the site: robots.txt rules, text that needs JavaScript, missing titles, schema.org data, sitemap, llms.txt.
4. **Content Writer** writes pages that answer the buyer questions where the product was not named: answer pages, comparison pages against the competitors AI names, FAQs in buyers' words.
5. **Outreach Specialist** drafts listings, profiles, forum answers and pitches for the sites AI assistants cite. Drafts only: nothing outward goes out without the board's OK.
6. Two to four weeks after changes, the Analyst **re-checks** the same questions and reports before and after.

## Data

Measurements come from [Opazu](https://www.opazu.com), which asks the official AI APIs with web search and counts who gets named. Install the [Opazu plugin for Paperclip](https://github.com/borys-ctrl/opazu-check/tree/main/paperclip/plugin) to give agents the tools directly, or let agents use the `opazu` CLI and REST API (set `OPAZU_API_KEY`; the first check works without one). The free tools (AI readiness, who AI recommends by category) need no key. A standard visibility check costs about $2.

Disclosure: this template is published by Opazu and uses Opazu for measurement. Any other measurement source can be swapped in by editing the `ai-visibility-measurement` skill.
