# Indy 500 Draft Model (2026)

A data-driven draft strategy tool for an 8-person Indy 500 pool with golf-style scoring.

## What It Does
- **Power Ranking (1–33)**: Every driver ranked by Expected Finishing Position for golf-style scoring (lowest combined finishes wins)
- **Win Probability**: Blended model (75% market odds + 25% grid-position logistic regression)
- **Laps Led**: Normal distribution fitted to 13 years of data
- **Yellow Flags**: Poisson distribution with weather adjustment

## Model Details

### Data-Driven (📊)
- **Market Odds** — post-qualifying sportsbook composite, vig-removed
- **Grid Position** — logistic regression fitted to 13 Indy 500 winners (2013–2025)
- **75/25 Blend** — calibrated against 7 years of known results
- **Laps Led** — Normal distribution (μ=62, σ=26) from 13 years
- **Yellow Flags** — Poisson (λ=6.2 base) from 13 years
- **DNF%** — Bayesian shrinkage adjusting for sample size

### Assumptions (⚠️)
- Backup car penalty (−15%)
- Weather caution bump (+0.8λ)

## Live Site

🔗 **[View the tool](https://YOUR_USERNAME.github.io/indy500-draft/)**

## License
MIT
