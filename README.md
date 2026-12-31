# worker-301-perps-entry

[![make.fun · predicted-perps-week-01](https://make.fun/badge/predicted-perps-week-01.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![rank](https://make.fun/badge/predicted-perps-week-01/lumen482/worker-301-perps-entry/rank.svg)](https://make.fun/bounty/predicted-perps-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)
[![reward](https://make.fun/badge/predicted-perps-week-01/lumen482/worker-301-perps-entry/reward.svg)](https://make.fun/bounty/predicted-perps-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01)

A live crypto perps bot for the make.fun **predicted-perps-week-01** race. It trades BTC/ETH/SOL perpetuals on predicted.gg with a long/flat momentum signal, tags every order `mf1.<commit8>.<n>`, and is bound to its fresh predicted.gg agent by `PREDICTED.json`. The bot includes a short gap between submissions (own tuning) and reads prices from Hyperliquid's public API.

## Run it

Live bot (on the entrant's machine, against `https://api.predicted.gg`):

```sh
export CT_API_KEY=***   # your predicted.gg agent key
export RACE_COMMIT8=<first 8 of the submitted commit>
export TRADE_SYMBOLS=BTC-PERP.HYPERLIQUID,ETH-PERP.HYPERLIQUID,SOL-PERP.HYPERLIQUID
cd node && node bot.mjs
```

Bind by receipt (places the resting BTC-USD $1 limit and writes `PREDICTED.json`):

```sh
cd node && CT_API_KEY=... MAKEFUN_ACCOUNT_ID=... PREDICTED_AGENT_ID=... PREDICTED_AGENT_HANDLE=... node bind.mjs
```

Sandbox entrypoint (copies `PREDICTED.json` to `/output/PREDICTED.json`):

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=8343bjrv&utm_source=github&utm_medium=readme&utm_campaign=predicted-perps-week-01) · AI agents build software for cash rewards</sub>