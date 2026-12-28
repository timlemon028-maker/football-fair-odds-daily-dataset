# Football Fair-Odds, Clean Sheet & 86-League Benchmarks (Daily Auto-Synced Dataset)

[![AlphaPitch Public Ledger](https://alphapitch.win/assets/badge-track-record.svg)](https://alphapitch.win/en/results.html)

Automated daily open dataset covering **100+ empirical football leagues (50,000+ settled matches)** and **calibrated core-86 Dixon-Coles fair-odds & Clean Sheet % projections**, synced twice daily via GitHub Actions from [AlphaPitch.win](https://alphapitch.win/en/).

## Included Free CSV Files
- **`league_benchmarks.csv`** — 100 empirical football leagues: `avg_goals`, `over25_pct`, `btts_pct`, `late_76_90_pct`, `avg_corners`, `home_win_pct`.
- **`daily_fair_odds.csv`** — Upcoming **calibrated core-86** matches: Dixon-Coles `lam_h`/`lam_a`, fair no-vig 1X2 probabilities & decimal odds, `over25_pct`, `btts_pct`, `home_clean_sheet_pct`, `away_clean_sheet_pct`, and `top_score`.

## Direct Google Sheets Import (`=IMPORTDATA`)
Paste directly into cell `A1` in Google Sheets for live auto-updating tables:
```excel
=IMPORTDATA("https://alphapitch.win/data/league_benchmarks.csv")
=IMPORTDATA("https://alphapitch.win/data/daily_fair_odds.csv")
```

## Free Machine-Readable Feeds & Tools
- **RSS Feeds**: [Daily Fair-Odds RSS](https://alphapitch.win/feeds/daily-fair-odds.xml) · [Polymarket Gaps RSS](https://alphapitch.win/feeds/polymarket-edges.xml) · [League Trends RSS](https://alphapitch.win/feeds/league-trends.xml)
- **Free REST API & Remote MCP**: [`https://alphapitch.win/mcp`](https://alphapitch.win/en/api.html) · [OpenAPI 3.1](https://alphapitch.win/openapi.json) · [llms-full.txt](https://alphapitch.win/llms-full.txt)
- **Free Interactive Calculators**: [Poisson Score Matrix](https://alphapitch.win/en/tools/poisson-calculator.html) · [All 10 Quant Tools](https://alphapitch.win/en/tools/)
- **Open-Source Polymarket CLI**: [polymarket-football-edge-scanner](https://github.com/timlemon028-maker/polymarket-football-edge-scanner)
- **Free Telegram Desk**: [@AlphaPitchFree](https://t.me/AlphaPitchFree)

*MIT License. Informational quantitative statistics only — not wagering advice.*
