# UAS-SimulasiSistem-Capstone-AnggaranSeminar-MonteCarlo
Simulasi membuat proposal dengan metode Monte Carlo (10.000 iterasi) untuk menentukan persentase dana cadangan (contingency reserve) pada perencanaan anggaran kegiatan seminar.

# Capstone Simulasi Sistem Kelompok
Studi Monte Carlo untuk menentukan besar dana cadangan pada anggaran satu kegiatan seminar kampus.

## Nama | NIM
Nabila Gandita | 2313000014

## Masalah dan keputusan
Panitia perlu memilih dana cadangan **5%, 10%, atau 15%** dari anggaran dasar Rp33.000.000 untuk satu seminar (target 200 peserta). Jumlah peserta dan harga vendor tidak pasti, sehingga RAB satu angka rentan defisit.

## Tujuan, KPI, dan scope
- **KPI utama:** P(TC ≤ B), probabilitas total biaya tidak melampaui pagu. Target latihan ≥ 90% (asumsi, bukan standar industri; tidak diubah setelah model dijalankan).
- **KPI pendukung:** P90 dan P95 total biaya, expected cost overrun, rata-rata sisa cadangan.
- **Scope:** satu seminar, dari penyusunan RAB hingga pelunasan. Pemasukan, arus kas harian, dan pajak dikecualikan.

## Metode dan rencana input
Monte Carlo, 10.000 iterasi, seed 42 (NumPy `default_rng`). Enam variabel acak (peserta, katering, kit, gedung, narasumber, operasional) dengan parameter **sintetis**. Data penawaran vendor dan arsip panitia masih direncanakan, belum terkumpul. Detail: `docs/data-dictionary.md`.

## Status
Minggu 12: proposal dan rancangan eksperimen. Notebook baseline awal ada di `notebooks/` dan masih dalam verifikasi; hasilnya belum dipakai untuk menetapkan skenario terbaik. 

## Dokumen
- Proposal: `docs/proposal.md`
- Model: `docs/model-konseptual.md`
- Eksperimen: `docs/experiment-plan.md`
- Data: `docs/data-dictionary.md`
- Kontribusi: `docs/contributions.md`

## Rencana minggu 13
1. Finalisasi baseline NumPy
2. Jalankan tiga teknik V&V: kasus ekstrem, konvergensi, assert dan cek manual 5 sampel.
3. Hasilkan histogram, P(TC ≤ B) dengan interval kepercayaan 95%, P90, P95, overrun dan sisa cadangan.
4. Tulis analisis dan keterbatasan.

## Sumber dan bantuan
Modul Praktikum Simulasi Sistem Minggu 12; Modul Praktikum Simulasi Monte Carlo (SI248010, Perbanas Institute); Law (2015); Banks et al. (2010). Bantuan AI dipakai untuk menyusun struktur dokumen dan sintaks kode.
