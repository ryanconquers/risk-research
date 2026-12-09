# Quantitative Risk Research

An independent study in quantitative risk management, focused on probability, financial returns, market risk measurement, and empirical research.

## Research Objective

This repository documents a 90-day independent research plan (7 December 2026 – 6 March 2027) to develop a foundation in quantitative risk research.

See [agreement.md](agreement.md) for the study plan and checkpoints.

## Repository Structure

- `agreement.md` — 90-day research agreement.
- `reading-log.md` — Study notes and research questions.
- `sources/` — Probability and quantitative risk reading materials.
- `var-es/` — Financial datasets and VaR/ES analysis.
  - `SP500.csv` — S&P 500 daily data (3 Dec 2021 – 3 Dec 2026).
  - `NIFTY50.csv` — Nifty 50 daily data (3 Dec 2021 – 3 Dec 2026).
  - `returns.ipynb` — Exploratory S&P 500 returns, historical VaR and Expected Shortfall calculations.
  - `returns.py` — Placeholder for reusable Python functions.

## Current Research

### Historical Returns, VaR and Expected Shortfall

The notebook explores S&P 500 daily percentage returns, missing observations, extreme daily movements, losses exceeding 2%, historical VaR at 95% and 99%, and Expected Shortfall at both confidence levels.

### S&P 500 and Nifty 50 Comparison

Both datasets cover the same five-year calendar period. Joint cleaning, trading-date alignment, and comparative analysis remain pending.

Research questions:

1. How did the S&P 500 and Nifty 50 compare over five years?
2. How strongly do their daily returns move together?
3. Does the Nifty 50's movement provide information about the S&P 500's direction?

These are open research questions, not established findings. Differences in trading calendars and market closing times will be considered during analysis.

## Progress

- [x] Establish the 90-day research agreement.
- [x] Record initial probability and counting concepts.
- [x] Study risk factors, loss and historical VaR.
- [x] Add five years of S&P 500 daily data.
- [x] Add five years of Nifty 50 daily data.
- [x] Formulate initial comparative research questions.
- [ ] Clean and validate both datasets.
- [ ] Align trading dates and calculate daily returns.
- [ ] Compare index performance and return dependence.
- [ ] Investigate directional and lead-lag relationships.
- [ ] Document methodology, limitations and findings.

---

This repository is an evolving research record. Analysis and conclusions will be added as the work progresses.
