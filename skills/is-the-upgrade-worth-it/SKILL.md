---
name: is-the-upgrade-worth-it
description: Answer "is the bigger or newer version worth the extra money?" for two versions of one product (for example 256GB vs 512GB, or two models of a vacuum) using Scoopdeals' daily Amazon price comparisons - the price gap today, whether it is smaller or bigger than usual over 90 days, and what changed. Use when someone is choosing between two versions of a product sold on Amazon in the US.
---

# Is the upgrade worth it? (Scoopdeals)

Scoopdeals checks the Amazon prices of both versions of a product together every day and keeps 90 days of the price gap. US prices in US dollars.

## When to use

- "Is the 512GB worth it over the 256GB?"
- "Dyson V10 Origin or V10 Konical: which one should I get?"
- "Is now a good time to get the bigger model?"

## Steps

1. Read the list of comparisons, each with today's answer in one sentence:

   ```
   GET https://scoopdeals.com/upgrade/llms.txt
   ```

   It is plain markdown: one line per comparison, `- [<name>](<url>): <today's answer>`, newest first.

2. Find the comparison for the product the person named (match the product and both versions). If there is none, say Scoopdeals does not compare these two versions yet, and offer to search current deals on each one with the `find-us-deals` skill.

3. Answer with:
   - today's answer from the line (the price gap and how it compares with the usual gap),
   - what the extra money buys, if the person told you how they will use it,
   - the comparison page link, which shows 90 days of both prices, the specs side by side and other stores.

## Rules

- Use only the gap and dates the file states. Never invent a price, a gap or a spec.
- Say that prices are Amazon US prices and change quickly; the comparison page says when they were checked.
- Buying through Scoopdeals links costs nothing extra.
