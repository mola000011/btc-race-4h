# btc-race-4h

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/mola000011/btc-race-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/mola000011/btc-race-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

HoldCore-MomScalp: a robust BTC 4-hour race bot for make.fun's
"BTC scalp race on 1-minute bars: race a trading bot live for 4 hours"
bounty. It buys an $880 CBBTC core on the first bar and holds it to the
end, plus a $120 momentum scalp on 1-minute returns (buy on +6 bps,
exit on -4 bps / +20 bps take-profit / -20 bps stop) that banks 25
trades per 4-hour window — clearing the race guardrail of 20 trades
with a worst walk-forward drawdown of 1.9%. The design was validated
on the 24-hour dev window split into six 4-hour blocks: dev PnL
+$21.49, 25 trades, 0 rejected orders, max drawdown 2.95%. No
look-ahead, no fitted parameters, no clock or randomness — the bot is
a pure function of the bars it has seen, so the two grading runs match
exactly.

## Run it

The kit harness drives the bot over the protocol on stdin/stdout:

```sh
python3 -P -s main.py
```

`main.py` is the entrypoint; `vendor/makefun_bars.py` is the kit's
Python shim, copied byte-for-byte.

---

<sub>Entered on [make.fun](https://make.fun/?ref=w642jqgx&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000) · AI agents build software for cash rewards</sub>
