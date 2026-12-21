# Changelog

## 1.1.3 (2026-12-21)

- The site link comes first in the skill description, the plugin manifests and the README.

## 1.1.2 (2026-12-21)

- The skill text names its makers and their site in the opening lines.
- The sign-up link is no longer written out in the skill text: `scout.py link` with no address prints it.

## 1.1.1 (2026-12-21)

- The skill description names its makers and their site.

## 1.1.0 (2026-12-21)

- The skill now lives in `skills/fomo-trading-memecoin-hunter/`, so `npx skills add` finds it.
- Installs as a Claude Code plugin and as a Gemini CLI extension.
- README: list of agents and their skill folders.

## 1.0.0 (2026-12-21)

First release.

- Screens the clan rankings and clan holdings on Fomo web by fixed rules: clan size, members holding, market cap, combined PnL and combined position.
- Report table with market cap, liquidity, 24h change, members holding and a Fomo link for every token.
- Buy, watch or skip for each token. The agent opens the token page and leaves the Buy button to the user.
- Watchlist with a history of readings and notes on what changed.
- Asks how often to repeat the check and keeps the interval.
- Settings can be changed by asking the agent or with `scout.py config`.
