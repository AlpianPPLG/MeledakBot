# 🔬 Backtest Methodology

## Historical Simulation Framework

**Dokumen**: Metodologi Backtest & Validasi Historis  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 📋 Overview Backtest

### Definisi Backtest

```
Backtest adalah simulasi running system trading pada data harga historis
untuk membuktikan bahwa strategi memiliki "EDGE" (keunggulan statistik).

Tujuan Backtest:
  1. Validate strategy logic untuk profit potential
  2. Identify parameter optimization opportunities
  3. Calculate risk metrics (drawdown, Sharpe ratio, dll)
  4. Stress-test dengan berbagai market conditions
  5. Establish baseline performance sebelum forward testing
```

### Karakteristik Backtest

```
✓ Berjalan dalam hitungan detik/menit
✓ Menggunakan historical data (1-3 tahun terakhir)
✓ Perfect fills (no slippage / spread impact)
✓ Ideal conditions (tidak ada latency, koneksi sempurna)
✓ Deterministic output (same input = same result)
✗ Tidak akurat untuk prediksi future performance
✗ Optimization bias (curve fitting risk)
```

---

## 🗃️ Data Requirements

### Data Quality Standards

#### Minimum Quality: 99.9% Real Ticks

```
Data Type:           Real Ticks (tick-by-tick data)
Format:              OHLC candles + volume + bid-ask spreads
Quality Grade:       99.9% (highest available)
Gap Handling:        Weekend gaps excluded, other gaps natural
```

#### Data Source Recommendations

| Provider               | Quality | Cost | Notes                  |
| ---------------------- | ------- | ---- | ---------------------- |
| **MT5 History Center** | 95%     | Free | Built-in, quick start  |
| **Dukascopy**          | 99.5%   | Free | High quality, M1+      |
| **TickData.com**       | 99.9%   | $$   | Premium, most accurate |
| **OANDA Historical**   | 98%     | Free | Good for FX pairs      |

### Data Specifications

#### Instrument Selection

```
PRIMARY INSTRUMENTS (High Liquidity):
  • EURUSD: Tightest spread, highest volume
  • GBPUSD: Good volatility, reliable data
  • USDJPY: Asian session opportunity
  • GOLD (XAUUSD): Trending instrument

AVOID:
  • Exotic pairs: Wide spread, low volume
  • Cryptocurrency: 24/7 volatility, non-standard hours
  • Illiquid stocks: Gap risk, slippage risk
```

#### Historical Data Range

```
RECOMMENDED PERIOD: 2-3 Years Historical Data

Rationale:
  • 2 years minimum: Capture multiple market cycles
    ├─ Bull market phase
    ├─ Correction phase
    ├─ Sideways/consolidation phase
    └─ Recovery phase

  • 3 years maximum: Balance between sample size & market change
    ├─ Too old: Market conditions outdated (old volatility regime)
    ├─ Too new: Insufficient trades for statistical significance
    └─ 3 years: Goldilocks zone for FX trading

MINIMUM: 12 months
OPTIMAL: 24 months
MAXIMUM: 36 months
```

### Data Validation Checklist

```
□ Missing candles check: No gaps in sequence (except weekends)
□ Outlier detection: No unrealistic spikes (data errors)
□ Volume patterns: Reasonable volume distribution
□ Spread patterns: Consistent with instrument/time
□ Open hours: Correct trading hours for instrument
□ Holiday periods: Properly marked/excluded
□ Data date range: 2-3 years as per requirements
□ File format: Compatible dengan MT5 (OHLC + volume)

VALIDATION FAILED? → Don't proceed, fix data first!
```

---

## ⚙️ Backtest Configuration

### MT5 Backtest Settings

#### Strategy Tester Configuration

```
Property Setting:
├─ Symbol:              EURUSD (start with main pairs)
├─ Period:              M1 (to capture intrabar entries)
├─ Model:               "Every tick (based on real ticks)"
├─ Starting Date:       [2 years back] (e.g., 2024-05-04)
├─ Ending Date:         [Today] (e.g., 2026-05-04)
├─ Spread:              Variable (realistic for news events)
├─ Slippage:            10 points (conservative estimate)
├─ Commission:          Based on broker (typically 1-2 pips roundtrip)
└─ Swap (Interest):     Based on broker overnight charge
```

#### Optimization Parameters

```
PARAMETERS TO OPTIMIZE:
├─ RSI Period:          14 (test range: 10-20)
├─ Stochastic Period:   14 (test range: 10-20)
├─ ATR Period:          14 (test range: 10-20)
├─ SL Distance:         2×ATR (fixed)
├─ TP Distance:         4×ATR (fixed)
├─ Trailing Distance:   1.5×ATR (fixed)
└─ Position Size:       2% risk per trade (fixed)

OPTIMIZATION METHOD:
  • Genetic Algorithm (faster, heuristic)
  • Brute Force (slower, exhaustive)
  • Progressive Method (balanced approach)
```

### Statistical Significance Settings

```
MINIMUM SAMPLE SIZE:
  • 100 trades minimum per backtest
  • 200 trades optimal for confidence
  • 500+ trades excellent for robustness

Rationale:
  • < 50 trades: Too few to draw conclusions
  • 50-100 trades: Borderline (possible curve-fitting)
  • 100-200 trades: Good sample size
  • > 200 trades: Excellent robustness
```

---

## 📊 Backtest Workflow

### Step 1: Data Preparation (Day 1)

```
Task Sequence:
┌─────────────────────────────────┐
│ 1. Download Historical Data      │ (30 min)
│    └─ From MT5 or external source│
│                                  │
│ 2. Import into MT5               │ (10 min)
│    └─ File → History → Import    │
│                                  │
│ 3. Validate Data Quality         │ (20 min)
│    └─ Check for gaps, outliers   │
│                                  │
│ 4. Create Test Environment       │ (15 min)
│    └─ Backup original data       │
│    └─ Setup test folder          │
│                                  │
│ 5. Documentation                 │ (10 min)
│    └─ Record data source & date  │
│    └─ Save validation results    │
│                                  │
└─────────────────────────────────┘
Total Time: ~1-2 hours
```

### Step 2: Initial Backtest Run (Day 1-2)

```
Task Sequence:
┌──────────────────────────────────┐
│ 1. Compile EA Code               │ (5 min)
│    └─ Check for syntax errors    │
│                                   │
│ 2. Configure Backtest Parameters │ (15 min)
│    └─ Symbol, period, dates      │
│    └─ Model: Every tick (real)   │
│    └─ Variable spread & slippage │
│                                   │
│ 3. Run First Backtest            │ (30 min - 2 hours)
│    └─ Monitor progress           │
│    └─ Check for runtime errors   │
│                                   │
│ 4. Review Initial Results        │ (20 min)
│    └─ Total trades generated?    │
│    └─ Profit factor calculation  │
│    └─ Any anomalies?             │
│                                   │
│ 5. Document Baseline             │ (15 min)
│    └─ Save report + screenshot   │
│    └─ Note issues for fixing     │
│                                   │
└──────────────────────────────────┘
Total Time: 1-3 hours
```

### Step 3: Parameter Optimization (Day 2-3)

```
Optimization Process:
┌─────────────────────────────────────┐
│ OPTIMIZATION PHASE                  │
├─────────────────────────────────────┤
│                                      │
│ Genetic Algorithm:                  │
│   Start: Random parameter values    │
│   Iterate: 50-100 generations       │
│   Fitness: Maximize Profit Factor   │
│   Duration: 2-4 hours (depending)   │
│                                      │
│ Results Analysis:                   │
│   • Top 5 parameter sets            │
│   • Profit factor comparison        │
│   • Drawdown analysis               │
│   • Win rate distribution           │
│   • Consistency (std deviation)     │
│                                      │
│ Selection Criteria:                 │
│   □ Profit Factor > 1.5             │
│   □ Max Drawdown < 20%              │
│   □ Consistent performance          │
│   □ Not over-optimized (fewer params)
│                                      │
└─────────────────────────────────────┘

CAUTION: Avoid Optimization Bias!

Risks:
  ✗ Over-optimization: Perfectly fit untuk historical data, fail pada future
  ✗ Parameter instability: Small param changes cause large profit swings
  ✗ Curve fitting: Only works untuk periode tested, tidak general

Mitigation:
  ✓ Use walk-forward optimization
  ✓ Test parameter sensitivity
  ✓ Select robust parameters (not extremes)
  ✓ Validate on OOS data (out-of-sample)
```

### Step 4: Robustness Testing (Day 3-4)

```
ROBUSTNESS TESTS:

1. Market Cycle Testing:
   ├─ Backtest on Bull market phase (last 6 months)
   ├─ Backtest on Bear market phase (previous 6 months)
   ├─ Backtest on Sideways phase (consolidation period)
   └─ Compare results: Consistent profit across cycles?

2. Volatility Regime Testing:
   ├─ High volatility period: EURUSD 2022 crisis
   ├─ Normal volatility period: Regular conditions
   ├─ Low volatility period: Quiet summer session
   └─ Analyze: Does EA adapt to different volatility?

3. News Impact Testing:
   ├─ Period with major economic news (high spread)
   ├─ Period with quiet news calendar (tight spread)
   ├─ Compare slippage & win rate impact
   └─ Validate news filter effectiveness

4. Time-of-Day Testing:
   ├─ Asia session (low liquidity)
   ├─ London session (high liquidity, high volume)
   ├─ NY session (high volatility, volatility expansion)
   └─ Compare performance by session

5. Parameter Sensitivity Testing:
   ├─ Vary parameters ±10% from optimal
   ├─ Measure profit change
   ├─ Safe if profit doesn't swing >20%
   └─ Robust if slight parameter change → slight profit change
```

### Step 5: Walk-Forward Validation (Day 4-5)

```
WALK-FORWARD TESTING (Prevent Curve-Fitting):

Purpose: Test parameters on different data than optimization

Method:
┌─────────────────────────────────┐
│ Total Data: 2 Years (24 months) │
├─────────────────────────────────┤
│                                  │
│ Split into Periods:              │
│   Month 1-12:  Train (optimize)  │
│   Month 13-14: Test (walk forward)
│   Month 15-24: Test (continuation)
│                                  │
│ Repeat with Rolling Window:      │
│   Optimize Month 1-12            │
│   Test Month 13-14               │
│   └─ Record results              │
│                                  │
│   Optimize Month 3-14            │
│   Test Month 15-16               │
│   └─ Record results              │
│                                  │
│   Continue pattern...            │
│                                  │
│ Final Metric:                    │
│   Average out-of-sample profit   │
│   Should be 70-80% of IS profit  │
│   If < 60%: Curve fitting likely │
│                                  │
└─────────────────────────────────┘

EXPECTED RESULTS:
  Good EA:  IS profit = 100%, OOS profit = 75% → Realistic
  Bad EA:   IS profit = 100%, OOS profit = 20% → Curve-fitted!
```

---

## 📈 Key Performance Metrics

### Primary Metrics

#### 1. **Profit Factor**

```
Formula: Gross Profit / Gross Loss

Target:  > 1.5 (professional standard)
Good:    > 1.8
Excellent: > 2.0

Interpretation:
  1.5  = For every $1 lost, $1.50 earned
  2.0  = For every $1 lost, $2.00 earned
  1.2  = INSUFFICIENT (too close to breakeven)
  <1.0 = FAILING (unprofitable)
```

#### 2. **Win Rate**

```
Formula: Winning Trades / Total Trades × 100%

Target:  > 55% (above coin flip odds)
Good:    > 60%
Excellent: > 65%

Note:
  With 1:2 risk:reward ratio, 50% WR is breakeven
  With 1:2 ratio + commissions, need ~55% to be profitable
  55% WR × 4 pips win - 45% WR × 2 pips loss = +1.4 pips avg
```

#### 3. **Max Drawdown (MDD)**

```
Formula: (Peak Balance - Lowest Balance) / Peak Balance × 100%

Target:  < 20%
Good:    < 15%
Excellent: < 10%

Safety Rule:
  Your account should be 3-5x larger than max drawdown
  If MDD = 20%, account must be 60-100k to risk $20k position

Example:
  MDD = 20% on $50k account = -$10k
  To survive: Actual account > $50k minimum
  Safer: $75k+ account (3:1 buffer)
```

#### 4. **Recovery Factor**

```
Formula: Gross Profit / Max Drawdown

Target:  > 2.0
Good:    > 3.0
Excellent: > 5.0

Interpretation:
  Recovery = 2.0: Profit equals 2× the largest loss
  Recovery = 5.0: Profit equals 5× the largest loss

Example:
  Profit: $10k, MDD: $2k → Recovery = 5.0 (excellent)
  Profit: $10k, MDD: $8k → Recovery = 1.25 (weak)
```

#### 5. **Sharpe Ratio**

```
Formula: (Average Return - Risk-free Rate) / Std Deviation of Returns

Target:  > 1.5
Good:    > 2.0
Excellent: > 3.0

Interpretation:
  1.5 = 1.5 units return per 1 unit risk (decent)
  2.0 = 2 units return per 1 unit risk (good)
  3.0 = 3 units return per 1 unit risk (excellent)

Calculator: MT5 Report tab → Statistics
```

### Secondary Metrics

#### 6. **Consecutive Losers**

```
Maximum acceptable: 5 consecutive losses
Acceptable range: 3-6 losses in a row
Formula: Longest losing streak in all trades

Why important:
  • Psychological impact (can you handle 5 losses?)
  • Margin safety (5 losses × 2% risk = 10% drawdown)
  • Signal that system can fail periodically
```

#### 7. **Consecutive Winners**

```
Maximum achieved: Indicates trend periods
Acceptable: 3-8 consecutive winners
Formula: Longest winning streak in all trades

Healthy if:
  • Exists at least one streak of 5+ winners
  • Shows system can capitalize on trends
  • Indicates some trades cluster in good conditions
```

#### 8. **Average Win vs Average Loss**

```
Formula:
  Avg Win = Total Profit / Number of Winning Trades
  Avg Loss = Total Loss / Number of Losing Trades

Ratio = Avg Win / Avg Loss

Target:  > 1.8 (ideally 2.0 for 1:2 risk:reward)

Expected:
  Avg Win: +40 pips
  Avg Loss: -20 pips
  Ratio: 2.0 ✓
```

#### 9. **Trades per Day/Week**

```
EURUSD Typical Range: 5-15 trades per day
Expected: ~8 trades per day average

Low trades (< 3/day):
  • Signal might be too strict
  • Opportunity cost high
  • Few samples for confidence

High trades (> 20/day):
  • Over-trading risk
  • Commission impact significant
  • May indicate over-optimization
```

#### 10. **Return on Risk (RoR)**

```
Formula: Gross Profit / Total Risk Deployed

Total Risk = All stop losses combined × lot size

Example:
  Gross Profit: $50,000
  Total Risk: $20,000
  RoR: 250% (for test period)

Expected: > 150% for 2-year backtest
```

---

## 🎯 Success Criteria (Backtest Phase)

```
BACKTEST PASS CRITERIA:

□ Total Trades ≥ 100 (for statistical significance)
□ Profit Factor ≥ 1.5 (breakeven territory minimum)
□ Win Rate ≥ 55% (profitable edge)
□ Max Drawdown ≤ 20% (risk management acceptable)
□ Recovery Factor ≥ 2.0 (profit >> loss)
□ Sharpe Ratio ≥ 1.5 (risk-adjusted good)
□ Consecutive Losers ≤ 6 (psychological acceptable)
□ Positive return all major market cycles (bullish/bearish/sideways)
□ Walk-forward OOS profit ≥ 70% of IS profit (not curve-fitted)
□ Parameter sensitivity acceptable (±10% param = ±10% profit)

IF ALL CRITERIA MET: ✓ PROCEED TO FORWARD TESTING
IF ANY CRITERIA FAILED: ✗ BACK TO OPTIMIZATION/TWEAKING
```

---

## 📝 Backtest Report Template

### Report Structure

```
BACKTEST REPORT - [Date]
═════════════════════════════════════

1. TEST PARAMETERS:
   • Instrument: EURUSD
   • Period: M1
   • Date Range: 2024-05-04 to 2026-05-04
   • Model: Every tick (real ticks)
   • Slippage: 10 points
   • Commission: 2 pips roundtrip
   • Spread: Variable

2. RESULTS SUMMARY:
   • Total Trades: XXX
   • Profit Factor: X.XX
   • Win Rate: XX%
   • Gross Profit: $XXXX
   • Max Drawdown: XX%
   • Sharpe Ratio: X.XX

3. TRADE STATISTICS:
   • Average Win: XX pips
   • Average Loss: XX pips
   • Largest Win: XX pips
   • Largest Loss: XX pips
   • Consecutive Wins: X
   • Consecutive Losses: X

4. TIME ANALYSIS:
   • Trades per Day: X
   • Best Hour: HH:00
   • Worst Hour: HH:00
   • Best Day: [MON-SUN]
   • Worst Day: [MON-SUN]

5. ANALYSIS & CONCLUSIONS:
   • Strategy performance assessment
   • Risk level evaluation
   • Readiness for forward testing
   • Recommended changes (if any)

6. NEXT STEPS:
   ☐ Proceed to forward testing
   ☐ Optimize parameters further
   ☐ Adjust SL/TP ratios
   ☐ Add filters
```

---

## ⚠️ Common Backtest Pitfalls

### Pitfall 1: Over-Optimization

```
Problem:  Parameters perfectly fit historical data but fail on future data
Sign:     Profit Factor 3.0+, Win Rate > 80% (unrealistically good)
Solution: Use walk-forward testing, don't fit too tightly
```

### Pitfall 2: Insufficient Data

```
Problem:  Too few trades to draw statistical conclusion
Sign:     Total trades < 50
Solution: Ensure minimum 100 trades, optimally 200-500
```

### Pitfall 3: Perfect Fills Assumption

```
Problem:  Backtest assumes exact entry price, reality has slippage
Sign:     Backtest TP hit rates very high
Solution: Add realistic slippage (10 points minimum)
```

### Pitfall 4: Ignoring Spread Variation

```
Problem:  Using fixed spread while real spread varies (news events)
Sign:     Doesn't account for Asian session tight spread vs London wide
Solution: Use variable spread in backtest configuration
```

### Pitfall 5: Look-Ahead Bias

```
Problem:  Code uses future data (candle close before decision)
Sign:     Extremely high accuracy
Solution: Code decision on candle open, not close
```

---

**Dokumen ini panduan komprehensif untuk conducting robust backtest sebelum forward testing.**
