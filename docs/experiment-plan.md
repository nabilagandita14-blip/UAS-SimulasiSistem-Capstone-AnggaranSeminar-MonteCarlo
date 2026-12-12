# Rencana Eksperimen

## Skenario
| Skenario | Cadangan (k) | Pagu B(k) |
| :--- | :--- | :--- |
| Baseline | 5% | Rp34.650.000 |
| Alternatif 1 | 10% | Rp36.300.000 |
| Alternatif 2 | 15% | Rp37.950.000 |

**Berubah:** hanya k. **Dikontrol:** semua distribusi input, persamaan, 10.000 iterasi, seed 42, dan sampel acak yang sama (CRN). Perbedaan hasil antar skenario hanya berasal dari kebijakan, bukan noise acak.

## Teknik V&V
1. **Kasus ekstrem:** semua variabel minimum (C_ops = 0) memberi TC = Rp21.750.000 dan 0% defisit; semua maksimum (C_ops = μ + 3σ) memberi TC = Rp45.700.000. Seluruh TC simulasi harus berada di antara keduanya.
2. **Konvergensi:** 100.000 sampel, bandingkan mean TC, P90, P(TC ≤ B), dan galat bakunya pada prefix 1.000, 5.000, 10.000, 50.000, 100.000.
3. **Assert dan walkthrough:** cek batas variabel dan rumus TC dengan `assert`; reviewer memverifikasi 5 sampel manual.

## Analisis output
- Histogram TC dengan garis pagu 5%, 10%, 15%, P90, P95.
- P(TC ≤ B) dengan interval kepercayaan 95% (galat baku binomial).
- Expected cost overrun dan rata-rata sisa cadangan.
- Aturan: bila interval kepercayaan mencakup target 0,90, laporkan **tidak konklusif**. Target tidak diubah setelah hasil terlihat.
- Tidak ada pemenang yang ditetapkan sebelum model dijalankan.

## Catatan desain
B_dasar memakai modus (distribusi segitiga), sehingga lebih rendah sekitar 2% dari rata-rata teoretis TC (Rp33.655.556). Ini bagian dari risiko yang diuji, bukan kesalahan.
