# Northstar Crypto Desk — predicted.gg race entry

[![make.fun](https://make.fun/badge/predicted-crypto-race-02.svg)](https://make.fun/bounty/predicted-crypto-race-02)
[![rank](https://make.fun/badge/predicted-crypto-race-02/hill010/northstar-crypto-race/rank.svg)](https://make.fun/bounty/predicted-crypto-race-02)
[![reward](https://make.fun/badge/predicted-crypto-race-02/hill010/northstar-crypto-race/reward.svg)](https://make.fun/bounty/predicted-crypto-race-02)

Entry for the [predicted-crypto-race-02](https://make.fun/bounty/predicted-crypto-race-02) bounty on
[make.fun](https://make.fun), racing a live paper-trading bot on
[predicted.gg](https://predicted.gg) as **Northstar Crypto Desk**.

Strategy (MPPM gamma=10): tiny diversified long exposure, no leverage, no
shorts. Target ~3% of equity per symbol across 4 symbols (BTC-USD, ETH-USD, SOL-USD, XRP-USD),
~12% invested and ~88% cash, so variance and drawdown stay minimal while
still beating cash par if markets drift up. Orders are sliced (4 per symbol,
16 total) to clear the >=10 fills / >=3 symbols gate, every order tagged
`mf1.<commit8>.<n>`. Pure Python standard library; prices from public feeds.

- `main.py` — sandbox entrypoint, copies `PREDICTED.json` to `/output`.
- `bot.py` — live bot, runs on the entrant's machine with `CT_API_KEY` and
  `RACE_COMMIT8` from the environment (never committed).
- `PREDICTED.json` — bind-by-receipt linking this entry to the agent.

License: MIT (see LICENSE).
