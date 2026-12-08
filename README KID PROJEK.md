
# Log Audit Koperasi Mahasiswa

**Mata Kuliah:** Keamanan dan Integritas Data  
**Program Studi:** Sains Data  
**Kelompok:** 5  
**Tahun Akademik:** 2026/2027 

## Judul dan Ringkasan Proyek
### Log Audit Koperasi Mahasiswa
Proyek ini bertujuan membangun dan mengevaluasi sistem log audit transaksi simpan-pinjam koperasi mahasiswa berbasis kriptografi. Sistem dirancang untuk menjaga integritas isi transaksi, urutan dan jumlah entri, serta keaslian penerbit log. Implementasi menggunakan Hash Chain SHA-256, HMAC-SHA256, Merkle Tree, dan tanda tangan digital Ed25519. Sistem kemudian diuji menggunakan tujuh skenario serangan untuk mengetahui kemampuan setiap mekanisme dalam mendeteksi manipulasi data.

## Fitur Utama
Sistem menggunakan beberapa mekanisme kriptografi dengan fungsi sebagai berikut:
| Fitur | Algoritma | Fungsi |
|---|---|---|
| Hash Chain | SHA-256 | Menghubungkan setiap entri dengan hash sebelumnya untuk mendeteksi perubahan dan gangguan urutan data. |
| HMAC | HMAC-SHA256 | Memeriksa integritas dan autentikasi entri menggunakan kunci rahasia. |
| Merkle Tree | SHA-256 | Menggabungkan hash entri dalam satu batch hingga menghasilkan Merkle Root. |
| Digital Signature | Ed25519 | Menandatangani checkpoint agar keaslian dan integritasnya dapat diverifikasi menggunakan public key. |
| Merkle Proof | SHA-256 | Membuktikan keanggotaan dan integritas satu entri tanpa memeriksa seluruh isi batch. |
| Verifikator | Hash Chain, HMAC, dan tanda tangan digital | Memeriksa validitas log dan mendeteksi manipulasi data. |

## Tujuan
- Membangun sistem pencatatan log transaksi yang dapat diperiksa integritasnya.
- Menerapkan hash chain, HMAC, Merkle Tree, dan tanda tangan digital.
- Menguji ketahanan sistem terhadap perubahan, penghapusan, penyisipan, pertukaran, dan pemotongan entri.
- Membandingkan kemampuan tiga versi verifikator dalam mendeteksi serangan.
- Mengevaluasi waktu verifikasi, ketepatan lokasi, dan overhead penyimpanan.

## Struktur Repositori
Berikut gambaran struktur file proyek:
```text
Log-Audit-Koperasi-Mahasiswa/
│
├── README.md
├── Projek_KID_semester_3_(Alexa,_Bulan,_Carissa,_Nabila).ipynb
├── konfig_kelompok.json
├── grafik1_deteksi.png
└── grafik2_waktu.png
```

**Keterangan:**

- `README.md`: Dokumentasi utama proyek.
- `Projek_KID_semester_3_(Alexa,_Bulan,_Carissa,_Nabila).ipynb`: Notebook berisi implementasi, pengujian, dan evaluasi sistem.
- `konfig_kelompok.json`: File konfigurasi kelompok dan eksperimen.
- `grafik1_deteksi.png`: Visualisasi hasil deteksi skenario serangan.
- `grafik2_waktu.png`: Visualisasi perbandingan waktu verifikasi.


## Data dan Konfigurasi
Data yang digunakan merupakan data transaksi simpan-pinjam sintetis yang dibangkitkan melalui notebook.
Jumlah entri	5.000
Ukuran batch	1.000 entri
Jumlah batch	5
Seed	5042
Algoritma tanda tangan	Ed25519
Algoritma hash	SHA-256
Setiap entri memuat informasi transaksi, prev_hash, hash, dan hmac. Setiap batch dilengkapi checkpoint yang memuat Merkle Root, jumlah entri, waktu checkpoint, serta tanda tangan digital.

## Mekanisme Sistem
- Hash Chain: menghubungkan setiap entri dengan hash entri sebelumnya untuk menjaga integritas dan urutan data.
- HMAC-SHA256: menghasilkan tag autentikasi menggunakan kunci rahasia.
- Merkle Tree: menggabungkan hash entri dalam satu batch hingga menghasilkan Merkle Root.
- Checkpoint dan Ed25519: menandatangani informasi checkpoint agar perubahan pada checkpoint dapat diketahui.
- Verifikator: memeriksa konsistensi hash, HMAC, tanda tangan, Merkle Root, dan jumlah entri.
- Merkle Proof: memungkinkan pemeriksaan integritas satu entri tanpa harus memeriksa seluruh isi batch.

## Skenario Pengujian
Sistem diuji menggunakan tujuh skenario serangan:
- A1: Mengubah nilai satu baris.
- A2: Menghapus satu baris.
- A3: Menyisipkan baris palsu.
- A4: Menukar urutan dua baris.
- A5: Mengubah baris dan menghitung ulang hash chain.
- A6: Memalsukan entri menggunakan kunci HMAC yang bocor.
- A7: Memotong entri terakhir.

## Hasil Evaluasi
Berdasarkan pengujian terhadap tujuh skenario serangan, diperoleh hasil:
- V-hash: mendeteksi 4 dari 7 serangan (57,14%).
- V-hmac: mendeteksi 5 dari 7 serangan (71,43%).
- V-ttd: mendeteksi 7 dari 7 serangan (100%).
Bukti Merkle untuk satu entri dalam batch berisi 1.000 entri membutuhkan 10 hash atau sekitar 320 byte dalam representasi biner SHA-256.
Pengujian tambahan juga menunjukkan bahwa penghapusan batch terakhir beserta checkpoint-nya dapat menyebabkan verifikator menyatakan log valid. Oleh karena itu, root checkpoint terakhir disarankan untuk disimpan pada pihak ketiga sebagai pembanding.

## Cara Menjalankan
1. Buka file notebook proyek (.ipynb) melalui Google Colab.
2. Pastikan seluruh bagian konfigurasi dan identitas kelompok telah terisi.
3. Jalankan notebook secara berurutan dari bagian awal hingga akhir.
4. Perhatikan keluaran setiap pengujian dan evaluasi yang dihasilkan.
5. Grafik dan tabel hasil pengujian dapat digunakan sebagai bahan analisis dan laporan.

## Konfigurasi

Konfigurasi eksperimen yang digunakan dalam pengujian akhir:

| Parameter | Nilai |
|---|---|
| Seed | 5042 |
| `n_entri` | 5000 |
| `ukuran_batch` | 1000 |
| Jumlah batch | 5 |
| Algoritma tanda tangan | Ed25519 |
| `n_ukur_verifikasi` | [1000, 10000] |
| `mode_uji_cepat` | False |

Penggunaan seed 5042 bertujuan agar pembangkitan data sintetis dapat menghasilkan data yang konsisten ketika eksperimen diulang. Sebanyak 5.000 entri dibagi menjadi lima batch dengan masing-masing 1.000 entri. Mode uji cepat dinonaktifkan pada eksperimen akhir.

## Ringkasan Hasil Pengujian

Pengujian dilakukan menggunakan tujuh skenario serangan terhadap tiga versi verifikator, yaitu V-hash, V-hmac, dan V-ttd.

### A. Matriks Deteksi Serangan

| Skenario | V-hash | V-hmac | V-ttd |
|---|---|---|---|
| A1 Mengubah nilai | Terdeteksi | Terdeteksi | Terdeteksi |
| A2 Menghapus baris | Terdeteksi | Terdeteksi | Terdeteksi |
| A3 Menyisipkan baris | Terdeteksi | Terdeteksi | Terdeteksi |
| A4 Menukar urutan | Terdeteksi | Terdeteksi | Terdeteksi |
| A5 Menghitung ulang hash chain | Lolos | Terdeteksi | Terdeteksi |
| A6 Menggunakan kunci HMAC bocor | Lolos | Lolos | Terdeteksi |
| A7 Memotong entri terakhir | Lolos | Lolos | Terdeteksi |

### B. Detection Rate

| Verifikator | Serangan Terdeteksi | Detection Rate |
|---|---:|---:|
| V-hash | 4 dari 7 | 57,14% |
| V-hmac | 5 dari 7 | 71,43% |
| V-ttd | 7 dari 7 | 100% |

Hasil menunjukkan bahwa V-ttd memiliki kemampuan deteksi paling tinggi karena memeriksa rantai hash, tanda tangan checkpoint, Merkle Root, dan jumlah entri.

### C. Hasil Evaluasi Merkle Tree
- Satu batch terdiri atas 1.000 entri.
- Bukti Merkle untuk satu entri membutuhkan 10 hash.
- Dengan ukuran SHA-256 sebesar 32 byte dalam representasi biner, ukuran bukti Merkle adalah sekitar 320 byte.
- Bukti Merkle memungkinkan auditor memeriksa satu entri tanpa harus memverifikasi seluruh isi batch.

### D. Pengujian Tambahan
- **P1:** Pengujian perubahan nilai pada 100 posisi acak berhasil mendeteksi 100 dari 100 perubahan dan menunjukkan lokasi yang tepat.
- **P2:** Penghapusan batch terakhir beserta checkpoint-nya menyebabkan verifikator menyatakan log VALID. Hal ini menunjukkan perlunya penyimpanan root checkpoint terakhir pada pihak ketiga.

## Catatan Keamanan dan Keterbatasan
### A. Catatan Keamanan

- Private key dan kunci HMAC tidak boleh disimpan atau dibagikan secara terbuka melalui repositori GitHub.
- Auditor menggunakan public key untuk memverifikasi tanda tangan digital.
- Kunci HMAC sebaiknya dibuat secara acak dan disimpan terpisah dari repositori.
- Root checkpoint terakhir disarankan untuk disimpan pada pihak ketiga agar penghapusan checkpoint dapat diketahui.

### B. Keterbatasan Sistem

- Data yang digunakan merupakan data transaksi sintetis, bukan transaksi koperasi nyata.
- Pengujian serangan dilakukan pada posisi yang telah ditentukan, kecuali pengujian tambahan A1 yang menggunakan 100 posisi acak.
- Waktu verifikasi dapat berbeda bergantung pada perangkat dan kondisi sistem.
- Tanda tangan digital hanya melindungi checkpoint yang masih tersedia. Penghapusan batch terakhir beserta checkpoint-nya belum dapat dideteksi tanpa salinan eksternal.
- Pengelolaan kunci pada notebook masih ditujukan untuk simulasi akademik dan belum merupakan konfigurasi untuk sistem produksi.

## Tautan Laporan

Dokumen laporan akhir proyek dapat diakses melalui tautan berikut:
[Laporan Akhir Proyek Keamanan dan Integritas Data](https://drive.google.com/file/d/11HmOfkMLdTthvFchVHnigrfk4QI0dw-R/view?usp=sharing)

## Anggota Kelompok

| Nama Anggota | NIM | Kontribusi |
|---|---|---|
| Alexa Azzahra Prasetyo | 25031554024 | Merkle Tree, checkpoint, Merkle Proof, dan evaluasi kuantitatif |
| Bulan Syafitri | 25031554048 | Recorder, konfigurasi, serialisasi, Hash Chain, dan HMAC |
| Carissa Regina Putri Yania | 25031554149 | Skenario serangan, matriks deteksi, dan mitigasi |
| Nabila Putri Misbahul | 25031554172 | Verifikator dan Threat Model |

---

**Proyek UAS Keamanan dan Integritas Data — Sains Data, 2026/2027**
