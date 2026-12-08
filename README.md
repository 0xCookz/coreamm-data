# coreamm-data

Public minute-by-minute record of the gap between every HYPE/USDC pool on Elysium and the HyperCore mid, written by CoreAMM's collector (keeper/leak.mjs in the coreamm repo). Read by https://coreamm.com/leak.

- summary.json: cumulative stats since the first sample
- days/YYYY-MM-DD.json: one row per minute: {t, block, mid, pools:{id:{px,bps}}}
