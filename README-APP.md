# Jacob's Ladder Racing — PWA

A phone viewer for the daily in-form trainer shortlist and its rolling bank.
Single folder, no build tools, hosted free on GitHub Pages.

## What's in here

| File | What it is |
|------|------------|
| `index.html` | Viewer — day tabs, selections, odds, result badges, stakes/returns and the rolling bank |
| `sw.js` | Service worker — app shell cache, always-fresh data |
| `manifest.webmanifest` | Install metadata, name, icons, colours |
| `icons/` | 192 + 512 px app icons |
| `data/latest.json`, `data/<date>.json` | Published selections for the day (finals + Super 6 + morning bank hint) |
| `data/results-<date>.json` | Settled results, per-pick money (Position Payout returns) and bank blocks |
| `data/index.json` | Day-tab list |

## Selection rules

- **Qualifying yards** (RaceMetrics, last 14 days): **3+ wins AND in profit**,
  matched to Sporting Life trainers; a yard with **more than 5 runners today**
  is excluded; non-runners dropped; dual entries keep the priced engagement.
- **One pick per race.** All runners from qualifying yards are ranked by
  Timeform stars (most first) → shortest current odds → forecast odds →
  Timeform 1-2-3 → cloth number. The top one is the pick.
- **Pick quality gate:** must be **5★+ Timeform AND 9/1 or shorter**
  (decimal < 10; forecast used if no current price). If the top runner fails
  the gate the whole race is demoted to strings — the next horse is not
  promoted.
- **Strings are reference only, not bets.** The app still lists them (and the
  Super 6) but they do not carry money or count in W·P·L.
- **Pre-off drift guard:** `preoff_check.py` refreshes live prices before the
  off; a pick whose price has drifted **more than 20% longer** than the
  morning price is flagged `⚠ drifted` in the app (and live NRs are marked).
  A flag is a warning to consider skipping, not an automatic removal.

## Money / rolling bank

- £10 start · **every pick** (only picks) stakes **1% of the rolling bank** at
  its race's off time.
- Returns are **Bet365 Position Payout at SP** (calibrated model in
  `racing-scripts/jacobs_pp_backtest.py`): PP1 on the winner and PP2/PP3/PP4
  on placed runners, based on finishing position and paid places.
- A non-runner or void race refunds the stake; pending races show their
  planned stake and do not move the bank until they settle.
- Bank, stake, return and `next_stake` are computed on the laptop by
  `publish_selections.bank_walk` / `analyze_results.py` and written into the
  results files. The app is a pure viewer.

## Daily flow (automated)

1. **05:15** `jacobs-morning.sh` → `inform_daily.py --refresh --publish`
   builds the shortlist and commits/pushes `data/latest.json` + `data/<date>.json`.
2. **Every 15 min, 10:00–22:45** `jacobs-preoff.sh` → `preoff_check.py`
   updates drift flags / NRs on the day's card and pushes only on changes.
3. **Every 30 min, 13:00–23:30** `results-refresh.sh` → `analyze_results.py
   --date <today> --refresh --publish` settles results, recomputes the whole
   rolling bank (Position Payout) and rewrites the results files.
4. Phone: open `https://jobsaboba.github.io/jacobs-ladder/`; tap
   **⟳ Refresh this day** (today auto-refreshes every 60 s while open).

## Legacy

`worker/` is the old optional wake-push Cloudflare Worker; the current app is
a pure viewer (no notifications/push subscription code), so the worker is
inactive/legacy. The old `~/jacobs-ladder-app` mirror and
`push_selections.sh` / `upload_app.sh` are not used by the active cron.
