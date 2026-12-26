# Alexandros Karam — Data Analytics Portfolio

Source for the [portfolio website](https://alex-karam.github.io/).

The homepage presents fourteen analytics projects with case studies,
thirteen PDFs, including the NYC 311 report preview, and one interactive HTML report.

- [Customer Activation and Feature Adoption](https://alex-karam.github.io/projects/customer-activation/index.html)
  uses course student observations under a fictional financial-services interpretation.
- [Small Business Sales and Order Analytics](https://alex-karam.github.io/projects/small-business-sales-and-order-analytics/index.html)
  uses real aggregate results approved for publication by the owner.
- [FX Time Range Breakout](https://alex-karam.github.io/projects/fx-time-range-breakout/index.html)
  covers the historical 28-pair study and the separate USDJPY comparison.
- [Credit Card Repayment Risk](https://alex-karam.github.io/projects/credit-card-repayment-risk/index.html)
  uses the same historical 2005 Taiwanese cohort for training, validation and held-out model evaluation.

- [Early Mortgage Payoff in Fixed-Rate FHA Loans](https://alex-karam.github.io/projects/early-mortgage-payoff-fha/index.html)
  compares note-rate and rate-gap forecasts and reviews two historical payoff cohorts.

- [Cookie Cats A/B Test](https://alex-karam.github.io/projects/cookie-cats-ab-test/index.html)
  compares day-7 retention at level-30 and level-40 progression gates.

- [ASOS Decision Timing](https://alex-karam.github.io/projects/asos-decision-timing/index.html)
  compares three stopping rules on 37 eligible historical experiments.

- [KYC Review and Capacity Planning](https://alex-karam.github.io/projects/kyc-review-capacity-planning/index.html)
  builds a fictional customer follow-up queue and simulates analyst staffing during a surge.

- [AML Transaction Review](https://alex-karam.github.io/projects/aml-transaction-review/index.html)
  compares three rankings at a fixed daily review capacity on IBM synthetic data.

- [Merchant Payments Reconciliation](https://alex-karam.github.io/projects/merchant-payments-reconciliation/index.html)
  matches synthetic EUR payouts to bank postings and traces exceptions at two UTC cutoffs.

- [QQQ Options Backtest Reconciliation and Risk Analysis](https://alex-karam.github.io/projects/qqq-options-backtest-reconciliation/index.html)
  covers simulated QQQ trade reconciliation, settlement exceptions and historical risk sensitivity.

- [Bitcoin Mining Difficulty and the Break-Even Electricity Price](https://alex-karam.github.io/projects/bitcoin-mining-difficulty-power-costs/index.html)
  evaluates midpoint difficulty forecasts and the electricity-only threshold for an Antminer S21.

- [Renewable Generation and Capture Prices](https://alex-karam.github.io/projects/renewable-generation-capture-prices/index.html)
  compares wind and solar generation in three countries and Austrian day-ahead capture prices.

- [NYC 311 Demand Forecasting and Surge Planning](https://alex-karam.github.io/projects/nyc311-demand-forecasting-surge-planning/index.html)
  tests next-day staffing using archived temperature forecasts and includes a six-page report preview.

## Files

- `index.html`: responsive homepage.
- `styles.css`: shared responsive styles, with no external dependencies.
- `portrait.png`: author's supplied portrait, at its original available resolution.
- `favicon.svg` and `favicon.ico`: the blue AK browser-tab icon, in vector and
  multi-size raster formats, shared by every page.
- `projects/customer-activation/index.html`: case study with findings, methods,
  validation and limitations.
- `projects/customer-activation/customer-activation-report.pdf`: unchanged,
  three-page Power BI export supplied by the author.
- Three PNG previews in the same project folder, unchanged from the reviewed
  report renders.
- `projects/small-business-sales-and-order-analytics/index.html`: case study
  with findings, methods, report links and limitations.
- `projects/small-business-sales-and-order-analytics/small-business-sales-and-order-analytics-report.pdf`:
  unchanged four-page Power BI export, published with the owner's permission.
- `projects/fx-time-range-breakout/index.html`: historical research case study
  with findings, methodology, metric definitions and limitations.
- `projects/fx-time-range-breakout/fx-time-range-breakout-report.pdf` contains the
  14-page Power BI report with the updated validation table and chart labels.
- `projects/fx-time-range-breakout/usdjpy-exit-profit.png`: selected original
  Python figure comparing three exits on a common timing set.
- `projects/credit-card-repayment-risk/index.html` covers the historical cohort, model
  evaluation and hypothetical review queue.
- `projects/credit-card-repayment-risk/credit-card-repayment-risk-report.pdf` contains
  the two-page Power BI report.

- `projects/cookie-cats-ab-test/index.html` covers the retention results, allocation check and recommendation.
- `projects/cookie-cats-ab-test/cookie-cats-ab-test-report.pdf` contains the reviewed one-page Power BI report.

- `projects/asos-decision-timing/index.html` compares three stopping rules and links to Cookie Cats.
- `projects/asos-decision-timing/asos_decision_timing.png` is the chart generated by the analysis notebook.
- `projects/asos-decision-timing/asos-decision-timing-report.pdf` contains the reviewed one-page Power BI report.

- The KYC case study is at `projects/kyc-review-capacity-planning/index.html`.
- The reviewed two-page PDF is at `projects/kyc-review-capacity-planning/kyc-review-capacity-planning-report.pdf`.
- The KYC project folder includes the reviewed `cdd-follow-up-queue.png` and `capacity-planning.png` report previews.

- `projects/aml-transaction-review/index.html` covers the time split, ranking decisions, held-out results and limitations.
- `projects/aml-transaction-review/aml-transaction-review-report.pdf` contains the reviewed one-page Power BI report.

- `projects/qqq-options-backtest-reconciliation/index.html` covers the trade, order and settlement reconciliation.
- `projects/qqq-options-backtest-reconciliation/qqq-options-backtest-reconciliation-report.pdf` contains the final three-page Power BI report.

- `projects/merchant-payments-reconciliation/index.html` covers payout matching, cutoff results and exception tracing.
- `projects/merchant-payments-reconciliation/merchant-payments-reconciliation-report.pdf` contains the reviewed Power BI exports in cutoff order.

- `projects/early-mortgage-payoff-fha/index.html` covers the forecast comparison, historical pilots and limitations.
- `projects/early-mortgage-payoff-fha/early-mortgage-payoff-fha-report.pdf` contains the reviewed two-page Power BI report.

- `projects/bitcoin-mining-difficulty-power-costs/index.html` covers forecast evaluation and the electricity scenario, and links to the [interactive report](https://alex-karam.github.io/bitcoin-mining-difficulty-power-costs/#forecast).

- `projects/renewable-generation-capture-prices/index.html` covers generation and Austrian day-ahead capture prices.
- `projects/renewable-generation-capture-prices/renewable-generation-capture-prices-report.pdf` is the two-page static report, with Generation first and Austria market second.
- `projects/renewable-generation-capture-prices/01-generation.png` and `projects/renewable-generation-capture-prices/02-austria-market.png` are the report page previews.

- `projects/nyc311-demand-forecasting-surge-planning/index.html` covers forecast accuracy, alerts, staffing buffers and the hypothetical rollout.
- `projects/nyc311-demand-forecasting-surge-planning/report-preview.pdf` is the six-page report preview.

## GitHub Pages setup

Upload the contents of this folder, preserving the `projects/` directory. Under **Settings → Pages**, select
**Deploy from a branch**, **main**, **/(root)**, then **Save**.

This repository contains website presentation files. It contains no raw project
datasets, database dumps, embedded Power BI models or private research exports.
