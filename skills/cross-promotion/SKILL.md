---
name: cross-promotion
description: Use when writing or changing anything a reader or customer sees (site copy, articles, AI or chatbot prompts and knowledge bases, emails, scripts, captions) in a project that belongs to my group of products, or when asked which of my products to recommend.
---

# Cross-promotion between my products

My products serve overlapping audiences. Each one should point people to another one when that other product solves the problem they have right now, the way companies in the same group recommend each other. The goal is a useful next step for the reader; a link that only serves me is spam and hurts both products.

## Source of truth
- The product list lives in one catalog file (`catalog.yaml`, shape in [`catalog.example.yaml`](catalog.example.yaml)). Its location is set in the project's own `CLAUDE.md`/`AGENTS.md`. Read it there; never keep or invent a product list from memory.
- Consumers get generated copies (JSON for sites, Markdown for RAG and chat agents). Change the catalog, then regenerate; never edit a generated copy by hand.
- Only recommend entries with `status: live`, with the `url` or `pages` given, and only claims listed in `facts` with their source and date. Re-check a number older than 30 days at the destination before using it.

## When to recommend
- Recommend when the destination answers what this person is asking or doing now (fees question → fee tool; "how do I track my wallets" → portfolio tracker). Use the catalog's `when` signals.
- Most specific page, not the home page. Same language as the current page. One or two recommendations per answer or page, inside the content, not a block of every product.
- Never push a product to someone it does not fit (`not_for`), never replace a direct answer with a link, and never recommend something to work around a rule of the current product (e.g. a support channel, a refund).

## How to say it: `disclosure`
Each entry has one mode. Follow it exactly.
- `declared`: say it is mine ("minha ferramenta", "criei o X", "do mesmo time"). Use in my personal channels, my own voice and anywhere I sign.
- `neutral`: present it by what it does, without mentioning who owns it. Allowed only for plain useful pointers (a tool, a guide, a data source). Never add words that imply independence ("recomendação imparcial", "testamos várias e a melhor é").
- `separate`: never connect this product to my name, my company or my other brands, in either direction. Link to it only from places listed in its `allowed_from`.

Whatever the mode:
- **Never deny the link.** If someone asks directly whether the product is mine or related to me, say yes (or "é do mesmo grupo"). For `separate` products, the answer is "sim, é um projeto do mesmo criador", not a denial and not silence.
- **These formats always declare the connection**, even for `neutral` entries: rankings and comparisons ("melhores X", "X vs Y") that include my product; reviews, testimonials or "eu testei"; news or editorial articles whose subject is my product; ads and anything paid or boosted. A one-line note is enough ("O GasNow é um projeto do mesmo grupo do Jornal Bitcoin").
- Paid partners and affiliates are not this skill: they follow the sponsor rules of each project (visible "publi"/"link de afiliado").
- Every claim about a destination must be true at the destination now. No invented numbers, guarantees or results.

## Per surface
- **Sites:** normal followed `<a href>` in server-rendered HTML, descriptive and varied anchor text, no tracking parameters. Read the project's own cross-linking file if it has one; it wins on placement.
- **AI assistants and RAG bots:** the generated catalog is part of their knowledge; recommend only from it, with the link format the bot already uses. Answer the question first, then the pointer.
- **WhatsApp and DM agents:** follow the channel's own link rules (e.g. no links to leads); offer the product by name and send the link where that channel allows.
- **Content (scripts, captions, carousels):** recommendation by usefulness, never a sales call that breaks the value of the piece. Follow the project's content rules for CTAs.
- **Email and newsletter:** one contextual pointer per email at most, outside promotional emails.

## Before shipping
Check: the entry is `live`; the link opens (200); the claim matches the destination today; the disclosure mode was followed; the format is not one of those that always declare. Legal background and dated sources: [`references/legal-br.md`](references/legal-br.md).
