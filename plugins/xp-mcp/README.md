# xp-mcp

Find tickets, check all-in prices, and buy — on XP, inside Claude Code.

XP (xp.tickets) is a ticket marketplace for concerts, sports, theater, and comedy across the U.S. and Canada. On most resale sites, sellers set a price and buyers take it or leave it. On XP, buyers have a say too: buy at the listed price, make an offer on tickets another fan is selling, or set the price you'd go for and let it fill when tickets match. Every price is all-in. The number you see is the number you pay.

Searching and price checks need no account. Claude asks you to sign in to XP only when you're ready to buy or want to see your orders. To make an offer on tickets or sell your own, go to https://xp.tickets. More for people at https://xp.tickets/agents.

## Install

```
/plugin marketplace add blpt-hngr/xp-claude-plugins
/plugin install xp-mcp@xp-claude-plugins
```

Or via the CLI:

```bash
claude plugin marketplace add blpt-hngr/xp-claude-plugins
claude plugin install xp-mcp@xp-claude-plugins
```

Local testing from a clone of this repo:

```
/plugin marketplace add ./
/plugin install xp-mcp@xp-claude-plugins
```

Reload after install: `/reload-plugins`.

## What you get

| | |
|---|---|
| **MCP server** | `https://mcp.xp.tickets/mcp` — tools to browse, buy, and check your account |
| **Skills** | `xp-context` (background + glossary), `xp-tickets` (search → prices → buy), `xp-ticket-verification` (validate seat data) |
| **Slash commands** | `/xp-mcp:find-tickets`, `/xp-mcp:event-info` |
| **Sub-agent** | `ticket-purchase` — end-to-end ticket shopping concierge |

## Ask before you act

Buying is binding. `buy_tickets` runs in two phases:

1. `confirm=false` — a preview. Nothing is placed or charged.
2. Claude reads the preview back to you: event, date, section, quantity, all-in total.
3. `confirm=true` — only after you say yes, in this conversation.

Claude never skips the preview and never confirms on an earlier yes.

## Tools

Money is dollars everywhere, for example `max_price_usd`.

### Browse (no sign-in)

| Tool | What it does |
|---|---|
| `search_events` | Find events by performer, team, venue, city, or keyword |
| `search_performers` | Find an artist, team, or comedian |
| `search_venues` | Find a venue by name |
| `get_venue_details` | Venue info plus what's coming up there |
| `get_event_details` | Full event card: venue, performers, price preview, images |
| `get_ticket_listings` | Ticket options and all-in prices for one event |
| `get_market_read` | Lowest all-in price per area of the building |
| `get_recent_sales` | What tickets actually sold for recently |
| `get_price_history` | Daily get-in price over time |
| `get_seat_map` | Venue seating chart (layout, not a seat view) |
| `check_listing` | Poll a listing's status by correlation id (advanced; needs the `X-XP-Correlation-Id` header) |

### Buy

| Tool | What it does |
|---|---|
| `buy_tickets` | Buy listed tickets at the all-in price. Default rail is a Stripe card checkout link; preview, pay, then confirm with `checkout_session_id` |
| `get_order_status` | Status of one order by `order_uuid` |
| `get_my_orders` | Your recent orders and where each stands |

### Account

| Tool | What it does |
|---|---|
| `auth_status` | Am I signed in? Only when asked, or after a sign-in error |
| `get_user_account` | Profile, order history, referral stats |
| `get_my_tickets` | Tickets delivered to your XP account |
| `get_my_wallet` | XP wallet address and USDC balance |

## How to use

**Just ask** — skills auto-load based on intent:

```
Find me 2 tickets to a Knicks game in November under $200
What's the lowest all-in price for Taylor Swift at MSG?
Did my order for Friday's show go through?
I have section 104, row B, seats 4-6 for Knicks Nov 14, verify it
```

**Slash commands** for explicit invocation:

```
/xp-mcp:find-tickets Knicks vs Celtics
/xp-mcp:event-info Madison Square Garden Dec 15
```

**Sub-agent** for end-to-end flows:

```
Use the ticket-purchase agent to find me 2 tickets to a Knicks game in November under $200
```

## Signing in

Protected tools return a sign-in error the first time; your MCP client then starts XP's OAuth flow. Claude calls the tool you asked for directly rather than checking `auth_status` first.

## Data, privacy, and support

The plugin bundles no code of its own: it attaches the hosted MCP server at `https://mcp.xp.tickets/mcp` and ships Markdown skills, commands, and one agent definition. Every tool call goes to that server and nowhere else. Browsing sends only your query. Signed-in tools act on your XP account under XP's OAuth. Card payments for `buy_tickets` happen on a Stripe-hosted checkout page, not inside the tool.

- Privacy policy: https://xp.tickets/privacy-policy
- Support: https://xpsupport.zendesk.com/hc/en-us/requests/new

## Troubleshooting

- **Plugin missing after install** → `/reload-plugins` or restart Claude Code.
- **MCP tools not listed** → `/mcp` to confirm `xp` server attached. If absent, check `~/.claude/plugins/cache/xp-claude-plugins/xp-mcp/<sha>/.mcp.json`.
- **Wrong content cached** → `claude plugin uninstall xp-mcp@xp-claude-plugins` then `claude plugin install xp-mcp@xp-claude-plugins`. Local-dir marketplaces don't auto-bump version on file edits.

## See also

- XP for agents: https://xp.tickets/agents
- The XP MCP server itself: https://mcp.xp.tickets/mcp
- XP marketplace: https://xp.tickets
- [Claude Code plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
