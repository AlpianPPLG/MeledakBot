# 🌍 Broker Integration Guidelines & Multi-Broker Support

## Complete Broker Compatibility & Setup Framework

**Dokumen**: Broker Integration Guidelines  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 🏦 Broker Selection & Comparison

### Critical Broker Requirements

```
MINIMUM REQUIREMENTS FOR HFMS SCALPER:

1. PLATFORM SUPPORT: MetaTrader 5 (MT5) only
   ✓ Must support MQL5 scripting
   ✓ Must have market execution (not instant execution only)
   ✓ Must support algorithmic trading / Expert Advisors
   ✗ MT4 not supported (outdated platform)
   ✗ cTrader, DXTrade, or others not supported

2. ACCOUNT TYPE: Standard/ECN accounts
   ✓ ECN preferred (lower spreads, faster execution)
   ✓ Standard acceptable (wider spreads but sufficient)
   ✗ Cent accounts (too limited lot sizes for our system)
   ✗ Islamic/swap-free accounts (excessive fees)

3. LOT SIZE FLEXIBILITY: Micro lots minimum
   ✓ Must support 0.01 lot (1 micro lot)
   ✓ Must support 0.10 lot (10 micro lots)
   ✓ Must support up to 3.0 lots for larger accounts
   ✗ Cannot have 0.1 lot minimum (too large)

4. SPREAD REQUIREMENTS: Fixed or Competitive Variable
   ✓ Fixed spreads: 1.0-1.8 pips (acceptable)
   ✓ Variable spreads: Average 1.2-1.5 pips (good)
   ✗ Spreads > 2.5 pips average (too wide)
   ✗ Spreads spike > 5 pips regularly (problematic)

5. LATENCY REQUIREMENT: < 100 ms to execution
   ✓ < 50 ms (excellent)
   ✓ 50-100 ms (acceptable)
   ✗ > 100 ms (too slow, slippage issues)

6. MINIMUM DEPOSIT: $5,000+
   ✓ Allows tier 1-2 position sizes
   ✓ Sufficient margin for 5 concurrent positions
   ✗ < $5,000 not recommended
```

### Recommended Brokers

```
TIER 1 BROKERS (Excellent for HFMS Scalper):

1. EXNESS
   ✓ Spreads: EURUSD 0.7-1.2 pips (raw)
   ✓ Leverage: 1:500 (high, but we don't use it fully)
   ✓ Minimum deposit: $10
   ✓ Latency: 3-5 ms (excellent, multiple server locations)
   ✓ Deposit methods: VISA, Skrill, Bitcoin (many options)
   ✗ Swap fees: High (not using overnight positions)
   Recommendation: BEST CHOICE for scalping

2. IC MARKETS
   ✓ Spreads: EURUSD 0.8-1.5 pips (ECN)
   ✓ Leverage: 1:500
   ✓ Minimum deposit: $200
   ✓ Latency: 8-12 ms (good)
   ✓ Execution: True ECN model
   ✓ Support: 24/5 excellent
   Recommendation: EXCELLENT alternative

3. VANTAGE
   ✓ Spreads: EURUSD 1.0-1.8 pips
   ✓ Leverage: 1:500
   ✓ Minimum deposit: $100
   ✓ Latency: 10-15 ms (acceptable)
   ✓ ASIC regulated (good safety)
   Recommendation: GOOD third option

TIER 2 BROKERS (Acceptable):
   • FXCM: Spreads 1.5-2.5 pips (higher than desired)
   • Pepperstone: Good but similar to IC Markets
   • Traders Way: Asian focus, lower liquidity

NOT RECOMMENDED:
   • Forex.com (high spreads, slow execution)
   • OANDA (slow execution for scalping)
   • AvaTrade (lower quality execution)
```

---

## ⚙️ Broker Setup Process

### Account Opening Checklist

```
STEP 1: BROKER SELECTION
□ Choose broker from Tier 1 list (Exness recommended)
□ Open account type: ECN or Standard
□ Select deposit method
□ Complete verification (KYC documents)

STEP 2: ACCOUNT SETUP
□ Set leverage to 1:200 (even though available 1:500)
□ Enable algorithmic trading/EA permission
□ Set minimum deposit: $5,000+
□ Choose account currency (USD recommended)

STEP 3: MT5 INSTALLATION
□ Download MT5 from broker website
□ Install on VPS (Windows Server 2019/2022)
□ Log in with trading account credentials
□ Update to latest MT5 version

STEP 4: CONNECTION VERIFICATION
□ Check connection status (should show green)
□ Verify account balance loads correctly
□ Test manual trade (place small, close immediately)
□ Check ping to server (should be < 50ms)
□ Verify timestamp accuracy (within 1 second)

STEP 5: EA INSTALLATION
□ Copy HFMSScalper.mq5 to Experts folder
□ Copy Include/ folder to Include folder
□ Restart MT5 or compile EA
□ Load EA on chart
□ Allow EA algorithmic trading
□ Verify logging to file system

STEP 6: TEST TRADE (BEFORE LIVE)
□ Set test position size: 0.01 lots (micro)
□ Generate manual test signal
□ Place order and immediately close
□ Verify order filled, check slippage
□ Confirm logs recorded correctly
□ Check broker statement matches logs

STEP 7: GO LIVE
□ Deposit funds to account
□ Set real position sizing parameters
□ Enable EA (set Status = LIVE)
□ Monitor first day closely
□ Archive first day logs
□ Verify performance matches backtest
```

---

## 📊 Spread Comparison Table

### Real-Time Spread Monitoring

```
EURUSD Spreads by Broker & Market Condition:

BROKER        | QUIET HOURS | LONDON OPEN | NY OPEN | HIGH IMPACT NEWS
──────────────────────────────────────────────────────────────────────────
Exness Raw    |  0.7 pips   |  1.0 pips   | 0.9 pips|   1.5-2.5 pips
IC Markets    |  0.8 pips   |  1.2 pips   | 1.0 pips|   2.0-3.0 pips
Vantage       |  1.0 pips   |  1.3 pips   | 1.2 pips|   2.5-3.5 pips
FXCM          |  1.5 pips   |  1.8 pips   | 1.5 pips|   3.0-5.0 pips

INTERPRETATION:
   • Exness Raw = 0.7 pips during quiet hours = Most cost-effective
   • At 0.7 pips, EA profit potential maximized
   • At 2.0 pips, EA profit potential halved

CALCULATION EXAMPLE:
   Signal generates: 100 pips profit target
   Slippage on entry: 2 pips
   Slippage on exit: 2 pips
   Broker spread cost: 0.5 pips (on entry only)

   With 0.7 pips spread:
      P&L = 100 - 2 - 2 - 0.7 = 95.3 pips ✓ Acceptable

   With 2.0 pips spread:
      P&L = 100 - 2 - 2 - 2.0 = 94.0 pips ✓ Still works

   With 4.0 pips spread:
      P&L = 100 - 2 - 2 - 4.0 = 92.0 pips ✗ Too much leakage
```

---

## 🔧 Broker-Specific Configuration

### Connection Parameters by Broker

```
EXNESS CONFIGURATION:

Server: Exness-MT5 (or Exness-MT5 2, 3, etc for redundancy)
Account Type: ECN Crypto or ECN Raw Spread
Leverage: 200:1 (conservative use)
Max Drawdown Tolerance: 20% (broker doesn't force close above this)

Margin Requirements:
   Position: 0.10 lots = ~$2 margin (50:1 from available)
   Total allowed: 5 × 0.10 lots = ~$10 margin
   Your account buffer: $50-100 (safe)

Execution: Market execution with slippage acceptable

───────────────────────────────────────

IC MARKETS CONFIGURATION:

Server: IC Markets-MT5
Account Type: Raw Spread (ECN)
Leverage: 500:1 (use 200:1)
Margin: Standard 0.5% per lot

Key Features:
   • True ECN matching (direct market connection)
   • Negative balance protection
   • Multiple server locations
   • High liquidity provider connections

───────────────────────────────────────

VANTAGE CONFIGURATION:

Server: Vantage-Live
Account Type: Standard or Raw
Leverage: 500:1
Regulation: ASIC (Australia)

Note:
   • Good for backup account
   • Slightly higher spreads
   • Reliable execution
```

### Multi-Broker Setup for Redundancy

```
RECOMMENDED: Two-Broker Setup

PRIMARY BROKER: Exness
   • Best spreads: 0.7 pips
   • Best latency: 3-5 ms
   • Trading account: Live small-medium size
   • Logs: HFMSScalper_EXNESS_2026-05-04.csv

BACKUP BROKER: IC Markets
   • Good spreads: 0.8-1.5 pips
   • Good latency: 8-12 ms
   • Account setup: Ready but not actively trading
   • Activation: If Exness has connection issues > 30 min

SWITCHING LOGIC:
   1. Normal: Trade only on Exness (primary)
   2. Exness latency > 50ms for > 10 minutes: Alert
   3. Exness disconnected for > 30 minutes: Switch to IC Markets
   4. Exness connection restored: Switch back immediately
   5. Log all switches in main event log

FUNDING:
   Exness account: $12,000 (primary capital)
   IC Markets account: $5,000 (backup capital)
   Total deployed: $17,000
```

---

## 📞 Broker Support & Incident Response

### Broker Support Information

```
EXNESS SUPPORT:

Live Chat: Available 24/7
   • Average response time: 2-5 minutes
   • Multilingual support
   • Knowledgeable staff

Email: support@exness.com
   • Response time: 4-24 hours
   • Use for non-urgent issues

Common Issues & Solutions:

Q: Connection drops frequently
A: 1) Try different server (Exness-MT5 2 or 3)
   2) Check VPS internet connection
   3) Restart MT5
   4) Contact support if persists

Q: Slippage higher than expected (5+ pips)
A: 1) Check market conditions (may be news time)
   2) Verify VPS ping time
   3) Check broker system status page
   4) Consider reducing position size temporarily

Q: Order rejection
A: 1) Check available margin
   2) Verify symbol is available for trading
   3) Check market hours
   4) Review error code in logs

───────────────────────────────────────

IC MARKETS SUPPORT:

Live Chat: 24/5 (Mon-Fri)
Phone: +61 3 8686 4000
Email: support@icmarkets.com

Priority queue: Higher for EA/VPS users
```

### Incident Escalation

```
SEVERITY LEVELS:

CRITICAL (Immediate Action):
   • Cannot connect to broker for > 5 minutes
   • Positions forced-closed without order
   • Margin call without warning

   Action: 1) Stop EA immediately
           2) Contact broker emergency support
           3) Switch to backup broker if available
           4) Manual position review
           5) Document incident thoroughly

HIGH (Within 1 hour):
   • Latency > 100ms consistently
   • Slippage > 10 pips on normal trades
   • Repeated order rejections (not margin related)

   Action: 1) Try alternate server
           2) Contact broker support
           3) Adjust position sizing if needed
           4) Monitor for resolution

MEDIUM (Within 4 hours):
   • Slippage 5-10 pips (minor, during news)
   • Occasional disconnects (< 5 minutes)
   • Spread spike but normalizes quickly

   Action: 1) Monitor situation
           2) Document in logs
           3) Analyze for patterns
           4) Inform broker if recurring

LOW (Cosmetic):
   • Slightly longer execution time
   • UI display lag in MT5
   • Minor discrepancies in P&L (< 0.1%)

   Action: 1) No immediate action
           2) Log for future review
```

---

## ✅ Broker Integration Verification Checklist

### Pre-Trading Verification

```
□ Broker account status: ACTIVE
□ Account balance loaded correctly
□ MT5 shows correct account/balance/leverage
□ Connection status: GREEN (connected)
□ Server latency: < 50 ms
□ Market time synchronized (within 1 second)
□ Bid-ask prices updating (live data)
□ Test order placed and closed successfully
□ Logging to correct broker folder
□ No order rejection messages in log
□ System logs show successful connection event
□ VPS ping to broker: < 20 ms
□ Download/upload speed adequate
□ No firewall/VPN blocking MT5
□ Backup broker account ready (if configured)
```

---

**Integrasi broker berkualitas = Eksekusi handal = Trading sukses.**
