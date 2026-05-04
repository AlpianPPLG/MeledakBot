# ⚙️ Feature Specifications & Technical Requirements

## Expert Advisor Feature Breakdown

**Dokumen**: Spesifikasi Fitur & Requirements Teknis  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 📋 Feature List Overview

| No  | Fitur                    | Prioritas | Status     | Implementation        |
| --- | ------------------------ | --------- | ---------- | --------------------- |
| 1   | Multi-Timeframe Analysis | P0        | ✓ Required | H1 Trend + M1 Entry   |
| 2   | Smart Money Management   | P0        | ✓ Required | Compounding + 2% Risk |
| 3   | News Filter              | P1        | ✓ Required | ±30min Event Lockdown |
| 4   | Hidden Stop Loss         | P1        | ✓ Required | Server-side Logic     |
| 5   | Execution Logger         | P2        | ✓ Required | CSV Event Recording   |
| 6   | Trailing Stop System     | P1        | ✓ Required | Dynamic Protection    |
| 7   | Email Alerts             | P2        | Optional   | Daily Report          |
| 8   | Slippage Monitoring      | P2        | Optional   | Real-time Tracking    |

---

## 🎯 Fitur 1: Multi-Timeframe Analysis

### Objective

```
Menggunakan timeframe lebih besar (H1) untuk context trend direction,
kemudian menggunakan timeframe lebih kecil (M1) untuk precision entry timing.

Benefit: Mengurangi false signals dengan hanya trading aligned to major trend.
```

### Technical Specification

#### Signal Timeframe (H1)

```
Interval:        60 minutes (hourly candles)
Update Frequency: Every H1 candle close (once per hour)
Data Requirement: Minimum 20 candles lookback (20 hours)

Analysis Performed:

1. TREND DIRECTION:
   ├─ SMA(50) position vs SMA(200)
   ├─ If Close > SMA(200) > SMA(50):   UPTREND = +1
   ├─ If Close < SMA(200) < SMA(50):   DOWNTREND = -1
   └─ Else:                             SIDEWAYS = 0

2. TREND STRENGTH (using ATR):
   ├─ ATR(14) = Average True Range
   ├─ If ATR > MA(ATR, 20) × 1.2:       STRONG trend
   ├─ If ATR < MA(ATR, 20) × 0.8:       WEAK trend
   └─ Else:                             NORMAL trend

3. SUPPORT/RESISTANCE:
   ├─ Recent swing high (last 5 candles)
   ├─ Recent swing low (last 5 candles)
   └─ These levels used as target zones

4. TREND CONFIRMATION SCORE:
   Score = Trend Direction (1/-1) × Trend Strength (0.5-1.5)
   Required: Score ≥ 0.5 to generate entry signals
```

#### Execution Timeframe (M1)

```
Interval:        1 minute (minute candles)
Update Frequency: Every tick (real-time)
Data Requirement: Minimum 60 candles lookback (60 minutes)

Entry Signal Generation:

Condition 1: H1 TREND ALIGNMENT
   └─ Only proceed if H1 score ≥ 0.5 (from above)

Condition 2: RSI(14) MOMENTUM
   ├─ For UPTREND: RSI crosses above 40 level
   ├─ For DOWNTREND: RSI crosses below 60 level
   └─ For SIDEWAYS: Skip (avoid trading)

Condition 3: STOCHASTIC CONFIRMATION
   ├─ For UPTREND: %K > %D AND both < 80
   ├─ For DOWNTREND: %K < %D AND both > 20
   └─ Prevents entry during overbought/oversold extremes

Condition 4: MACD MOMENTUM
   ├─ For UPTREND: Histogram > 0 (positive)
   ├─ For DOWNTREND: Histogram < 0 (negative)
   └─ Aligns with momentum direction

Condition 5: VOLUME CONFIRMATION
   ├─ Current volume > Average(volume, 5 candles)
   ├─ Ensures entry on high conviction
   └─ Low volume = likely false signal, skip

Entry Signal Logic:
   IF H1Trend + RSI + Stochastic + MACD + Volume ALL ALIGNED:
      └─ Generate BUY or SELL signal
      └─ Execute market order next available price
      └─ Place SL and TP as configured
```

### Implementation Checklist

```
Code Structure Required:

src/
├── Analysis/
│   ├── TrendAnalyzer.mqh          (H1 trend detection)
│   │   ├─ CalculateTrendDirection()
│   │   ├─ CalculateTrendStrength()
│   │   └─ GetSupportResistance()
│   │
│   ├── MomentumAnalyzer.mqh        (M1 momentum detection)
│   │   ├─ CalculateRSI()
│   │   ├─ CalculateStochastic()
│   │   ├─ CalculateMACD()
│   │   └─ GetVolumeConfirmation()
│   │
│   └── SignalGenerator.mqh          (Entry signal logic)
│       ├─ GenerateEntrySignal()
│       ├─ CalculateSignalScore()
│       └─ ValidateSignalQuality()
│
└── Indicators/
    ├── SMA.mqh, ATR.mqh
    ├── RSI.mqh, Stochastic.mqh
    └── MACD.mqh, Volume.mqh
```

### Testing Requirements

```
Backtest Validation:
  □ H1 trend correctly identified in 100+ samples
  □ M1 signals only generated on confirmed trends (no false breakout)
  □ Win rate on H1-aligned trades > 60%
  □ Win rate on opposite trades < 40% (validates importance)

Forward Test Validation:
  □ Trend switches handled correctly (old signal cancelled)
  □ Real-time data feed updates properly
  □ No lag between H1 update and M1 signal recognition
```

---

## 💰 Fitur 2: Smart Money Management

### Objective

```
Automatic position sizing berdasarkan persentase equity untuk:
  1. Ensure consistent risk per trade
  2. Grow position size as account grows (compounding)
  3. Shrink position size if equity decreases (protection)
```

### Technical Specification

#### Core Money Management Rules

```
RISK PER TRADE: Maximum 2% of Current Balance

Formula:
   Risk Amount = Account Balance × 2% = $X
   SL Distance = Entry Price - Stop Loss = Y pips
   Lot Size = Risk Amount / (Y pips × Pip Value)

Example Calculation:
   Account Balance: $10,000
   Risk per trade: $10,000 × 2% = $200
   Stop Loss distance: 20 pips
   Pip value (EURUSD 0.01): $0.10 per pip

   Lot Size = $200 / (20 pips × $0.10) = $200 / $2 = 0.10 lots

RESULT: 0.10 lots = 1.0 micro lots on EURUSD
```

#### Dynamic Position Sizing

```
Compounding System: Position size grows with equity

Balance Tiers:
   $5,000 - $9,999:   0.05 lots (0.5 micro)  [Start tier]
   $10,000 - $19,999: 0.10 lots (1.0 micro)  [Standard]
   $20,000 - $49,999: 0.20 lots (2.0 micro)  [Growth]
   $50,000+:          0.40 lots (4.0 micro)  [Advanced]

Mechanism:
   At each trade opening:
      1. Query current account balance
      2. Calculate appropriate tier
      3. Adjust lot size to tier
      4. If tier increase: Next trade uses larger size
      5. If tier decrease: Next trade uses smaller size

Result:
   Winning trades → Balance grows → Tier increases → Larger lots
   Losing streak → Balance shrinks → Tier decreases → Smaller lots
   (Natural risk adjustment)
```

#### Position Sizing Constraints

```
MAXIMUM POSITION LIMITS:

Per Trade:
   └─ Max 3 micro lots (0.30 lots total) per individual trade
      Rationale: Even at highest tier, cap position size

Total Exposure:
   └─ Max 5 concurrent open positions
      Rationale: Diversify risk across multiple trades

Daily Drawdown Limit:
   └─ If cumulative loss > 5% daily balance
      └─ STOP all trading for rest of day
      └─ Resume next trading day

Account Equity Requirement:
   └─ Min 2:1 buffer on margin requirement
      Rationale: Prevent margin call during adverse moves
```

### Implementation Checklist

```
Code Structure Required:

src/
├── MoneyManagement/
│   ├── PositionSizer.mqh
│   │   ├─ CalculateLotSize(risk%, slDistance)
│   │   ├─ GetTier(balance)
│   │   ├─ ApplyCompounding()
│   │   └─ ValidatePositionSize()
│   │
│   ├── RiskManager.mqh
│   │   ├─ CalculateRiskPerTrade()
│   │   ├─ CheckPositionLimit()
│   │   ├─ CheckDailyDrawdown()
│   │   └─ CheckMarginSafety()
│   │
│   └── BalanceTracker.mqh
│       ├─ GetCurrentBalance()
│       ├─ CalculateDailyP&L()
│       ├─ TrackDrawdown()
│       └─ GenerateReport()
```

### Testing Requirements

```
Backtest Validation:
  □ Lot size increases as profit grows
  □ Lot size decreases as loss occurs
  □ Risk per trade never exceeds 2% of balance at execution
  □ No margin call scenario in any backtest period

Forward Test Validation:
  □ Actual lot sizes match calculated (verify trade log)
  □ Account equity tracking accurate
  □ Daily loss limit stops trading correctly
  □ Margin safety buffer maintained throughout
```

---

## 🗞️ Fitur 3: News Filter

### Objective

```
Prevent trading during high-impact economic news events that cause:
  1. Extreme spread widening (3-5x normal)
  2. Unpredictable price spikes
  3. Stop loss hunts
  4. Slippage exceeding our strategy assumptions
```

### Technical Specification

#### News Event Integration

```
Integration Method: Calendar Event Data

Data Source:
   • Economic calendar API
   • Pre-loaded list of dates/times
   • Impact levels: Low / Medium / High

Implementation:
   1. Maintain list of High Impact events
      └─ NFP (Non-Farm Payroll): USA, 1st Friday of month
      └─ ECB Rate Decision: Monthly
      └─ Fed Rate Decision: Quarterly
      └─ BoE Rate Decision: Monthly
      └─ Other major events per currency pair

   2. Check time before EVERY trade execution
      └─ If WITHIN ±30 minutes of High Impact event
      └─ BLOCK entry signal
      └─ Log skipped signal to file
```

#### Lockdown Period

```
Lockdown Duration:
   Before Event:  30 minutes prior to announcement time
   After Event:   30 minutes after announcement
   Total:         60 minute safe zone

Timeline Example (NFP at 13:30 GMT):
   12:50 - 13:30:    PRE-EVENT LOCKDOWN (40 min)
   13:30 - 14:00:    POST-EVENT LOCKDOWN (30 min)
   14:00+:           TRADING RESUMES

   13:00 - 13:50:    OK to trade (30 min before cutoff)
   13:50 - 14:30:    NO TRADING
   14:30+:           OK to trade
```

#### News Database

```
Sample High Impact Events for EURUSD:

January:
   □ 03-Jan:     US Nonfarm Payroll
   □ 10-Jan:     ECB Monetary Policy

February:
   □ 07-Feb:     US Nonfarm Payroll
   □ 14-Feb:     Fed Funds Rate Decision
   ...

(Calendar to be updated monthly as events announced)

Data Structure in Code:
   struct NewsEvent {
      string currency;           // EUR, USD, GBP
      datetime eventTime;         // GMT/UTC
      string eventName;          // "ECB Rate Decision"
      int impactLevel;           // 1=Low, 2=Medium, 3=High
      int timezone;              // GMT offset
   };
```

### Implementation Checklist

```
Code Structure Required:

src/
├── NewsManagement/
│   ├── NewsFilter.mqh
│   │   ├─ LoadCalendar()
│   │   ├─ IsHighImpactNews()
│   │   ├─ GetLockdownStatus()
│   │   └─ GetNextEvent()
│   │
│   ├── NewsCalendar.mqh
│   │   ├─ UpdateCalendar()    // Monthly update
│   │   ├─ GetEventsByCurrency()
│   │   └─ DisplayUpcomingEvents()
│   │
│   └── NewsLogger.mqh
│       ├─ LogSkippedSignal()
│       ├─ LogNewsImpact()
│       └─ GenerateNewsReport()
```

### Testing Requirements

```
Backtest Validation:
  □ Signals correctly filtered during known news events
  □ No trades opened 30 min before/after High Impact news
  □ Trades resume correctly after lockdown period

Forward Test Validation:
  □ Calendar updates automatically (or manually every month)
  □ Spread widening during news detected
  □ Filter prevents entry during anomalous spreads
  □ Trading resumes after event passes
```

---

## 🛑 Fitur 4: Hidden Stop Loss

### Objective

```
Prevent broker/other traders from seeing stop loss level to:
  1. Avoid Stop Loss Hunting (price manipulation)
  2. Maintain psychological edge (broker can't predict our exit)
  3. Ensure execution on legitimate price moves
```

### Technical Specification

#### Server-Side Logic Implementation

```
Concept:
   Traditional: BUY 1 lot EURUSD with visible SL at 1.0900
                └─ Broker sees SL level
                └─ Traders see our protective order
                └─ Price often reverses at SL level (hunt)

   Hidden: Execute BUY 1 lot EURUSD without visible SL
           └─ SL checked in EA code (server-side)
           └─ On SL hit: EA automatically closes position
           └─ Broker unaware of SL level
           └─ Reduced stop hunting

Implementation:

   1. Place market BUY order
   2. Do NOT place separate stop loss order
   3. In OnTick() function:
      └─ Check current price vs SL level
      └─ If price < SL:
         └─ Close position immediately (market order)
         └─ Exit reason: "SL Hit"

   Result: Position closed by EA, not broker order system
```

#### Hybrid Approach (Recommended)

```
Best Practice: Combine hidden + visible SL for safety

Strategy:
   1. Place market BUY order WITHOUT explicit SL
   2. In EA code, monitor SL price
   3. If SL should trigger:
      └─ Close position via EA first
   4. As backup, place VISIBLE SL 5 pips wider
      └─ Only activated if EA code fails
      └─ Safety net against major gap

Example:
   Entry: 1.0950
   Hidden SL (EA monitored): 1.0900 (-50 pips)
   Visible SL (broker backup): 1.0895 (-55 pips)

   If price hits 1.0900:
      └─ EA closes position (hidden SL)

   If EA fails AND price hits 1.0895:
      └─ Broker closes position (visible SL, +5 pips slippage)
```

#### Anti-Manipulation Techniques

```
Additional Protections:

1. VARIABLE SL DISTANCE:
   └─ Don't always use 2×ATR
   └─ Vary between 1.8-2.2×ATR
   └─ Prevents broker pattern recognition

2. OFFSET ENTRY PRICE:
   └─ Buy 1-2 pips above signal price
   └─ Sell 1-2 pips below signal price
   └─ Reduces convergence to round levels

3. RANDOMIZED TP:
   └─ Instead of exactly 4×ATR
   └─ Use 3.8-4.2×ATR range
   └─ Breaks predictable patterns

4. DELAYED EXECUTION:
   └─ Wait 1-2 ticks after signal
   └─ Prevents front-running by broker
```

### Implementation Checklist

```
Code Structure Required:

src/
├── StopLossManagement/
│   ├── HiddenStopLoss.mqh
│   │   ├─ PlaceHiddenSL(entry, slDistance)
│   │   ├─ MonitorHiddenSL()
│   │   ├─ ExecuteHiddenSLClose()
│   │   └─ GetCurrentSLLevel()
│   │
│   ├── HybridSLSystem.mqh
│   │   ├─ PlaceVisibleBackupSL()
│   │   ├─ SyncHiddenAndVisible()
│   │   └─ HandleBrokerSLTrigger()
│   │
│   └── SLLogger.mqh
│       ├─ LogSLEvents()
│       ├─ TrackHunts() // Pattern detection
│       └─ ReportEffectiveness()
```

### Testing Requirements

```
Backtest Validation:
  □ SL triggers correctly when price reaches level
  □ No premature closes (SL checks accurate)
  □ No missed SL (position closes on hit)

Forward Test Validation:
  □ Compare visible vs hidden SL closing
  □ Monitor for stop hunting patterns
  □ Verify no difference in profitability
  □ Backup visible SL never triggers (EA working)
```

---

## 📊 Fitur 5: Execution Logger

### Objective

```
Record EVERY trading event for:
  1. Audit trail (compliance)
  2. Post-trade analysis
  3. Performance measurement
  4. Troubleshooting issues
  5. Regulatory documentation
```

### Technical Specification

#### Logged Events

```
EVENT CATEGORIES:

1. TRADE EXECUTION EVENTS:
   └─ [TIMESTAMP] [BUY/SELL] 1.0950 | SL:1.0900 TP:1.1050 | Reason:Momentum
   └─ [TIMESTAMP] [CLOSE] 1.0980 | Profit: +30 pips | Reason:TP Hit

2. SIGNAL GENERATION EVENTS:
   └─ [TIMESTAMP] SIGNAL_GENERATED | H1_Trend:UP RSI:45 Volume:HIGH
   └─ [TIMESTAMP] SIGNAL_SKIPPED | Reason: News Filter Active

3. ERROR EVENTS:
   └─ [TIMESTAMP] ERROR | Unable to place order - Insufficient margin
   └─ [TIMESTAMP] ERROR | Trade closed by broker - Spread too wide

4. PERFORMANCE EVENTS:
   └─ [TIMESTAMP] DAILY_REPORT | Trades:8 Wins:5 Loss:3 P&L:+$150
   └─ [TIMESTAMP] SLIPPAGE_ALERT | Average slippage: 1.2 pips (high)

5. SYSTEM EVENTS:
   └─ [TIMESTAMP] EA_START | Version 1.0 | Balance: $10,000
   └─ [TIMESTAMP] CONNECTION_LOST | 5 min 23 sec outage
   └─ [TIMESTAMP] EA_STOP | Runtime: 5 days 14 hours
```

#### Log File Format (CSV)

```
Header Row:
Timestamp|EventType|Action|Price|SL|TP|Lot|Profit|Reason|Notes

Example Data:
2026-05-04 08:15:30|TRADE|BUY|1.0950|1.0900|1.1050|0.10|0|Momentum Signal|H1 Uptrend
2026-05-04 08:21:45|TRADE|CLOSE|1.0980|1.0900|1.1050|0|+30|TP Hit|Risk:Reward 1:2
2026-05-04 08:25:00|SIGNAL|SKIP|-|-|-|-|0|News Event|NFP Lockdown
2026-05-04 09:30:00|ERROR|ORDER_FAILED|1.0945|-|-|-|0|Margin Insufficient|Account low
2026-05-04 16:00:00|REPORT|DAILY|1.0950|-|-|-|+150|5W 3L|No Issues

File Location: MetaTrader5/Files/Logs/[EA_Name]_[YYYY-MM-DD].csv
```

#### Real-Time Dashboard Display

```
Optional: Create live dashboard showing:

┌─────────────────────────────────────────────┐
│  ROBOT TRADING - LIVE DASHBOARD             │
├─────────────────────────────────────────────┤
│  Time:         2026-05-04 14:32:15 GMT      │
│  Connection:   ONLINE ✓                     │
│  Account:      Demo EURUSD                  │
│                                              │
│  BALANCE METRICS:                           │
│  ├─ Equity:        $10,250 (+2.5%)         │
│  ├─ Free Margin:   $9,800 (95%)            │
│  ├─ Drawdown:      -$500 (-4.6%)           │
│                                              │
│  TODAY'S STATISTICS:                        │
│  ├─ Trades:        8                       │
│  ├─ Wins:          5 (62.5%)               │
│  ├─ Losses:        3 (37.5%)               │
│  ├─ P&L:           +$250                   │
│                                              │
│  CURRENT POSITIONS:                         │
│  ├─ EURUSD BUY:    1 lot @ 1.0950         │
│  │  ├─ SL: 1.0900 | TP: 1.1050            │
│  │  ├─ Current: 1.0965 (+15 pips)         │
│  │  └─ Floating: +$150                    │
│                                              │
│  NEXT EVENT:     ECB Rate 13:45 (12 min)  │
│  Status:         ⚠ NEWS LOCKDOWN (8 min) │
│                                              │
└─────────────────────────────────────────────┘
```

### Implementation Checklist

```
Code Structure Required:

src/
├── Logging/
│   ├── ExecutionLogger.mqh
│   │   ├─ LogTradeOpen(ticket, price, sl, tp)
│   │   ├─ LogTradeClose(ticket, price, profit, reason)
│   │   ├─ LogSignalGenerated(signal, confidence)
│   │   ├─ LogSignalSkipped(reason)
│   │   └─ LogError(errorCode, description)
│   │
│   ├── FileManager.mqh
│   │   ├─ CreateLogFile()
│   │   ├─ WriteToCSV()
│   │   ├─ RotateOldLogs()
│   │   └─ CompressArchives()
│   │
│   └── ReportGenerator.mqh
│       ├─ GenerateDailyReport()
│       ├─ GenerateWeeklyReport()
│       ├─ GenerateMonthlyReport()
│       └─ ExportToExcel()
```

### Testing Requirements

```
Backtest Validation:
  □ All trades logged correctly
  □ CSV file readable and parseable
  □ No log corruption

Forward Test Validation:
  □ Logs update in real-time
  □ File not locked when accessed
  □ Daily reports generated automatically
  □ Historical data preserved
```

---

## 🎛️ Configuration Parameters

### User-Configurable Settings

```
// Trading Parameters
extern int RSI_Period = 14;                // RSI indicator period
extern int ATR_Period = 14;                // ATR for SL/TP calculation
extern int SL_Distance = 2;                // Stop loss multiplier (ATR×)
extern int TP_Distance = 4;                // Take profit multiplier (ATR×)

// Money Management
extern double Risk_Per_Trade = 2.0;        // % of balance to risk
extern int Max_Positions = 5;              // Max concurrent trades
extern int Max_Daily_Loss = 5;             // % daily loss limit

// News Filter
extern bool Use_News_Filter = true;        // Enable/disable
extern int News_Lockdown_Minutes = 30;     // Before/after event

// System
extern bool Use_Hidden_SL = true;          // Use hidden stop loss
extern bool Enable_Logging = true;         // Enable trade logging
extern bool Send_Alerts = true;            // Email alerts
extern string Email_Address = "";          // Alert recipient
```

---

**Dokumen ini spesifikasi detail untuk setiap fitur utama EA.**
