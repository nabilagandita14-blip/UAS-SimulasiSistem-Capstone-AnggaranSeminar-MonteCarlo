# Proposal Capstone Simulasi Sistem
## Analisis Besar Cadangan Biaya untuk Risiko Pembengkakan Anggaran Kegiatan Seminar Menggunakan Metode Monte Carlo

* **Nama:** Nabila Gandita
* **NIM:** 2313000014
* **Repository GitHub:**
* **Status Proyek:** Minggu 12 — proposal dan rancangan eksperimen.

---

## 1. Perumusan Masalah dan Keputusan Utama

1. **Sistem yang dipelajari** adalah sistem perencanaan dan realisasi anggaran satu periode kegiatan seminar kampus (target 200 peserta) dalam batas mulai dari penetapan Rencana Anggaran Biaya (RAB) awal hingga pelunasan seluruh komponen biaya pasca-acara.
2. **Keputusan yang ingin dibantu** adalah memilih besarnya persentase dana cadangan (*contingency reserve*) antara **5% (Baseline)**, **10% (Alternatif 1)**, atau **15% (Alternatif 2)** dari anggaran dasar, untuk mengantisipasi pembengkakan biaya (*cost overrun*).
3. **Simulasi dibutuhkan karena** komponen biaya seminar (katering, seminar kit, sewa gedung dan audiovisual, narasumber, operasional) dan jumlah peserta hadir tidak pasti, sehingga perhitungan deterministik rata-rata tidak menangkap risiko ekstrem; hasilnya akan dinilai memakai **probabilitas kecukupan anggaran** dan **persentil total biaya (P90/P95)**.

---

## 2. Tujuan, KPI, Boundary, dan Asumsi

### Tujuan Studi
Mengevaluasi tiga alternatif persentase dana cadangan agar panitia memiliki dasar kuantitatif untuk menyeimbangkan perlindungan terhadap risiko defisit dan efisiensi dana (menghindari dana mengendap berlebih) pada satu periode seminar.

### Key Performance Indicators (KPI)
* **KPI Utama: Probabilitas Kecukupan Anggaran**
  * **Formula:** P(TC ≤ B) = (jumlah iterasi dengan TC ≤ B) / (total iterasi), dengan B = Anggaran Dasar × (1 + k)
  * **Unit:** rasio 0–1, disajikan dalam persen
  * **Populasi:** 10.000 iterasi simulasi satu seminar
  * **Horizon:** satu periode seminar (RAB hingga pelunasan pasca-acara)
  * **Target (asumsi latihan):** minimal **90%** (rasio ≥ 0,90). Angka ini target latihan/asumsi panitia, bukan standar industri, dan **tidak diubah setelah model dijalankan**.
* **KPI Pendukung dan Konsekuensi Sumber Daya**
  * **Persentil biaya P90 dan P95** (Rp).
  * **Expected Cost Overrun:** rata-rata (TC − B) hanya pada iterasi dengan TC > B (Rp).
  * **Unused Reserve:** rata-rata (B − TC) pada iterasi dengan TC ≤ B (Rp), sebagai indikator dana yang mengendap.

### Boundary (Batasan Sistem)
* **Awal proses:** penetapan estimasi komponen biaya pada penyusunan RAB.
* **Akhir proses:** total realisasi pengeluaran seluruh komponen biaya setelah acara selesai.
* **Termasuk:** katering, seminar kit, sewa gedung dan AV, honor dan akomodasi narasumber, publikasi/operasional.
* **Dikecualikan:** pemasukan (tiket, sponsor), *cash flow timing*, pajak badan, dan kegiatan di luar satu seminar ini.

### Asumsi dan Dampaknya
1. **Independensi antar-komponen.** Semua komponen independen, kecuali katering dan kit yang bergantung pada jumlah peserta hadir (N). *Dampak:* lonjakan harga serentak membuat risiko aktual lebih tinggi daripada hasil model.
2. **Rentang harga wajar.** Variasi harga berada dalam rentang pasar lokal; tidak ada *force majeure*. *Dampak:* pembatalan gedung mendadak atau bencana tidak tercakup.
3. **Parameter sintetis awal.** Parameter disusun dari kisaran harga lokal sebagai estimasi; penawaran vendor dan arsip panitia masih **direncanakan, belum terkumpul**. *Dampak:* hasil berlaku untuk seminar skala sekitar 150–230 peserta dan tidak dapat digeneralisasi ke konferensi besar.

---

## 3. Model Konseptual dan Kebutuhan Data

### Persamaan Model Monte Carlo
* **Jumlah peserta:** N = ⌊X_N + 0,5⌋, dengan X_N ~ Triangular(150, 200, 230)
* **Total biaya aktual:**

  TC = N × (C_kat + C_kit) + C_ged + C_nar + max(C_ops, 0)

* **Total pagu anggaran:**

  B_k = B_dasar × (1 + k), dengan k ∈ {0,05; 0,10; 0,15}

* **Anggaran dasar:** B_dasar = 200 × (50.000 + 25.000) + 10.000.000 + 5.000.000 + 3.000.000 = **Rp33.000.000**. Angka ini memakai **modus** untuk distribusi segitiga (N, katering, gedung, narasumber) dan nilai tengah untuk Uniform dan Normal, yaitu estimasi paling mungkin yang lazim dipakai panitia. Karena distribusi segitiga miring kanan, rata-rata teoretis biaya (Rp33.655.556) sekitar 2% di atas B_dasar. Selisih ini sengaja tidak dikoreksi dan menjadi bagian dari risiko yang diuji.
* Alur input → perhitungan → output (diagram): `docs/model-konseptual.md`.

### Tabel Kebutuhan Data
| Variabel | Definisi / Unit | Sumber / Status | Input Model | Risiko dan Rencana Cadangan |
| :--- | :--- | :--- | :--- | :--- |
| Jumlah peserta (N) | Peserta hadir hari-H (orang) | Direncanakan (survei panitia) / sintetis | Triangular(150, 200, 230), dibulatkan | Tanpa data survei: pakai 75%–115% kapasitas aula |
| Katering (C_kat) | Konsumsi per peserta (Rp/orang) | Direncanakan (3 penawaran vendor) / sintetis | Triangular(45.000, 50.000, 60.000) | Vendor belum merespons: kisaran harga katering kampus ±15% |
| Seminar kit (C_kit) | Totebag, bloknot, pulpen, ID card (Rp/orang) | Sintetis (estimasi e-commerce) | Uniform(20.000, 30.000) | Konstanta bila harga dikunci kontrak |
| Gedung dan AV (C_ged) | Sewa aula, proyektor, sound system (Rp) | Direncanakan (brosur sewa) / sintetis | Triangular(8.000.000, 10.000.000, 13.000.000) | Aula gratis: ganti dengan lembur teknisi dan dekorasi |
| Narasumber (C_nar) | Honor, transport, hotel (Rp) | Sintetis (standar biaya kampus) | Triangular(4.000.000, 5.000.000, 7.500.000) | Pisahkan lokal dan luar kota bila terlalu lebar |
| Operasional (C_ops) | Publikasi, spanduk, dokumentasi (Rp) | Sintetis (estimasi panitia) | Normal(3.000.000, 500.000), nilai negatif dibatasi ke 0 (*clipping*) | Ganti Triangular bila data aktual miring |

Seed = 42 (`numpy.random.default_rng`). Parameter sintetis dipilih dari kisaran harga lokal dan belum divalidasi dengan data historis.

---

## 4. Rencana Eksperimen, V&V, dan Analisis Output

### Skenario Eksperimen
* **Baseline:** cadangan **5%** → pagu **Rp34.650.000**
* **Alternatif 1:** cadangan **10%** → pagu **Rp36.300.000**
* **Alternatif 2:** cadangan **15%** → pagu **Rp37.950.000**
* **Yang berubah:** hanya persentase cadangan k. **Yang dikontrol:** semua distribusi input, persamaan biaya, 10.000 iterasi, dan sampel acak yang sama (*Common Random Numbers*, seed 42), sehingga perbedaan hasil murni akibat kebijakan.

### Rencana Verifikasi dan Validasi (V&V)
1. **Uji kasus ekstrem.** Semua variabel di nilai minimum (C_ops = 0) harus menghasilkan TC = Rp21.750.000 dan 0% defisit; semua di nilai maksimum (C_ops = μ + 3σ) harus menghasilkan TC = Rp45.700.000, cocok dengan hitungan manual. Seluruh TC simulasi harus berada di antara kedua batas itu.
2. **Uji konvergensi iterasi.** Bangkitkan 100.000 sampel, lalu bandingkan mean TC, P90, dan P(TC ≤ B) beserta galat bakunya pada prefix 1.000, 5.000, 10.000, 50.000, dan 100.000 iterasi untuk menunjukkan 10.000 iterasi memadai.
3. **Assert dan code walkthrough.** Pengecekan otomatis (`assert`) di Python, dan verifikasi manual 5 sampel pertama oleh reviewer kelompok.

### Rencana Analisis Output (Minggu 13)
Menjalankan 10.000 iterasi untuk menghasilkan: histogram total biaya dengan garis pagu 5%, 10%, 15%; P(TC ≤ B) per skenario **beserta interval kepercayaan 95%**; P90 dan P95; *expected cost overrun*; dan *unused reserve*. Bila interval kepercayaan suatu skenario mencakup target 90%, hasilnya dilaporkan **tidak konklusif**, bukan dibulatkan. Tidak ada hasil fiktif dan tidak ada pemenang yang ditetapkan sebelum model dijalankan.

---

## 5. Peran, Repository, dan Jadwal

| Keluaran | PIC | Reviewer | Target |
| :--- | :--- | :--- | :--- |
| Proposal (`docs/proposal.md` dan PDF) | [Nama 1] | [Nama 2] | Minggu 12 |
| Model konseptual dan kamus data | [Nama 2] | [Nama 3] | Minggu 12 |
| Rencana eksperimen, repo, slide | [Nama 3] | [Nama 1] | Minggu 12 |
| Baseline NumPy dan V&V | Semua anggota | Lintas anggota | Minggu 13 |

Struktur repository: `README.md`, `docs/proposal.md`, `docs/model-konseptual.md`, `docs/experiment-plan.md`, `docs/data-dictionary.md`, `docs/contributions.md`; `src/` dan `notebooks/` untuk implementasi.

---

## 6. Keterbatasan, Sumber, dan Bantuan AI
* **Keterbatasan:** model statis satu periode, mengabaikan korelasi antar-harga vendor, dan memakai parameter sintetis, sehingga hasilnya alat bantu perencanaan internal, bukan jaminan biaya aktual.
* **Sumber:** Modul Praktikum Simulasi Sistem Minggu ke-12 (*Project Clinic Proposal Capstone*); Modul Praktikum Simulasi Monte Carlo (SI248010, Perbanas Institute); Law, A. M. (2015), *Simulation Modeling and Analysis*; Banks et al. (2010), *Discrete-Event System Simulation*.
* **Bantuan AI:** digunakan untuk menyusun struktur dokumen dan sintaks kode; seluruh isi diverifikasi oleh anggota kelompok. [Tambahkan cara verifikasi yang kalian lakukan.]
