# Sensitivity analysis of an investment timing option

This repository holds the code for the illustrative example in *Sensitivity analysis in real options studies: a practical workflow*, an extended abstract for the Annual International Real Options Conference. The notebook rebuilds the example from scratch: the real options model, the Monte Carlo sample, the global sensitivity indices, the SimDec decomposition, the regional sensitivity profiles and Figure 1.

## Quick start

```bash
pip install -r requirements.txt
jupyter notebook timing_option_example.ipynb
```

Run all cells. The notebook takes about 20 seconds on a laptop and writes two files next to itself:

- `timing_option_sample.csv`: the 4,096 sampled input combinations and both outputs
- `figure1_timing_option.png`: Figure 1 of the paper

## What the notebook reproduces

| Section | Paper element | What it computes |
| --- | --- | --- |
| 1. Model | Model equations | Option to invest within 10 years, quarterly decisions, price under GBM or a mean-reverting process in log price (Schwartz, 1997); backward induction on a 361-node log-price grid; check against the perpetual GBM closed form |
| 2. Monte Carlo simulation | Table 2 | 4,096 scrambled Sobol' points over seven uniform inputs, including the process choice as a categorical input |
| 3. Sensitivity analysis | Table 3 and text | First-order and combined indices (simple binning), mean outputs of the six SimDec scenarios, regional profiles within each process and the heterogeneity index *H* |
| 4. Figure 1 | Figure 1 | SimDec stacked histograms (a, b) and regional sensitivity profiles (c, d) |

## Inputs

| Input | Group | Range |
| --- | --- | --- |
| Stochastic process | Model design choice | GBM or MRP, equal probability |
| Volatility σ | Uncertainty variable | 0.15–0.45 |
| Convenience yield δ (GBM only) | Uncertainty variable | 0.04–0.08 |
| Reversion speed κ (MRP only) | Uncertainty variable | 0.1–0.7 per year |
| Long-run price P̄ (MRP only) | Uncertainty variable | 40–60 €/t |
| Discount rate r | Fixed parameter | 5–9% |
| Investment cost I | Fixed parameter | 500–650 M€ |

The plant produces 1 Mt per year for 20 years, and the current price is 50 €/t.

## Requirements

`requirements.txt` pins `simdec` to the version the published results were computed with (1.5.2), because the sensitivity estimators may change between releases. The other packages are left unpinned.

The results were computed with:

| Package | Version |
| --- | --- |
| Python | 3.13.18 |
| simdec | 1.5.2 |
| numpy | 2.5.3 |
| pandas | 3.0.5 |
| scipy | 1.18.1 |
| matplotlib | 3.11.2 |

## Reproducibility notes

- **Fixed seed.** The Sobol' sequence is scrambled with seed 20261219, so the same package versions give the same sample and the same numbers.
- **Solver check.** With a 150-year horizon and a finer grid, the solver gives a GBM trigger of 193.3 €/t against 199.6 €/t from the perpetual closed form. The finite, quarterly option should come out slightly below the perpetual one.
- **Rounding.** Two indices lie on a rounding boundary: the combined index of σ for the trigger price (0.165) and the first-order index of r for option value (0.005). Printed to two decimals they appear as 0.16 and 0.00.
- **Figure colours.** Panels a and b are drawn with `simdec.visualization`. Its palette is passed reversed (`pal[::-1]`) so that the histogram colours follow `simdec.tableau`, with GBM in reds, MRP in olives, and low σ darkest. Panels c and d use Paul Tol's colour-blind-safe "muted" palette.

## Citation

If you use this code, please cite the paper:

> Stepanov, R. & Kozlova, M. (2027). Sensitivity analysis in real options studies: a practical workflow. Extended abstract, Annual International Real Options Conference.

and the SimDec package:

> Roy, P. T., & Kozlova, M. (2024). Simulation decomposition in Python. *Journal of Open Source Software*, 9(98), 6713.

## License

BSD-3
