# 🏗️ System Architecture & Code Structure

## MQL5 Expert Advisor Design

**Dokumen**: Arsitektur Sistem & Struktur Kode  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 📐 Overall Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────┐
│                    MT5 PLATFORM                             │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │              MAIN EA FILE (Expert.mq5)               │  │
│  │  ┌────────────────────────────────────────────────┐  │  │
│  │  │  OnInit()      - Initialize EA                │  │  │
│  │  │  OnDeinit()    - Cleanup resources            │  │  │
│  │  │  OnTick()      - Main loop (every tick)       │  │  │
│  │  └────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
│           │                      │                          │
│           ▼                      ▼                          │
│  ┌─────────────────┐   ┌─────────────────┐               │
│  │ ANALYSIS LAYER  │   │ EXECUTION LAYER │               │
│  │                 │   │                 │               │
│  │ • Trend Analysis│   │ • Order Manager │               │
│  │ • Momentum Calc │   │ • Position Mgmt │               │
│  │ • Signal Genera │   │ • Close Logic   │               │
│  │ • Confidence    │   │ • Slippage Calc │               │
│  └────────┬────────┘   └────────┬────────┘               │
│           │                      │                          │
│           └──────────┬───────────┘                          │
│                      ▼                                       │
│           ┌─────────────────────────┐                       │
│           │  DECISION ENGINE        │                       │
│           │                         │                       │
│           │ • Validate Signal       │                       │
│           │ • Check News Filter     │                       │
│           │ • Check Risk Limits     │                       │
│           │ • Position Size Calc    │                       │
│           │ • Execute or Skip       │                       │
│           └────────┬────────────────┘                       │
│                    │                                         │
│           ┌────────┴────────┐                               │
│           ▼                 ▼                                │
│      ┌──────────┐    ┌──────────┐                          │
│      │ BROKER   │    │ LOGGING  │                          │
│      │ ORDERS   │    │ SYSTEM   │                          │
│      └──────────┘    └──────────┘                          │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Folder Structure

### MetaEditor Directory Organization

```
MetaTrader5/
├── Experts/
│   └── HFMSScalper/                   ← Project folder
│       ├── HFMSScalper.mq5            ← Main EA file
│       ├── HFMSScalper.ex5            ← Compiled executable
│       │
│       ├── Include/                   ← Library files
│       │   ├── Analysis/
│       │   │   ├── TrendAnalyzer.mqh
│       │   │   ├── MomentumAnalyzer.mqh
│       │   │   └── SignalGenerator.mqh
│       │   │
│       │   ├── Execution/
│       │   │   ├── OrderManager.mqh
│       │   │   ├── PositionManager.mqh
│       │   │   └── TradeCloser.mqh
│       │   │
│       │   ├── Money/
│       │   │   ├── PositionSizer.mqh
│       │   │   ├── RiskManager.mqh
│       │   │   └── BalanceTracker.mqh
│       │   │
│       │   ├── News/
│       │   │   ├── NewsFilter.mqh
│       │   │   └── NewsCalendar.mqh
│       │   │
│       │   ├── Logging/
│       │   │   ├── ExecutionLogger.mqh
│       │   │   ├── FileManager.mqh
│       │   │   └── ReportGenerator.mqh
│       │   │
│       │   ├── Indicators/
│       │   │   ├── CustomRSI.mqh
│       │   │   ├── CustomATR.mqh
│       │   │   ├── CustomMACD.mqh
│       │   │   └── CustomStochastic.mqh
│       │   │
│       │   └── Utils/
│       │       ├── MathUtils.mqh
│       │       ├── DateTimeUtils.mqh
│       │       ├── StringUtils.mqh
│       │       └── Constants.mqh
│       │
│       └── Data/                      ← Configuration
│           └── Settings.ini           ← Backtest parameters
│
├── Files/
│   └── Logs/                          ← Output logs
│       ├── HFMSScalper_2026-05-04.csv
│       ├── HFMSScalper_2026-05-05.csv
│       └── ...
│
└── Tester/                            ← Backtest results
    └── Results/
        ├── Report_2024_2025.html
        └── Report_2025_2026.html
```

---

## 🎯 Core Modules

### 1. MAIN EA FILE: HFMSScalper.mq5

```
STRUCTURE:

//═══════════════════════════════════════════════════════════════
// EXPERT ADVISOR: High-Frequency Momentum Scalper (HFMS)
// Version: 1.0
// Date: 2026-05-04
//═══════════════════════════════════════════════════════════════

#property strict
#include "Include/Analysis/TrendAnalyzer.mqh"
#include "Include/Analysis/MomentumAnalyzer.mqh"
#include "Include/Analysis/SignalGenerator.mqh"
#include "Include/Execution/OrderManager.mqh"
#include "Include/Money/PositionSizer.mqh"
#include "Include/News/NewsFilter.mqh"
#include "Include/Logging/ExecutionLogger.mqh"

// ═══════ INPUT PARAMETERS ═══════
extern int RSI_Period = 14;
extern int ATR_Period = 14;
extern double Risk_Per_Trade = 2.0;
extern bool Use_News_Filter = true;
extern bool Use_Hidden_SL = true;
extern bool Enable_Logging = true;

// ═══════ GLOBAL VARIABLES ═══════
TrendAnalyzer       trendAnalyzer;
MomentumAnalyzer    momentumAnalyzer;
SignalGenerator     signalGenerator;
OrderManager        orderManager;
PositionSizer       positionSizer;
NewsFilter          newsFilter;
ExecutionLogger     executionLogger;

//═══════════════════════════════════════════════════════════════
// INITIALIZATION FUNCTION
//═══════════════════════════════════════════════════════════════

int OnInit() {
   // 1. Initialize modules
   if (!trendAnalyzer.Init(PERIOD_H1)) {
      executionLogger.LogError(GetLastError(), "TrendAnalyzer init failed");
      return INIT_FAILED;
   }

   // 2. Load news calendar
   if (Use_News_Filter) {
      if (!newsFilter.LoadCalendar()) {
         executionLogger.LogWarning("News calendar not loaded");
      }
   }

   // 3. Setup logging
   if (Enable_Logging) {
      executionLogger.CreateLogFile();
      executionLogger.LogEvent("EA_START", "Version 1.0", AccountBalance());
   }

   return INIT_SUCCEEDED;
}

//═══════════════════════════════════════════════════════════════
// DEINITIALIZATION FUNCTION
//═══════════════════════════════════════════════════════════════

void OnDeinit(const int reason) {
   if (Enable_Logging) {
      executionLogger.LogEvent("EA_STOP", "Runtime ended", AccountBalance());
      executionLogger.GenerateDailyReport();
   }
}

//═══════════════════════════════════════════════════════════════
// MAIN TICK FUNCTION (Called on every new tick)
//═══════════════════════════════════════════════════════════════

void OnTick() {
   // 1. Check basic preconditions
   if (IsTradeAllowed() == false) {
      executionLogger.LogWarning("Trading not allowed");
      return;
   }

   if (AccountFreeMargin() < 0) {
      executionLogger.LogError(134, "Insufficient margin");
      return;
   }

   // 2. Update H1 trend analysis (once per hour)
   if (new_hour()) {
      trendAnalyzer.Update();
   }

   // 3. Check news filter (every tick)
   if (Use_News_Filter && newsFilter.IsInLockdown()) {
      // In news lockdown - don't trade
      return;
   }

   // 4. Generate M1 entry signal
   EntrySignal signal = signalGenerator.GenerateSignal();

   if (signal.type != SIGNAL_NONE) {
      executionLogger.LogSignalGenerated(signal);

      // 5. Validate signal confidence
      if (signal.confidence < MIN_CONFIDENCE_THRESHOLD) {
         executionLogger.LogSignalSkipped(signal, "Low confidence");
         return;
      }

      // 6. Check risk limits
      if (!risksManager.CheckRiskLimits()) {
         executionLogger.LogSignalSkipped(signal, "Risk limit exceeded");
         return;
      }

      // 7. Calculate position size
      double lotSize = positionSizer.CalculateLotSize(signal);

      // 8. Execute order
      int ticket = orderManager.ExecuteOrder(signal, lotSize);

      if (ticket > 0) {
         executionLogger.LogTradeOpen(ticket, signal);
      } else {
         executionLogger.LogError(GetLastError(), "Order execution failed");
      }
   }

   // 9. Manage existing positions
   ManageOpenPositions();

   // 10. Check for end-of-day cleanup
   if (is_market_close_time()) {
      executionLogger.GenerateDailyReport();
   }
}

//═══════════════════════════════════════════════════════════════
// HELPER: Manage Open Positions (Trailing SL, Hidden SL, TP Check)
//═══════════════════════════════════════════════════════════════

void ManageOpenPositions() {
   // Iterate through open positions
   for (int i = OrdersTotal() - 1; i >= 0; i--) {
      if (OrderSelect(i, SELECT_BY_POS)) {
         // 1. Check hidden SL
         if (Use_Hidden_SL) {
            if (orderManager.CheckHiddenSL(OrderTicket())) {
               executionLogger.LogTradeClose(OrderTicket(), "Hidden SL Hit");
               OrderClose(OrderTicket(), OrderOpenPrice(), OrderOpenPrice(), 0);
            }
         }

         // 2. Update trailing stop
         orderManager.UpdateTrailingStop(OrderTicket());
      }
   }
}
```

---

## 🔧 Module Breakdown

### Analysis Module (TrendAnalyzer.mqh)

```
PURPOSE: Determine market trend direction on H1 timeframe

KEY FUNCTIONS:

class TrendAnalyzer {
   // Calculate SMA positions
   double GetSMA(int period, int shift);

   // Determine trend direction (1 = UP, -1 = DOWN, 0 = SIDEWAYS)
   int GetTrendDirection();

   // Get trend strength (0.5 to 1.5)
   double GetTrendStrength();

   // Get support/resistance levels
   struct SupportResistance {
      double support;
      double resistance;
   };
   SupportResistance GetLevels();

   // Check if trend still valid
   bool IsTrendValid();

   // Recalculate (called once per H1 candle)
   void Update();
};

DATA STORED:
   - Current trend direction (-1, 0, +1)
   - Trend strength factor (0.5-1.5)
   - Support level
   - Resistance level
   - Trend start time
   - Confidence level (0-100%)
```

### Momentum Analyzer (MomentumAnalyzer.mqh)

```
PURPOSE: Detect M1 momentum signals (entry points)

KEY FUNCTIONS:

class MomentumAnalyzer {
   // RSI calculation & crossover detection
   double GetRSI(int period);
   bool IsRSICrossover();

   // Stochastic calculation & alignment check
   bool IsStochasticAligned();

   // MACD histogram direction
   bool IsMACDPositive();

   // Volume confirmation
   bool IsVolumeConfirmed();

   // Combined momentum score (0-100%)
   int GetMomentumScore();

   // Real-time update (every tick)
   void Update();
};

OUTPUT:
   - Momentum score (0-100%)
   - Individual indicator scores (RSI, Stochastic, MACD, Volume)
   - Recommended action (BUY, SELL, WAIT)
```

### Signal Generator (SignalGenerator.mqh)

```
PURPOSE: Combine trend + momentum to generate entry signals

ENTRY SIGNAL STRUCTURE:

struct EntrySignal {
   int type;           // SIGNAL_BUY, SIGNAL_SELL, SIGNAL_NONE
   double price;       // Signal price
   int confidence;     // 0-100% (quality score)
   double slDistance;  // ATR multiplier for SL
   double tpDistance;  // ATR multiplier for TP
   string reason;      // Why signal generated
   datetime time;      // Signal generation time
};

SIGNAL GENERATION LOGIC:

EntrySignal GenerateSignal() {
   EntrySignal signal;

   // Must have valid H1 trend
   if (!trendAnalyzer.IsTrendValid()) {
      signal.type = SIGNAL_NONE;
      return signal;
   }

   // Get momentum score
   int momentumScore = momentumAnalyzer.GetMomentumScore();

   // Calculate confidence
   signal.confidence = trendAnalyzer.GetTrendStrength() * 50 +
                       (momentumScore / 2);

   // Generate signal based on confluence
   if (trendAnalyzer.GetTrendDirection() == 1 &&
       momentumAnalyzer.GetMomentumScore() > 60) {
      signal.type = SIGNAL_BUY;
      signal.price = Ask;
   } else if (trendAnalyzer.GetTrendDirection() == -1 &&
              momentumAnalyzer.GetMomentumScore() < 40) {
      signal.type = SIGNAL_SELL;
      signal.price = Bid;
   } else {
      signal.type = SIGNAL_NONE;
   }

   return signal;
}
```

### Order Manager (OrderManager.mqh)

```
PURPOSE: Handle all order placement, modification, and closing

KEY FUNCTIONS:

class OrderManager {
   // Place new order with SL/TP
   int ExecuteOrder(EntrySignal signal, double lotSize);

   // Update trailing stop (called on every tick)
   void UpdateTrailingStop(int ticket);

   // Monitor & close on hidden SL
   bool CheckHiddenSL(int ticket);

   // Close position manually
   bool ClosePosition(int ticket, string reason);

   // Modify order (SL/TP adjustment)
   bool ModifyOrder(int ticket, double newSL, double newTP);
};

ORDER EXECUTION TEMPLATE:

int ExecuteOrder(EntrySignal signal, double lotSize) {
   // 1. Calculate SL level
   double slLevel = signal.type == SIGNAL_BUY ?
                    Ask - (ATR * signal.slDistance * Point) :
                    Bid + (ATR * signal.slDistance * Point);

   // 2. Calculate TP level
   double tpLevel = signal.type == SIGNAL_BUY ?
                    Ask + (ATR * signal.tpDistance * Point) :
                    Bid - (ATR * signal.tpDistance * Point);

   // 3. Apply slippage buffer if needed
   // (handled in broker connection)

   // 4. Send order to broker
   int ticket = OrderSend(
      Symbol(),                    // Currency pair
      signal.type == SIGNAL_BUY ? OP_BUY : OP_SELL,
      lotSize,                     // Lot size
      signal.type == SIGNAL_BUY ? Ask : Bid,
      10,                          // Slippage in points
      slLevel,                     // Stop loss
      tpLevel,                     // Take profit
      "HFMS Scalper",              // Comment
      0,                           // Magic number
      0,                           // Expiration
      clrGreen                     // Color
   );

   return ticket;
}
```

---

## 🔄 Data Flow Diagram

### Trade Lifecycle

```
┌─────────────────────────────────────────────────────────────┐
│                  NEW TICK ARRIVES                           │
└────────────────────┬────────────────────────────────────────┘
                     ▼
            ┌─────────────────┐
            │ Check Preconditions│
            │ • Trading enabled? │
            │ • Margin OK?      │
            │ • News lockdown?  │
            └────────┬──────────┘
                     │
        ┌────────────┴────────────┐
        │                         │
        ▼ NO                      ▼ YES
    SKIP THIS TICK           ┌─────────────────┐
                              │ Analyze Trend   │
                              │ (H1 Timeframe)  │
                              └────────┬────────┘
                                       ▼
                              ┌─────────────────┐
                              │ Generate Signal │
                              │ (M1 Timeframe)  │
                              └────────┬────────┘
                                       │
                        ┌──────────────┴──────────────┐
                        │                             │
                        ▼ Signal Generated           ▼ No Signal
                   ┌─────────────┐             CONTINUE MONITORING
                   │ Validate    │
                   │ • Confidence│
                   │ • Risk      │
                   │ • Limits    │
                   └────────┬────────┘
                            │
                   ┌────────┴──────────┐
                   │                  │
                   ▼ PASS            ▼ FAIL
              ┌──────────┐    LOG SKIP REASON
              │ Calculate│
              │ Lot Size │
              └────────┬─┘
                       ▼
              ┌──────────────┐
              │ Place Order  │
              │ + SL + TP    │
              └────────┬─────┘
                       ▼
              ┌──────────────┐
              │ Log Trade    │
              │ to CSV       │
              └────────┬─────┘
                       ▼
        ┌─────────────────────────────┐
        │ TRADE OPEN - MONITOR        │
        │ • Trailing SL (every tick)  │
        │ • Hidden SL (every tick)    │
        │ • TP level (every tick)     │
        └─────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
        ▼              ▼              ▼
    SL HIT         TP HIT         MANUAL CLOSE
        │              │              │
        └──────────────┴──────────────┘
                       ▼
              ┌──────────────┐
              │ Close Trade  │
              │ Calculate P&L│
              └────────┬─────┘
                       ▼
              ┌──────────────┐
              │ Log Close    │
              │ to CSV       │
              └──────────────┘
```

---

## 💾 Data Management

### State Variables to Maintain

```
DURING EA RUNNING SESSION:

Trend State:
   struct TrendState {
      int direction;           // 1, -1, or 0
      double strength;         // 0.5 - 1.5
      double support;          // Last swing low
      double resistance;       // Last swing high
      datetime lastUpdate;     // H1 candle close time
   };

Signal State:
   struct SignalState {
      int lastSignalType;      // Last generated signal
      datetime lastSignalTime; // When generated
      int consecutiveLosses;   // Streak counter
      int consecutiveWins;     // Win streak counter
   };

Position State:
   struct PositionState {
      int totalOpenPositions;  // Count of open trades
      double totalExposure;    // Sum of all SL distances
      double dailyPnL;         // Today's profit/loss
      double dailyLoss;        // Cumulative daily loss only
   };

All persist throughout EA runtime and reset daily (OnTick check).
```

---

**Dokumentasi ini panduan lengkap struktur code yang akan diimplementasikan.**
