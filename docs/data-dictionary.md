# Kamus Data

Seluruh parameter saat ini **sintetis** (seed 42). Status "direncanakan" berarti data belum dikumpulkan.

| Variabel | Simbol | Definisi / unit | Sumber / status | Distribusi | Alasan | Risiko dan cadangan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Jumlah peserta | N | Peserta hadir (orang) | Direncanakan (survei panitia) / sintetis | Triangular(150, 200, 230), dibulatkan | Target 200, ada risiko no-show atau tambahan | Pakai 75%–115% kapasitas aula |
| Biaya katering | C_kat | Rp/orang | Direncanakan (3 penawaran) / sintetis | Triangular(45.000, 50.000, 60.000) | Miring kanan karena risiko naik harga | Kisaran harga kampus ±15% |
| Seminar kit | C_kit | Rp/orang (totebag, bloknot, pulpen, ID card) | Sintetis (estimasi e-commerce) | Uniform(20.000, 30.000) | Pilihan paket berpeluang sama | Konstanta bila harga dikunci |
| Sewa gedung dan AV | C_ged | Rp | Direncanakan (brosur sewa) / sintetis | Triangular(8 jt, 10 jt, 13 jt) | Risiko lembur dan alat tambahan | Aula gratis: ganti dekorasi dan teknisi |
| Narasumber | C_nar | Rp (honor, transport, hotel) | Sintetis (standar biaya kampus) | Triangular(4 jt, 5 jt, 7,5 jt) | Ketidakpastian tiket dan hotel | Pisahkan lokal dan luar kota |
| Operasional | C_ops | Rp (publikasi, spanduk, dokumentasi) | Sintetis (estimasi panitia) | Normal(3 jt, 0,5 jt), dibatasi ke 0 (clipping) | Variasi simetris sekitar estimasi | Triangular bila data miring |

## Konstanta
| Nama | Nilai | Keterangan |
| :--- | :--- | :--- |
| B_dasar | Rp33.000.000 | 200 × (50.000 + 25.000) + 10 jt + 5 jt + 3 jt |
| k | 0,05; 0,10; 0,15 | Persentase cadangan |
| Iterasi | 10.000 | Per skenario |
| Seed | 42 | `numpy.random.default_rng` |
| Target KPI | ≥ 0,90 | Asumsi latihan |

## Batas generalisasi
Hasil hanya berlaku untuk seminar skala sekitar 150–230 peserta dengan parameter sintetis di atas.
