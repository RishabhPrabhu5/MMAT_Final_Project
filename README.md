# State-Dependent Market Impact: Can Machine Learning Beat Kyle's λ?

MSCF 46982 (Market Microstructure and Algorithmic Trading) final project.

We test whether conditioning on the pre-trade market state (spread, depth, imbalance, volatility, recent flow,
time of day, market-wide moves) predicts the price impact of order flow better than a constant-coefficient Kyle (1985)
regression, using NYSE TAQ data for TSLA, AAPL, MSFT, AMZN and JPM in February 2020.

## Files

| File | Contents |
|---|---|
| `impact_notebook.ipynb` | The full analysis: kdb+ data pull, features, models, cross-validation, out-of-sample test, figures |

## Running the notebook

1. Use the course `AlgoTrading` kernel (PyKX in `jupyter_qfirst` mode). Extra package: `scikit-learn`.
2. Store your kdb+ credentials in the OS keyring for service `tpr-mscf-kx.tepper.cmu.edu`, as in the course template
   (`__andrewid__` → your Andrew ID, then your Andrew ID → your password).
3. Run all cells. The first run queries the server once per stock-day and caches the results in `impact_cache/`
   (ignored by git); later runs read the cache.
