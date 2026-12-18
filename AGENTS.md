# Rules for AI agents using Scoopdeals data

These rules apply to any agent (Claude Code, Codex, Cursor, Copilot and others) that uses the skills in this
repository, the Scoopdeals MCP server (`https://scoopdeals.com/mcp`) or the Scoopdeals API
(`https://scoopdeals.com/wp-json/sdh/v1`, docs at https://scoopdeals.com/developers).

## Facts, not guesses

- Use only what the API or MCP server returned. Never invent a price, a coupon, stock, a store, a date, a
  statistic or price history.
- Say when each price was checked (`price_history_checked`, or `posted`). Prices change quickly; the store's price
  at checkout is the one that counts.
- These are US deals with prices in US dollars. Say so to people outside the US; never guess a region from where
  someone is.

## Discounts

- `percent_off` is against the store's list price: the store's own claim. Call it "% off the list price", never a
  verified saving.
- `percent_below_usual_price` and `lowest_in_90_days` come from Amazon price history: that is the evidence a deal is
  real. Rank "best" or "real" deals by these.
- `lowest_in_90_days: null` means "not confirmed now", not "no".

## Links and fair use

- Send people to the deal page `url` on scoopdeals.com; it links to the store. Do not build store or affiliate links
  yourself. When someone buys through Scoopdeals links, Scoopdeals may earn a small fee; it costs them nothing extra.
- Keep to about one request a second (60 a minute). Cache answers for a few minutes rather than repeating calls.
- The API and MCP server are read-only and free, with no key or sign-in.

## Changing these skills

- Skills live in `skills/<name>/SKILL.md` with `name` and `description` frontmatter. Keep each skill to one task.
- Keep the rules above in every skill. Check a change with `npx skills add ./ --list` and
  `claude plugin validate .`.
