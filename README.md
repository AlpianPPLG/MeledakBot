# Meledak EA

Expert Advisor MQL5 untuk MetaTrader 5 dengan pendekatan high-frequency momentum scalping. Proyek ini berfokus pada analisis multi-timeframe, manajemen risiko bertingkat, filter news, hidden stop loss, trailing stop, dan execution logging.

## Ringkasan

- Platform: MetaTrader 5
- Bahasa: MQL5
- Source utama: `meledak.mq5`
- Strategi: H1 untuk trend context, M1 untuk entry execution
- Target penggunaan: backtest, forward test, lalu deployment terbatas dengan kontrol risiko ketat

## Fitur Utama

- Multi-timeframe analysis: H1 untuk arah trend, M1 untuk sinyal entry
- Confluence entry: RSI, Stochastic, MACD, volume, dan trend alignment
- Smart money management: position sizing berbasis tier akun dan risk per trade
- News filter: menahan trading saat periode high-impact news
- Hidden stop loss: SL internal tidak selalu dikirim ke broker
- Trailing stop: proteksi profit otomatis
- Execution logger: pencatatan trade untuk audit dan evaluasi performa
- Safety controls: daily loss limit, max drawdown alert, max concurrent positions, spread filter, connection monitoring

## Cara Pakai

1. Buka file `meledak.mq5` di MetaEditor.
2. Pastikan semua include dan parameter sudah sesuai dengan broker/simbol yang dipakai.
3. Compile EA untuk memastikan tidak ada error.
4. Jalankan backtest di Strategy Tester MetaTrader 5.
5. Uji di akun demo atau cent account sebelum live trading.

## Parameter Penting

- `InpSymbol`: simbol yang diperdagangkan, default `EURUSD`
- `InpSignalTF`: timeframe trend, default `PERIOD_H1`
- `InpExecutionTF`: timeframe entry, default `PERIOD_M1`
- `InpRiskPercent`: risiko per trade
- `InpTakeProfitPoints` / `InpStopLossPoints`: jarak TP dan SL
- `InpUseNewsFilter`: aktif/nonaktif news filter
- `InpUseHiddenSL`: aktif/nonaktif hidden SL
- `InpUseTrailingStop`: aktif/nonaktif trailing stop
- `InpEnableLogging`: aktif/nonaktif logging CSV

## Struktur Proyek

- `meledak.mq5`: source utama EA
- `MeledakDocs/`: dokumentasi strategi, arsitektur, risiko, deployment, dan KPI

## Dokumentasi

Mulai dari [MeledakDocs/00_DOCUMENTATION_INDEX.md](MeledakDocs/00_DOCUMENTATION_INDEX.md) untuk peta dokumen lengkap.

Dokumen yang paling penting:

- [MeledakDocs/01_EXECUTIVE_SUMMARY.md](MeledakDocs/01_EXECUTIVE_SUMMARY.md)
- [MeledakDocs/05_FEATURE_SPECIFICATIONS.md](MeledakDocs/05_FEATURE_SPECIFICATIONS.md)
- [MeledakDocs/06_SYSTEM_ARCHITECTURE.md](MeledakDocs/06_SYSTEM_ARCHITECTURE.md)
- [MeledakDocs/07_MONEY_MANAGEMENT_SYSTEM.md](MeledakDocs/07_MONEY_MANAGEMENT_SYSTEM.md)
- [MeledakDocs/08_RISK_MANAGEMENT_FRAMEWORK.md](MeledakDocs/08_RISK_MANAGEMENT_FRAMEWORK.md)
- [MeledakDocs/13_DEPLOYMENT_CHECKLIST_AND_GO_LIVE.md](MeledakDocs/13_DEPLOYMENT_CHECKLIST_AND_GO_LIVE.md)

## Alur Kerja yang Disarankan

1. Baca dokumentasi strategi dan risk management.
2. Backtest dengan data historis yang representatif.
3. Forward test di demo atau cent account.
4. Validasi logging, slippage, drawdown, dan eksekusi broker.
5. Deploy secara bertahap hanya jika semua metrik lolos.

## Peringatan Risiko

EA ini dirancang untuk strategi yang agresif. Tidak ada jaminan profit, dan hasil trading sangat dipengaruhi spread, slippage, kualitas data, latensi, serta kondisi pasar. Gunakan akun demo atau cent account terlebih dahulu, lalu aktifkan live trading hanya jika semua pengujian stabil.

## Catatan Teknis

- Proyek ini tidak memakai build tool khusus; kompilasi dilakukan langsung di MetaEditor.
- Pastikan simbol, timeframe, ukuran lot, dan batas risiko disesuaikan dengan kondisi broker.
- Logging CSV dan news filter bergantung pada konfigurasi MT5 dan data yang tersedia.

## Lisensi

Belum ditentukan.
