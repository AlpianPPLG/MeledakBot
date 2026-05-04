# 📊 Performance Metrics, KPIs & Success Criteria

## Complete Performance Measurement Framework

**Dokumen**: Performance Metrics & KPIs  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 🎯 Key Performance Indicators (KPIs)

### Primary Success Metrics

```
THESE 4 METRICS DETERMINE SUCCESS OR FAILURE:

1. PROFIT FACTOR ≥ 1.5
   ═══════════════════════════
   Formula: Total Wins ÷ Total Losses

   Example:
      Gross profit: $5,000
      Gross loss: -$3,000
      Profit Factor: $5,000 ÷ $3,000 = 1.67 ✓ PASS

   Why it matters:
      • 1.0 = Break even
      • < 1.0 = Losing system
      • 1.5+ = Consistently profitable
      • 2.0+ = Very profitable

   Target: 1.5 minimum (aggressive), 2.0+ (excellent)


2. MAXIMUM DRAWDOWN ≤ 20%
   ═════════════════════════════
   Formula: Peak Balance to Trough Balance ÷ Peak Balance

   Example:
      Peak balance: $10,000
      Lowest balance during drawdown: $8,500
      Drawdown: ($10,000 - $8,500) ÷ $10,000 = 15% ✓ PASS

   Why it matters:
      • Shows worst-case scenario
      • 20% = Can handle this without panic
      • 30%+ = Too risky psychologically
      • > 50% = Unacceptable (margin call risk)

   Target: 20% maximum (can experience 20% loss and recover)

   Critical: At 50% drawdown, need 100% gain to recover
            At 20% drawdown, need only 25% gain to recover


3. WIN RATE ≥ 50%
   ═══════════════════════════════
   Formula: Total Winning Trades ÷ Total Trades

   Example:
      Winning trades: 60
      Losing trades: 40
      Total trades: 100
      Win rate: 60 ÷ 100 = 60% ✓ PASS

   Why it matters:
      • 50% = Exactly break even if 1:1 risk:reward
      • 60% = Profitable with 1:2 risk:reward
      • 70%+ = Excellent system
      • < 40% = Likely losing system

   Target: 55-65% (realistic, achievable)

   Note: With 1:2 risk:reward, only need 35% win rate
         But 55%+ ensures buffer for slippage/fees


4. RECOVERY FACTOR ≥ 2.0
   ═══════════════════════════════════════════════════
   Formula: Total Net Profit ÷ Maximum Drawdown (in $)

   Example:
      Total profit for year: $8,000
      Maximum drawdown: $4,000
      Recovery factor: $8,000 ÷ $4,000 = 2.0 ✓ PASS

   Why it matters:
      • Shows efficiency of profit vs risk
      • 2.0 = Generate 2x the drawdown as profit
      • 3.0+ = Excellent recovery ability
      • < 1.0 = System doesn't recover losses

   Target: 2.0 minimum, 3.0+ ideal

   Good insight: Can tell if profits concentrated or spread
                 Flat recovery = consistent profits ✓
                 Spike then crash = luck or curve-fitting ✗
```

---

## 📈 Secondary Performance Metrics

### Profitability Metrics

```
MONTHLY NET PROFIT
   ──────────────────────────────
   Target: +10% per month (conservative)

   Calculation:
      Month 1: (Starting $10,000 + Profit $1,000) = $11,000
      Month 2: (Starting $11,000 + Profit $1,100) = $12,100
      Month 3: (Starting $12,100 + Profit $1,210) = $13,310

      Compounding: 10% monthly = 213% annually
                   (if it held for full year)

   Reality check: Usually 8-12% in forward test

   Warning signs:
      • Only +3% per month = System too conservative
      • Profit spike month then drop = Unsustainable
      • Negative month = Risk management working

EXPECTED VALUE PER TRADE
   ──────────────────────────────────────
   Formula: (Win Rate × Avg Win) - ((1 - Win Rate) × Avg Loss)

   Example:
      Win rate: 60%
      Average win: $150
      Average loss: -$100

      Expected Value = (0.60 × $150) - (0.40 × $100)
                     = $90 - $40
                     = +$50 per trade ✓

   Interpretation:
      • Positive EV = System profitable
      • +$50 per trade × 20 trades/day = +$1,000 daily (feasible)
      • Verify: Is actual daily profit close to (EV × trades)?

   If not matching:
      • Larger drawdowns than expected
      • Slippage worse than accounted for
      • False signals not filtered properly

PROFIT FACTOR PER HOUR
   ──────────────────────────────────────────
   Compare profit generation across different times

   Example:
      8:00-9:00 (London open): $350 profit (20 trades, 65% win)
      10:00-11:00 (slow): $50 profit (5 trades, 60% win)
      14:00-15:00 (NY open): $420 profit (25 trades, 68% win)

      Best hours: NY open (14:00) and London open (8:00)
      Action: Focus trading during these high-probability hours
```

### Consistency Metrics

```
CONSECUTIVE WINS / LOSSES
   ────────────────────────────────
   Max consecutive wins: ___
   Max consecutive losses: ___

   Healthy pattern: 2-3 wins, then 1 loss, then repeat
   Red flag: 10+ consecutive losses (system broken?)

   Tracking:
      Trade 1: WIN (streak = 1)
      Trade 2: WIN (streak = 2)
      Trade 3: LOSS (streak = 0, record max = 2)
      Trade 4: WIN (streak = 1)
      Trade 5: WIN (streak = 2)
      Trade 6: WIN (streak = 3)
      Trade 7: LOSS (streak = 0, record max = 3)

VARIANCE ANALYSIS
   ───────────────────────────────────
   Are profits consistent or lumpy?

   Example A (Good):
      Week 1: +$500
      Week 2: +$520
      Week 3: +$510
      Week 4: +$530
      Variance: Very low, consistent performance

   Example B (Bad):
      Week 1: +$2,000
      Week 2: -$500
      Week 3: +$1,500
      Week 4: -$800
      Variance: Very high, unpredictable

   Ideal: Low variance + positive mean
   Terrible: High variance + negative mean

DAILY VOLATILITY (P&L σ)
   ──────────────────────────────────────────
   Standard deviation of daily P&L

   If average daily profit: +$200
   If daily volatility (σ): $50
   Then 68% of days should be: $150 to $250 range

   Normal: σ = 20-30% of average profit
   Good: σ = 10-20% of average profit
   Best: σ = < 10% of average profit
```

### Risk Metrics

```
SHARPE RATIO (Risk-adjusted returns)
   ────────────────────────────────────────────────
   Formula: (Average Return - Risk-free Rate) ÷ Volatility

   Example:
      Average daily return: +$200
      Risk-free rate: 0% (for simplicity)
      Daily volatility: $50
      Sharpe Ratio: $200 ÷ $50 = 4.0 (excellent)

   Interpretation:
      • > 1.0: Good (managing risk well)
      • 1.0-2.0: Very good
      • 2.0-3.0: Excellent
      • > 3.0: Outstanding (risk management mastery)

   Warning:
      • If Sharpe drops from 3.0 to 1.5: Market changed
      • Investigate: New drawdown? Slippage? Market regime?

SORTINO RATIO (Downside risk only)
   ───────────────────────────────────────────────────
   Like Sharpe but only penalizes downside volatility

   Useful because:
      • Upside volatility is good (large wins)
      • Downside volatility is bad (large losses)
      • Sortino ignores positive volatility

   If Sortino > Sharpe: System benefits from upside skew
   If Sortino < Sharpe: System has downside skew (bad)

CALMAR RATIO (Return per unit of max drawdown)
   ──────────────────────────────────────────────
   Formula: Annual Return % ÷ Maximum Drawdown %

   Example:
      Annual return: +50%
      Maximum drawdown: -20%
      Calmar Ratio: 50% ÷ 20% = 2.5

   Interpretation:
      • > 2.0: Good (efficient use of risk)
      • 1.0-2.0: Acceptable
      • < 1.0: Return not worth the drawdown risk
```

---

## 🎯 Backtest vs Forward Test Comparison

### Validation Matrix

```
METRIC                  BACKTEST TARGET    FORWARD TEST TARGET   VARIANCE TOLERANCE
─────────────────────────────────────────────────────────────────────────────────────
Win Rate                60-70%              55-65%                -10% to +5%
Profit Factor           1.7-2.5             1.5-2.0               -10% to +15%
Max Drawdown            15-20%              20-25%                +0%-10%
Recovery Factor         2.5-3.5             2.0-2.8               -15% to 0%
Avg Win (pips)          80-120              70-100                -15% to +10%
Avg Loss (pips)         40-60               40-60                 -10% to +10%
Monthly Return          +12%-15%            +8%-10%               -3% to 0%
Sharpe Ratio            2.5-3.5             1.5-2.5               -30% to -40%
Daily Trades            15-25               10-20                 -30% to +20%

EXPECTED DEGRADATION (Backtest → Forward Test):
   • All metrics will be worse in forward test (realistic)
   • If degradation > 20%: Something is wrong
   • If degradation < 10%: Excellent match
```

### Cross-Validation Example

```
SCENARIO: Backtest shows 70% win rate, forward test shows 55%

Analysis:
   Possible reasons:
   1. Curve-fitting in backtest (using perfect data)
   2. Slippage worse in real market (+1-2 pips actual)
   3. News events cause false signals (backtest data smooth)
   4. Market regime changed (correlations different)
   5. Broker spreads wider than historical average

Action Plan:
   1. Review backtest settings: Is slippage realistic? Yes ✓
   2. Run backtest WITH news filter: Do signals reduce? Yes
   3. Check forward test data: Any gap events? Yes
   4. Compare spreads: Backtest used 1.2 pips, actual 1.8 pips
   5. Conclusion: Market is choppier, system still working within tolerance

Decision: Accept 55% win rate as realistic, proceed with forward test
          (Still meets 50% minimum target)
```

---

## 📋 Daily Monitoring Dashboard

### Sample Daily Report

```
═══════════════════════════════════════════════════════════════
                   HFMS SCALPER DAILY REPORT
                     4 May 2026 - LIVE
═══════════════════════════════════════════════════════════════

ACCOUNT METRICS:
   Starting Balance:       $12,450
   Current Balance:        $12,850
   Daily P&L:              +$400 (+3.2%)
   Daily Win Rate:         65% (13 wins, 7 losses)
   Max Drawdown Today:     -$150 (-1.2%)

TRADING ACTIVITY:
   Trades Today:           20
   Winning Trades:         13
   Losing Trades:          7
   Avg Win:                +$65
   Avg Loss:               -$29
   Biggest Win:            +$180 (Trade #8 at 14:30)
   Biggest Loss:           -$120 (Trade #14 at 15:45)

TIME OF DAY ANALYSIS:
   London Open (8-9 AM):   8 trades, 75% win rate, +$380
   Mid-Day (10-12 PM):     4 trades, 50% win rate, -$40
   NY Open (1-2 PM):       8 trades, 63% win rate, +$60

POSITION METRICS:
   Current Exposure:       0.20 lots (on 1.0950 BUY)
   Max Margin Used:        32%
   Margin Safety Buffer:   OK (> 50% required)
   Slippage Range:         1-3 pips (normal)

ALERTS & NOTES:
   ⚠️  Slippage spiked to 5 pips at 15:45 (news time)
   ℹ️  News filter prevented 3 trades during 15:30-16:00
   ✓   All SL stops hit automatically (no issues)
   ✓   No connection problems

SYSTEM HEALTH:
   CPU Usage:              18%
   Memory:                 420 MB
   Ping to Broker:         4.2 ms
   Disconnects Today:      0

ROLLING METRICS (Last 7 days):
   7-Day Win Rate:         62%
   7-Day Profit Factor:    1.85
   7-Day Monthly Equivalent: +8.4%
   7-Day Max Drawdown:     -4.2%

DECISION FOR TOMORROW:
   ✓ System performing within targets
   ✓ No changes needed
   ✓ Continue as-is

═══════════════════════════════════════════════════════════════
```

---

## 🚨 Success Criteria - GO/NO-GO Decision

### Forward Test Success Threshold

```
CRITERIA FOR ACCEPTING SYSTEM AS PROFITABLE:

Minimum 30 days of live forward test data required

At 30-day mark, check:

✓ PASS: Profit Factor ≥ 1.5
   If not: System loses money after fees/slippage

✓ PASS: Maximum Drawdown ≤ 25%
   If not: Unacceptable risk (margin call danger)

✓ PASS: Win Rate ≥ 50%
   If not: Losing more trades than winning

✓ PASS: Monthly Profit ≥ +5%
   If not: Return too low for risk taken

✓ PASS: No catastrophic losses (> -10% in single day)
   If yes: Risk management broken

✓ PASS: Consistent profit (not random lucky streak)
   If not: Results may be coincidence

✓ PASS: Recovery Factor ≥ 1.8
   If not: Not recovering from drawdowns efficiently

DECISION:
   All 7 pass  → APPROVED for full live trading (scale up) ✓✓✓
   6 pass      → APPROVED with caution (maintain position size)
   5 pass      → MARGINAL - Continue monitoring (no scaling)
   < 5 pass    → REJECTED - Go back to backtest/optimization

WHAT IF TESTS FAIL?

If Profit Factor < 1.5:
   → System losing money
   → Issue: Entry signals poor quality, or SL too tight
   → Fix: Review last 100 trades, tighten signal filter
   → Back to backtest optimization

If Drawdown > 25%:
   → Risk management failing
   → Issue: Position sizing too large, or SL too wide
   → Fix: Reduce position size tier 1 level
   → Back to backtest with new parameters

If Win Rate < 50%:
   → Signals not working
   → Issue: Market regime changed, or false signals
   → Fix: Re-calibrate indicators, review all 50 trades
   → Back to backtest optimization
```

---

## 📊 KPI Tracking Spreadsheet Template

```
DATE | TRADES | WINS | WIN% | PROFIT | FACTOR | DRAWDOWN% | MARGIN% | NOTES
──────────────────────────────────────────────────────────────────────────────
5/4  |   20   |  13  | 65%  |  +400  |  1.85  |   -1.2%   |   32%   | NYC strong
5/5  |   18   |  11  | 61%  |  +320  |  1.72  |   -3.4%   |   28%   | Mid-day choppy
5/6  |   22   |  15  | 68%  |  +540  |  2.10  |   -0.8%   |   35%   | Trend strong
5/7  |   15   |   8  | 53%  |  +180  |  1.45  |   -5.1%   |   22%   | News event impact
5/8  |   19   |  12  | 63%  |  +360  |  1.90  |   -2.1%   |   30%   | Normal day
──────────────────────────────────────────────────────────────────────────────
AVG  |   18.8 | 11.8 | 62%  |  +360  |  1.80  |   -2.5%   | 29.4%   | Target met ✓

WEEKLY SUMMARY:
   Total Profit: +$1,800 (+4.8% on $37.5k avg balance)
   Monthly Equivalent: +20% (extrapolated, if sustainable)
   Sharpe Ratio: 2.8 (excellent)
   Status: ✓ MEETS ALL TARGETS
```

---

**Ukur dengan akurat, kelola dengan disiplin, tumbuh dengan konsisten.**
