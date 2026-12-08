---
name: Set up the product profile
assignee: ceo
project: ai-search-growth
---

Ask the board for, and write down in this project:

1. **Product name** as buyers know it.
2. **Website.**
3. **What it is, in a buyer's words** ("invoicing app for freelancers", "family dentist in Austin, TX"). This decides which questions are asked, so get it right.
4. **Online or local.** For a local business, the city and state.
5. **Budget for paid checks** (a standard check is about $2) and whether an Opazu API key is set (plugin settings or `OPAZU_API_KEY`). Without a key, the first check is free.
6. **What the team may do without asking**: open pull requests on the site repo? Deploy? (Outward messages always need the board's OK.)

If the site's repository is available, also run `npx -y opazu init --name "<name>" --url <site> --what "<buyer words>"` there to save `opazu.json`.
