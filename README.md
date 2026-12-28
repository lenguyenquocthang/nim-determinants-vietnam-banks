# Determinants of Net Interest Margin in Vietnamese Commercial Banks, 2013–2023

Panel study of the net interest margin (NIM) of **27 listed Vietnamese joint-stock commercial banks over 2013–2023 (297 bank-years, balanced)**, including the COVID-19 period. Part of my [quant portfolio](https://github.com/lenguyenquocthang/quant-portfolio); a related study is [nim-determinants-vietnam-banks-2018-2023](https://github.com/lenguyenquocthang/nim-determinants-vietnam-banks-2018-2023).

**Pages:** [Landing](https://lenguyenquocthang.github.io/nim-determinants-vietnam-banks/) · [Scroll presentation](https://lenguyenquocthang.github.io/nim-determinants-vietnam-banks/presentation/) · [Research report](https://lenguyenquocthang.github.io/nim-determinants-vietnam-banks/report/)

## Specification

$$\mathrm{NIM}_{it}=\alpha+\beta_1\mathrm{CAR}_{it}+\beta_2\mathrm{CAP}_{it}+\beta_3\mathrm{LDR}_{it}+\beta_4\mathrm{NPL}_{it}+\beta_5\mathrm{ER}_t+\beta_6\mathrm{INF}_t+\beta_7\mathrm{GDP}_t+\beta_8\mathrm{COVID}_t+u_i+\varepsilon_{it}$$

CAR is the capital adequacy ratio, CAP equity over total assets, LDR loans over deposits and NPL the non-performing loan ratio (all in %). ER (VND per USD), INF and GDP growth are annual macro series; COVID equals 1 in 2020–2022.

## Method

The main model is the fixed-effects model (FEM) with bank-clustered standard errors. Pooled OLS, REM and FGLS with bank-specific variances and AR(1) errors ($\rho=0.70$) are used for comparison. The F test ($F=26.5$) and Breusch–Pagan LM ($LM=656.8$) reject pooled OLS; Hausman ($H=5.56$, 4 df, $p=0.235$) and a cluster-robust Mundlak test ($p=0.479$) do not reject REM. Residuals are heteroskedastic (modified Wald $p<0.001$) and autocorrelated (Wooldridge $p=0.0009$); the largest VIF is 1.98. Macro variables take only 11 yearly values, so their p-values are computed by a **wild cluster bootstrap by year** (Webb weights).

## Results

| Variable | Expected | FEM (main) | β* | FGLS | Bootstrap p | Reading |
|---|---|---|---|---|---|---|
| LDR | + | +0.024*** | +0.30 | +0.013*** | – | supported |
| CAP | + | +0.108*** | +0.27 | +0.109*** | – | supported |
| NPL | − | −0.057*** | −0.09 | −0.059*** | – | supported; depends on a few banks |
| COVID | − | +0.187*** | +0.07 | +0.201*** | 0.316 | opposite sign, not robust by year |
| GDP | ± | +0.030** | +0.04 | +0.038*** | 0.038 | positive, small |
| CAR | ± | +0.007 | +0.02 | +0.020 | – | not significant |
| ER | − | −0.00002 | −0.01 | +0.00007 | 0.506 | not significant |
| INF | ± | −0.004 | −0.00 | −0.003 | 0.199 | not significant |

β* is the standardised FEM coefficient. *** p < 0.01, ** p < 0.05.

**Robustness.** CAP and LDR are stable with year effects, winsorising and when banks are dropped one at a time. The NPL coefficient stays between −0.082 and −0.051, with a largest p-value of 0.138 when NVB is dropped.

**Prediction.** One-year-ahead RMSE over 2017–2023 is 0.60 for FEM, 1.05 for pooled OLS and 0.46 for last year's NIM: the model explains differences between banks rather than forecasting NIM.

**Relation to the 2018–2023 study.** The [companion study](https://github.com/lenguyenquocthang/nim-determinants-vietnam-banks-2018-2023) covers the same banks over six years with total assets instead of LDR and CAR. Its equity coefficient is not significant within banks because equity ratios change little over a short period, and its COVID result rests on six years only; the 11-year sample does not confirm it.

## Limitations

27 banks and 11 annual observations; COVID is a common dummy for three years and reflects everything specific to that period; no instruments, so results are associations, not causal effects.

## Repository

| Path | Content |
|---|---|
| `presentation/` | Scroll presentation (VI/EN, light/dark) |
| `report/` | Research report (VI/EN) |
| `data/` | Balanced panel of 27 banks × 11 years |
| `code/` | Python code, results (JSON) and figures |
| `SUMMARY.md` | One-page summary |

```bash
cd code && pip install -r requirements.txt
python run.py            # reads ../data, writes results/nim_results.json (~20 s)
```

Academic analysis, not investment advice.
