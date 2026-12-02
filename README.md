# ahcheng91-stocks-race-24h

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/AhCheng91/ahcheng91-stocks-race-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/AhCheng91/ahcheng91-stocks-race-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400)

Steady Basket: a low-turnover long-only bot for make.fun's 24-hour tokenized-stock race
(NVDAx, QQQx, SPYx and TSLAx on Solana). It holds the two volatile names at half of equity
each, protects the position with a basket crash brake, and spends almost nothing on fees.

## Run it

```sh
node main.ts
```

It speaks `agent-fun/bars-replay/v1` on stdin/stdout and needs Node 22 or later and nothing
else: the standard library plus the vendored kit shim in `vendor/`.
