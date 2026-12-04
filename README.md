# Cumin Seeds Export Planner (HS 090931)

A single-page, browser-based tool for planning exports of cumin seeds (HS 090931, neither crushed nor ground). It covers India's export position, a weighted scorecard for choosing a destination market, a volume and profit model, a stress test, and a checklist of market access conditions.

No installation or build step is needed. Open `index.html` in any modern browser.

## Features

- **Export position:** India's cumin seed exports, world exports, India's world share, and a Revealed Comparative Advantage (RCA) figure, with a 2016 to 2024 chart.
- **Market scorecard:** Ranks candidate markets (UAE, Morocco, Saudi Arabia, United States, United Kingdom) on market size, growth, and room for India. Weights are adjustable, and the UAE can be included or excluded.
- **Volume and profit model:** Calculates revenue, profit, and break-even volume from units per week, weeks of supply, price, cost, and fixed costs.
- **Top-down check:** Compares bottom-up revenue with a target share of the chosen market's imports.
- **Stress test:** Shows profit under price falls, cost increases, volume declines, and a combined downside case.
- **Market access checklist:** Fields for MFN tariffs, preferential tariffs, rival tariffs, non-tariff measures, trade remedies, and logistics routes.

Every input updates the plan summary and all tables immediately.

## Data Sources

- ITC Trade Map (importer and India-by-destination files)
- Public sources for the market access defaults, where found

Value figures are shown in USD million. The latest complete year used is 2024, as 2025 data appears only partly reported.

## Assumptions

Volume, price, cost, and fixed-cost values are starting assumptions. Replace them with sourced figures before relying on the output. Access fields marked "confirm" should be checked on MacMap or with the WTO.

## Project Structure

```
.
├── index.html
└── README.md
```

## Hosting on GitHub Pages

1. Push the repository to GitHub with `index.html` at the root.
2. Go to **Settings > Pages**, select the `main` branch and the root folder, then save.

The planner will be available at `https://<your-username>.github.io/<repository-name>/`.

## Disclaimer

This tool is for planning and education. It does not constitute trade, legal, or financial advice. Verify tariffs, regulations, and market data with official sources before making export decisions.

## License

Add a license here, for example MIT.