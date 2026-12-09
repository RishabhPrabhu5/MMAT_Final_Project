# State-Dependent Market Impact in E-mini S&P 500 Futures: Can Machine Learning Beat Kyle's λ?

MSCF 46982 (Market Microstructure and Algorithmic Trading) final project.

We test whether conditioning on the pre-trade market state (time of day, recent volatility, momentum, activity and
recent order flow) predicts the price impact of order flow better than a constant Kyle (1985) λ. Data: CME E-mini
S&P 500 futures (ES), front-month contract, 1-minute bars with aggressor-signed order flow, regular trading hours,
September–December 2018. Models: constant λ (OLS), linear state-dependent λ (OLS with interactions), and gradient
boosting.

## Files

| File | Contents |
|---|---|
| `final.ipynb` | The full analysis: kdb+ data pull, features, models, out-of-sample test, figures |

## Running the notebook

1. Use the course `AlgoTrading` kernel (PyKX in `jupyter_qfirst` mode). Extra package: `scikit-learn`.
2. Store your kdb+ credentials in the OS keyring for service `tpr-mscf-kx.tepper.cmu.edu`, as in the course template
   (`__andrewid__` → your Andrew ID, then your Andrew ID → your password).
3. Run all cells. The first run queries the server once per trading day and caches the bars in `cme_cache/`
   (ignored by git); later runs read the cache.
