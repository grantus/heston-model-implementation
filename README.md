# Heston model calibration and reproduction

The repository contains a [reproduction](reproduction/reproduction.ipynb) of an experiment from the paper [An Analysis of the Heston Stochastic Volatility Model: Implementation and Calibration using Matlab](https://arxiv.org/abs/1502.02963) and a [presentation](presentation/main.pdf) explaining the core ideas and empirical results of the paper.

## Calibration results

| Stock | Method | Paper MAE (USD) | [Reproduced MAE (USD)](reproduction/results/D1-D2-D3_local-asa_seed42/summary.csv) | Δ MAE (USD) | Inside bid–ask spread (both) |
|---|---|---:|---:|---:|---:|
| Biogen (D1) | Local least squares | 0.3369 | 0.3368 | −0.0001 | 12/15 |
| Biogen (D1) | ASA | 0.3436 | 0.3459 | +0.0023 | 12/15 |
| Priceline (D2) | Local least squares | 0.3903 | 0.3903 | 0.0000 | 15/15 |
| Priceline (D2) | ASA | 0.4235 | 0.3964 | −0.0271 | 15/15 |
| Yahoo (D3) | Local least squares | 0.0197 | 0.0194 | −0.0003 | 24/30 |
| Yahoo (D3) | ASA | 0.0200 | 0.0194 | −0.0006 | 24/30 |
