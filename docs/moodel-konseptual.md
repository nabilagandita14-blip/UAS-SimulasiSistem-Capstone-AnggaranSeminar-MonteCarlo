# Model Konseptual

Metode: Monte Carlo (sistem statis satu periode, tanpa antrean atau dinamika waktu).

## Diagram input, perhitungan, output
```mermaid
flowchart LR
  subgraph IN[Input acak per iterasi]
    N["N ~ Triangular(150, 200, 230), dibulatkan"]
    KAT["C_kat ~ Triangular(45rb, 50rb, 60rb)"]
    KIT["C_kit ~ Uniform(20rb, 30rb)"]
    GED["C_ged ~ Triangular(8jt, 10jt, 13jt)"]
    NAR["C_nar ~ Triangular(4jt, 5jt, 7,5jt)"]
    OPS["C_ops ~ Normal(3jt, 0,5jt), dibatasi >= 0"]
  end
  N & KAT & KIT & GED & NAR & OPS --> TC["TC = N x (C_kat + C_kit) + C_ged + C_nar + C_ops"]
  K["Kebijakan k = 5%, 10%, 15%"] --> B["B(k) = 33.000.000 x (1 + k)"]
  TC --> GAP["Gap = B - TC"]
  B --> GAP
  GAP --> KPI["KPI: P(TC <= B), P90, P95, overrun, sisa cadangan"]
```

## Persamaan
- TC = N × (C_kat + C_kit) + C_ged + C_nar + C_ops
- B(k) = B_dasar × (1 + k), B_dasar = Rp33.000.000
- Gap = B(k) − TC; Gap < 0 berarti defisit

## Dependensi
Katering dan kit bergantung pada N (dikalikan jumlah peserta). Gedung, narasumber, dan operasional independen satu sama lain dan dari N.

## Batas sistem
Awal: penyusunan estimasi RAB. Akhir: total realisasi biaya dihitung. Dikecualikan: pemasukan, arus kas harian, pajak, acara lain.

## Prosedur per iterasi (untuk implementasi)
1. Bangkitkan enam sampel acak (seed 42).
2. Hitung TC.
3. Untuk tiap k, bandingkan TC dengan B(k) pada sampel yang sama (Common Random Numbers).
4. Setelah 10.000 iterasi, hitung KPI.
