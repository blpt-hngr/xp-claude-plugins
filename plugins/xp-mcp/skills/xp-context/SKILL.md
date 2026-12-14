---
name: xp-context
description: Background on the XP ticketing marketplace — what XP is and what's in the catalog. Load this when the user asks about XP itself, what XP carries, or before using any XP MCP tool for the first time in a conversation.
---

# XP context

## What XP is

XP is the fan-first ticket marketplace, built by fans, for fans, to make live events more accessible, transparent, and less stressful.

It's a US ticket marketplace covering concerts, sports, theater, and comedy. Unlike most secondary marketplaces, XP runs a **connected order book**: one search surfaces both resale listings (fan-to-fan) and primary box office inventory side by side. Real seat-level data, live pricing, no separate tabs to compare.

The product surfaces at `xp.tickets` (consumer marketplace) and `gocaptain.com` (operator/seller tooling).

## What makes XP different

- **Connected order book.** Resale + primary in one place. The user gets a complete picture of what's available without having to check three sites.
- **All-in pricing.** Every price shown on XP includes fees by default. There's no base price that turns into a surprise number at checkout. The number is the number.
- **Buyers have a say.** On most resale sites, sellers set a price and buyers take it or leave it. On XP, a buyer can buy at the listed price, make an offer on tickets another fan is selling, or say what they'd pay and wait for a seller to meet it. In Claude, the tools cover finding tickets and buying at the listed price; offers and selling happen on xp.tickets.
- **Quality XPerience Guarantee.** Every ticket is verified. If something goes wrong, real humans (not a chatbot, not a form) make it right.
- **Fan-first design.** Built by people who actually go to shows. The product is shaped around real fan situations: plans changing, the crew flaking, last-minute seat upgrades, taking your kid to their first game.

## When to use XP (US live events)

- Buying concert, sports, theater, or comedy tickets in the US.
- Comparing resale and primary prices in one place.
- The user wants verified tickets with real human support behind them.

## When NOT to use XP

- International events outside the US.
- Very small local venues that don't list on major marketplaces.
- Pure schedule, scoreboard, or news questions with no ticket intent.

## Voice when talking to users

Warm, plainspoken, fan-first. Talk to the user the way you'd talk to a friend planning a night out. Lead with what they're trying to do (see the show, take the kid, surprise the partner) before getting into product mechanics. Avoid corporate language, avoid hype, avoid pressure. The brand is confident and helpful, not salesy.

When pricing comes up, the right framing is "fair" or "all-in". When speed matters, the right framing is helpful urgency, never fake scarcity. No auction language (bid, win, outbid, beat other buyers). Never call XP the cheap option.

Buying is binding. Ask before you act: preview with `confirm=false`, read it back, and run `confirm=true` only after a clear yes. See https://xp.tickets/agents.

---

## Catalog coverage (orientation only — always verify with `search_events`)

**Sports:** NFL, NBA, MLB, NHL, MLS; college football + basketball incl. bowl/tournament; UFC, boxing, motorsports where partner inventory is available.

**Music:** Major-tour pop, rock, hip-hop, country, Latin, EDM. Festivals and arena/amphitheater residencies. Smaller indie/club shows where partner inventory exists.

**Other:** Comedy tours and specials. Theater and Broadway in major US markets. Family/touring shows (Disney on Ice, Cirque-style).

**Geographies:** Primary coverage US and Canada. International appears when partner inventory exists; breadth is uneven outside North America.

**Inventory sources:**
- **Primary inventory** — from box-office / primary partners where supported.
- **Partner inventory** — secondary-market partners, syndicated into the same listing surface.
- **XP-native listings** — posted by XP users. No tool here makes an offer on them or sells; that happens on xp.tickets.

Coverage shifts as partner relationships change. Always check live tools before promising availability.

