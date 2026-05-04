# 🖥️ VPS Deployment Setup Guide & Configuration

## Complete Virtual Private Server Configuration for HFMS Scalper

**Dokumen**: VPS Deployment Setup Guide  
**Versi**: 1.0  
**Tanggal**: 4 Mei 2026

---

## 🎯 VPS Selection & Specifications

### System Requirements

```
MINIMUM SPECIFICATIONS:

CPU:
   • Processor: 2+ cores minimum (Intel Xeon recommended)
   • Speed: 2.0+ GHz
   • Type: Modern processor (2020 or newer preferred)
   • Expected usage: 15-25% max during trading

RAM:
   • Memory: 2 GB minimum (4 GB recommended)
   • Expected usage: 500-800 MB (MT5 + Windows overhead)

STORAGE:
   • Disk space: 50 GB minimum SSD
   • Speed: SSD (not HDD - critical for performance)
   • Used by: Windows OS (20GB), MT5 (500MB), Logs (1-2 GB/month)

NETWORK:
   • Connection: 100 Mbps dedicated
   • Latency to broker: < 50 ms (ideally 3-10 ms)
   • Uptime SLA: 99.9% minimum
   • Redundancy: Dual ISP recommended

OS RECOMMENDATIONS:
   ✓ Windows Server 2022 (newest, best support)
   ✓ Windows Server 2019 (proven, stable)
   ✗ Windows Server 2016 (old, EOL approaching)
   ✗ Windows 10/11 (consumer OS, not for production)
```

### VPS Provider Selection

```
TIER 1 PROVIDERS (Recommended for HFMS Scalper):

1. VULTR
   ✓ Locations: 30+ worldwide (choose close to broker servers)
   ✓ Pricing: $4-12/month for adequate specs
   ✓ Uptime: 99.99% SLA
   ✓ Features: Hourly billing, instant provisioning
   ✓ Windows Server: Available ($15-25/month additional for OS)
   Recommendation: EXCELLENT choice

2. LINODE
   ✓ Locations: 11+ datacenters
   ✓ Pricing: $6-20/month
   ✓ Uptime: 99.9% SLA
   ✓ Windows Server: Available
   ✓ Support: 24/7 excellent
   Recommendation: VERY GOOD alternative

3. AWS LIGHTSAIL
   ✓ Predictable pricing
   ✓ Strong infrastructure
   ✓ Auto-backups available
   ✗ Windows Server more expensive
   ✗ More complex setup
   Recommendation: ACCEPTABLE if familiar with AWS

TIER 2 PROVIDERS (Acceptable):
   • DigitalOcean (but Windows Server expensive)
   • Hetzner (good for Linux, Windows expensive)
   • Contabo (budget option, less reliable)

NOT RECOMMENDED:
   • Very cheap providers (< $3/month)
   • Hosting with unknown uptime records
   • Providers without 24/7 support
```

### Broker Server Location Proximity

```
OPTIMIZE LATENCY:

If using EXNESS:
   • Broker servers in: EU, USA, Asia, Australia
   • Choose VPS closest to primary broker server
   • Typical: Frankfurt (EU), New York (US), Singapore (Asia)

   Latency expectations:
   • Same country: 1-3 ms
   • Neighboring country: 5-15 ms
   • Different continent: 20-50 ms

LOCATION SELECTION STRATEGY:

   For trading EURUSD primarily:
   → VPS in Frankfurt, Germany (1-2 ms to EU brokers)

   For trading USDXX primarily:
   → VPS in New York area (5-10 ms to US brokers)

   For trading AUDUSD primarily:
   → VPS in Sydney area (3-5 ms to AU brokers)

   For global (best compromise):
   → UK or Netherlands (fast to both EU and US)
```

---

## ⚙️ VPS Setup Process

### Initial VPS Provisioning

```
STEP 1: VPS ORDERING

With Vultr (example):
   1. Create account at vultr.com
   2. Add payment method
   3. Deploy new server:
      - Location: Frankfurt (or your choice)
      - Server type: Cloud Compute (regular)
      - OS: Windows Server 2022
      - Size: 2 CPU, 4 GB RAM, 80 GB SSD
      - Automatic backups: Enable
   4. Wait for provisioning (5-10 minutes)
   5. Note IP address and admin password

───────────────────────────────────────

STEP 2: INITIAL CONNECTION

   Via Remote Desktop (Windows):
   1. Open Remote Desktop Connection
   2. Enter IP address
   3. User: Administrator
   4. Password: (provided by VPS provider)
   5. Connect
   6. Accept security certificate

   Initial tasks:
   ✓ Change Administrator password
   ✓ Disable Windows Defender (MT5 conflicts)
   ✓ Turn off Windows Update notifications
   ✓ Set timezone to UTC or broker timezone
   ✓ Update network drivers
   ✓ Test internet connectivity

───────────────────────────────────────

STEP 3: SYSTEM HARDENING (Security)

   Firewall:
   1. Open Windows Defender Firewall
   2. Inbound: Allow only Remote Desktop (3389)
   3. Allow MT5 to communicate (add exception)
   4. Block all other inbound traffic

   User Management:
   1. Create new user: "trader" (not Admin)
   2. Add "trader" to Remote Desktop Users group
   3. Log in as "trader" for daily operation
   4. Keep Admin account for emergency only

   Backup:
   1. Enable automatic backups (if VPS provider allows)
   2. Backup frequency: Daily
   3. Retention: 7 days minimum

───────────────────────────────────────

STEP 4: SOFTWARE INSTALLATION

   Windows Updates:
   1. Run Windows Update
   2. Install all critical/security updates
   3. Reboot if required
   4. Disable automatic restart (let system idle)

   Network Optimization:
   1. Update NIC (network card) drivers
   2. Disable power saving for NIC
   3. Set QoS (Quality of Service) to prioritize MT5

   Performance:
   1. Set power plan to "High Performance"
   2. Disable unnecessary services
   3. Disable Windows animations
```

### MT5 Installation

```
STEP 5: METATRADER 5 INSTALLATION

   Download MT5:
   1. Visit broker website (e.g., Exness MT5 download)
   2. Download Windows Server version (or standard Windows)
   3. Save installer to desktop

   Install MT5:
   1. Run installer
   2. Accept default installation path
   3. Select: Do NOT launch after install
   4. Complete installation
   5. Restart system (not required but recommended)

   Configure MT5:
   1. Launch MT5
   2. Select broker/server: Exness-MT5 (or your broker)
   3. Log in with trading account credentials
   4. Account type: Real (for live trading)
   5. Settings:
      - Allow algorithmic trading: YES
      - Allow DLL imports: YES (if using external libraries)
      - Allow network requests: YES (if using API)

   Terminal Check:
   1. Check Experts advisor log: Should show "EA loaded"
   2. Check Data window: Verify real-time price updates
   3. Terminal status: Should show "Connected"
   4. Server time: Should match current time (within 1s)

───────────────────────────────────────

STEP 6: EA INSTALLATION

   Copy Files:
   1. Open File Manager
   2. Navigate to: C:\Users\[username]\AppData\Roaming\MetaQuotes\Terminal\[UUID]\MQL5\Experts\
   3. Create folder: "HFMSScalper"
   4. Copy HFMSScalper.mq5 into this folder
   5. Copy entire "Include" folder into MQL5\ (not subfolder)

   Compile EA:
   1. In MT5, open MetaEditor (F4)
   2. Open HFMSScalper.mq5
   3. Compile (Ctrl+F7 or right-click → Compile)
   4. Check for errors in compilation log
   5. If errors: Fix and recompile
   6. Close MetaEditor

   Load EA on Chart:
   1. Right-click on EURUSD chart
   2. Select: Attach Expert Advisor
   3. Select: HFMSScalper
   4. In dialog:
      - Enabled: YES
      - Allow algorithmic trading: YES
      - Allow DLL imports: NO (not needed)
   5. Click OK
   6. Monitor Experts tab for confirmation

   Logging Test:
   1. Check EA is running (icon with moving lines on chart)
   2. Open Files folder: C:\Users\[username]\AppData\Roaming\MetaQuotes\Terminal\[UUID]\Files\Logs\
   3. Should see: HFMSScalper_YYYY-MM-DD.csv created
   4. File should be updating (new entries every few minutes)
   5. Verify format matches specification
```

---

## 📊 Network Optimization

### Latency Monitoring

```
PING MONITORING TO BROKER:

Tool: Built into Windows
   1. Open Command Prompt
   2. Run: ping exness.com -t (continuous)
   3. Monitor average latency
   4. Expected: 5-30 ms
   5. Red flag: > 100 ms consistently

Alternative tools:
   • NetLimiter: Visual network monitoring
   • Glasswire: Network activity visualization
   • Latency Monitor: Real-time latency tracking

Setting Alerts:
   If ping > 50 ms for > 5 minutes:
   1. Restart network interface
   2. Check for background downloads
   3. Contact VPS provider if persists
   4. Consider server/location change

MT5 Built-in Latency Check:
   1. In MT5 Terminal, Tools → Options → Network
   2. Check "Send heartbeat" - verify every few seconds
   3. Terminal header shows connection status
   4. Green = good, Red = problem
```

### Bandwidth Optimization

```
BANDWIDTH REQUIREMENTS:

Normal trading:
   • Typical: 5-10 KB/minute (very light)
   • Per day: 7-14 MB (minimal)
   • Spike during trade: 1-5 KB instant

Do NOT worry about:
   • Bandwidth limits (trading uses almost none)
   • 1 Gbps connection not needed
   • 100 Mbps is more than adequate

Issues to watch:
   • If lag increases: Check for background updates/downloads
   • Windows Update: Disable auto-download on VPS
   • Antivirus: Can consume bandwidth (often false alarm)
   • Backups: Configure non-trading hours only
```

---

## 🔍 System Monitoring

### Daily System Health Check

```
MONITORING SCRIPT (Windows Task Scheduler):

Task: Run every 4 hours
Action: Log system metrics to file

Metrics to track:
   • CPU usage %
   • Memory usage %
   • Disk usage %
   • Network latency to broker
   • MT5 process status (running?)
   • Connections to broker (active?)
   • Log file update (recent entries?)

If any alert:
   1. Investigate cause
   2. Email alert to trader
   3. Consider automatic restart if needed
```

### Performance Baseline

```
NORMAL OPERATION BASELINE:

CPU: 10-20% average (MT5 + Windows)
   - Spike to 40% during trades: Normal
   - Sustained > 50%: Problem (investigate)

Memory: 400-600 MB used
   - Should NOT grow over time
   - Growing memory = Memory leak (restart EA)

Disk: 70-80% full maximum
   - Logs accumulate 1-2 GB/month
   - Archive old logs monthly

Network: 5-10 KB/min average
   - Spikes to 50+ KB/min during trades: Normal
   - Sustained high: Problem (check for updates)

Uptime: 99.9%+ (only restarts = Windows updates)
   - Unplanned restarts: Investigate cause
   - Manual restarts: Document reason

MT5 process: Always running and responsive
   - Check in Task Manager
   - Should use < 100 MB RAM
```

---

## 🔄 Maintenance & Updates

### Monthly Maintenance

```
FIRST SUNDAY OF MONTH: Maintenance Window

1. Review system logs for errors
   - Any connection issues?
   - Any unusual activity?
   - Document findings

2. Clean up old log files
   - Archive logs older than 1 month
   - Compress archived logs
   - Backup to external storage

3. Check disk space
   - Delete unnecessary files
   - Target: Keep 20% free space minimum

4. Test backup/restore
   - If using automatic backups: Verify they work
   - Download and verify backup integrity
   - Document backup location

5. Performance benchmark
   - Compare current ping vs baseline
   - If degraded: Check with VPS provider

6. Windows updates check
   - Evaluate pending updates
   - Schedule restart (non-trading hours) if critical
```

### When to Restart VPS

```
RECOMMENDED RESTART SCHEDULE:

Weekly: Sunday evening (non-trading hours)
   Reason: Windows memory management
   Time: 18:00 UTC (after trading hours)
   Duration: 2 minutes

After major Windows update: ASAP
   Reason: Security/stability
   Time: Between trading sessions
   Duration: 5 minutes

If system unstable (slow, lag, crashes):
   Restart immediately
   Backup logs first
   Investigate cause afterward

Before major market event:
   Consider restart beforehand
   Ensures clean state

After 30+ days uptime:
   Not critical but recommended
   Ensures system freshness

RESTART PROCEDURE:
   1. Backup recent log files
   2. Close all applications
   3. Restart system (Windows → Restart)
   4. Wait 5 minutes for full startup
   5. Verify MT5 connects and EA loads
   6. Verify logging working
   7. Ready for trading
```

---

## ✅ VPS Deployment Checklist

### Pre-Launch Verification

```
□ VPS provisioned and online
□ Remote Desktop connection working
□ Windows Server OS fully updated
□ Windows Defender firewall configured
□ Administrator password changed
□ Network ping to broker: < 50 ms
□ Automatic backups enabled
□ MT5 installed successfully
□ MT5 connects to broker (green status)
□ Account balance loads correctly
□ Real-time data flowing (prices updating)
□ EA file copied to Experts folder
□ EA compiles without errors
□ EA loads on EURUSD chart
□ EA logging working (CSV file created)
□ Test trade placed and closed successfully
□ Logs show test trade entry and exit
□ System resource usage normal (CPU/RAM)
□ No error messages in MT5 log
□ Backup trader account available (if configured)
□ Emergency contact information documented
□ Documentation stored (screenshots, settings)
```

### Post-Launch Daily Check

```
Daily (automated or manual):
□ VPS status: Running (ping successful)
□ MT5 status: Connected to broker
□ EA status: Running on chart (moving icon)
□ CPU/RAM usage: Normal range
□ Network latency: < 50 ms
□ Log file: Updated in last 5 minutes
□ No error messages in logs
□ Backup broker ready (if configured)

If any check fails:
   → Diagnose immediately
   → Document in incident log
   → Restart services if needed
   → Contact support if persists
```

---

**VPS stabil = Trading lancar = Profit terjaga.**
