# 🚀 Forward Test Framework

## Real-Time Validation Protocol

**Dokumen**: Metodologi Forward Test & Real-Time Validation  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 📋 Overview Forward Test

### Definisi Forward Test (Paper Trading)

```
Forward Test adalah running real trading system pada LIVE market conditions
menggunakan DEMO atau CENT account untuk membuktikan strategi berfungsi
di dunia nyata dengan hambatan eksekusi sebenarnya.

Tujuan Forward Test:
  1. Validate EA behaves correctly dalam live market
  2. Test actual broker latency, spread, slippage
  3. Verify news filter effectiveness
  4. Monitor money management & position sizing
  5. Psychological preparation untuk live trading
  6. Collect real trade data untuk comparison dengan backtest
```

### Karakteristik Forward Test

```
✓ Berjalan dalam real-time (jika test 1 minggu → tunggu 1 minggu)
✓ Live market conditions (actual spread, latency, news events)
✓ Real execution barriers (slippage, requote, disconnects)
✓ Psychological challenges (monitoring, emotional pressure)
✗ No profit (demo account) atau micro-risk (cent account)
✗ Longer duration (1 bulan minimum untuk statistical significance)
```

---

## 📊 Forward Test vs Backtest Comparison

### The Reality Gap

```
┌──────────────────────────────────────────────────────────────┐
│           BACKTEST vs FORWARD TEST COMPARISON                │
├──────────────────────────────────────────────────────────────┤
│                                                                │
│  METRIC                BACKTEST      FORWARD      DIFFERENCE  │
│  ────────────────────────────────────────────────────────────  │
│  Spread                Fixed          Variable     ±2-3 pips  │
│  Latency               0ms            5-50ms       Real delay  │
│  Fills                 Perfect        Slippage     ±0.5-1 pip │
│  News Impact           Included       Real-time    Higher vol  │
│  Connection            Perfect        Variable     Reconnects  │
│  Psychological         Ideal          Stressful    Human factor│
│                                                                │
│  RESULT IMPACT:                                               │
│  ├─ Profit Factor:    1.8 → 1.5      (16% decrease)         │
│  ├─ Win Rate:         60% → 55%      (8% decrease)           │
│  ├─ Max Drawdown:     15% → 20%      (33% increase)          │
│  └─ Sharpe Ratio:     1.7 → 1.2      (29% decrease)          │
│                                                                │
└──────────────────────────────────────────────────────────────┘
```

### Why Forward Test is Critical

```
Analogy: Backtest is like practicing in a simulation. Forward test is like
         learning to ride a bike on a real street with traffic.

Reality Factors Tested:
  1. SLIPPAGE
     ├─ Backtest: Assumed entry exactly at signal price
     ├─ Forward: Actual entry might be 0.5-1.5 pips away
     └─ Impact: Cost per trade increases 0.3-1.0 pips

  2. SPREAD VARIABILITY
     ├─ Backtest: Spread constant or simple variation
     ├─ Forward: Spread widens 3-5x during news events
     └─ Impact: Stop loss becomes 1-2 pips wider (risk increases)

  3. LATENCY
     ├─ Backtest: Order executes instantly (0ms)
     ├─ Forward: Order execution takes 5-50ms
     └─ Impact: Price moved during transit (slippage chance)

  4. NEWS EVENTS
     ├─ Backtest: News filter works "theoretically"
     ├─ Forward: Real news spikes can exceed filter parameters
     └─ Impact: Risk management tested realistically

  5. CONNECTION RELIABILITY
     ├─ Backtest: Always connected
     ├─ Forward: Occasional disconnects, reconnects
     └─ Impact: Position management during outage

  6. PSYCHOLOGICAL FACTORS
     ├─ Backtest: Unemotional, mechanical
     ├─ Forward: Manual monitoring, potential override temptation
     └─ Impact: Human error possibility
```

---

## 🎯 Forward Test Environment Setup

### Account Selection

#### Demo Account (Recommended for First Forward Test)

```
Pros:
  ✓ No real money risk
  ✓ Unlimited trading without risk concern
  ✓ Full psychological stress test (learning)
  ✓ Extended testing possible (months if needed)

Cons:
  ✗ Demo spreads sometimes tighter than real
  ✗ Liquidity might differ from real account
  ✗ Psychological pressure lower (no money at risk)

Recommendation: Start here for 1-2 month validation
```

#### Cent Account (Micro-Lot, Real Money)

```
Pros:
  ✓ Real money (even if small: $50-100)
  ✓ Real broker conditions (spreads, fees)
  ✓ Psychological realism (actual loss possible)
  ✓ Real liquidity conditions

Cons:
  ✗ Small profit potential (1 cent per pip)
  ✗ Account can blow if not careful
  ✗ Requires active monitoring
  ✗ Emotional stress if losing

Recommendation: After demo success, validate on cent account
```

### Account Specifications

```
Account Configuration:

Demo Account:
  • Initial Balance: $10,000
  • Leverage: 1:100 (typical)
  • Lot Size: 0.01 micro lots
  • Instrument: EURUSD (primary)
  • Timeframe: M1 + H1
  • Server: LIVE (real market data, demo execution)

Cent Account:
  • Initial Balance: $100 (1000 cents)
  • Leverage: 1:100
  • Lot Size: 0.01 micro lots
  • Instrument: EURUSD (primary)
  • Timeframe: M1 + H1
  • Server: LIVE (real market data, real execution)
```

### VPS Configuration

```
VPS REQUIREMENTS (Critical for Forward Test):

Latency Target:    < 5ms to broker server
Memory:            2GB minimum
CPU:               1 vCore minimum
Network:           Dedicated, stable
Location:          Same region as broker server
Uptime:            99.5%+ (minimize disconnects)

Hosting Providers:
  • AWS (Ireland for EU brokers)
  • DigitalOcean (multiple regions)
  • Contabo (cheap, good latency)
  • Local colocation (if available)

Setup Checklist:
  □ VPS provisioned & running
  □ MT5 installed
  □ EA deployed & compiled
  □ Real-time data connection stable
  □ Latency < 5ms verified
  □ Remote access confirmed working
```

---

## 🚀 Forward Test Deployment Checklist

### Pre-Launch Validation (24 hours before)

```
SYSTEM CHECKS:
  □ EA code compiles without errors
  □ All indicators load correctly
  □ Connection to broker: CONNECTED
  □ Account balance visible: YES
  □ Test trades executable (manual buy/sell test): YES
  □ Order size calculation correct (2% risk verified)
  □ Stop loss placement tested: CORRECT
  □ Take profit placement tested: CORRECT
  □ Trailing stop logic tested: WORKING

VPS/INFRASTRUCTURE CHECKS:
  □ VPS uptime: > 99.5%
  □ Disk space available: > 2GB
  □ Memory usage: < 70%
  □ Network latency: 3-5ms
  □ Internet connection: Stable (no jitter)
  □ Remote access: Working
  □ Backup internet: Available (for redundancy)

DATA & MONITORING CHECKS:
  □ Logging enabled (CSV file)
  □ Email alerts configured
  □ Daily email report template ready
  □ Backup folder for trade logs created
  □ Monitoring dashboard setup (optional)
  □ Screenshot baseline taken

TEAM CHECKS:
  □ Primary monitor assigned
  □ Backup monitor assigned
  □ Communication channel established
  □ Emergency contact list created
  □ Escalation procedures documented
  □ Daily standup scheduled (9 AM)

IF ANY CHECKS FAILED: → Do not launch! Fix first.
IF ALL CHECKS PASSED: → Safe to launch forward test
```

---

## 📅 Forward Test Timeline

### Recommended Duration: 4-8 Weeks

```
WHY 4-8 WEEKS?

Rationale:
  • 1 week: Too short (only 5 trading days, may not capture all conditions)
  • 2 weeks: Still short (10 trading days, limited sample)
  • 4 weeks: Better (20 trading days, decent sample)
  • 8 weeks: Excellent (40 trading days, robust sample)
  • 12+ weeks: Overkill (unnecessary, time to go live)

Sample Size Target:
  • Trades expected: 5-10 per day
  • 4 weeks: 100-200 trades (good sample)
  • 8 weeks: 200-400 trades (excellent sample)

Statistical Significance:
  • 100 trades: Confidence ~85%
  • 200 trades: Confidence ~92%
  • 300 trades: Confidence ~95%
```

### Week-by-Week Plan

```
┌─────────────────────────────────────────────────────────────┐
│  WEEK 1: LAUNCH & EARLY MONITORING                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Day 1-3:                                                   │
│  • EA launches & runs on LIVE data                         │
│  • First few trades executed                               │
│  • Monitor for any runtime errors                          │
│  • Record first impressions & observations                 │
│                                                              │
│  Day 4-5:                                                   │
│  • Review first 10-20 trades                               │
│  • Compare execution prices vs backtest expectation        │
│  • Check slippage magnitude                                │
│  • Verify position sizing correctness                      │
│                                                              │
│  Metrics to Track:                                          │
│  ├─ Trades executed: X
│  ├─ Win rate current: X%
│  ├─ Avg slippage: X pips
│  ├─ Any errors/warnings: NONE ✓
│  └─ Confidence: BUILDING                                   │
│                                                              │
│  Go/No-Go Decision:                                         │
│  • If critical bug detected → STOP & FIX                  │
│  • If running smoothly → CONTINUE                          │
│  • If minor issues → LOG & MONITOR                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  WEEK 2: VALIDATION & PATTERN EMERGENCE                     │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Accumulated Data:                                          │
│  • ~30-50 trades completed                                 │
│  • Win rate stabilizing                                    │
│  • Patterns emerging                                       │
│                                                              │
│  Analysis Tasks:                                            │
│  □ Compare forward test results vs backtest baseline       │
│  □ Identify any deviations in trade patterns               │
│  □ Test news filter (check if High Impact news handled)    │
│  □ Verify trailing stop is working                         │
│  □ Check equity curve smoothness                           │
│                                                              │
│  Metrics Comparison:                                        │
│  • Backtest Profit Factor: 1.8                             │
│  • Forward Test PF (current): 1.6 (acceptable within 10%)  │
│  • Backtest Win Rate: 60%                                  │
│  • Forward Test WR (current): 58% (within range)           │
│                                                              │
│  Status Assessment:                                         │
│  ✓ ON TRACK: Metrics align with backtest expectations      │
│  ⚠ MONITORING: Slight deviation but within tolerance       │
│  ✗ ALARM: Major deviation from backtest (investigate)      │
│                                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  WEEK 3: STRESS TESTING & OPTIMIZATION                      │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Accumulated Data:                                          │
│  • ~60-80 trades completed                                 │
│  • Win rate more statistically reliable                    │
│  • Profit/loss patterns clear                              │
│                                                              │
│  Stress Tests:                                              │
│  □ Did any news events occur? How did EA handle?           │
│  □ Were there any server disconnections? Recovery OK?      │
│  □ Did spread widen significantly? Was equity preserved?   │
│  □ Maximum consecutive losers experienced?                 │
│  □ Any margin call warnings?                               │
│                                                              │
│  If Issues Found:                                           │
│  • Document issue in log                                   │
│  • Implement fix (if needed)                               │
│  • Deploy fix to VPS                                       │
│  • Monitor fix effectiveness                               │
│  • Decide: Continue with same EA or retry                  │
│                                                              │
│  Performance Checkpoint:                                    │
│  • Profit Factor current: ___                              │
│  • Backtest target: 1.5                                    │
│  • Status: ✓ PASS / ⚠ MONITOR / ✗ FAIL                     │
│                                                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  WEEK 4: CONFIRMATION & DECISION                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Final Data Set:                                            │
│  • ~100-150 trades completed (good sample size)            │
│  • Statistics reliable for decision-making                 │
│  • All metrics calculated                                  │
│                                                              │
│  Final Analysis:                                            │
│  □ Profit Factor: _____ (target > 1.5)                     │
│  □ Win Rate: ____% (target > 55%)                          │
│  □ Max Drawdown: ____% (target < 20%)                      │
│  □ Recovery Factor: _____ (target > 2.0)                   │
│  □ Slippage Average: _____ pips                            │
│  □ Sharpe Ratio: _____ (target > 1.2)                      │
│                                                              │
│  Comparison vs Backtest:                                    │
│  Metric            Backtest    Forward    Difference        │
│  ─────────────────────────────────────────────             │
│  Profit Factor      1.8          1.6       -11% ✓           │
│  Win Rate          60%          56%        -7% ✓            │
│  Slippage Avg       0            0.7      +0.7 pips ✓       │
│                                                              │
│  GO/NO-GO DECISION:                                         │
│  ✓ GO LIVE:     All metrics acceptable, proceed            │
│  ⚠ EXTEND:      Add 2-4 more weeks of testing              │
│  ✗ ABORT:       Major deviation, return to development     │
│                                                              │
└─────────────────────────────────────────────────────────────┘

WEEKS 5-8 (if extended):
  • Continue monitoring & data collection
  • Look for consistency across different market conditions
  • Test robustness in bull/bear/sideways markets
  • Final confirmation before go-live decision
```

---

## 📊 Real-Time Monitoring Dashboard

### Daily Monitoring Checklist

```
EVERY MORNING (Before Market Opens):
  □ VPS status check: ONLINE?
  □ EA status: RUNNING?
  □ Account equity: SUFFICIENT?
  □ Connection to broker: ACTIVE?
  □ Today's economic calendar: Any High Impact news?
  □ Yesterday's trades review: Any issues?
  □ Overnight gaps: Any major price moves?

DURING MARKET HOURS (Check every 4 hours):
  □ Active positions: Any trades open?
  □ Stop loss levels: Still appropriate?
  □ Trailing stop: Working correctly?
  □ P&L current session: Positive/Negative?
  □ Spread current: Normal or widened?
  □ CPU/Memory usage: Normal?
  □ Disk space: Still available?

EVERY EVENING (After Market Close):
  □ Daily trades completed: X trades
  □ Daily P&L: +$XXX or -$XXX
  □ Biggest win: +XXX pips
  □ Biggest loss: -XXX pips
  □ Any warnings/errors: NONE ✓
  □ Logs updated: YES
  □ Report emailed: YES

RED FLAGS - Immediate Action Required:
  ✗ EA not responding (restart)
  ✗ Negative equity (investigate immediately)
  ✗ Repeated errors (stop EA, diagnose)
  ✗ Spread 5x normal (news event, monitor)
  ✗ Server disconnection > 5min (check internet)
  ✗ Win rate < 40% (statistical anomaly, investigate)
```

### Weekly Performance Review

```
EVERY FRIDAY CLOSE:

Data Collection:
  • Total trades this week: ___
  • Winning trades: ___
  • Losing trades: ___
  • Win rate weekly: ___%
  • Weekly P&L: $____
  • Max adverse excursion: ___
  • Max favorable excursion: ___

Comparison:
  • Weekly vs monthly average: ___% above/below
  • Any unusual market conditions? (list)
  • News events impacted trading? (describe)
  • Any system errors? (describe)

Metrics Snapshot:
  • Cumulative profit factor (since start): ____
  • Cumulative win rate (since start): ___%
  • Max drawdown so far: ___%
  • Current drawdown: ___%

Assessment:
  ☐ On track for forward test success
  ☐ Monitoring required (slight deviation)
  ☐ Concern raised (investigate)
  ☐ Critical issue (stop EA, fix)

Notes:
  [Space for observations, insights, questions]
```

---

## 🎯 Forward Test Success Criteria

```
FORWARD TEST PASS CONDITIONS:

Primary Metrics (Must All PASS):
  □ Total trades ≥ 100 (statistical sample size)
  □ Profit factor ≥ 1.4 (real-world realistic target)
  □ Win rate ≥ 54% (above breakeven with slippage)
  □ Max drawdown ≤ 25% (real-world worse case)
  □ Recovery factor ≥ 1.8 (profit >> largest loss)
  □ No critical bugs (system stable)
  □ Slippage average < 2 pips (acceptable for scalp)

Performance vs Backtest (Tolerance):
  □ Profit factor: 90-100% of backtest (not much worse)
  □ Win rate: 90-100% of backtest (natural degradation)
  □ Max drawdown: 100-125% of backtest (allowed higher)

Reliability Checks:
  □ Uptime: 99%+ (< 1 hour downtime total)
  □ Trade execution: 100% (all orders executed)
  □ No margin calls or warnings
  □ Logging complete (all trades recorded)

Special Event Handling:
  □ High impact news: Handled without major loss
  □ Server disconnect: Recovery automatic, no stuck trades
  □ Spread spike: Risk management still effective

IF ALL CRITERIA MET: ✓✓✓ GREEN LIGHT FOR LIVE TRADING
IF ANY CRITERIA FAILED: ✗ EXTEND FORWARD TEST OR DEBUG
```

---

## 📝 Forward Test Report Template

```
FORWARD TEST REPORT
═════════════════════════════════════════════════════════

Report Period:       [Start Date] to [End Date] (X weeks)
Account Type:        Demo / Cent Account
Initial Balance:     $X,XXX
Final Balance:       $X,XXX
Total Return:        +X% or -X%

TEST CONFIGURATION:
├─ Instrument:       EURUSD
├─ Timeframe:        M1 + H1
├─ VPS Latency:      X ms
├─ Slippage Applied: X pips
├─ Spread Avg:       X pips
└─ Model:            Real market conditions

PERFORMANCE METRICS:
├─ Total Trades:           XXX
├─ Winning Trades:         XXX (X%)
├─ Losing Trades:          XXX (X%)
├─ Consecutive Wins:       X
├─ Consecutive Losses:     X
├─ Avg Win:                XX pips
├─ Avg Loss:               XX pips
├─ Largest Win:            XXX pips
├─ Largest Loss:           XXX pips
├─ Profit Factor:          X.XX
├─ Sharpe Ratio:           X.XX
├─ Max Drawdown:           X%
├─ Recovery Factor:        X.XX
└─ Daily Avg Win:          $XXX

COMPARISON VS BACKTEST:
┌─────────────────┬───────────┬─────────┬────────────┐
│ Metric          │ Backtest  │ Forward │ Variance   │
├─────────────────┼───────────┼─────────┼────────────┤
│ Profit Factor   │   1.8     │  1.6    │   -11%     │
│ Win Rate        │   60%     │  56%    │   -7%      │
│ Max Drawdown    │   15%     │  18%    │   +20%     │
│ Sharpe Ratio    │   1.7     │  1.3    │   -24%     │
└─────────────────┴───────────┴─────────┴────────────┘

ISSUES ENCOUNTERED:
  1. [Issue 1 description] - Resolution: [how fixed]
  2. [Issue 2 description] - Resolution: [how fixed]
  3. [Issue 3 description] - Resolution: [how fixed]

RECOMMENDATION:
  ☑ Ready for LIVE TRADING (all criteria met)
  ☐ Extend forward test (minor refinements needed)
  ☐ Return to development (major issues found)

SIGN-OFF:
  QA Manager: ________________  Date: _____
  Risk Manager: ______________  Date: _____
```

---

**Forward test adalah the bridge antara idealized backtest dan real-world live trading.**
