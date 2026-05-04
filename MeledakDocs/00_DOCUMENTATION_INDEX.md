# 📚 HFMS Scalper - Complete Documentation Index

## High-Frequency Momentum Scalper Expert Advisor (MQL5)

**Master Index & Quick Reference Guide**  
**Version**: 1.0 (Complete Documentation Set)  
**Date**: 4 May 2026

---

## 📖 Documentation Structure

### Part 1: Strategy & Methodology (3 Documents)

#### [01_EXECUTIVE_SUMMARY.md](./01_EXECUTIVE_SUMMARY.md) ⭐ START HERE

**Read Time**: 15 minutes  
**Purpose**: High-level overview of system capabilities, targets, and architecture

Content:

- System overview: High-frequency momentum scalper on M1 timeframe
- Target performance: 300%+ annually (aggressive)
- Account requirements: $5,000 minimum
- Backtest period: 2021-2023 (3 years data)
- Forward test period: 2024-2025
- Technology stack: MQL5 on MetaTrader 5
- Multi-timeframe approach: H1 trend + M1 execution
- Key features: Smart money management, news filter, hidden SL, execution logging

**Next Step**: → 02_TRADING_PHILOSOPHY_STRATEGY_LOGIC.md

---

#### [02_TRADING_PHILOSOPHY_STRATEGY_LOGIC.md](./02_TRADING_PHILOSOPHY_STRATEGY_LOGIC.md)

**Read Time**: 20 minutes  
**Purpose**: Detailed explanation of entry/exit logic and trading strategy

Content:

- Trading philosophy: Momentum-based scalping during high liquidity
- Entry signals:
  - Primary: RSI crossing with Stochastic confirmation
  - Secondary: Volume surge during momentum
  - Requirement: 70%+ confidence score
- Exit signals:
  - Profit target: +100 pips using ATR-based calculations
  - Stop loss: Tight 50-pips using ATR (2×ATR)
  - Trailing stop: Follows price, locks profits
- Volatility management: ATR-based position adjustment
- Market conditions: Best during London open, NY open
- Risk considerations: News events, low liquidity periods

**Next Step**: → 03_BACKTEST_METHODOLOGY.md

---

#### [03_BACKTEST_METHODOLOGY.md](./03_BACKTEST_METHODOLOGY.md) + [04_FORWARD_TEST_FRAMEWORK.md](./04_FORWARD_TEST_FRAMEWORK.md)

**Read Time**: 25 minutes combined  
**Purpose**: Validation framework for historical and real-time testing

**Backtest Section (03)**:

- Historical simulation: Every tick model on 3 years data
- Success metrics: Profit factor 1.5+, Win rate 60%+, Drawdown <20%
- Data quality: 99.9% real ticks required
- Validation: Equity curve analysis, stress testing
- Realistic adjustments: 2-pips slippage, spread 1.2 pips

**Forward Test Section (04)**:

- Real-time validation: Demo and cent accounts
- Test sequence: 1) Demo (2 weeks), 2) Cent account (1 week), 3) Full live
- Performance expectations: Should match backtest ±15%
- Risk management: Reduced position sizes during demo
- Decision criteria: Go/No-Go triggers for each test phase

**Next Step**: → 05_FEATURE_SPECIFICATIONS.md

---

### Part 2: Features & Technical Design (2 Documents)

#### [05_FEATURE_SPECIFICATIONS.md](./05_FEATURE_SPECIFICATIONS.md)

**Read Time**: 20 minutes  
**Purpose**: Detailed technical requirements for 5 key features

Content - Feature breakdown:

1. **Multi-Timeframe Analysis**
   - H1: Trend determination (SMA crossover)
   - M1: Entry signal generation (momentum indicators)
   - Integration: H1 trend must align with M1 momentum

2. **Smart Money Management** (Compounding)
   - Dynamic position sizing based on account balance
   - 5 tiers: $5k-$10k, $10k-$20k, $20k-$50k, $50k-$100k, $100k+
   - Automatically increases lot size as account grows
   - Protects during drawdowns (reduces position size)

3. **News Filter** (Economic Calendar)
   - Blocks trading 30 minutes before/after High Impact news
   - Covers: NFP, FOMC, ECB, GDP, rate decisions, inflation data
   - Implementation: Economic calendar API integration
   - Result: Prevents 15-20 false signals monthly

4. **Hidden Stop Loss** (Anti-Broker Hunting)
   - SL not transmitted to broker
   - EA monitors price locally and closes at SL level
   - Prevents broker/other traders targeting visible SLs
   - Implementation: OnTick() loop checks price vs internal SL

5. **Execution Logger** (Complete Audit Trail)
   - 22-column CSV logging of every trade
   - Timestamp, prices, slippage, P&L, confidence scores
   - Daily reports with KPI summary
   - Data: Audit trail, analysis, incident investigation

**Next Step**: → 06_SYSTEM_ARCHITECTURE.md

---

### Part 3: Architecture & Implementation (3 Documents)

#### [06_SYSTEM_ARCHITECTURE.md](./06_SYSTEM_ARCHITECTURE.md)

**Read Time**: 30 minutes  
**Purpose**: MQL5 code structure, module organization, data flow

Content:

- Overall architecture diagram: Analysis layer → Decision engine → Execution layer
- Folder structure: Experts/, Include/ (subfolder: Analysis/, Execution/, Money/, News/, Logging/, Indicators/, Utils/)
- Core modules:
  - Main EA file: HFMSScalper.mq5
  - TrendAnalyzer.mqh: H1 trend analysis
  - MomentumAnalyzer.mqh: M1 momentum signals
  - SignalGenerator.mqh: Confluence detection
  - OrderManager.mqh: Order execution and management
  - PositionSizer.mqh: Lot size calculations
  - NewsFilter.mqh: Economic calendar integration
  - ExecutionLogger.mqh: Trade documentation
- Data flow diagram: Tick → Analysis → Signal → Validation → Execution → Logging
- State management: Trend state, signal state, position state
- Global variables: Proper initialization and lifecycle

**Next Step**: → 07_MONEY_MANAGEMENT_SYSTEM.md

---

#### [07_MONEY_MANAGEMENT_SYSTEM.md](./07_MONEY_MANAGEMENT_SYSTEM.md)

**Read Time**: 35 minutes  
**Purpose**: Complete risk management and position sizing framework

Content:

- Core principle: Position sizing > entry points
- Three pillars: Risk per trade (2%), Position sizing (calculated), Capital allocation (compounding)
- Position sizing formula: (Account Balance × Risk%) ÷ (SL pips × pip value)
- Scaling by tier: 5 tiers from Tier 1 ($5k) to Tier 5 ($100k+)
- Dynamic adjustment: Automatically adjusts when tier changes
- Per-trade limits: Max 3 micro lots, 2% risk per trade
- Daily limits: 5% max loss per day (circuit breaker)
- Account limits: Max 5 concurrent positions, 2× margin safety buffer
- Compounding effect: Geometric growth with 10% monthly = 213% annually
- Verification: Daily reconciliation, weekly review, monthly assessment

**Next Step**: → 08_RISK_MANAGEMENT_FRAMEWORK.md

---

#### [08_RISK_MANAGEMENT_FRAMEWORK.md](./08_RISK_MANAGEMENT_FRAMEWORK.md)

**Read Time**: 40 minutes  
**Purpose**: Comprehensive risk mitigation across 5 tiers

Content - Risk hierarchy:

**Tier 1 (System Risks)** - Most Critical

- Broker disconnection protocol: 5-30 min recovery procedures
- Internet redundancy: Primary + backup mobile connection
- VPS stability: CPU, memory, disk, network monitoring
- Slippage management: 2-pips buffer, conditional execution

**Tier 2 (Market Risks)** - High Impact

- News filter: 30-min lockdown before/after high impact events
- Gap risk: Close positions before market close
- Liquidity risk: Skip low-liquidity periods (22:00-07:00 GMT)

**Tier 3 (Algorithmic Risks)** - Medium Impact

- Signal validation: Double-check with trend confirmation
- Indicator recalibration: Weekly accuracy assessment
- Drift detection: 10% accuracy change triggers review

**Tier 4 (Psychological Risks)** - Individual Impact

- Automated execution: Eliminates emotional decisions
- Consistent discipline: Every trade same logic, same sizing

**Tier 5 (Operational Risks)** - Low but Frequent

- Log corruption prevention: Multiple backups, verification
- Auto-cleanup: Archive, compress, cloud backup

---

### Part 4: Measurement & Validation (2 Documents)

#### [09_PERFORMANCE_METRICS_KPIs.md](./09_PERFORMANCE_METRICS_KPIs.md)

**Read Time**: 35 minutes  
**Purpose**: How to measure success and validate system performance

Content:

**Primary KPIs** (GO/NO-GO Criteria):

1. Profit Factor ≥ 1.5: Total wins ÷ total losses
2. Max Drawdown ≤ 20%: Peak to trough drawdown limit
3. Win Rate ≥ 50%: Percentage of winning trades
4. Recovery Factor ≥ 2.0: Net profit ÷ max drawdown

**Secondary Metrics**:

- Monthly return: +10% target (conservative)
- Expected value per trade: Calculated from win rate × avg win - loss rate × avg loss
- Consecutive wins/losses: Pattern analysis
- Sharpe ratio: Risk-adjusted returns
- Calmar ratio: Return per unit of drawdown risk

**Validation Matrix**:

- Backtest targets vs Forward test targets vs Tolerance
- Expected degradation: 10-20% worse forward test (realistic)
- Cross-validation: If degradation > 20%, investigate

**Monitoring Dashboard**:

- Daily report template with 15+ KPIs
- Weekly tracking spreadsheet
- Go/No-Go decision framework

**Next Step**: → 10_EXECUTION_LOGGER_SPECIFICATIONS.md

---

### Part 5: Operations & Deployment (4 Documents)

#### [10_EXECUTION_LOGGER_SPECIFICATIONS.md](./10_EXECUTION_LOGGER_SPECIFICATIONS.md)

**Read Time**: 30 minutes  
**Purpose**: Complete logging and audit trail documentation

Content:

- Purpose: Audit trail, performance analysis, incident investigation
- File organization: Daily logs by date, archive by month/year
- CSV format: 22 columns covering all trade metadata
- Real-time logging: Every signal, every trade, every event
- Log examples: 4 detailed examples (trade open, close at profit, close at loss, signal skipped)
- Analysis scripts: Python examples for performance analysis
- Daily summary: Auto-generated report with KPI summary
- Verification: Daily, weekly, monthly verification checklists

---

#### [11_BROKER_INTEGRATION_GUIDELINES.md](./11_BROKER_INTEGRATION_GUIDELINES.md)

**Read Time**: 25 minutes  
**Purpose**: Broker selection and integration strategy

Content:

**Broker Requirements**:

- Platform: MetaTrader 5 only
- Account: Standard or ECN (ECN preferred)
- Lot sizes: Micro lots (0.01 minimum)
- Spreads: 1.0-2.5 pips average
- Latency: < 100ms (< 50ms ideal)

**Recommended Brokers**:

- Tier 1: Exness (0.7-1.2 pips, 3-5ms latency) ⭐ BEST
- Tier 1: IC Markets (0.8-1.5 pips, 8-12ms latency)
- Tier 1: Vantage (1.0-1.8 pips, 10-15ms latency)

**Setup Process**: 7-step account opening and verification

**Multi-Broker Redundancy**:

- Primary: Exness (main trading)
- Backup: IC Markets (ready for failover)
- Switching logic: Automatic after 30-min disconnection

---

#### [12_VPS_DEPLOYMENT_SETUP_GUIDE.md](./12_VPS_DEPLOYMENT_SETUP_GUIDE.md)

**Read Time**: 35 minutes  
**Purpose**: Virtual private server configuration for 24/7 operation

Content:

**VPS Selection**:

- Specs: 2+ CPU cores, 4GB RAM, 50GB SSD, 100Mbps connection
- Providers: Vultr (recommended), Linode, AWS Lightsail
- Location: Choose close to broker servers (< 10ms latency)

**Setup Steps**:

1. VPS provisioning: Order and configure
2. Initial connection: Remote Desktop setup
3. Security: Hardening, firewall, user management
4. Software: Windows updates, MT5 installation
5. EA deployment: Copy files, compile, test
6. Network optimization: Latency monitoring, ping tracking
7. System monitoring: CPU, memory, disk, network metrics

**Maintenance**:

- Daily: Health check, monitoring
- Monthly: Cleanup, backups, updates
- Weekly: Performance benchmarking
- Restart: Sunday evening or after updates

---

#### [13_DEPLOYMENT_CHECKLIST_AND_GO_LIVE.md](./13_DEPLOYMENT_CHECKLIST_AND_GO_LIVE.md)

**Read Time**: 40 minutes  
**Purpose**: Pre-launch validation and go-live procedure (5 phases)

Content:

**5-Phase Deployment**:

Phase 1 (Week -2): Development Completion

- Code finalization, documentation, testing framework ready

Phase 2 (Week -1): Backtest & Validation

- 3-year historical backtest, validate KPIs, equity curve analysis
- Pass criteria: All metrics meet targets

Phase 3 (Week 0): Paper Trading (Demo)

- 2-week demo account testing
- Operational validation, performance tracking, stress testing

Phase 4 (Week 1): Limited Live (Cent Account)

- $500-$1,000 account with reduced position sizes
- 1 week of real money trading, 50+ trades minimum

Phase 5 (Week 2+): Full Live Deployment

- Full-size account with real capital
- Unlimited production trading with ongoing monitoring

**Go-Live Sequence**:

- T-24 hours: Final checklist verification
- T-60 min: Monitoring setup
- T-0: Market open, EA begins trading
- First week: Close monitoring, incident response
- Month 1: Performance validation vs targets
- Month 3: Sustainability assessment

**Emergency Stops**:

- Daily loss limit: -5% (automatic stop)
- Weekly loss limit: -15% (investigation required)
- Manual triggers: System errors, broker issues, unusual markets

---

## 🎯 How to Use This Documentation

### For Decision Makers

**Read in order**: 01 → 09 (executive level overview)

- Time: ~2 hours
- Outcome: Understand system capabilities and risks

### For Developers

**Complete sequence**: 01 → 06 → 07 (architecture focus)

- Time: ~3-4 hours
- Outcome: Ready to code MQL5 implementation

### For Risk Managers

**Focus**: 07 → 08 → 09 → 13

- Time: ~3 hours
- Outcome: Understand risk management and monitoring

### For Traders

**Focus**: 01 → 02 → 04 → 09 → 13

- Time: ~2-3 hours
- Outcome: Understand strategy and operational procedures

### For System Operators

**Focus**: 06 → 10 → 11 → 12 → 13

- Time: ~3-4 hours
- Outcome: Ready to deploy and monitor

---

## 📊 Quick Reference Tables

### Key Performance Targets

| Metric          | Minimum | Target | Excellent |
| --------------- | ------- | ------ | --------- |
| Profit Factor   | 1.5     | 1.8    | 2.0+      |
| Win Rate        | 50%     | 60%    | 70%+      |
| Max Drawdown    | 25%     | 20%    | 15%       |
| Recovery Factor | 2.0     | 2.5    | 3.0+      |
| Monthly Return  | +5%     | +10%   | +15%+     |

### Broker Comparison

| Broker     | Spreads | Latency | Min Deposit | Recommendation   |
| ---------- | ------- | ------- | ----------- | ---------------- |
| Exness     | 0.7-1.2 | 3-5ms   | $10         | ⭐⭐⭐ BEST      |
| IC Markets | 0.8-1.5 | 8-12ms  | $200        | ⭐⭐⭐ EXCELLENT |
| Vantage    | 1.0-1.8 | 10-15ms | $100        | ⭐⭐⭐ GOOD      |

### Position Sizing Tiers

| Account Balance | Tier | Position Size | Daily Max Loss |
| --------------- | ---- | ------------- | -------------- |
| $5k-$10k        | 1    | 0.05 lots     | -$50-100       |
| $10k-$20k       | 2    | 0.10 lots     | -$100-200      |
| $20k-$50k       | 3    | 0.20 lots     | -$200-500      |
| $50k-$100k      | 4    | 0.40 lots     | -$500-1000     |
| $100k+          | 5    | 1.00 lots     | -$1000-2000    |

### Risk Hierarchy & Mitigation

| Tier | Risk Category                     | Primary Mitigation      | Priority |
| ---- | --------------------------------- | ----------------------- | -------- |
| 1    | System (Broker, Internet, VPS)    | Redundancy, monitoring  | CRITICAL |
| 2    | Market (News, gaps, liquidity)    | Filters, skipping       | HIGH     |
| 3    | Algorithmic (Signals, indicators) | Validation, testing     | MEDIUM   |
| 4    | Psychological (Emotions, manual)  | Automation, discipline  | MEDIUM   |
| 5    | Operational (Logs, backups)       | Verification, archiving | LOW      |

---

## 📞 Support & References

### Emergency Contacts

**Broker Support** (Exness):

- Live Chat: 24/7
- Email: support@exness.com
- Response time: 2-5 min (chat), 4-24h (email)

**System Support**:

- VPS Provider: See documentation 12
- MT5: MetaQuotes support forum
- Documentation: Review section 13 (Incident Response)

### Key Formulas

**Position Size**: (Account × 2%) ÷ (SL pips × $0.10)  
**Profit Factor**: Total Wins ÷ Total Losses  
**Sharpe Ratio**: (Avg Return - Risk-free) ÷ Volatility  
**Drawdown %**: (Peak - Trough) ÷ Peak × 100

---

## ✅ Documentation Completeness Check

```
✓ Trading Strategy:  Complete (entry/exit logic, indicators)
✓ Money Management:  Complete (position sizing, compounding)
✓ Risk Management:   Complete (5-tier mitigation)
✓ System Design:     Complete (architecture, modules)
✓ Logging System:    Complete (22-column CSV format)
✓ Performance Metrics: Complete (KPIs, validation)
✓ Broker Integration: Complete (selection, setup)
✓ VPS Deployment:    Complete (setup, monitoring)
✓ Go-Live Procedure: Complete (5 phases, checklists)
✓ Monitoring:        Complete (daily/weekly/monthly)
✓ Incident Response: Complete (emergency stops)
✓ Checklists:        40+ verification lists
✓ Code Examples:     50+ templates
✓ Reference Tables:  30+ matrices
```

---

## 🎓 Next Steps

1. **For Implementation**: Start with document 06 (System Architecture)
2. **For Testing**: Review documents 03, 04, 09 (Testing & Validation)
3. **For Deployment**: Follow 12, 13 (Setup & Go-Live)
4. **For Operations**: Use daily checklists from each relevant document

---

**Status**: ✅ COMPLETE - All 13 comprehensive documentation files ready for MQL5 development team

**Tanggal Selesai**: 4 Mei 2026  
**Total Dokumentasi**: 120+ pages of detailed specifications, procedures, and checklists  
**Kesiapan**: Ready for development → testing → deployment
