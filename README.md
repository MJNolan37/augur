# Augur

**Independent financial research and market intelligence across three scales: the economy, market regimes, and individual instruments.**

In ancient Rome, an augur interpreted signs before an undertaking. Augur reimagines that practice through empirical research: **observe the signs, test the interpretation, preserve the uncertainty.** The goal is to sharpen judgment, not foretell the future.

[Matthew Nolan](https://github.com/MJNolan37) · [Research portfolio](https://github.com/MJNolan37/Portfolio) · [Research workflow](https://github.com/MJNolan37/ai-research-playbook)

## Three observatories, one research philosophy

Development status as of December 27, 2026.

| Scale / instrument | Research question | Public entry point | Development status |
| --- | --- | --- | --- |
| **Macro — Augur: Monetary Dynamics** | Do models of money, credit, output and inflation improve on a persistence baseline under comparable information sets? | [Research preview](https://github.com/MJNolan37/augur-monetary-dynamics) · [Run synthetic demo](https://github.com/MJNolan37/augur-monetary-dynamics#run-the-demo) | **Available:** forecasting dashboard, FRED retrieval pipeline and synthetic experiments to compare models against inflation persistence. **Next:** verify live FRED/ALFRED retrieval and evaluate real-world forecasts. |
| **Market — Volatility & Dispersion Atlas** | Could Ichimoku-inspired cloud geometry applied to volatility and dispersion rather than price reveal meaningful market regimes? | [V&D Cloud research](https://github.com/MJNolan37/vd-cloud) · [Open interactive Atlas preview](https://mjnolan37.github.io/vd-cloud/) | **Evolution:** original indicator research found descriptive patterns, not established predictive value. **Available:** synthetic interactive preview of volatility, correlation distance, comparative performance, ideal daily-compounded leverage and learning insights. **In preparation:** public QQQ/TQQQ edition, pending market-data permission. |
| **Instrument — Options Augur** | How are contract prices, volatilities, liquidity and sensitivities evolving, and how does position risk change without a trade? | [Foundational options research](https://github.com/MJNolan37/options-positioning-research) | **Available in personal application:** import CSV option chains, compare market snapshots, analyze contract pricing and track position risk. **In review:** direct market-data API integration. **Prototype:** Battlefield Evolution, a replay of option-chain changes. **Next:** public synthetic demo. |

These are complementary perspectives, not a unified model: each observatory has its own implementation, data, assumptions and validation. A cross-observatory research view is a future direction, not a built capability.

## Public exhibits vs. personal applications

This GitHub initiative showcases my independently directed research and software development. It is not access to my personal working environment, account or live records.

- **Monetary Dynamics:** an inspectable research preview with a FRED economic-data retrieval pipeline and repeatable synthetic experiments. These include a planted money-inflation relationship and state-dependent responses. Live FRED/ALFRED retrieval remains unverified, and the experiments do not establish forecasting power on real data.
- **Volatility & Dispersion Atlas:** began as V&D Cloud, an experiment adapting Ichimoku-style geometry to volatility and cross-sectional dispersion instead of price. Research on QQQ and developed-market country ETFs found visually coherent regimes but did not establish predictive validity or a consistent advantage over simpler baselines. Atlas carries that learning into an interactive dashboard for comparing volatility and daily-return alignment. A common-starting-value performance comparison, theoretical daily-compounded leverage benchmark and refreshable learning insights help observers investigate and challenge possible explanations. The public preview uses fictional instruments; the full QQQ/TQQQ edition remains local while market-data publication permissions are reviewed. Neither is a validated trading signal.
- **Options Augur:** the independently tested application is in personal use. It imports downloaded option-chain CSV files, compares pricing, volatility and Greeks across contracts and dates, and tracks the changing risk of recorded positions. Direct market-data API retrieval is under validation; the application does not execute trades. The [available foundational study](https://github.com/MJNolan37/options-positioning-research) uses synthetic option-chain fields and a historical underlying-price path. Screenshots of the new application use synthetic data. A read-only browser exhibit is planned; a future reviewed local distribution would use each user's own data, independent of mine. The current app is not distributed through this hub.

## How I work

I define research questions, analytical contracts, release gates, and tradeoffs; AI-assisted implementation and independent review help me build and challenge the tools. I preserve source evidence, compare like with like, distinguish absent data from zero, test failure modes, and document limitations. A successful computation does not establish predictive validity.

## Other research

- [Project Parallax](https://github.com/MJNolan37/Project-Parallax) — independent equity variance decomposition research.
- [AI Research Playbook](https://github.com/MJNolan37/ai-research-playbook) — human-directed research and independent review process.

Augur is an independent research and educational initiative. It does not provide trade recommendations, automated execution, or investment advice. Linked repositories retain their own licenses and data terms.
