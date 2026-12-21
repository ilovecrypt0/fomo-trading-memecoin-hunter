# Fomo Trading: MemeCoin Hunter

A skill for AI agents that looks through the Clans tab of [Fomo web](https://fomo.family/r/GemQueenX) and brings back a short list of small tokens that several members of a big clan are holding and that have not run yet. For every token on the list the agent asks you one thing: buy, watch or skip.

Made by Gemqueenx at [fomotrading.app](https://fomotrading.app/).

## What it does

Clans on Fomo are groups of traders who share their positions. When four or five members of a 25-member clan sit in the same $300K token and it is still close to their entry, that is worth a look. Finding those rows by hand means opening every big clan and scrolling through hundreds of holdings. The agent does that part.

1. It opens the clan ranking in your own browser, where you are already signed in to Fomo.
2. It reads the holdings of the big clans and keeps the rows that pass the rules below.
3. It shows you a table: token, chain, market cap, liquidity, 24h change, members holding, clan, combined position, combined PnL and a Fomo link.
4. It asks what you want to do with each token.
5. It asks how often you want the check repeated: every few hours, once a day or only when you ask.

| You say | The agent does |
|---|---|
| Buy | Opens the token's page on Fomo. You pick the amount and press Buy yourself. |
| Watch | Saves the token and its numbers, and compares them the next time you ask. |
| Skip | Drops the token and does not show it again. |

The agent never presses Buy, Sell or Deposit, never types an amount and never signs in for you. That is written into the skill as a rule, because it works next to an account with real money in it.

## The rules

| Setting | Default | Meaning |
|---|---|---|
| `timeframe` | `ALL` | Which clan ranking is read first: `24H`, `7D`, `30D` or `ALL` |
| `min_clan_members` | 20 | Only clans with at least this many members |
| `min_holders` | 4 | At least this many members of the clan hold the token |
| `max_market_cap` | 1000000 | Market cap under this, in dollars |
| `max_pnl_pct` | 50 | Combined PnL of the members at most this, so tokens that already ran are left out |
| `min_position_usd` | 1000 | Combined position of the members at least this |
| `max_clans` | 10 | How many clans are read in one run |
| `max_results` | 10 | Longest list shown |

Ask the agent to change any of them ("only clans from the past week", "at least 6 members holding", "up to $2M market cap"), or run `python3 scripts/scout.py config --set min_holders=6`.

## What you need

- An AI agent that loads skills in the `SKILL.md` format. The list is below.
- A browser tool that works in your own Chrome, where you are signed in at fomo.family. Claude in Chrome, Browser MCP and Chrome DevTools MCP all do.
- Python 3. The script uses the standard library only.

## Agents it works with

The skill is a plain `SKILL.md` folder, the open Agent Skills format, so any agent that reads that format can load it. Put the folder where your agent looks for personal skills:

| Agent | Folder for the skill |
|---|---|
| Claude Code | `~/.claude/skills/` |
| Claude desktop app and claude.ai | No folder: upload the release ZIP under Customize, then Skills |
| OpenAI Codex CLI | `~/.agents/skills/` |
| Grok Build (xAI's Grok agent) | `~/.grok/skills/` or `~/.agents/skills/` |
| Cursor | `~/.cursor/skills/` or `~/.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` |
| Google Antigravity | `~/.gemini/config/skills/` or `~/.agents/skills/` |
| GitHub Copilot (CLI and VS Code agent mode) | `~/.copilot/skills/` or `~/.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` or `~/.agents/skills/` |
| Goose | `~/.agents/skills/` |
| Amp | `~/.config/agents/skills/` or `~/.agents/skills/` |
| Windsurf (now Devin Desktop) | `~/.config/devin/skills/` or `~/.agents/skills/` |
| Cline | `~/.cline/skills/` |
| Roo Code | `~/.roo/skills/` or `~/.agents/skills/` |
| Kiro | `~/.kiro/skills/` |
| Factory Droid | `~/.factory/skills/` or `~/.agents/skills/` |
| Junie (JetBrains) | `~/.junie/skills/` |
| OpenHands | `~/.agents/skills/` |
| OpenClaw | `~/.agents/skills/` |
| Hermes Agent | `~/.hermes/skills/` |

The folders come from each agent's own documentation as of December 2026. We tested the skill with Claude Code and Browser MCP. In the other agents it loads the same way, and what it can do there depends on the browser tool you connect: the agent has to reach the Chrome where you are signed in to Fomo. An agent that only has a sandboxed or cloud browser cannot see your Fomo session.

## Install

With the skills CLI, which puts the skill in the right folder for the agent you pick:

```bash
npx skills add ilovecrypt0/fomo-trading-memecoin-hunter
```

As a Claude Code plugin:

```
/plugin marketplace add ilovecrypt0/fomo-trading-memecoin-hunter
/plugin install fomo-trading-memecoin-hunter@fomo-trading
```

As a Gemini CLI extension:

```bash
gemini extensions install https://github.com/ilovecrypt0/fomo-trading-memecoin-hunter
```

By hand: download the ZIP from [Releases](https://github.com/ilovecrypt0/fomo-trading-memecoin-hunter/releases), unpack it and move the `fomo-trading-memecoin-hunter` folder into your agent's folder from the table above. For the Claude desktop app, upload the same ZIP.

## Use

Sign in to Fomo in your browser, then ask in your own words:

- "What are the big Fomo clans holding that is still small?"
- "Find me memecoins on Fomo with the clan screen, past week only."
- "How are my watched tokens doing?"

After the first list the agent asks how often it should check again. Tell it "every 6 hours", "once a day" or "only when I ask". If your agent can run tasks on a timer it sets the check up and tells you how to stop it. If it cannot, it tells you so and checks whether one is due each time you open a session. A timed check reports new matches and what changed on your watchlist. It does not buy anything.

A run takes about a minute and makes a few dozen read requests, the same ones the Fomo page makes for itself.

The table looks like this (made-up rows, to show the shape):

| # | Token | Chain | Market cap | Liquidity | 24h | Members holding | Clan | Combined position | Combined PnL | Fomo link |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | AAA | solana | $248.8K | $41.2K | -6.1% | 21 of 25 | Clan one | $1,674 | -18.7% | fomo.family/tokens/solana/…?r=gemqueenx |
| 2 | BBB | bnb | $120.9K | $28.5K | +3.4% | 11 of 28 | Clan two | $5,210 | +21.4% | fomo.family/tokens/bnb/…?r=gemqueenx |

Under the table the agent lists what it left out and why, for example tokens over the market cap limit.

## Files

| File | What it is |
|---|---|
| `skills/fomo-trading-memecoin-hunter/SKILL.md` | The instructions the agent follows |
| `skills/fomo-trading-memecoin-hunter/scripts/scout.py` | Settings, filtering, the report table, the watchlist, the check interval and the link helper |
| `skills/fomo-trading-memecoin-hunter/scripts/collect.js` | Reads the clan rankings and holdings inside the Fomo tab |
| `.claude-plugin/`, `.cursor-plugin/`, `gemini-extension.json` | Manifests that let Claude Code, Cursor and Gemini CLI install the skill as a plugin or extension |

Your settings, watchlist and skipped tokens stay on your computer, in `~/.fomo-memecoin-hunter/`. Nothing is sent anywhere except the read requests to Fomo from your own browser session.

## Fomo referral code

Every Fomo link the agent shows or opens ends in `?r=gemqueenx`, the referral code of fomotrading.app. The agent says so when it shows the list.

| Your account | What the code does |
|---|---|
| New Fomo account | Fomo's 0.50% trading fee becomes 0.45%, and fomotrading.app earns a share of the fees |
| Existing account | Nothing changes |

To sign up with the code, open [fomo.family/r/GemQueenX](https://fomo.family/r/GemQueenX). The full guide is at [fomotrading.app/referral-code](https://fomotrading.app/referral-code/).

## Risk

The skill is a filter with fixed rules. It is not financial advice and it does not predict anything. Tokens under a $1M market cap can lose most of their value in hours and can go to zero, and thin liquidity can make them hard to sell. Clan data only shows what members hold on Fomo. Only trade money you can afford to lose.

## About

| | |
|---|---|
| Name | Fomo Trading: MemeCoin Hunter |
| Author | Gemqueenx |
| Site | [fomotrading.app](https://fomotrading.app/), guides for the Fomo app |
| Version | 1.1.1 ([changelog](CHANGELOG.md)) |
| Format | Agent Skill (`SKILL.md`), also packaged as a Claude Code plugin and a Gemini CLI extension |
| Works with | Claude Code, Claude desktop app, Codex CLI, Grok Build, Cursor, Gemini CLI, Antigravity, GitHub Copilot, OpenCode, Goose, Amp, Devin Desktop, Cline, Roo Code, Kiro, Factory Droid, Junie, OpenHands, OpenClaw, Hermes Agent |
| Referral code | GEMQUEENX, in every Fomo link |
| License | MIT |

This is an independent tool, not an official Fomo product.
