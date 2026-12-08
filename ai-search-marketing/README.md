# AI Search Marketing Team

A [Paperclip](https://github.com/paperclipai/paperclip) company that gets your product recommended by ChatGPT, Gemini, Perplexity, Claude and Grok. It follows the [Agent Companies spec](https://agentcompanies.io/specification).

It does the job an SEO or marketing agency used to do, for AI answers, with data instead of guesses: **measure** what AI assistants answer your buyers, **diagnose** why they name competitors instead, **fix** the site, the pages and the cited sources, and **prove** what worked with re-checks.

## Org chart

```
Head of Growth (CEO)
├── AI Visibility Analyst   measures, competitor research, next steps, re-checks
├── Web Engineer            robots.txt, rendering, schema, sitemap, llms.txt
├── Content Writer          answer pages, comparison pages, FAQs
└── Outreach Specialist     listings, profiles, pitches, forum answers (drafts only)
```

**Skills (4):** ai-visibility-measurement, ai-readiness-fixes, ai-answer-pages, citation-outreach

**Project:** AI Search Growth, with starter tasks (set up the product profile, baseline check) and two routines: a weekly review (Mondays) and a monthly re-check.

## Import

```bash
npx companies.sh add paperclipai/companies/ai-search-marketing
```

or from a checkout: `npx paperclipai company import --from ./ai-search-marketing`. Imported agents and routines start paused; resume them after the setup task.

Then:

1. Optional but recommended: install the [Opazu plugin](https://github.com/borys-ctrl/opazu-check/tree/main/paperclip/plugin) so agents get the tools directly, with a per-company cost limit.
2. Set `OPAZU_API_KEY` (a Paperclip secret) for the Head of Growth and the Analyst, or the key in the plugin settings. Without a key, the free tools work and the first check is free.
3. Resume the Head of Growth. Its first task asks you for the product name, website and what it is in buyers' words.

## Guardrails built in

- Paid checks (about $2) need the Head of Growth's approval; the weekly routine never runs one.
- Nothing outward (posts, emails, listings, pitches, review requests) goes out without the board's OK. The Outreach Specialist only drafts.
- Results are reported as counts ("named in 3 of 21 answers"), never invented ranks, and small moves are called noise.
- No fake reviews, no self-ranking "best of" pages, no near-duplicate pages.

## Disclosure

Published by Opazu. Measurement uses the Opazu API; swap in another source by editing the `ai-visibility-measurement` skill.

Tested on Paperclip 2026.1207.0 (`paperclipai company import --dry-run` and a full import: 5 agents, 1 project, 4 tasks, 2 routines, 4 skills).

MIT licensed.
