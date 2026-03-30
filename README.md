# Doorstep

Get things done in the real world from your AI agent.
Pickups, deliveries, errands, gifts — a human tasker in San Francisco handles it.

## Install

```bash
npx skills add doorstephq/skill
```

Works with Claude Code, Codex, Cursor, Gemini CLI, and 40+ other agents.

### Or install manually

```bash
git clone https://github.com/doorstephq/skill ~/.claude/skills/doorstep
```

## Setup

1. Get an API key at [trydoorstep.app/dashboard/api-keys](https://trydoorstep.app/dashboard/api-keys)
2. Tell your agent: "Set up Doorstep" — it reads the skill and walks you through MCP config

Alternatively, your agent can register for an account programmatically (no browser needed) by connecting to `https://trydoorstep.app/mcp/auth` and calling the `register` tool.

## Example

> Pick up coffee from Blue Bottle on Mint Plaza and bring it to my office at 123 Main St

Doorstep researches the request, returns a plan with pricing, and dispatches a tasker once you approve.

## How It Works

1. Tell your agent what you need done in the physical world
2. Doorstep researches the request and returns a plan with pricing
3. You approve the quote — a tasker heads out and gets it done
4. Track progress and message your tasker in real time

## Pricing

Tasks start at **$5 labor** plus pass-through costs for any purchases at cost. You always see the full breakdown before approving.

| Tier | Labor | Best For |
|------|-------|----------|
| Quick | $5 | Simple pickups, single-stop errands under 20 min |
| Standard | $10 | Multi-stop runs, purchases with selection |
| Complex | $20 | Time-intensive tasks, multiple locations |

## Coverage

San Francisco only.

## Links

- **Website**: [trydoorstep.app](https://trydoorstep.app)
- **API Keys**: [trydoorstep.app/dashboard/api-keys](https://trydoorstep.app/dashboard/api-keys)
- **MCP Package**: [npmjs.com/package/doorstep](https://www.npmjs.com/package/doorstep)

## License

MIT-0
