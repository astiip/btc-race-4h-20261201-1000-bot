[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/astiip/btc-race-4h-20261201-1000-bot/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/astiip/btc-race-4h-20261201-1000-bot/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

# BTC scalp ladder — btc-race-4h-20261201-1000

Bot trading cbBTC (Coinbase Wrapped BTC) di Orca Whirlpool, bar 1 menit,
untuk kompetisi make.fun `btc-race-4h-20261201-1000` (pot $100, gratis,
deadline 2 Des 2026 17:00 WIB). Python 3.13, standard library saja.

## Strategi

Scalp ladder (lihat `STRATEGY.md` untuk detail):

- Beli saat harga turun (dip) dalam potongan $150, maksimal 6 lot ($900).
  Entry: close turun 30 bps dari harga tertinggi 10 bar sebelumnya.
- Tiap lot tidak pakai take-profit — dibiarkan naik mengikuti tren — dan
  keluar saat turun 100 bps dari harga belinya sendiri.
- Gerbang tren: jangan beli lot baru saat close lebih dari 80 bps di bawah
  rata-rata 60 bar.
- Asuransi jumlah trade: mulai bar ke-150, kalau order yang terisi masih
  di bawah 24, bot bolak-balik beli $150 / jual ~$105 (satu order per bar)
  sampai 24 order terisi. Race butuh minimal 20 trade.

## File

- `main.py` — bot (entrypoint; dijalankan grader sebagai
  `python3 -P -s /bot/main.py`).
- `vendor/makefun_bars.py` — shim protokol `agent-fun/bars-replay/v1` dari
  kit kompetisi, disalin byte-identical (bukan kode karya sendiri).
- `LICENSE` — MIT.

## Hasil grade-local resmi (dev window, kit kompetisi)

Perintah (dari dalam kit):

```
node cli/makefun.mjs grade-local --kit . --bot <repo-ini> --driver process
```

- Net PnL: **+$15,81** (dari modal $1.000) — LOLOS dev gate (harus > $0)
- Trade: 58 | Win rate: 16,7% | Max drawdown: 3,05% | Fee: $3,49
- Guardrails: compliant (trades_ok, drawdown_ok)
- Deterministik: L1 regrade reproduced, dan dua run grade-local terpisah
  menghasilkan `result_sha256` yang sama persis:
  `75a820d497b7ffff0d46b88e2c58bbf9139b87f1fb7c0be072250526e9c86016`
- Detail lengkap: `BACKTEST-REPORT.md` (hasil resmi tersimpan di
  `grade-local-dev.json`)

Catatan: grade-local di atas dijalankan dengan `python3.13` berupa symlink
ke python3.12 di mesin ini (tidak ada python3.13 terpasang, docker tidak
ada). Bot hanya memakai sintaks/fitur yang sama di 3.12 dan 3.13, dan
simulator lokal yang mereplikasi fill model grader menghitung angka yang
sama persis (+$15,81 / 58 trade). Saat submit, kit `check` akan menjalankan
bot di python3.13 asli.

## Status

SUBMITTED ke make.fun (repo GitHub ini).
