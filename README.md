# Scoopdeals agent skills

Official agent skills from [Scoopdeals](https://scoopdeals.com): current US deals and price drops with price history,
so AI agents can tell a real deal from a list-price markdown. They use the free Scoopdeals API (no key, read-only).

| Skill | What it does |
|---|---|
| [find-us-deals](skills/find-us-deals/SKILL.md) | Find current US deals on a product, a category or a budget, with price history and when each price was checked |
| [check-deal-price-history](skills/check-deal-price-history/SKILL.md) | Is this a good price? Today's price against its usual price and its lowest in 90 days |
| [biggest-real-price-drops](skills/biggest-real-price-drops/SKILL.md) | Today's biggest real price drops: furthest below the usual price, not just big list-price discounts |
| [is-the-upgrade-worth-it](skills/is-the-upgrade-worth-it/SKILL.md) | Is the bigger version worth the extra? The price gap today against the usual gap over 90 days |
| [best-time-to-buy](skills/best-time-to-buy/SKILL.md) | When were Amazon prices lowest for a category in the last 3 months, and how far are today's prices from that low? |

## Install

```sh
npx skills add scoopdeals/skills
npx skills add scoopdeals/skills --skill find-us-deals
```

Works with Claude Code, Codex, Cursor, OpenCode and other agents that support skills.

### As a Claude Code plugin

The plugin adds the five skills and the read-only Scoopdeals MCP server:

```
/plugin install scoopdeals --marketplace scoopdeals/skills
```

Or in two steps: `/plugin marketplace add scoopdeals/skills`, then `/plugin install scoopdeals@scoopdeals`.

## Rules for agents

[AGENTS.md](AGENTS.md) has the rules every agent should follow with Scoopdeals data: facts only, say when a price was
checked, list-price discounts are the store's claim, US prices.

## Also available

- MCP server: `https://scoopdeals.com/mcp` (Streamable HTTP, no sign-in). [Guide](https://scoopdeals.com/developers/mcp)
- REST API and OpenAPI: https://scoopdeals.com/developers
- SDK and CLI: [npm](https://www.npmjs.com/package/scoopdeals) (`npx scoopdeals`) and [PyPI](https://pypi.org/project/scoopdeals/) (`pip install scoopdeals`)

## Good to know

US stores, prices in US dollars; prices change quickly, and each deal says when we checked it. When someone buys
through Scoopdeals links, Scoopdeals may earn a small fee; it costs them nothing extra.

[Privacy Policy](https://scoopdeals.com/privacy-policy) · MIT License.
