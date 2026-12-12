# Price Pulse

A single-file pricing advisor for small shops, built for **GreenLeaf Organics** (40 SKUs).

Open price-pulse.html in any browser. No install, no server, no network calls.

## What it does
- Matches each product to competitor listings and compares **unit price** (per 100 g / 100 ml), not pack price.
- Shows where each price sits in the market: low / median / high.
- Flags **overpriced** (above market, sales falling) and **underpriced** (below market, thin margin, selling well) products.
- Recommends a new price with a plain-language reason and the margin effect.
- **Guardrail:** never recommends below cost / (1 - minimum margin). The minimum margin is the slider.
- What-if slider, Accept / Reject, decision log, CSV upload and export.

## Data
All shop, sales and competitor figures are **synthetic**. No scraping, no store logins, no personal data.
Every market price carries a source and capture date; listings older than 30 days are marked **OLD** and excluded from the median.

## Simulation
Projected volume and gross profit are labelled **SIMULATION** and use a stated price-sensitivity assumption. They are estimates, not forecasts.

## Metrics in the demo
Match accuracy 95% (38/40 auto-matched) · guardrail compliance 100% · time to first insight measured on load.