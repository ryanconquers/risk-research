# Probability and Counting (7 december 2026)
1. **50-50 Fallacy and Mars Paradox**
   
   I found these concepts interesting and quite relatable to the way I think. Just because something exists and something else doesn't, it doesn't mean there cannot be a third possibility. The same idea applies to the Mars Paradox. The fact that the probability is 1/2 is particularly interesting.

2. **Leibniz's Mistake**
   
   This was pretty funny yet interesting to understand. He considered (5,6) and (6,5) indistinguishable when rolling two different dice, leading him to conclude that (6,6) was equally likely.

3. **Grid Paths**
   
   This example was interesting because it showed that probability is not limited to dice or problems like the Birthday Paradox. We can also apply probability to grids by considering horizontal and vertical movements.

# Risk Management Basics (8 december 2026)

## A1. Risk Factors, Loss and VaR

### 1. Risk Factor

The value of a position or portfolio at time \(t\) can be represented as a function of time and \(d\) underlying risk factors.

\[
V_t = f(t, Z_t)
\]

Where:

- \(Z_t = (Z_{t,1}, Z_{t,2},........., Z_{t,d})\)
- \(d\) = Number of underlying risk factors.

### 2. Loss

The difference between the portfolio values at two consecutive time periods represents the **Profit and Loss (P&L)**.

\[
P\&L = V_{t+1} - V_t
\]

The loss is defined as the negative of P&L:

\[
L_{t+1} = -(V_{t+1} - V_t)
\]

Where:

- \(L_{t+1}\) = Loss at time \(t+1\).
- Positive values represent losses.
- Negative values represent profits.

The change in risk factors is represented as:

\[
X_{t+1} = Z_{t+1} - Z_t
\]

### 3. Connection to My Code (Historical VaR)

```python
def hist_var(returns, level):
    return -returns.quantile(1 - level)
```

- VaR uses historical returns to estimate the potential loss threshold at a chosen confidence level.
- `quantile()` finds the lower-tail return, and the minus sign converts it into a positive loss.

For example:
- 95% VaR uses the 5th percentile of returns.
- 99% VaR uses the 1st percentile of returns.

# Research Question (9 december 2026)
```
1. How did the S&P 500 and Nifty 50 compare over 5 years?
2. How strongly do their daily returns move together?
3. Does Nifty's move tell us the S&P's direction? these are the questions and max data i can download for nifty a50 is 1 year from the nse
```
# Conditional Probability — Chapter 2 (9 December 2026)

## 2.1 Importance of Thinking Conditionally

- **All probabilities are conditional:** Conditioning is the soul of statistics.
- Probability can be understood progressively:
  - P(R)
  - P(R | C)
  - P(R | B1, B2, ..., Bn)
- **Case-by-case analysis:** Evaluate probabilities under different conditions.

## 2.2 Definition and Intuition

[Notes to be added]
