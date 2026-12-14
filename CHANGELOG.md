# Changelog

What changed in each version of Edge Check. Each version is a git tag you can always go back to.

## v1.0 · 2026-12-03

First public release, at https://edge.huskerhedge.com.

### Added
- Its own address: edge.huskerhedge.com, in place of husker-hedge.github.io/edge-check.
- An anonymous visit counter (GoatCounter): one image request per page view, no script and no cookies. It counts that the page was opened and never sees your trades.
- A feedback link: DM @HuskerHedge on X.
- This changelog.

### Changed
- The stats card's footer shows edge.huskerhedge.com.
- The page footer says exactly what is counted, instead of "no tracking".

## Before v1.0: built in parts, November 2026
- Stats card: a square 1080 × 1080 PNG with total R, win rate, profit factor, trade count, months covered and the equity curve (83a6adb).
- Equity curve; splits by grade, entry time, weekday and direction; MAE and MFE (0b8898a).
- Stats and plain-English cards: win rate, expectancy, profit factor, drawdown, streaks (9af3c15).
- Load a CSV, match its columns, show the trades table (5e01c65).
- First page (60b1eee).
