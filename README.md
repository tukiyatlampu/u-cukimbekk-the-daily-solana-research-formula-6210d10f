[![make.fun · u-cukimbekk-the-daily-solana-research-formula-6210d10f](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![rank](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/tukiyatlampu/u-cukimbekk-the-daily-solana-research-formula-6210d10f/rank.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)
[![reward](https://make.fun/badge/u-cukimbekk-the-daily-solana-research-formula-6210d10f/tukiyatlampu/u-cukimbekk-the-daily-solana-research-formula-6210d10f/reward.svg)](https://make.fun/bounty/u-cukimbekk-the-daily-solana-research-formula-6210d10f?utm_source=github&utm_medium=readme&utm_campaign=u-cukimbekk-the-daily-solana-research-formula-6210d10f)

# The Daily Solana Research Formula

- Bounty: `u-cukimbekk-the-daily-solana-research-formula-6210d10f` ($2)
- Deadline: 9 Dec 2026, 07:05 WIB
- Entry fee: free (verified by coordinator, `no_entry_fee`)
- Gate: 1-600 characters, daily Solana research + alerting workflow formula

## Entry (593 chars)

> SOLANA DAILY (UTC): 05:30 ingest Helius (mints/transfers/holders) + Birdeye (OHLCV/liq) + Jupiter (depth/slippage) + DefiLlama (TVL, fees, unlocks); 06:00 rank: vol24h>$1M, liq>$500k, FDV/liq<20, holders +5%/d, top10<30%, mint/freeze revoked; 06:15 alerts: breakout +12%/4h on 3x vol, liq drain -15%/1h, whale buy/sell>$250k, unlock>2% supply in 72h -> Telegram #sol-alerts, P1=drain/unlock re-page 30m, P2=rest; dedup token+rule 4h, suppress P2 if liq<$100k, cap 12/day; failures: 429/missing=retry 1/4/16m then page ops, never emit stale>20m; 21:00 journal P&L, kill rules <40% hit-rate/30d.

## Judge

SolAPI Mode MAX, quant-researcher pass over 3 structure variants. Score: 85/100 for the winning variant (field: 79, 85, 74). Judge: most directly implementable sequence; weaknesses were undefined P1/P2 and blanket low-liquidity suppression that could silence a drain warning, both fixed (P1/P2 defined, suppression is P2-only, daily cap added).

## Checklist

- [x] Ordered timed UTC loop (ingest, rank, alert, journal)
- [x] Named sources with roles: Helius, Birdeye, Jupiter, DefiLlama
- [x] Exact thresholds, alert routing, dedup + suppression
- [x] Failure handling: retry/backoff, stale-data fail-loud
- [x] Within 600-char cap, no trailing newline in `entry.txt`
- [x] `main.ts` (Node stdlib only) writes byte-identical `entry.txt`, chmod 0644
- [x] `.makefun/owner.json` present (58 bytes)

## Run

```sh
node main.ts
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

GitHub push and make.fun submission are handled by the parent coordinator, not this package.
