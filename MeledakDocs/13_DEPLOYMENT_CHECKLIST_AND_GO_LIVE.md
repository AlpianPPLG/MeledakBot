# ✅ Deployment Checklist & Go-Live Procedure

## Complete Pre-Launch Validation & Production Readiness Framework

**Dokumen**: Deployment Checklist & Go-Live Procedure  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 🎯 Pre-Launch Phases

### Phase 1: Development Completion (Week -2)

```
MILESTONE: Code complete, ready for testing

DELIVERABLES TO VERIFY:

✓ EA Code:
   □ All MQL5 files compiled without errors
   □ All #include statements resolve correctly
   □ No debug/test code remaining
   □ Comments documenting all complex logic
   □ Version number updated (1.0)
   □ Magic number assigned (for multi-EA protection)
   □ Backup copy stored securely

✓ Documentation:
   □ All 13 documentation files complete
   □ System Architecture document finished
   □ Risk Management framework documented
   □ Deployment procedure finalized
   □ Incident response plan created
   □ Monitoring checklists prepared
   □ Backup and recovery procedures documented

✓ Configuration Files:
   □ Input parameters set for backtest
   □ Default parameters documented
   □ Parameter ranges defined
   □ Configuration template created

✓ Testing Framework:
   □ Backtest data selected (3 years historical)
   □ Backtest period defined (2021-2023)
   □ Forward test period ready (2024-2025)
   □ Live demo account ready
   □ Test broker account funded
   □ Logging format verified

SIGN-OFF: Development team confirms readiness
```

### Phase 2: Backtest & Validation (Week -1)

```
MILESTONE: Backtest complete, results acceptable

BACKTEST EXECUTION:

1. Initial Backtest Run:
   □ Date range: 2021-01-01 to 2023-12-31 (3 years)
   □ Timeframe: M1 (1-minute candles)
   □ Symbol: EURUSD
   □ Spread: 1.2 pips average (realistic)
   □ Slippage: 2 pips added (conservative)
   □ Commissions: Included if applicable
   □ Optimize: NO (use fixed parameters)
   □ Model: Every tick (most accurate)

2. Results Validation:
   □ Total trades: > 100 (statistically significant)
   □ Win rate: 55-70% ✓
   □ Profit factor: > 1.5 ✓
   □ Max drawdown: < 20% ✓
   □ Recovery factor: > 2.0 ✓
   □ Monthly average: +8% to +12% ✓
   □ Consecutive losses: < 10 ✓
   □ Sharpe ratio: > 1.5 ✓

3. Equity Curve Analysis:
   □ Upward trend overall (not random)
   □ Drawdowns recovered (not permanent)
   □ Consistency visible (not luck-based)
   □ No suspicious spikes (curve-fitting check)
   □ Comparable across different symbols (GBPUSD, AUDUSD)

4. Report Generation:
   □ Export backtest report
   □ Save as HTML report
   □ Generate summary statistics
   □ Create equity curve graph
   □ Document all settings used
   □ Store in Version Control

DECISION GATE:
   All parameters met? → Proceed to Phase 3
   Any parameter failed? → Back to Phase 1 (optimization)
```

### Phase 3: Paper Trading (Week 0 - Live Account Demo)

```
MILESTONE: Forward test on demo/cent account

DEMO ACCOUNT SETUP:

□ Broker: Exness or IC Markets
□ Account type: Demo or Cent account
□ Starting balance: $5,000-$10,000
□ Trading period: 2 weeks full market cycle
□ Leverage: Same as live (1:200)

MONITORING DURING DEMO:

Days 1-3: Operational Validation
   □ EA loads and runs without crashes
   □ Signals generate and execute
   □ Logging working correctly
   □ Slippage reasonable (< 5 pips average)
   □ No connection issues
   □ Margin not dropping unexpectedly

Days 4-7: Performance Tracking
   □ Accumulate 20-30 trades minimum
   □ Win rate in expected range (50-70%)
   □ Profit factor acceptable
   □ P&L approximately +2% per week
   □ Daily reports match backtest expectations
   □ Any deviations explained

Days 8-14: Stress Testing
   □ Trading through news events (if not filtered)
   □ Trading through volatile sessions
   □ Handle overnight gaps (if any)
   □ System recovery after losses
   □ Maximum drawdown measured
   □ Compare to backtest metrics

VALIDATION CHECKLIST:

□ Demo account P&L positive (ideally +5-10%)
□ Win rate within ±5% of backtest
□ Profit factor within ±10% of backtest
□ Max drawdown within 5% more than backtest
□ No system crashes or errors
□ Execution quality good (low slippage)
□ Risk management working (stops hit, limits honored)
□ Logging complete and accurate
□ Incident response tested (at least once)

PASS CRITERIA:
   All items checked → Proceed to Phase 4
   Any item failed → Investigate and fix before proceeding
   Performance degraded > 20% → Back to optimization

SIGN-OFF: Trading team confirms demo performance acceptable
```

### Phase 4: Limited Live Trading (Week 1 - Cent Account)

```
MILESTONE: Initial live capital deployment

CENT ACCOUNT STRATEGY:

Purpose: Real money with minimal risk
Account size: $500-$1,000
Position size: Reduced by 5x (0.01 lots = 1 micro lot instead of 0.10)
Duration: 1 week minimum
Risk exposure: 0.2% max per trade instead of 2%

OBJECTIVES:

1. Verify execution with real money
2. Test all risk management protocols
3. Confirm logging accuracy with real broker
4. Validate slippage calculations
5. Build confidence before full deployment
6. Document any broker-specific issues

DAILY MONITORING:

□ Account balance updates correctly
□ Orders execute with expected slippage
□ Logs show accurate P&L
□ Position sizing correct
□ SL/TP levels accurate
□ No technical issues
□ Margin management working

WEEKLY REVIEW:

□ 50+ trades completed
□ Win rate: 55-65% (in spec)
□ Profit factor: > 1.4 (slightly reduced due to small position)
□ Max drawdown: < 5% account (acceptable for small account)
□ Total P&L: Positive (ideally +1-2%)
□ No concerns or issues

If successful: Proceed to Phase 5
If problems found: Fix issues on demo first, then retry Phase 4

SIGN-OFF: Risk manager approves cent account performance
```

### Phase 5: Full Live Deployment (Week 2+)

```
MILESTONE: Production deployment with full capital

FULL ACCOUNT SETUP:

Broker: Primary broker (Exness recommended)
Account type: Real/Live account
Starting capital: $10,000-$50,000 (depends on risk tolerance)
Position sizing: Full tier-based sizing (0.10 lots base)
Duration: Unlimited (production system)
Goal: Profitable operation with <20% max drawdown

INITIAL DEPLOYMENT (First Week):

Days 1-2: System Verification
   □ Account fully funded
   □ EA connects and loads
   □ Logging to correct path
   □ System status shows ready
   □ All monitoring active

Days 3-7: Live Trading Initiation
   □ Accept first trades (smaller positions)
   □ Monitor execution quality closely
   □ Track each trade individually
   □ Verify daily reports
   □ Check risk metrics
   □ Confirm balance updates

Target for first week:
   □ 10-20 trades executed
   □ Win rate: 50-65%
   □ No system issues or crashes
   □ P&L: Positive or neutral (at minimum, no major losses)
   □ Total equity change: Within expected range

ONGOING MONITORING (Week 2+):

Immediate (Daily):
   □ System running and connected
   □ Account balance correct
   □ EA status: Active
   □ No errors in logs
   □ Margin within safe range

Short-term (Weekly):
   □ Win rate tracking
   □ Profit factor monitoring
   □ Maximum drawdown check
   □ Performance vs backtest
   □ Incident documentation
   □ Risk metrics review

Medium-term (Monthly):
   □ Comprehensive performance review
   □ P&L analysis vs target
   □ System optimization needs
   □ Broker performance evaluation
   □ Risk management validation
   □ Incident response review

DECISION CHECKPOINTS:

After 1 month:
   □ Monthly P&L positive?
      YES → Continue → GOOD
      NO → Investigate issues
   □ Win rate within expectations?
      YES → Continue → GOOD
      NO → Review signal filter
   □ Max drawdown acceptable?
      YES → Continue → GOOD
      NO → Reduce position size

After 3 months:
   □ Annualized return sustainable?
      YES → Consider scaling → EXCELLENT
      NO → Keep monitoring
   □ Any patterns in losses?
      YES → Optimize rules
      NO → System working → GOOD
   □ Overall performance meeting targets?
      YES → Proceed to scale-up
      NO → Back to optimization phase
```

---

## 🚀 Go-Live Procedure

### Final Pre-Launch Checklist (24 Hours Before Go-Live)

```
SYSTEM VERIFICATION:

VPS & Infrastructure:
□ VPS server status: Running and healthy
□ Network latency to broker: < 50 ms
□ Internet connection: Stable
□ Backup connectivity: Ready (if configured)
□ System resource usage: Normal (< 30% CPU, < 800 MB RAM)
□ Disk space: 20%+ free
□ Automatic backups: Enabled and tested
□ System time: Synchronized to NTP

Broker Connection:
□ Primary broker account: Fully funded and active
□ Backup broker account: Ready (if configured)
□ Account verification: Complete
□ Trading hours verified: Market hours known
□ Account restrictions: None (EA trading enabled)
□ Previous test trade: Closed successfully

MT5 Platform:
□ MT5 version: Latest (build 4890+)
□ Connection status: GREEN (Connected)
□ Quote update: Active and current
□ Data synchronized: All symbols updated
□ Terminal ready: No warnings or errors

EA System:
□ EA file: Copied to Experts folder
□ EA compiled: Successfully, no errors
□ EA version: Correct (v1.0)
□ Configuration: Loaded correctly
□ Logging: Output path verified
□ Input parameters: Set for live trading
□ Test positions: All closed

Documentation & Procedures:
□ Emergency contact list: Finalized
□ Incident response procedure: Reviewed
□ Risk management rules: Understood
□ Monitoring checklist: Prepared
□ Trading hours: Confirmed
□ Holiday calendar: Checked

SIGN-OFF REQUIRED:
- Trading Manager
- Risk Manager
- Technical Lead
- (All must approve before proceeding)
```

### Launch Sequence (First Trading Day)

```
TIMELINE:

T - 60 minutes (Before market open):
   ✓ Arrive at monitoring station (or setup remote monitoring)
   ✓ Verify all systems operational
   ✓ Coffee/preparation ☕
   ✓ Open monitoring dashboard
   ✓ Check market calendar for news
   ✓ Verify broker connection one last time

T - 30 minutes:
   ✓ Enable EA on chart (set Enabled = Yes in settings)
   ✓ Verify EA status icon appears on chart
   ✓ Monitor first log entries
   ✓ Watch for any errors or warnings

T - 0 (Market Open):
   ✓ EA begins processing ticks
   ✓ Monitor first signals generated
   ✓ Monitor first trade execution (if signal comes)
   ✓ Verify position sizes correct
   ✓ Verify SL/TP levels correct
   ✓ Watch execution price vs bid/ask

T + 30 minutes (First Hour):
   ✓ If trades executed: Verify all fields logged correctly
   ✓ Monitor P&L (should fluctuate, but positive on wins)
   ✓ Check margin still safe (> 50% available)
   ✓ Verify no connection issues
   ✓ Review first log entries

T + 4 hours (Mid-Session):
   ✓ Review all trades so far
   ✓ Verify win rate in reasonable range
   ✓ Check profit factor
   ✓ Monitor for any unusual patterns
   ✓ Verify system health (CPU, memory, disk)

T + 8 hours (Session End):
   ✓ Generate daily summary report
   ✓ Archive logs
   ✓ Review daily statistics
   ✓ Document any observations
   ✓ Note any issues for next day
   ✓ Backup all files

CRITICAL MONITORING:
   ⚠️  If drawdown > 5%: Reduce position size by half
   ⚠️  If 5 consecutive losses: Review signal filter
   ⚠️  If system crash: Restart EA, investigate cause
   ⚠️  If connection issue: Use backup broker
   ⚠️  If profit factor < 1.0 after 30 trades: PAUSE
```

---

## 🔴 Emergency Stop Procedures

### When to Stop Trading

```
AUTOMATIC STOP TRIGGERS:

Daily Loss Limit Hit:
   • -5% of account in single day
   • Action: EA automatically stops
   • Duration: Until next day market open
   • Recovery: Review trades, then resume

Weekly Loss Limit Hit:
   • -15% of account in single week
   • Action: Pause trading, investigate
   • Duration: 1 week minimum
   • Recovery: After full diagnostic

System Errors (Consecutive):
   • 3+ order rejections in a row
   • Multiple connection drops in 1 hour
   • Logging failures
   • Action: Manual stop, restart system

MANUAL STOP TRIGGERS:

   Critical situations:
   □ Broker notification of account issue
   □ Connection latency > 200 ms consistently
   □ Unusual price behavior (gap, flash crash)
   □ Broker server issues announced
   □ Major economic news with unpredictable outcome
   □ Any system instability

EMERGENCY STOP PROCEDURE:

   1. IMMEDIATE: Close all open positions
      • Right-click position → Close
      • OR: OrderClose() command
      • Target: All positions closed within 30 seconds

   2. STOP EA: Disable on chart
      • Right-click EA → Enabled = No
      • OR: Remove EA from chart

   3. INVESTIGATE:
      • Check logs for errors
      • Contact broker if needed
      • Review system status
      • Document incident

   4. ANALYZE:
      • Determine root cause
      • Fix issue before resuming
      • Update risk management if needed

   5. RESTART:
      • Only after cause identified and fixed
      • Smaller position size initially
      • Close monitoring for first hour
```

---

## 📊 Success Metrics - First Month

### Targets & Validation

```
GOAL: Confirm system works in live trading

FIRST WEEK TARGETS:
□ No system crashes: ✓ Critical
□ All positions opened correctly: ✓ Critical
□ All positions closed correctly: ✓ Critical
□ Logs complete and accurate: ✓ Critical
□ Win rate: 50-65% ✓
□ Slippage reasonable: 1-5 pips average ✓
□ Margin safety maintained: Always > 50% available ✓
□ P&L: Slightly positive or neutral acceptable

FIRST MONTH TARGETS:
□ Win rate: 55-70% ✓
□ Profit factor: > 1.5 ✓
□ Max drawdown: < 20% ✓
□ Monthly return: +5% to +10% ✓
□ Total trades: 50-100+ ✓
□ No major errors or issues ✓
□ All risk management working: ✓
□ Confidence high: Ready to scale ✓

DECISION AFTER MONTH 1:

All targets met:
   → Continue operation
   → Consider scaling up (increase position size)
   → Monitor for next 3 months

Targets mostly met (90%+):
   → Continue with caution
   → Smaller position size than planned
   → Investigate underperformance areas

Targets not met (< 90%):
   → PAUSE trading
   → Full system diagnostic
   → Back to optimization
   → Return to demo testing
```

---

## ✅ Go-Live Master Checklist

### Complete Validation

```
SYSTEM CHECKS:
□ VPS operational and healthy
□ Network connectivity stable
□ Broker connection active
□ MT5 synchronized with broker
□ Account balance correct
□ EA installed and compiled
□ Logging system active
□ Emergency procedures documented
□ Backup broker ready

OPERATIONAL CHECKS:
□ Risk management understood
□ Position sizing correct
□ SL/TP logic verified
□ Signal filter working
□ News filter configured (if used)
□ Money management active
□ Account preservation measures in place
□ Drawdown limits set

MONITORING CHECKS:
□ Monitoring dashboard active
□ Alerts configured
□ Contact list finalized
□ Incident response plan ready
□ Escalation procedures clear
□ Communication plan in place
□ Daily review schedule set
□ Weekly review schedule set

DOCUMENTATION CHECKS:
□ All 13 documentation files complete
□ System architecture understood
□ Risk parameters documented
□ Performance targets clear
□ Success criteria defined
□ Failure response documented
□ Training materials prepared (if team involved)

APPROVALS:
□ Technical Lead: __________ Date: ____
□ Trading Manager: __________ Date: ____
□ Risk Manager: __________ Date: ____
□ CEO/Decision Maker: __________ Date: ____

AUTHORIZED TO PROCEED: YES [ ] NO [ ]

Date/Time Go-Live Authorized: __________________
```

---

**Persiapan rinci = Peluncuran lancar = Trading sukses.**
