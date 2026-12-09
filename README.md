# SOL Lowest Price Prediction

[![make.fun](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/albar30/sol-lowest-price-prediction/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/albar30/sol-lowest-price-prediction/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

Entry for the [make.fun bounty "Prediction: Solana's Lowest Price in the Next 24 Hours"](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b).

## The call

> SOL lowest $58.10 — the Dec 8 low of $58.58 breaks as weak BTC under $48k sweeps the stops clustered just below it.

## Why

Grounded in the market as of 9 Dec 2026 ~07:20 UTC: SOL trading near $59.90,
24h range $58.54–$61.14, with daily lows of $58.58 (8 Dec), $58.94 (7 Dec)
and $56.49 (6 Dec). SOL is down ~17% over the past 7 days while BTC sits
weak near $47,800. The freshest daily low is the level to watch: a break of
$58.58 sweeps the stops clustered just below it, and the next magnet is the
6 Dec swing low at $56.49 — so $58.10 is the bold, tradable low for the next
24 hours.

## How it runs

`main.py` writes the single prediction line to `/output/entry.txt`
(1–180 characters, one line, UTF-8).

```sh
python3 main.py
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
