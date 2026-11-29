# Yield Curve Analysis and Bond Risk Model

**Questions:** What does the Australian yield curve tell us about future
rates? Can investors earn extra return by "riding" it? How sensitive are
bond prices to rate changes?

![Yield curve](yield_curve.png)

## What the model does
Built in Excel from historical Australian zero-coupon bond yields,
using the 2016–2017 average curve.

1. **Yield curves:** average curves for five 2-year periods (2012–2021)
2. **Forward rates:** one-year forward rates implied by the 2016–2017 curve
3. **Riding the yield curve:** one-year return on zero-coupon bonds of each
   maturity, assuming the curve stays unchanged
4. **Bond risk:** price, Macaulay duration, modified duration and
   convexity for three bonds
5. **Yield shocks:** exact price change vs duration estimate vs
   duration + convexity estimate

## Key findings

### Riding the curve (1-year holding period)
| Bond maturity | 1-year return | Extra vs 1-year bond |
|---|---|---|
| 1 year | 1.56% | – |
| 2 years | 1.75% | +0.19 pp |
| 5 years | 2.56% | +1.00 pp |
| 10 years | 3.29% | +1.73 pp |

![Riding returns](riding_returns.png)

- The curve sloped upward, so longer bonds "rolled down" to lower yields
  and rose in price
- Yields fell in later years, so the strategy would have earned even
  more, but that came from rates moving, not from the strategy itself

### Bond risk ($1,000 face value)
| Bond | Price | Macaulay duration | Convexity |
|---|---|---|---|
| A: 2 yrs, 4% coupon, 8% yield | $927.40 | 1.94 yrs | 4.44 |
| B: 4 yrs, 6% coupon, 6% yield | $1,000.00 | 3.62 yrs | 14.81 |
| C: 6 yrs, 8% coupon, 4% yield | $1,211.51 | 5.00 yrs | 29.21 |

![Price vs yield](price_vs_yield.png)

- Longer bonds have higher duration and convexity, so they are more
  sensitive to rate changes
- Duration alone misprices large yield moves; adding convexity corrects
  most of the error

## Formulas used
- Price: P = Σ CF / (1 + i)^t
- Macaulay duration: D = Σ [t × PV(CF)] / P
- Modified duration: D* = D / (1 + i)
- Price change: ΔP ≈ (−D* × Δy + ½ × Convexity × Δy²) × P
- Forward rate: f(n, n+1) = (1 + s(n+1))^(n+1) / (1 + s(n))^n − 1
- Riding return: HPR = P(after 1 year) / P(today) − 1

## Tools and skills
Excel · fixed income · yield curve analysis · duration and convexity

## Data
Historical Australian zero-coupon bond yields (dataset supplied for
coursework).

*Built as part of a Master of Finance group project (2026).*
