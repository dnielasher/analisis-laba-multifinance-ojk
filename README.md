# Analisis Laba Industri Multifinance Indonesia, 2023 sampai 2025

Proyek Excel yang memakai data Statistik Lembaga Pembiayaan OJK. Awalnya hanya satu pertanyaan: kenapa laba industri multifinance anjlok di Desember 2025, dan apakah itu memang hal biasa di bulan Desember? Di tengah jalan saya menambah satu pertanyaan lagi: apakah angka rata-rata industri menyembunyikan perbedaan antar kelompok perusahaan?

## Ringkasan hasil

Laba sebelum pajak industri di Desember 2025 sebesar -542 miliar rupiah, padahal rata-rata Januari sampai November 2025 sekitar 2.275 miliar per bulan. Turunnya laba hampir sama besar dengan naiknya beban penyisihan piutang pembiayaan. Desember 2023 dan 2024 tidak menunjukkan pola yang sama.

NPF hampir tidak bergerak di bulan itu, tetapi piutang yang dihapus buku hampir dua kali lipat dari biasanya. Jadi NPF saja tidak cukup untuk menilai kualitas kredit.

Data Portal OJK menunjukkan hal lain. NPF kelompok aset terkecil ada di atas 25%, sedangkan NPF industri hanya sekitar 3%, karena kelompok terbesar memegang hampir seluruh bobot piutang. Kalau empat kelompok dirata-rata begitu saja, gambaran yang muncul jauh berbeda dari rata-rata tertimbang.

Semua ini konsisten dengan penjelasan bahwa lonjakan penyisihan menekan laba Desember 2025. Kenapa penyisihannya naik belum bisa saya pastikan, karena datanya hanya di tingkat industri.

## Latar belakang dan pertanyaan

Multifinance adalah perusahaan pembiayaan (kendaraan, alat berat, pinjaman multiguna) yang tidak menerima tabungan. Dananya berasal dari modal, pinjaman bank, dan surat utang. Di data OJK, ROE industri turun dari 12,20% di November 2025 menjadi 10,71% di Desember. Dugaan awal saya, beban penyisihan melonjak.

Pertanyaan yang saya uji:

1. Apakah laba dan beban penyisihan bulanan Desember 2025 menyimpang dari bulan lain, termasuk Desember 2023 dan 2024?
2. Komponen biaya mana yang paling menjelaskan turunnya laba?
3. Adakah tanda dari sisi kualitas kredit (NPF dan hapus buku)?
4. Apakah rasio industri menyembunyikan perbedaan antar kelompok aset, dan dari mana perubahan ROE dan NPF antara Desember 2024 dan Juni 2026 berasal?

Dugaan awal saya juga menyebut ROE pulih di Juni 2026. Data PP berhenti di Desember 2025 dan data Portal tidak memuat Desember 2025, jadi "pulih" dari Desember 2025 tidak bisa saya buktikan. Yang bisa saya bandingkan hanya Juni 2026 dengan Desember 2024.

## Data

- OJK, Statistik Lembaga Pembiayaan, edisi Desember 2023, 2024, dan 2025 (file Excel).
- Sheet PP2 (laba rugi) dari ketiga file: 36 akun, Desember 2022 sampai Desember 2025.
- Sheet PP3 (rekening administratif, termasuk hapus buku) dan PP4 (rasio) dari file 2025 saja.
- Ekspor Portal Data OJK: rasio per kelompok total aset, lengkap dengan pembilang dan penyebut, untuk empat bulan (Desember 2024, Januari 2025, Februari 2025, dan Juni 2026). Kelompok 1 sampai 4 saya cocokkan dengan sheet PP5 lewat angka piutang Desember 2024. Kelompok 4 ternyata gabungan dua kelompok terkecil di PP5.
- Satuan miliar rupiah. Datanya agregat, bukan per perusahaan.

## Cara kerja

1. **Pembersihan di Power Query.** Judul tabel, catatan kaki, dan baris kosong dibuang. Tabel lebar diubah menjadi tabel panjang (unpivot), lalu ketiga file ditumpuk. File 2023 memakai tanggal 1 atau 20 di tiap bulan, jadi semua tanggal diseragamkan ke akhir bulan.
2. **Duplikat.** Desember 2023 dan Desember 2024 muncul di dua file. Saya buktikan dulu lewat query audit bahwa angkanya identik, baru duplikatnya dibuang. Hasilnya 1.332 baris (37 bulan x 36 akun).
3. **Nilai bulanan.** PP2 bersifat kumulatif tahun berjalan. Nilai bulanan dihitung sebagai kumulatif bulan ini dikurangi bulan lalu, dan Januari sama dengan kumulatifnya sendiri. Rumusnya memakai SUMIFS dan COUNTIFS pada tabel Excel.
4. **Validasi.** Jumlah 12 bulan sama dengan kumulatif Desember. Pendapatan dikurangi beban sama dengan laba. Jumlah 10 akun beban sama dengan beban operasional. Desember 2024 sama di dua file. Setiap pengecekan punya syarat tambahan supaya tidak menunjukkan OK ketika semua nilainya nol.
5. **Analisis laba.** Rincian beban Desember 2025 per akun dibanding rata-rata Januari sampai November, perbandingan tiga Desember (jarak dari rata-rata dalam satuan simpangan baku), dan pemindaian 36 akun dengan penanda otomatis.
6. **Kualitas kredit.** NPF dari PP4 dan hapus buku dari PP3, dilihat berdampingan sepanjang 2025.
7. **Data Portal.** Dimuat ke Data Model dengan tiga measure DAX: rasio tertimbang, rata-rata sederhana, dan bobot penyebut. Sebelum dipakai, hasilnya saya cocokkan dengan PP4 untuk tiga bulan yang sama. Setelah itu perubahan ROE dan NPF diuraikan menjadi efek perubahan bobot kelompok dan efek perubahan rasio di dalam kelompok.

## Temuan

**Desember dibanding rata-rata Januari sampai November di tahun yang sama** (miliar rupiah, nilai bulanan):

| Akun | Tahun | Desember | Rata-rata Jan-Nov | Jarak dari rata-rata |
|---|---|---|---|---|
| Laba sebelum pajak | 2023 | 2.518,3 | 2.428,6 | +0,2 |
| Laba sebelum pajak | 2024 | 2.213,8 | 2.422,3 | -0,8 |
| Laba sebelum pajak | 2025 | -542,2 | 2.275,0 | -7,9 |
| Penyisihan piutang pembiayaan | 2023 | 1.768,5 | 1.532,5 | +0,9 |
| Penyisihan piutang pembiayaan | 2024 | 2.141,3 | 1.933,2 | +1,2 |
| Penyisihan piutang pembiayaan | 2025 | 5.135,9 | 2.278,9 | +8,2 |

Jarak dihitung sebagai selisih dibagi simpangan baku bulanan dari 11 bulan Januari sampai November. Hanya Desember 2025 yang jauh dari kebiasaan.

**Rincian beban operasional Desember 2025:**

- Total beban operasional 12.218,7, dibanding rata-rata Januari sampai November 9.463,1.
- Akun Penyisihan/Penyusutan naik 2.821,4, lebih besar dari kenaikan totalnya. Sembilan akun lain saling menutupi.
- Akun terbesar bukan akun yang berubah paling banyak. Bunga bernilai besar tiap bulan, tetapi di Desember 2025 sedikit di bawah rata-ratanya.
- Dari 36 akun, tujuh melewati batas tiga simpangan baku. Sebagian besar satu rantai dengan penyisihan (akun induk dan anaknya, dan tiga tingkat laba). Pajak tangguhan dan premi transaksi swap juga ikut menyimpang. Hubungannya belum saya telusuri.

**Kualitas kredit:** NPF naik 0,07 poin persen dari November ke Desember 2025. Hapus buku bulanan Desember sebesar 3.674,0, atau 1,88 kali rata-rata Maret sampai November.

**Data Portal, per kelompok total aset:**

| Kelompok aset | NPF Des 2024 | NPF Jun 2026 |
|---|---|---|
| Di atas 5 triliun | 2,06% | 2,60% |
| 1 sampai 5 triliun | 2,87% | 3,67% |
| 500 miliar sampai 1 triliun | 4,05% | 3,57% |
| Di bawah 500 miliar | 27,35% | 15,56% |
| Industri (tertimbang) | 2,70% | 3,01% |
| Rata-rata sederhana empat kelompok | 9,08% | 6,35% |

Arah keduanya berlawanan. NPF industri naik, sedangkan rata-rata sederhana turun, karena bobot kelompok terkecil hanya sekitar 2% dari piutang.

**Perubahan antara Desember 2024 dan Juni 2026:**

- ROE industri naik dari 13,77% ke 14,67% (+0,90 poin). Efek perubahan bobot -0,47, efek perubahan rasio +1,37. Kenaikannya terutama dari ROE kelompok 1 sampai 5 triliun yang naik dari 7,0% ke 15,7%, sedangkan kelompok terbesar justru turun dari 17,7% ke 15,5%.
- NPF industri naik dari 2,70% ke 3,01% (+0,31 poin). Efek perubahan bobot -0,08, efek perubahan rasio +0,40. Kenaikannya terutama datang dari kelompok terbesar, sementara NPF kelompok terkecil turun.

## Keterbatasan

- Datanya agregat seluruh industri, jadi penyebab di tingkat perusahaan tidak bisa dilihat.
- Hanya tiga Desember yang dibandingkan, dan simpangan baku dihitung dari 11 titik per tahun. Angkanya alat bantu menilai penyimpangan, bukan uji statistik.
- NPF Desember 2025 di PP4 bernilai 0,0251 bulat, sedangkan bulan lain punya banyak desimal. Kemungkinan dibulatkan di sumber.
- Saldo hapus buku Januari 2025 janggal (10.359,8 di Januari lalu 7.080,8 di Februari), jadi baseline hapus buku saya mulai Maret.
- PP3 dan PP4 baru dari file 2025. Hapus buku dan NPF untuk 2023 dan 2024 belum dibandingkan.
- Rasio dari data Portal cocok dengan PP4, dengan selisih terbesar sekitar 0,14 poin persen (FAR). Penyebabnya tidak saya ketahui.
- Data Portal tidak memuat Desember 2025, dan perusahaan bisa pindah kelompok aset antar periode. Karena itu efek perubahan rasio per kelompok bukan semata perbaikan di perusahaan yang sama.
- Definisi rasio di PP4 dan Portal (misalnya apakah ROE sudah diannualisasi) belum saya cocokkan dengan sheet Glossary OJK. Saya mengasumsikannya sudah diannualisasi.

## Alat yang dipakai

Excel: Power Query (sambung file, bersihkan, unpivot, append, reference, group by, remove duplicates, parameter folder), tabel Excel dengan rumus terstruktur, SUMIFS, COUNTIFS, AVERAGEIFS, EOMONTH, nama untuk rentang, satu rumus array untuk simpangan baku bersyarat, PivotTable dengan slicer, conditional formatting, dan grafik. Untuk data Portal saya memakai Data Model dengan tiga measure DAX tingkat dasar (DIVIDE, SUM, AVERAGEX, CALCULATE, ALL).

## Isi proyek dan cara membuka

```
Proyek1_Multifinance/
  01_data_mentah/   file OJK asli dan ekspor Portal, tidak diubah
  02_workbook/      Proyek1_Multifinance_v01.xlsx
  03_dokumentasi/   dashboard.png
```

Sheet di workbook:

| Sheet | Isi |
|---|---|
| Info | ringkasan proyek, sumber, dan daftar sheet |
| Dashboard | satu halaman: empat angka utama dan tiga grafik |
| Ringkasan | laba dan penyisihan per bulan, 2023 sampai 2025 |
| Tiga_Desember | Desember 2023, 2024, 2025 dibanding kebiasaan tahunnya |
| Rincian_Beban | beban per akun, Desember 2025 dibanding rata-rata Januari sampai November |
| Kualitas_Kredit | NPF dan hapus buku per bulan di 2025 |
| Pindai_Akun | 36 akun, dengan penanda otomatis untuk yang menyimpang |
| Dekomposisi_Rasio | uraian perubahan ROE dan NPF industri (efek bobot dan efek rasio) |
| Cek_Portal | pencocokan rasio Portal dengan PP4 |
| Pivot_Portal | PivotTable rasio per kelompok aset, pilih rasio lewat slicer |
| Pivot_Akun | PivotTable nilai bulanan semua akun, pilih satu tahun di slicer |
| Validasi | pendapatan dikurangi beban sama dengan laba |
| Cek | audit bulan yang muncul di dua file |
| Data | tabel panjang PP2 (1.332 baris) dengan nilai bulanan |
| Data_PP4, Data_PP3, Data_Portal | data rasio, hapus buku, dan data Portal |

Alamat folder data disimpan di satu parameter Power Query bernama `FolderData`. Kalau workbook dibuka di komputer lain, ubah nilainya ke lokasi folder `01_data_mentah` (Power Query Editor, Manage Parameters), lalu klik Data, Refresh All.

## Pengembangan berikutnya

- Memperluas hapus buku dan NPF ke 2023 dan 2024.
- Memakai data Portal dengan lebih banyak bulan, termasuk Desember 2025 kalau sudah tersedia.
- Mencocokkan definisi rasio dengan Glossary OJK.
