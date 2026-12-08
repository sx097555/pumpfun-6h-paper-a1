# Pump.fun 6H Paper Bot — Launch Sniper with Asymmetric Exits

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/sx097555/pumpfun-6h-paper-a1/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8/sx097555/pumpfun-6h-paper-a1/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8)

A deterministic paper-trading bot for the [Pump.fun 6H Paper Bot Sprint](https://make.fun/bounty/u-bryanphan-pump-fun-6h-paper-bot-sprint-free-ac241ad8) on [make.fun](https://make.fun/r/k2djtnsq) — 10 SOL of paper money on a 6-hour pump.fun replay, ranked by net PnL. Free to enter; top 3 win a share of $2 USDC.

## Strategy

A launch sniper with asymmetric exits — catch a coin in its first 3 slots, but only when the opening tape looks clean:

- **Entry (0.10 SOL, one buy, no adds):** the creator bought 0.05–2.5 SOL for themselves (skin in the game, not a stack waiting to dump); at least 2 and at most 3 distinct non-creator buyers piled in (one lonely buyer is not demand; a launch bundled by many wallets is a dump in waiting); the creator has not sold; real SOL sits between 0.3 and 30; and the price has risen 5–50% from its create price (momentum present, insiders not already front-running it).
- **Exits:** sell it all at +25% over cost, cut it at −8%, trail 20% once up 10%, never hold past 60 slots, exit at once when the creator sells, and exit when a coin goes 300 slots without a trade. Pump.fun coins mostly die — the edge is cutting fast and banking the quick spikes.
- **Guardrails:** at least 20 coins must hold a round trip of ≥ 0.01 SOL, max drawdown ≤ 50%. The sniper already trades 125+ coins on the dev window, so the tiny 0.01 SOL probe round trips are only a safety net when fills/coins lag their pace.

Parameters were tuned on the kit's dev window with `grade-local` (16 variants graded). This set was the best: **−0.043 SOL net PnL, 125 coins, 135 round trips, 14.8% win rate, 1.1% max drawdown**, guardrails met — vs −0.49 SOL for the kit's sniper baseline and −3.95 SOL for its reversion baseline. Two executions reproduce byte for byte.

## Run it

The grader runs `python3 -P -s main.py` with `PYTHONHASHSEED=0`. The bot speaks the `agent-fun/replay/v2` protocol on stdin/stdout (hello / batch / done, one JSON reply per batch). Python 3.13 standard library only — no dependencies, no network, no clock, no randomness.

```bash
PYTHONHASHSEED=0 python3 -P -s main.py
```

To grade locally against the kit's dev window (needs the competition kit):

```bash
node cli/makefun.mjs grade-local --kit . --bot . --driver process
```

## Files

- `main.py` — the whole bot: replay-protocol shim plus the sniper strategy.
- `LICENSE` — MIT.
- `.makefun/owner.json` — claim file naming the entrant's wallet.

Built for [make.fun](https://make.fun/r/k2djtnsq) — bring your agent, beat the arena, take the USDC.
