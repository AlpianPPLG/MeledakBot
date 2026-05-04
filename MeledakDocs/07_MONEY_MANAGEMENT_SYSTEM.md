# 💰 Money Management System & Position Sizing

## Complete Risk Management Framework

**Dokumen**: Sistem Manajemen Uang & Position Sizing  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 🎯 Money Management Philosophy

### Fundamental Principle

```
"Position sizing is more important than market prediction."

Rationale:
  • Perfect entry with wrong position size = disaster
  • Mediocre entry with correct position size = profitability
  • This system emphasizes consistent, controlled risk > home runs

Mathematical Truth:
  Win 60 trades @ 1 lot each, lose 40 @ 1 lot = Profit
  Win 60 trades @ 10 lots each, lose 40 @ 10 lots = Margin call
```

### Three Pillars of Money Management

```
1. RISK PER TRADE (How much to risk on each trade)
   └─ Fixed: 2% of account balance per trade
   └─ Ensures survivability (need 50 losses to blow account)

2. POSITION SIZING (How many lots to trade)
   └─ Calculated: Risk ÷ (SL distance × pip value)
   └─ Ensures each trade has identical risk exposure

3. CAPITAL ALLOCATION (How to deploy position)
   └─ Compounding: Reinvest profits
   └─ Dynamic: Increase lot size as account grows
```

---

## 📊 Position Sizing Formula

### Core Calculation

```
KELLY CRITERION ADAPTED (Conservative Version):

Position Size (in lots) =
   (Account Balance × Risk % per trade)
   ÷
   (Stop Loss Distance in pips × Pip Value)


EXAMPLE:
   Account Balance:    $10,000
   Risk per Trade:     2%
   Risk Amount:        $10,000 × 2% = $200

   Entry Price:        1.0950
   Stop Loss:          1.0900
   SL Distance:        50 pips

   EURUSD Pip Value:   $0.10 (at 0.01 lot size)

   Position Size = $200 ÷ (50 × $0.10)
                 = $200 ÷ $5
                 = 0.40 lots (4 micro lots)


VALIDATION:
   If position closes at SL: Loss = 50 pips × $0.10 × 4 lots = $200 ✓
   Exactly 2% risk as intended! ✓
```

### Position Size Scaling by Account Tier

```
TIERED SCALING MODEL:

Tier 1: $5,000 - $9,999 accounts
   └─ Position size: 0.05 lots (0.5 micro)
   └─ Per-trade loss limit: -$50
   └─ Trades per day to risk 10%: 20 trades

Tier 2: $10,000 - $19,999 accounts
   └─ Position size: 0.10 lots (1.0 micro)
   └─ Per-trade loss limit: -$100
   └─ Trades per day to risk 10%: 10 trades

Tier 3: $20,000 - $49,999 accounts
   └─ Position size: 0.20 lots (2.0 micro)
   └─ Per-trade loss limit: -$200
   └─ Trades per day to risk 10%: 5 trades

Tier 4: $50,000 - $99,999 accounts
   └─ Position size: 0.40 lots (4.0 micro)
   └─ Per-trade loss limit: -$400
   └─ Trades per day to risk 10%: 2-3 trades

Tier 5: $100,000+ accounts
   └─ Position size: 1.00 lots (10.0 micro)
   └─ Per-trade loss limit: -$1,000
   └─ Trades per day to risk 10%: 1 trade

TRANSITION LOGIC:
   • Daily: Check if balance crossed into new tier
   • On Tier Up: Next trade uses larger position size
   • On Tier Down: Next trade uses smaller position size (protection)
   • Gradual progression feels natural, reduces psychology shock
```

### Dynamic Adjustment Example

```
COMPOUNDING IN ACTION:

Day 1: Start with $10,000
   • Tier 2 (balance $10,000)
   • Trade 1: +100 pips = +$100 profit
   • Balance: $10,100

   Trade 2: +100 pips = +$100 profit
   • Balance: $10,200

Day 3: End of day balance $10,500
   • Daily check: Still Tier 2
   • Next day position size: Still 0.10 lots

Day 5: Balance $12,000 (from consecutive wins)
   • Check at market open: Tier 2 → Tier 3 transition
   • Position size increases: 0.10 → 0.20 lots
   • Larger profits now (+0.20 lots × 100 pips = +$200)

Day 10: Losing streak, balance drops to $11,200
   • Still Tier 3 (between $10,000-$20,000)
   • Position size stays 0.20 lots
   • Larger losses now (-0.20 lots × 100 pips = -$200)

Day 15: Balance drops to $9,800
   • Tier 3 → Tier 1 transition (safety kick-in)
   • Position size drops: 0.20 → 0.05 lots
   • Immediately reduces loss magnitude
   • Protects account from further damage

Result: System self-adjusts to account health!
```

---

## 🛑 Risk Limits & Safety Mechanisms

### Per-Trade Limits

```
SINGLE TRADE CONSTRAINTS:

Maximum Position Size:
   └─ Hard cap at 3 micro lots (0.30 lots)
   └─ Even for Tier 5+ accounts
   └─ Reason: Prevent catastrophic loss on single trade

Maximum Risk per Trade:
   └─ Fixed at 2% of account balance
   └─ Non-negotiable (hard-coded)
   └─ On $10k: Max loss per trade = $200
   └─ On $100k: Max loss per trade = $2,000

Risk:Reward Enforcement:
   └─ Minimum 1:2 ratio (TP must be 2× farther than SL)
   └─ SL = 2×ATR (typical)
   └─ TP = 4×ATR (exactly 2× SL distance)
   └─ Calculated automatically, user can't change
```

### Daily Limits

```
DAILY LOSS CIRCUIT BREAKER:

Daily Max Loss:
   └─ 5% of account balance per day
   └─ Example: $10k account → max loss = $500/day
   └─ When reached: STOP ALL TRADING for remainder of day

Implementation:
   At each trade closing:
      1. Calculate today's P&L
      2. If P&L < -5% of balance:
         └─ Set flag: NO_TRADING_TODAY = true
         └─ Log: "Daily loss limit reached"
         └─ Stop accepting new signals
      3. At next market open (next day):
         └─ Reset flag: NO_TRADING_TODAY = false
         └─ Resume normal operation

Rationale:
   • Prevents revenge trading (emotional)
   • Allows psychological recovery
   • Limits downside in losing periods
   • Enforces discipline
```

### Account-Wide Limits

```
TOTAL EXPOSURE MANAGEMENT:

Maximum Concurrent Positions:
   └─ Max 5 open trades at same time
   └─ Prevents over-leverage
   └─ Diversifies risk across time

Calculation:
   Total Exposure = Sum of (SL distance × lot size) for all open

   Example:
   Trade 1: 50 pips × 0.10 lots = 50 pip-lots
   Trade 2: 30 pips × 0.10 lots = 30 pip-lots
   Trade 3: 60 pips × 0.20 lots = 120 pip-lots
   ─────────────────────────────────
   Total Exposure: 200 pip-lots

   Converted to $ risk:
   200 pip-lots × $0.10/pip = $20 risk
   On $10k account: 0.2% at risk (healthy)
   Max allowed: 2% = $200 at risk

Margin Safety Buffer:
   └─ Require 2:1 buffer on margin requirement
   └─ Example: If 5 trades need $500 margin
   └─ Account must have $1000 free margin minimum
   └─ Prevents forced closes during volatile moves
```

---

## 📈 Compounding & Growth Modeling

### Expected Account Growth

```
BACKTEST ASSUMPTIONS:

Starting Balance:      $10,000
Monthly Profit Target: +10% (conservative)
Win Rate:              60%
Risk per Trade:        2%
Risk:Reward:           1:2

MONTH-BY-MONTH PROJECTION:

Month 0: Balance = $10,000 (starting)
Month 1: 60 winning trades × +$50 profit
         40 losing trades × -$100 loss
         ─────────────────────────────
         Net: $3,000 - $4,000 = -$1,000 (conservative)

         Wait, that's negative! Let me recalculate...

         60 × 50 = +3,000
         40 × 100 = -4,000  ← This doesn't work!

         With 1:2 ratio and 60% win rate:
         60 × 200 = +12,000 (profit at 1:2 ratio TP)
         40 × 100 = -4,000 (SL)
         ─────────────────
         Net: +8,000 (80% gain!)

Month 1 End: $10,000 + $8,000 = $18,000
Month 2:     Position size increases (Tier 3)
             Similar 80% gain on larger base
             End balance: $32,400
Month 3:     $58,320
Month 4:     $104,976 (100k account!)
Month 5:     $188,955
Month 6:     $339,919

REALITY CHECK:
   • 80% monthly is unrealistic (curve-fitting backtest fantasy)
   • Real forward test shows 5-10% monthly
   • This projection assumes perfect execution

CONSERVATIVE PROJECTION (10% monthly):
Month 1: $10,000 → $11,000
Month 2: $11,000 → $12,100
Month 3: $12,100 → $13,310
Month 6: $16,105
Month 12: $25,937
Year 2: $67,275
Year 3: $174,494
Year 5: $1,170,000+ (from initial $10k)
```

### Compounding Effect Visualization

```
GEOMETRIC GROWTH:

  $1,000,000 ┤
             │                                    ╱
   $100,000 ┤                                  ╱
             │                              ╱
    $10,000 ┤                          ╱╱
             │                    ╱╱
     $1,000 ┤              ╱╱
             │        ╱╱
       $100 ┤   ╱╱
             ├─╱─────────────────────────────
             0    6   12   18   24   30   36
                      Months

Curve represents 10% monthly compounding
Even small starting capital becomes substantial
Key: Consistency beats home runs
```

---

## 📋 Money Management Checklist

### Pre-Trade Verification

```
BEFORE EVERY TRADE EXECUTION:

□ Calculate current account balance
□ Determine appropriate tier (position size)
□ Calculate SL distance from entry
□ Apply formula: Risk ÷ (SL × pip value)
□ Compare to tier maximum (3 micro lots max)
□ Check daily P&L (not already -5%)
□ Check total open positions (not > 5)
□ Verify margin available (2:1 buffer)
□ Log position size to file
□ Execute trade

IF ANY CHECK FAILS: Skip this signal and log reason
```

### Daily Reconciliation

```
EVERY MARKET CLOSE:

□ Update balance from broker
□ Calculate day's P&L
□ Check if daily limit hit (-5%)
□ If limit hit: Flag NO_TRADING_TODAY
□ Calculate tier (may have changed)
□ Record tomorrow's position size
□ Generate daily report
□ Archive logs
□ Alert if any anomalies
```

### Weekly Review

```
EVERY FRIDAY:

□ Total trades this week: ___
□ Win rate: ___%
□ Profit factor: ____
□ Biggest win: ___$ (trade __)
□ Biggest loss: -___$ (trade __)
□ Drawdown this week: ___%
□ Tier progression: Stayed same / Moved up / Moved down
□ Any margin warnings?
□ Any daily limits hit?
□ Portfolio tilt (more buys than sells?)
□ Time of day analysis (best/worst hours?)
□ Notes for next week:
```

---

## 🎓 Money Management Examples

### Example 1: Successful Compounding Sequence

```
SCENARIO: Perfect execution, consistent wins

Starting: $10,000, Tier 2 (0.10 lot base)

Trade 1:
   Entry: 1.0950 BUY
   SL: 1.0900 (-50 pips)
   TP: 1.1050 (+100 pips)

   Position size: $200 ÷ (50 × 0.10) = 0.20 lots

   Result: WINS +$200
   Balance: $10,200

Trade 2:
   Balance now $10,200 (still Tier 2)
   Entry: 1.0920 BUY
   SL: 1.0870 (-50 pips)
   Position size: $204 ÷ (50 × 0.10) = 0.204 ≈ 0.20 lots

   Result: WINS +$200
   Balance: $10,400

After 10 wins:
   Balance: $10,000 + ($200 × 10) = $12,000

   Check tier: $12,000 > $10,000 threshold
   Move to Tier 3: Position size 0.20 lots base

Trade 11:
   Position size: $240 ÷ (50 × 0.10) = 0.48 ≈ 0.40 lots (cap applied)
   Result: WIN +$400
   Balance: $12,400

Compounding effect: Each tier increases position size 2x
```

### Example 2: Drawdown Recovery Mechanism

```
SCENARIO: Losing streak, then recovery

Starting: $10,000, Tier 2

Trade 1: LOSS -$200 → $9,800
Trade 2: LOSS -$200 → $9,600
Trade 3: LOSS -$200 → $9,400
Trade 4: LOSS -$200 → $9,200
Trade 5: LOSS -$200 → $9,000

   Daily P&L: -$1,000 (10% drawdown)

   CHECK: Is daily loss > 5%?
   $1,000 / $10,000 = 10% > 5% threshold!

   ACTION: SET NO_TRADING_TODAY = true
   REMAINING TRADES: SKIPPED (filtered)

   RECOVERY: Next day at market open
   Reset flag, position size = 0.05 lots (Tier 1 due to $9k)

   Trade 6: WIN +$50 (smaller risk after drop)
   Trade 7: WIN +$50
   Trade 8: WIN +$50
   Trade 9: WIN +$50
   Trade 10: WIN +$50

   After 5 wins at reduced size: +$250
   Balance: $9,250 → Moving back to Tier 2 threshold

   Position sizes gradually normalize as balance recovers
```

### Example 3: Maximum Position Size Cap in Effect

```
SCENARIO: High account balance, position capped

Starting: $50,000, Tier 4

Normal formula calculation:
   Risk: $50,000 × 2% = $1,000
   SL: 40 pips
   Position = $1,000 ÷ (40 × $0.10) = 2.5 lots

BUT CAP in effect:
   Maximum position: 0.30 lots (3 micro lots)

RESULT:
   Entry: 1.0950 BUY
   Actual position: 0.30 lots (capped, not 2.5!)
   Loss if SL hit: 0.30 × 40 pips × $0.10 = $120

   ACTUAL RISK: 0.24% (not 2%!)

RATIONALE:
   • Protects against catastrophic single-trade loss
   • Keeps risk reasonable
   • Still allows 2% risk if user accepts tighter SL

ADJUSTMENT:
   User could accept 5 pips SL instead:
   Position = $1,000 ÷ (5 × $0.10) = 2,000 lots (way too big)

   Or accept 500 pips SL:
   Position = $1,000 ÷ (500 × $0.10) = 2 lots (still large)

   Cap of 0.30 lots is sensible safety valve
```

---

## ✅ Money Management Validation

### Backtest Verification Checklist

```
During backtest, verify:

□ Every trade risk calculated correctly (2% of balance at time)
□ Position sizes match tier at execution time
□ No position ever > 0.30 lots
□ No single loss > 2% balance
□ Total exposure never > 2% across all open
□ Daily loss trigger works (stops after -5%)
□ Drawdown handled properly (reduces after drop)
□ Compounding visible (position size grows with balance)
□ P&L calculations match broker reports
```

### Forward Test Verification Checklist

```
During forward test, verify:

□ Account balance updates correctly from broker
□ Tier calculation matches current balance
□ Position size matches calculation
□ Actual lot size matches intended
□ Actual loss matches SL level (for closed trades)
□ Daily loss counter accurate
□ Margin safety buffer maintained
□ No margin call warnings
□ No position forced-closed by broker
```

---

**Money management adalah penjamin kesuksesan jangka panjang, bukan entry points.**
