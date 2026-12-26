# Tipologi Kesenjangan Gender Provinsi: Paradoks Pendidikan dan Kerja Perempuan

Di provinsi mana perempuan sudah relatif setara di sekolah, tetapi masih tertinggal di dunia kerja? Proyek ini mengelompokkan 38 provinsi Indonesia berdasarkan delapan indikator kesenjangan gender dari Badan Pusat Statistik (BPS), dengan nilai rata-rata 2020–2024. Tiga metode klaster dibandingkan: K-Means, Fuzzy C-Means (FCM), dan Ward. Hasilnya disajikan dalam dashboard interaktif **Peta Paradoks**.

Tugas mata kuliah Data Mining, Kelompok 7, S1 Statistika, FMIPA, Universitas Padjadjaran.

- **Dashboard interaktif:** [Buka dashboard](https://claude.ai/artifact/Va2MbcYMzGVx84sRy5Re5G) (berkas: [`index.html`](index.html))
- **Analisis:** [Baca analisis](https://claude.ai/artifact/KC3Q2f11eMG928e7Te2gss) (berkas: [notebook Python](Tipologi_Kesenjangan_Gender_Provinsi_Paradoks_Pendidikan_dan_Kerja_Perempuan_Analysis.ipynb))

## Temuan utama

- **Pendidikan hampir setara, kerja belum.** Rasio perempuan terhadap laki-laki, rata-rata 38 provinsi, adalah 1,02 untuk harapan lama sekolah dan 0,92 untuk rata-rata lama sekolah. Untuk partisipasi angkatan kerja rasionya hanya **0,66**, dan untuk pengeluaran per kapita **0,55**.
- **Ada tiga tipologi provinsi.** K-Means dan FCM menghasilkan pembagian yang sama persis:

  | Klaster | Tipologi | Jumlah | Rasio RLS | Rasio TPAK |
  |---|---|---:|---:|---:|
  | K0 | Kerja tinggi, sekolah tertinggal | 6 | 0,798 | 0,764 |
  | K1 | Paradoks: sekolah tinggi, kerja rendah | 15 | 0,947 | 0,597 |
  | K2 | Tengah: relatif seimbang | 17 | 0,933 | 0,684 |

- **Enam provinsi memenuhi kriteria paradoks di tingkat provinsi:** Gorontalo, Kepulauan Riau, Riau, Sulawesi Selatan, Sulawesi Tengah, dan Sulawesi Utara. Rasio partisipasi kerja terendah di antara keenamnya ada di Riau (0,546).
- **Klaster paradoks dan provinsi paradoks tidak sama.** Klaster dibentuk dari delapan variabel sekaligus, sedangkan kriteria provinsi hanya memakai tiga rasio. Karena itu Sulawesi Selatan memenuhi kriteria paradoks, tetapi masuk klaster tengah.
- **Partisipasi kerja tinggi belum tentu berarti setara.** K0 punya rasio partisipasi kerja tertinggi, tetapi juga rasio pendidikan terendah dan rata-rata penduduk miskin tertinggi (23,31%).
- **Batas antartipologi tidak tegas.** Sebanyak 24 dari 38 provinsi punya derajat keanggotaan FCM tertinggi di bawah 0,6. Dari enam provinsi paradoks, hanya Riau yang keanggotaannya tegas (0,74).

Semua hasil bersifat deskriptif dan relatif terhadap provinsi lain, bukan bukti sebab-akibat.

## Cara membaca dashboard

Pilihan **K-Means / Fuzzy C-Means / Ward** mengganti hasil klaster yang ditampilkan. Tanda ★ menunjukkan provinsi paradoks. Arahkan kursor ke peta atau grafik untuk melihat nilainya, dan pakai tombol di kanan atas untuk mengganti tema terang atau gelap.

| Halaman | Isi |
|---|---|
| **Ringkasan** | Temuan utama, peta tipologi, anggota tiap klaster, arah kebijakan, dan kaitan dengan SDGs 4, 5, dan 8. |
| **Peta** | Peta yang bisa diperbesar dan diwarnai menurut klaster, keyakinan FCM, atau salah satu dari 13 indikator. |
| **Profil klaster** | Posisi tiap klaster terhadap rata-rata 38 provinsi, beserta tabel variabel input dan profil. |
| **Paradoks** | Sebaran paritas pendidikan dan kerja. Ambangnya bisa digeser untuk menguji seberapa peka daftar provinsinya. |
| **Provinsi** | Detail satu provinsi, perbandingan dengan provinsi lain, profil paling mirip, dan perkembangan 2020–2024. |
| **Metode** | Evaluasi klaster, PCA, dendrogram, korelasi, Silhouette, dan keanggotaan FCM tiap provinsi. |
| **Data** | Tabel lengkap yang bisa dicari, disaring, diurutkan, dan diunduh sebagai CSV. |

## Data

Sumber: Badan Pusat Statistik, 38 provinsi, tahun 2020–2024. Rasio dan selisih dihitung per provinsi per tahun, lalu dirata-ratakan.

**Variabel input (membentuk klaster)**

| Kode | Keterangan | Perhitungan | Sumber |
|---|---|---|---|
| `RASIO_RLS` | Rata-rata lama sekolah | Perempuan ÷ laki-laki | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/NDU5IzI=/x.html) |
| `RASIO_HLS` | Harapan lama sekolah | Perempuan ÷ laki-laki | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/NDU3IzI=/x.html) |
| `RASIO_TPAK` | Tingkat partisipasi angkatan kerja | Perempuan ÷ laki-laki | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/MjIwMCMy/x.html) |
| `SELISIH_TPT` | Tingkat pengangguran terbuka | Perempuan − laki-laki, poin persen | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/MjgyNCMy/x.html) |
| `RASIO_PPK` | Pengeluaran per kapita disesuaikan | Perempuan ÷ laki-laki | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/NDYxIzI=/x.html) |
| `SUMB_PEND_P` | Sumbangan pendapatan perempuan | Persen | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/NDY3IzI=/x.html) |
| `PROF_P` | Perempuan sebagai tenaga profesional | Persen | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/NDY2IzI=/x.html) |
| `PARLEMEN_P` | Keterlibatan perempuan di parlemen | Persen | [Tabel BPS](https://www.bps.go.id/id/statistics-table/2/NDY0IzI=/x.html) |

Rasio di bawah 1 berarti perempuan tertinggal. Selisih pengangguran positif berarti pengangguran perempuan lebih tinggi.

**Variabel profil (hanya untuk menjelaskan klaster)**

| Kode | Keterangan |
|---|---|
| `IPG` | Indeks Pembangunan Gender |
| `IDG` | Indeks Pemberdayaan Gender |
| `IKG` | Indeks Ketimpangan Gender (makin rendah makin setara) |
| `MISKIN` | Persentase penduduk miskin |
| `TPT_TOTAL` | Tingkat pengangguran terbuka total |

## Metode

1. **Praproses.** Delapan variabel input distandardisasi menjadi z-score dengan `StandardScaler`, tanpa winsorizing.
2. **Klasterisasi.** K-Means (`n_init=50`), FCM (`m=2`), dan Ward diuji pada k = 2 sampai 6. K-Means dan FCM memakai seed 42.
3. **Evaluasi.** Kualitas klaster diukur dengan Silhouette dan Davies-Bouldin. Kesesuaian antarmetode diukur dengan Adjusted Rand Index (ARI).
4. **Pemilihan k.** k = 2 punya Silhouette tertinggi, tetapi terlalu kasar untuk mencari paradoks. k = 3 dipilih karena profil ketiga klasternya mudah dibedakan.
5. **Penandaan paradoks.** Provinsi ditandai paradoks jika memenuhi ketiga syarat ini:
   - rasio RLS pada atau di atas median (0,931);
   - rasio HLS pada atau di atas median (1,020);
   - rasio TPAK di bawah median (0,647).

**Perbandingan metode pada k = 3**

| Metode | Silhouette | Davies-Bouldin | Ukuran K0, K1, K2 | ARI terhadap K-Means |
|---|---:|---:|---|---:|
| K-Means | 0,211 | 1,399 | 6, 15, 17 | 1,000 |
| Fuzzy C-Means | 0,211 | 1,399 | 6, 15, 17 | 1,000 |
| Ward | 0,210 | 1,342 | 6, 10, 22 | 0,597 |

Silhouette tinggi dan Davies-Bouldin rendah berarti lebih baik. FCM konvergen dalam 55 iterasi dengan Fuzzy Partition Coefficient 0,4591. Dibanding K-Means, Ward memindahkan lima provinsi dari klaster paradoks ke klaster tengah: Gorontalo, Jawa Barat, Kalimantan Tengah, Sulawesi Tengah, dan Sulawesi Utara.

## Menjalankan di komputer sendiri

### Dashboard

Buka `index.html` di browser. Semua data, gambar, dan kodenya sudah ada di satu berkas, jadi tidak perlu memasang apa pun atau tersambung ke internet.

### Analisis

Notebook ditulis untuk Google Colab.

1. Buka [Google Colab](https://colab.research.google.com/), lalu unggah [notebook](Tipologi_Kesenjangan_Gender_Provinsi_Paradoks_Pendidikan_dan_Kerja_Perempuan_Analysis.ipynb).
2. Siapkan data `Rekap_Gender_2020-2024.xlsx` dengan lembar `Provinsi_Resmi_BPS`. Data ini tidak disertakan di sini.
3. Jalankan semua sel, lalu pilih berkas Excel tersebut saat diminta di bagian 2.
4. Hasilnya terunduh sebagai `hasil_klaster_gender_provinsi.xlsx`.

Pustaka yang dipakai: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `scipy`, dan `scikit-fuzzy`.

Nomor klaster FCM dan Ward di notebook berbeda dari dashboard. Di dashboard, nomornya sudah disejajarkan dengan klaster K-Means yang paling mirip.

## Struktur berkas

| Berkas | Isi |
|---|---|
| [`index.html`](index.html) | Dashboard interaktif dalam satu berkas |
| [Notebook Python](Tipologi_Kesenjangan_Gender_Provinsi_Paradoks_Pendidikan_dan_Kerja_Perempuan_Analysis.ipynb) | Analisis lengkap, dari pembentukan variabel sampai penyimpanan hasil |
| `README.md` | Penjelasan proyek |

## Keterbatasan

- **Struktur klaster lemah.** Silhouette sekitar 0,21, jadi tipologi ini sebaiknya dibaca sebagai kecenderungan, bukan kelompok yang terpisah tegas.
- **Data Papua tidak lengkap.** Papua Barat Daya, Papua Pegunungan, Papua Selatan, dan Papua Tengah hanya punya data 2024. Data provinsi induknya untuk 2020–2023 masih mencakup wilayah pemekaran.
- **Rata-rata sederhana.** Rata-rata 38 provinsi tidak dibobot jumlah penduduk dan bukan angka nasional resmi BPS.
- **Paradoks bersifat relatif.** Ambangnya memakai median, jadi daftar provinsinya bisa berubah jika ambang atau datanya berubah.
- **Indikator beririsan.** IPG, IDG, dan IKG beririsan dengan variabel input, jadi bukan bukti terpisah untuk mendukung hasil klaster.

## Tim

Kelompok 7, Data Mining:

- Abdul Aziz Nur Sani
- Anolius Laia
- Asrial Qodri Siregar
- David Christian
- Muhammad Iqbal Ali M. H.
- Rahiyang Raja Niskala P.

Dosen pengampu: Dr. Anindya Apriliyanti Pravitasari, S.Si., M.Si.

## Referensi metode

- Bezdek, J. C. (1981). *Pattern Recognition with Fuzzy Objective Function Algorithms*. Plenum Press.
- Davies, D. L., & Bouldin, D. W. (1979). A cluster separation measure. *IEEE Transactions on Pattern Analysis and Machine Intelligence, PAMI-1*(2), 224–227.
- Hubert, L., & Arabie, P. (1985). Comparing partitions. *Journal of Classification, 2*, 193–218.
- MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. *Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability, 1*, 281–297.
- Rousseeuw, P. J. (1987). Silhouettes: A graphical aid to the interpretation and validation of cluster analysis. *Journal of Computational and Applied Mathematics, 20*, 53–65.
- Ward, J. H. (1963). Hierarchical grouping to optimize an objective function. *Journal of the American Statistical Association, 58*(301), 236–244.

## Sumber dan lisensi pihak lain

- **Data:** Badan Pusat Statistik.
- **Batas wilayah:** [Indonesia GeoJSON 38 Provinces](https://github.com/denyherianto/indonesia-geojson-topojson-maps-with-38-provinces), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), diproyeksikan ulang.
