# Model risk in delta hedging: Black–Scholes versus Heston

Two models can agree on today's price of an option and still disagree on how many shares to hold tomorrow. This notebook measures what that disagreement costs.

A desk sells a one-year at-the-money call in a simulated Heston market. It receives the Heston price, 8.6860, and a Black–Scholes volatility (19.41%) is fitted to give **exactly the same premium**. The desk then hedges with shares under three rules, on the same 20,000 paths, with the same payoff and the same cash accounting:

- **A.** Black–Scholes delta at the implied volatility frozen at the start (0.579 shares on day 0);
- **B.** Heston delta, the sensitivity to the spot with the variance held fixed (0.637 shares);
- **C.** Heston minimum-variance hedge, which adds the spot–variance correlation term $\frac{\rho\xi}{S}\frac{\partial C}{\partial v}$ (0.550 shares).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/bezgourhiba/model-risk-stochastic-volatility/blob/main/model_risk_stochastic_volatility.ipynb)

![Standard deviation of the hedged P&L by rule and rebalancing frequency, with two control markets](figures/hedging_risk.png)

## Results

The market is simulated with $v_0 = \theta = 0.04$, $\kappa = 2$, $\xi = 0.3$, $\rho = -0.7$, $S_0 = K = 100$, $T = 1$ year and $r = 2\%$. P&L is in currency per option, at maturity.

- **The correlation term is the largest effect.** With daily rebalancing, the standard deviation of the P&L is **1.39** for rule C against **1.90** for the plain Heston delta B. That is 0.506 less per option (95% bootstrap interval [0.493, 0.520]), or 26.6%. The 5% quantile also improves, from −3.32 to −2.44.
- **Against the Black–Scholes hedge**, rule C lowers the standard deviation from 1.58 to 1.39 (0.183, interval [0.170, 0.195]). The model's own delta, B, is riskier than both.
- **Rebalancing daily instead of weekly lowers the standard deviation by only 10% to 15%**, against 54% when the variance is constant. Most of what is left is variance risk independent of the spot, which no position in shares can hedge. For rule C, that variance term alone explains 89% of the daily P&L's variance.

These numbers describe one option and one set of known parameters. Rules B and C also observe the true instantaneous variance, which a real desk would have to estimate.

## What the notebook does

1. Prices the call with QuantLib's analytic Heston engine and with a vectorised Fourier pricer (Lewis's formula with a Black–Scholes control variate). Over 445 states the largest difference between the two is $5.5 \times 10^{-9}$, and the pricer's sensitivities are checked against finite differences.
2. Derives the three hedge ratios, including $h^C = \partial C/\partial S + \frac{\rho\xi}{S}\,\partial C/\partial v$, and compares them on the initial contract.
3. Simulates 20,000 Heston paths (full truncation scheme, four steps a day) and runs the desk's cash account with daily and weekly rebalancing.
4. Reports the mean, standard error, standard deviation and 5% quantile of the P&L, with paired bootstrap intervals.
5. Explains the results with two control markets (constant variance; zero correlation) and an attribution of the P&L to variance shocks.
6. Checks the simulation (martingale, Monte Carlo price), the accounting (self-financing), the time step and the pricer's error, and runs 11 targeted tests.

## Running it

Open the notebook with the Colab badge above and choose *Runtime → Run all*. There is no data file and no API key; the first cell installs QuantLib if it is missing. The full run takes 5 to 6 minutes on a standard Colab CPU runtime and 1.1 minutes on a two-core Linux machine.

Locally: `pip install -r requirements.txt`, then open `model_risk_stochastic_volatility.ipynb` with Jupyter.

Tested on Colab (Python 3.13, NumPy 2.4, pandas 2.2, QuantLib 1.44) and locally with Python 3.12 (NumPy 2.3, pandas 2.2, SciPy 1.17, matplotlib 3.10, QuantLib 1.44) and Python 3.13 (NumPy 2.5, pandas 3.1, SciPy 1.18, matplotlib 3.11, QuantLib 1.44). The seed is fixed (2027): the two local environments give identical results, and the Colab run prints the same numbers.

## Limits

- One simulated market with known parameters and one option. The size of the gaps depends on the vol of vol, the correlation and the maturity.
- Rules B and C observe the instantaneous variance and use the true parameters.
- No transaction costs, and shares are the only hedging instrument: the variance risk independent of the spot would need a second option to hedge.
- Two rebalancing frequencies and a local minimum-variance criterion. They measure a change; they do not prove a limit.

## Files

| | |
|---|---|
| `model_risk_stochastic_volatility.ipynb` | the analysis, with its outputs |
| `figures/hedging_risk.png` | the figure above, written by the notebook |
| `requirements.txt` | Python packages |
