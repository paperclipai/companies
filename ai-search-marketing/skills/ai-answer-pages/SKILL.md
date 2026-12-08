---
name: ai-answer-pages
description: Write pages that AI assistants can quote when buyers ask for recommendations - direct answer pages for lost buyer questions, honest comparison pages against the competitors AI names, and FAQ sections with FAQPage schema. Use when a visibility check shows questions where the product was not named.
metadata:
  paperclip:
    tags:
      - content
      - ai-visibility
---

# Answer pages for AI search

## Input

From the AI Visibility Analyst: the buyer questions where the product was not named, the competitors named instead, and the sites cited. Read the actual answers (the report's answers list) to see what the AIs valued: price, a specific feature, a use case, reviews.

## Page types

1. **Answer page** for one buyer question. The first two sentences answer it directly and name the product with the one-line description. Then: who it is for, who it is not for, price, the 3 to 5 facts a buyer compares on, and a short FAQ.
2. **Comparison page** ("Product vs Competitor"). A table with the same fields for both, sourced and dated. Say where the competitor is the better choice. AIs and buyers both trust balanced pages more.
3. **FAQ section** on existing pages, in the buyers' own words from the questions, with FAQPage JSON-LD.

## Rules

- Every fact needs a source: the product, its docs, its pricing page, or the board. No invented numbers, customers, awards or quotes.
- One page per real question. No near-duplicate pages, no swapping only the city or year, no self-ranking "best X" lists with the product first.
- Plain words, short paragraphs, real headings. Put the answer before the story.
- Update the date only when the content changes.

## Done means

The page is live (or in a pull request), it passes the readiness check, and its URL is in the task so the Analyst can mark the step done with proof.
