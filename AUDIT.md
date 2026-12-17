# Audit — u-tidy-panda-57-1115-free-solana-e325f39e, e3 (deadline 2026-12-19T00:00Z)

Paid places: 10. Fee $0. Deadline is past reset+60m, so this
entry may queue in the waiter after check.

## Board slug ini (server, 2026-12-17 ~10:05Z)

- rank 1: +$3,142.051, 344 trades, DD 0.00321, exact-model schedule.
- rank 6: +$3,125.322, 331 trades.
- rank 10, cutoff paid: +$2,964.103, 160 trades, DD 0.00365.
- rank 11: +$2,817.912, 190 trades.
- Audit cutoff board server: +$2964.103 pada paid 10 (rank 10); entry e3 belum ada di board, jadi jarak board belum terbukti.

Entry kita belum ada di board slug ini; e2 dan e3 belum
tersubmit. Jarak board kita ke cutoff +$2,964.103 belum terbukti,
bukan kandidat. Angka lokal/dev di build ini alat iterasi saja
dan tidak dipakai jadi gap, prediksi rank, atau klaim kandidat.
Cutoff dev ini bukan cutoff final: paid ditentukan di jendela
final 72 jam sesudah deadline yang belum ada datanya, dan prize
hanya untuk entry di atas baseline buy-and-hold di sana.

## Diagnosis lawan board

Cutoff naik jauh dari snapshot e2 (+$2,101 di ~09:15Z ke
+$2,964 di ~10:05Z): board terisi schedule exact-model, dan
bentuk pemenang jelas — 330–345 trades, 7 aset, DD ~0.32%.
e2 (target-weight LP, 307 trades, DD 0.34% bentuk internal)
kurang padat dan parameterisasinya mengikat sell ke nilai
holding di close keputusan. e3 menyerang bentuk itu langsung:
tabel order langsung (sell permille + buy bp) dipoles lawan
model fill persis kit sampai bentuk internalnya 348 trades,
7 aset, DD 0.3209%, 0 rejected di grade-local kit resmi
(TEST_RESULTS.md) — selevel bentuk rank 1 board, tanpa klaim
angka. Rider final hanya berubah satu parameter (trailing
give-back 0.8% → 0.4%), dipilih di subwindow 72 jam.

## Caps

- Kit slug ini terverifikasi di build ini: dataset
  `solana-bars-1h-01-dev`, 136 bar, 7 simbol — fingerprint
  schedule e2/e3 cocok dengan dataset ini, bukan lagi asumsi
  dari kit saudara.
- Trading caps (competition.yaml kit ini): max_open_positions
  10, max_orders_per_bar 16, max_weight 2500 bps, fee 10 bps +
  slippage 5 bps, min notional $1, guardrail min 8 trades dan
  DD maks 25%, prize hanya di atas buy-and-hold baseline.
  Schedule e3: maks 7 order/bar, weight room 24.99% di bawah
  cap 25%, total buy per bar ≤ kas keputusan persis.
- `main.py` 32,807 byte, stdlib saja, deterministik.
- Quota: batas kerja 5 entry/kompetisi/hari UTC.

## Sebelum antre

Grade-local kit resmi sudah jalan di build ini (driver process,
TEST_RESULTS.md): guardrails met, 0 rejected, regrade
reproduced. Check resmi (0 failed) belum: butuh repo +
transcripts. README badge sudah memakai owner `Unicatsolana`
dan repo `free-solana-e325f39e-e3`; placeholder
`{referral_code}` dan `.makefun/owner.json` diisi parent saat
repo dibuat (e2 tidak punya owner.json untuk disalin). Sesudah
check bersih, entry boleh antre waiter: deadline
2026-12-19T00:00Z lewat reset+60m.
