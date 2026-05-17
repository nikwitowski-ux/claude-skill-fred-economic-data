# claude-skill-fred-economic-data

A Claude Code skill for querying the [FRED API](https://fred.stlouisfed.org/docs/api/fred/) (Federal Reserve Economic Data) — 800,000+ economic time series from 100+ sources.

> **Attribution:** This skill was originally created by **[K-Dense Inc.](https://www.k-dense.ai)** as part of their Claude Scientific Skills suite. This repository mirrors their public distribution for easier discovery and install. All credit for the underlying skill design and prompt engineering goes to K-Dense.

## What it does

Direct access to the Federal Reserve Bank of St. Louis's economic data API:

- **U.S. macro** — GDP, unemployment, inflation (CPI/PCE), industrial production
- **Interest rates** — federal funds rate, treasury yields across the curve, mortgage rates
- **Markets** — exchange rates, money supply (M1/M2), bank reserves
- **Housing** — Case-Shiller, housing starts, home prices, mortgage data
- **Regional** — state and metro-level employment, income, GDP
- **International** — comparable indicators for major economies

Useful for: macroeconomic analysis, financial research, policy studies, economic forecasting, academic research.

## Install

```bash
git clone https://github.com/nikwitowski-ux/claude-skill-fred-economic-data ~/.claude/skills/fred-economic-data
```

Get a free API key from [FRED](https://fred.stlouisfed.org/docs/api/api_key.html) and set it as `FRED_API_KEY` in your environment.

Restart Claude Code; the skill auto-activates when you ask about economic indicators, rates, inflation, or any FRED series.

## License

License terms follow K-Dense Inc.'s original public distribution. This repo is a redistribution mirror, not a relicensing. For original source and any updates, see K-Dense's official channels.
