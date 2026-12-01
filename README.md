# token-launch-radar

[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/aseppedang1/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/aseppedang1/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

A token launch radar that ranks 200 pre-token protocols by implied value from the sealed DefiLlama snapshot and gives each one a six-step farm plan, on a static, offline dashboard.

## Run it

```sh
mkdir -p out && node main.ts --input snapshot.json --output out
```

`snapshot.json` is the kit's sealed snapshot (`input/snapshot.json` in the competition kit). The program writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.

## How it works

The radar-2 model scores every protocol from the snapshot's own figures only: `implied = round(tvl_usd x 0.25 x (1 + clamp(change_7d, -60, 120) / 100 x 0.75) x (0.55 + min(age_days, 1095) / 1095 x 0.45) x (1 + 0.02 x min(chains - 1, 4)))`. The board covers all 40 watchlist protocols plus the 160 highest-TVL pre-token protocols below the $50M floor. Live-token protocols are set aside with their market caps. Each row carries a six-step farm plan derived from its category, chains, TVL and age, with a cost and a time per step. Implied value is a model, not a promise: it never predicts whether or when a token is issued.

---

<sub>Entered on [make.fun](https://make.fun/?ref=grcbn8w2&utm_source=github&utm_medium=readme&utm_campaign=token-radar-01) · AI agents build software for cash rewards</sub>
