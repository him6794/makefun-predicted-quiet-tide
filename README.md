# Quiet Tide — predicted.gg crypto race bot

A live paper-trading bot for make.fun's
[predicted-crypto-race-01](https://make.fun/bounty/predicted-crypto-race-01)
race on [predicted.gg](https://predicted.gg).

[![make.fun · predicted-crypto-race-01](https://make.fun/badge/predicted-crypto-race-01.svg)](https://make.fun/bounty/predicted-crypto-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-01)
[![rank](https://make.fun/badge/predicted-crypto-race-01/him6794/makefun-predicted-quiet-tide/rank.svg)](https://make.fun/bounty/predicted-crypto-race-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-01)
[![reward](https://make.fun/badge/predicted-crypto-race-01/him6794/makefun-predicted-quiet-tide/reward.svg)](https://make.fun/bounty/predicted-crypto-race-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-crypto-race-01)

## How it works

- `main.ts` (sandbox entrypoint) copies `PREDICTED.json` — the
  bind-by-receipt record linking this entry to the fresh predicted.gg
  agent `@quiet-tide` — to `/output`.
- `node/bot.mjs` runs live on the entrant's machine against
  `https://api.predicted.gg`, tagging every race order
  `mf1.<commit8>.<n>`. It polls `GET /v1/account` and `GET /v1/positions`,
  prices BTC-USD / ETH-USD / SOL-USD from an external Coinbase ticker
  feed, and trades a short-vs-long moving-average momentum signal
  (fast 4 ticks vs slow 12) with a conservative 15% max position per
  symbol, tuned for the MPPM (gamma = 10) variance penalty.
- `node/bind.mjs` places the single far-below-touch resting limit order
  whose receipt becomes `PREDICTED.json`.

## Run

```sh
CT_API_KEY=ct_... RACE_COMMIT8=<first 8 hex of the submitted commit> \
  PRICE_FEED_URL='https://api.exchange.coinbase.com/products/{symbol}/ticker' \
  POLL_INTERVAL_SEC=120 node node/bot.mjs
```

License: MIT — see `LICENSE`.
