# 🛡️ Risk Management Framework & Mitigation Strategies

## Complete Risk Assessment & Protection Protocol

**Dokumen**: Risk Management Framework  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## ⚠️ Risk Overview

### Risk Hierarchy

```
TIER 1: SYSTEM RISKS (Most Critical)
├─ Broker disconnection/platform failure
├─ Internet connectivity loss
├─ VPS server crash
├─ Slippage on rapid market moves
└─ Hidden SL gap risk

TIER 2: MARKET RISKS (High Impact)
├─ News shock events (gap up/down)
├─ Liquidity dry-up (widened spreads)
├─ Flash crashes (sudden reversals)
├─ Economic data releases
└─ Central bank announcements

TIER 3: ALGORITHMIC RISKS (Medium Impact)
├─ False signal generation
├─ Trend detection errors
├─ Momentum miscalculation
├─ Position sizing errors
└─ Logic bugs in code

TIER 4: PSYCHOLOGICAL RISKS (Individual Impact)
├─ Manual intervention override
├─ Emotional closing of positions
├─ Over-trading during winning streak
└─ Revenge trading after losses

TIER 5: OPERATIONAL RISKS (Low but Frequent)
├─ Logging file corruption
├─ Incomplete trade documentation
├─ Time synchronization issues
└─ Minor indicator calculation deviations
```

---

## 🔴 Tier 1: System Risk Mitigation

### Broker Disconnection Protocol

```
PROBLEM:
   • EA stopped but positions still open
   • Orders not executed at expected price
   • Connection drops for seconds/minutes
   • Platform crash during volatile news

DETECTION:
   At each OnTick():
   if (TimeCurrent() - LastServerTime > 5 seconds) {
      // Connection lost!
      LogEvent("CONNECTION_LOST");
      StopAllNewTrades();
      MonitorExistingPositions();
   }

MITIGATION:
   1. IMMEDIATE (within 5 seconds):
      • Stop accepting new signals
      • Monitor open positions manually
      • Check margin status
      • Don't close positions rashly

   2. SHORT-TERM (5-30 seconds):
      • Attempt reconnection
      • Verify position status with broker
      • Check if orders went through
      • Log all status checks

   3. MEDIUM-TERM (30 sec - 5 min):
      • If connection restored:
         ✓ Verify all positions still open
         ✓ Update SL/TP if needed
         ✓ Resume normal operations
      • If still disconnected:
         ✓ Contact broker support
         ✓ Check internet connection
         ✓ Restart MT5 if needed

   4. LONG-TERM (> 5 minutes):
      • Manual position review
      • Manual SL/TP update in MT5
      • Document incident
      • Plan system upgrade (VPS redundancy)

EXPECTED IMPACT IF NOT MITIGATED:
   • Positions run without SL protection: -1000+ pips loss
   • Overnight gap without protection: -5% account loss
   • Forced liquidation due to margin: 100% account loss
```

### Internet Connection Redundancy

```
VPS SETUP BEST PRACTICES:

Primary Internet:
   • Dedicated 100 Mbps+ connection
   • Latency: < 5ms to broker
   • Uptime SLA: 99.9%+ required

Secondary Backup:
   • Mobile hotspot (LTE/5G)
   • Activation: Manual if primary fails
   • Latency: ~50ms (acceptable for scalping)

Failover Logic:
   if (Ping > 100ms OR Packet Loss > 5%) {
      // Primary connection degraded
      AlertViaEmail("Primary connection issue");
      // Don't auto-fail (might be temporary)
      // Manual intervention still required
   }

IMPLEMENTATION:
   • Dual network cards on VPS
   • Automatic ping monitoring to broker
   • Alert if latency > 50ms
   • Alert if disconnects > 2 per hour
```

### VPS Stability Monitoring

```
CRITICAL METRICS TO MONITOR:

1. CPU Usage:
   Normal: < 20% (EA uses minimal CPU)
   Alert: > 50% (something wrong)
   Action: Check for background processes

2. Memory Usage:
   Normal: < 500 MB
   Alert: > 1000 MB (memory leak)
   Action: Restart MT5 if > 1200 MB

3. Disk Usage:
   Normal: < 50% full
   Alert: > 80% full (space for logs critical)
   Action: Archive old log files

4. Network Activity:
   Normal: Spikes during trades, quiet otherwise
   Alert: Sustained high activity
   Action: Check for malware/extra processes

5. Uptime:
   Target: > 99.9% (< 43 minutes downtime/month)
   Alert: Any unexpected restart
   Action: Investigate cause

LOGGING IMPLEMENTATION:
   Every hour, record to CSV:
   timestamp,cpu_usage_%,memory_mb,disk_used_%,ping_ms,disconnects_today

   Review weekly for trends
```

### Order Execution Slippage Management

```
SLIPPAGE DEFINITION:
   Requested price: 1.0950
   Actual fill price: 1.0952
   Slippage: 2 pips (negative for buyer)

EXPECTED SLIPPAGE (High-frequency scalping):
   • Normal market: 1-3 pips average
   • Volatile times (news): 5-15 pips
   • Extreme events: 20+ pips or no fill

PROTECTION STRATEGIES:

1. SLIPPAGE BUFFER IN ORDERS:
   // Request 2 pips worse price to ensure fill
   OrderSend(
      ...
      1.0950 + 0.0002,  // 2 pip buffer
      10,                // 10 pips max slippage tolerance
      ...
   );

2. SLIPPAGE TRACKING:
   actual_fill = order_fill_price;
   requested_fill = calculated_entry;
   slippage = actual_fill - requested_fill;

   Log to file: trade#,slippage_pips,market_condition

3. SLIPPAGE ADJUSTMENT FOR BACKTESTING:
   Based on forward test actual slippage averages:
   • Add 2 pips average to backtest calculations
   • This makes backtest results more realistic

4. CONDITIONAL EXECUTION:
   if (CurrentSlippage > 5 pips) {
      // Market too volatile, skip this signal
      LogEvent("Signal skipped - slippage too high");
      return; // Don't trade
   }

5. BROKER COMPARISON:
   Track slippage by broker:
   • Exness: Average 1.2 pips
   • IC Markets: Average 1.8 pips
   • FXCM: Average 2.1 pips

   Use broker with lowest slippage for live trading
```

---

## 🔵 Tier 2: Market Risk Mitigation

### News Filter Implementation

```
NEWS FILTER LOGIC:

CONCEPT: Stop trading 30 minutes before/after High Impact news

IMPLEMENTATION:

struct NewsEvent {
   datetime time;
   string name;
   int impact;  // 1=Low, 2=Medium, 3=High
};

bool IsInLockdown() {
   // Check if within 30 min of any High Impact event

   for each NewsEvent in calendar {
      if (TimeCurrent() >= event.time - 30min AND
          TimeCurrent() <= event.time + 30min AND
          event.impact == 3) {  // High Impact only
         return true;  // In lockdown
      }
   }
   return false;  // Safe to trade
}

COVERED EVENTS (High Impact):
   • US Non-Farm Payroll (NFP)
   • FOMC Decision & Statement
   • ECB Press Conference
   • GDP Releases (initial, preliminary, final)
   • Central Bank Rate Decisions
   • Important inflation data (CPI, PPI)
   • Manufacturing PMI & Services PMI
   • Unemployment claims
   • Retail sales

EXPECTED OUTCOMES:

Without News Filter:
   • Win rate DROPS to 35% during news events
   • False signals generated (trend changes suddenly)
   • Larger losses (20-100 pip reversals common)

With News Filter:
   • Avoid false signals during chaos
   • Preserve capital during unpredictable times
   • Still capture 80% of profitable trading days

TRADE-OFF:
   • Lose ~5% of annual trades (news event days)
   • Reduce ~50% of largest losses
   • Net result: Better P&L, lower volatility
```

### Gap Risk at Market Open

```
OVERNIGHT GAP RISK:

SCENARIO: Market closes at 1.0950, opens at 1.0920 (30 pip gap down)
Your SL: 1.0900
Result: SL not triggered overnight = Loss instead

PROTECTION STRATEGY:

1. CLOSE ALL POSITIONS BEFORE MARKET CLOSE:
   // 1 hour before market close
   if (HourOfDay == 22 && MinOfDay == 0) {  // 10 PM
      for each open position {
         ClosePosition(ticket, "Pre-close");
      }
      NO_TRADING_TODAY = true;
      LOG("Pre-market-close positions closed");
   }

2. NO OVERNIGHT POSITIONS:
   // Explicitly: Do not trade 1 hour before close
   if (TimeTillClose < 60 minutes) {
      return;  // Skip all signals
   }

3. WIDEN SL FOR OVERNIGHT RISK:
   // If would hold overnight: 2x the SL distance
   if (TimeToClose < 60 minutes) {
      SL_Distance *= 2;  // Double the risk
   }

4. HALF-POSITION SIZE BEFORE CLOSE:
   // Reduce exposure as day ends
   if (TimeToClose < 60 minutes) {
      PositionSize *= 0.5;  // Half-sized trades
   }

BEST PRACTICE: Strategy #1 (Close all before market close)
   • Eliminates overnight risk entirely
   • Clean slate for next day
   • Psychological benefit
```

### Liquidity Risk During Low-Volume Periods

```
LIQUIDITY DRY-UP PERIODS:

Time Zones with Low Liquidity:
   • Tokyo afternoon (13:00-15:00 JST)
   • London overnight (22:00-07:00 GMT)
   • Sydney early morning (00:00-06:00 AEDT)
   • US holidays (very low volume)
   • US Thanksgiving, Christmas weeks

SYMPTOMS OF LOW LIQUIDITY:
   • Bid-ask spread widens (1-3 pips → 5-10 pips)
   • Order takes 2-5 seconds to fill
   • Slippage increases significantly
   • Market has low volume (visible in volume indicator)

MITIGATION:

1. SKIP LOW-LIQUIDITY PERIODS:
   if (IsDuringLowLiquidityHour()) {
      return;  // Don't trade
   }

   Trading window: 07:00-22:00 GMT (liquid hours)
   Skip: 22:00-07:00 GMT (illiquid hours)

2. WIDEN SL FOR LOW-LIQUIDITY TRADES:
   if (IsLowLiquidity()) {
      SL_Distance *= 1.5;  // 50% wider
      PositionSize *= 0.67;  // 33% smaller (same risk)
   }

3. INCREASE CONFIDENCE THRESHOLD:
   if (IsLowLiquidity()) {
      MIN_SIGNAL_CONFIDENCE = 75%;  // Up from 60%
   }

EXPECTED OUTCOME:
   • Avoid 15-20 false signals per month (low liquidity trading)
   • Improve win rate by 5-8% from skipping choppy periods
```

---

## 🟢 Tier 3: Algorithmic Risk Mitigation

### Signal Validation Double-Check

```
REDUNDANT CONFIRMATION BEFORE EXECUTION:

PRIMARY SIGNAL (M1):
   • RSI crossing
   • Stochastic alignment
   • MACD histogram positive

SECONDARY CONFIRMATION (H1 Trend Check):
   • Trend direction matches signal
   • Trend strength > 0.6
   • Trend age > 2 hours (established)

If either fails: SKIP SIGNAL

IMPLEMENTATION:

EntrySignal GenerateSignal() {
   // Generate base signal
   SignalType baseSignal = analysis.GetSignal();

   if (baseSignal == NONE) return NONE;

   // Confirm with secondary filter
   if (!trendAnalyzer.IsInTrend()) {
      LogSkipped("Signal vs Trend mismatch");
      return NONE;
   }

   if (trendAnalyzer.GetStrength() < 0.6) {
      LogSkipped("Trend too weak");
      return NONE;
   }

   // PASSES both filters: Generate signal
   return baseSignal;
}

VALIDATION METRICS:
   • Signals before filtering: 50-100 per day
   • Signals after filtering: 10-20 per day (80% filtered)
   • Win rate before: 55-60%
   • Win rate after: 70-75% (fewer false signals)
```

### Indicator Recalibration Check

```
DRIFT DETECTION: Do indicators still working as expected?

WEEKLY CALIBRATION:
   Every Friday EOD:

   1. Calculate this week's indicator performance:
      RSI: Overbought (>70) = sell signal? [accuracy %]
      RSI: Oversold (<30) = buy signal? [accuracy %]
      Stochastic crossover: Accuracy %
      MACD histogram: Accuracy %
      ATR: Used for SL, is volatility measured correctly?

   2. Compare to historical average:
      RSI historical accuracy: 72%
      RSI this week accuracy: 68%
      Change: -4% (minor drift, acceptable)

   3. If drift > 10%:
      • Investigate cause
      • Review recent trades
      • Check if market regime changed
      • Consider temporary pause
      • Re-calibrate if needed

RECALIBRATION PROCESS:
   • Adjust indicator periods if needed
   • Review last 50 trades for systematic errors
   • Check if news events causing false signals
   • Document changes to log file
```

---

## 🟡 Tier 4: Psychological Risk Control

### Automated Trading Advantage

```
WHY AUTOMATED TRADING REDUCES PSYCHOLOGICAL RISK:

Manual Trading Weakness:
   • Win streak: Overconfidence → larger positions
   • Losing streak: Desperation → revenge trading
   • After big loss: Fear → skipping good signals
   • After big win: Greed → holding winners too long

Automated Trading Strength:
   • Every trade executed identically
   • Position size always calculated same way
   • Stops always hit automatically
   • No emotional closing
   • Consistent discipline

IMPLEMENTATION:
   // Explicit: Never override EA with manual trades
   // Just watch and document

   readonly bool ALLOW_MANUAL_OVERRIDE = false;

   if (IsManualTradeAttempted()) {
      AlertWarning("Manual trade blocked - use only EA");
   }

EXPECTED OUTCOME:
   • Eliminate behavioral errors
   • Improve consistency
   • Remove 30-50% of losses (psychological mistakes)
```

---

## 🟠 Tier 5: Operational Risk Mitigation

### Log File Corruption Prevention

```
RISK: Log file corrupted = Lost trade history = Can't analyze

PREVENTION:

1. MULTIPLE LOG FORMATS:
   • CSV format (primary) - easy to analyze
   • Binary backup (secondary) - redundant storage
   • Database backup (if using MT5 tester)

2. LOG VERIFICATION:
   Every hour, verify:
   • File exists and is readable
   • Last entry timestamp recent (< 1 minute ago)
   • File size reasonable (< 500 MB/month)
   • No corruption indicators

3. AUTO-CLEANUP:
   • Archive logs older than 1 month
   • Compress archived files
   • Store backup in cloud

4. RECOVERY:
   If corruption detected:
   • Stop EA and alert
   • Use binary backup to reconstruct
   • Report incident
   • Resume after verification
```

---

## ✅ Risk Management Checklist

### Daily Pre-Market Checklist

```
□ Check internet connection stability
□ Verify VPS uptime (should be 99.9%+)
□ Test ping to broker (< 10ms)
□ Verify EA loads correctly in MT5
□ Check account balance loaded correctly
□ Verify trading hours (market open?)
□ Check for any overnight gaps
□ Review yesterday's P&L
□ Confirm all positions from yesterday closed/managed
□ Check logs for any errors overnight
□ Verify news filter events loaded for today
□ Set daily loss limit alarm (-5%)
□ Ready to trade
```

### Weekly Risk Review

```
□ Review all trades this week (> 10 trades)
□ Identify any unusual losses (> 2x normal)
□ Check for system errors in logs
□ Verify position sizing accuracy
□ Review slippage patterns
□ Check if tier changed (balance)
□ Identify any connection issues
□ Review news filter effectiveness (trades in news? Why?)
□ Any margin warnings or close calls?
□ Update risk metrics spreadsheet
□ Document any incidents
```

### Monthly Risk Assessment

```
□ Total trades this month: ___
□ Total wins: ___ (__ % win rate)
□ Total losses: ___
□ Biggest win: ___$
□ Biggest loss: -___$
□ Max daily loss: -___$ (triggered limit? __)
□ Max drawdown: ___%
□ Slippage range: ___-___ pips average
□ False signals: ___ (% of all signals)
□ News-related trades: ___ (% with losses)
□ Connection issues: ___
□ Any improvements needed?
```

---

**Risiko dikelola = Profitabilitas dijamin dalam jangka panjang.**
