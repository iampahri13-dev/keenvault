<div align="center">

```text
  ██╗  ██╗███████╗███████╗███╗   ██╗██╗   ██╗ █████╗ ██╗   ██╗██╗  ████████╗
  ██║ ██╔╝██╔════╝██╔════╝████╗  ██║██║   ██║██╔══██╗██║   ██║██║  ╚══██╔══╝
  █████╔╝ █████╗  █████╗  ██╔██╗ ██║██║   ██║███████║██║   ██║██║     ██║   
  ██╔═██╗ ██╔══╝  ██╔══╝  ██║╚██╗██║╚██╗ ██╔╝██╔══██║██║   ██║██║     ██║   
  ██║  ██╗███████╗███████╗██║ ╚████║ ╚████╔╝ ██║  ██║╚██████╔╝███████╗██║   
  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═══╝  ╚═══╝  ╚═╝  ╚═╝ ╚═════╝ ╚══════╝╚═╝   
```

# KeenVault — Pencatat Keuangan Pribadi & Celengan Digital

**Brankas finansial pribadi bernuansa Navy, hangat dengan sentuhan Keen, ringan, dan siap terhubung ke Google Sheets.**

*made by pahrixski*

[![Tema](https://img.shields.io/badge/Tema-Dark%20%26%20Light%20Navy-0D1B32?style=for-the-badge)](./index.html)
[![Penyimpanan](https://img.shields.io/badge/Penyimpanan-Browser%20localStorage-38BDF8?style=for-the-badge)](./index.html)
[![Format Data](https://img.shields.io/badge/Sheets-CSV%20%26%20TSV%20Ready-10B981?style=for-the-badge)](./index.html)
[![Arsitektur](https://img.shields.io/badge/Single%20File-HTML%20%2B%20Tailwind%20%2B%20JS-1E3A8A?style=for-the-badge)](./index.html)

</div>

---

## Daftar Isi

1. [Tentang KeenVault](#1-tentang-keenvault)
2. [Identitas Visual, Nuansa "Keen", & Tema Navy](#2-identitas-visual-nuansa-keen--tema-navy)
3. [Fitur Lengkap Aplikasi](#3-fitur-lengkap-aplikasi)
4. [Struktur Navigasi & Alur Kerja Pengguna](#4-struktur-navigasi--alur-kerja-pengguna)
5. [Logika Perhitungan Saldo & Celengan](#5-logika-perhitungan-saldo--celengan)
6. [Integrasi Ekspor & Impor ke Google Sheets / Excel](#6-integrasi-ekspor--impor-ke-google-sheets--excel)
7. [Struktur Data & Penyimpanan Lokal (`localStorage`)](#7-struktur-data--penyimpanan-lokal-localstorage)
8. [Panduan Menjalankan & Penggunaan Harian](#8-panduan-menjalankan--penggunaan-harian)
9. [Kustomisasi & Pengembangan Lanjutan](#9-kustomisasi--pengembangan-lanjutan)
10. [Pemecahan Masalah (Troubleshooting)](#10-pemecahan-masalah-troubleshooting)
11. [Catatan Penutup & Kredit](#11-catatan-penutup--kredit)

---

## 1. Tentang KeenVault

**KeenVault** adalah aplikasi web pencatat keuangan pribadi dan celengan digital (*savings goals*) yang dirancang agar terasa ringan, fokus, tidak penuh iklan yang mengganggu, serta langsung bisa dipakai dari kondisi kosong (*clean start* `Rp0`) tanpa harus mengurus data contoh yang membingungkan.

Banyak aplikasi pencatat keuangan atau celengan di luar sana terasa terlalu ramai, menumpuk terlalu banyak menu tersembunyi, atau memaksakan akun cloud sejak detik pertama. **KeenVault** mengambil pendekatan sebaliknya:

* **Mulai dari Nol (`Rp0`):** Saat pertama kali dibuka, seluruh saldo, riwayat transaksi, dan daftar celengan berada dalam kondisi bersih (`Rp0` dan kosong), sehingga setiap angka yang muncul benar-benar berasal dari catatanmu sendiri.
* **Satu File Mandiri (`index.html`):** Seluruh tampilan, gaya visual, logika perhitungan, pengelolaan celengan, serta fitur ekspor/impor CSV dan Google Sheets sudah menyatu dalam satu berkas HTML modern.
* **Responsif Mobile & Desktop:** Nyaman dipakai satu tangan di layar HP dengan bilah navigasi bawah 4 menu, sekaligus tetap rapi saat dibuka di layar laptop atau desktop.
* **Sentuhan Personal "Keen":** Hadir dengan identitas hangat, kompas kecil sebagai simbol arah tujuan finansial, label **KeenVault**, dan kredit **made by pahrixski**.

---

## 2. Identitas Visual, Nuansa "Keen", & Tema Navy

### Logo & Simbol Identitas

Di bagian header **KeenVault**, terdapat dua elemen simbolik utama yang melambangkan arah dan ketajaman rencana keuangan:

```text
      .---.          +-------------------------------+
     /  ^  \         |  ★ VAULT  •  KeenVault        |
    |  / \  |        |  made by pahrixski            |
     \  v  /         +-------------------------------+
      '---'
     Kompas           Badge Keen & Identitas Kreator
```

* **Emblem Kompas:** Menggambarkan arah target tabungan dan kontrol arus kas agar langkah finansial tetap terukur.
* **Badge `★ Vault` & Label `KeenVault`:** Memberi karakter khas yang hangat namun tetap menjaga keterbacaan angka nominal tetap menjadi prioritas utama.
* **Kredit `made by pahrixski`:** Ditempatkan rapi di bawah nama **KeenVault** pada header serta di bagian footer sebagai identitas pembuat.

### Pergantian Tema Gelap & Terang Bernuansa Navy

Pergantian tema di pojok kanan atas menggunakan **tombol simbol tunggal** (ikon matahari saat berada di mode gelap, dan ikon bulan saat berada di mode terang) agar antarmuka tetap minimalis:

| Mode Tema | Nuansa Latar & Permukaan | Karakter Aksen | Cocok Untuk |
| :--- | :--- | :--- | :--- |
| **Dark Navy** *(Default)* | Biru dongker pekat (`#07101F` & `#0D1B32`) | Biru langit terang (`#38BDF8`), hijau emerald (`#34D399`), coral rose (`#FB7185`) | Penggunaan malam hari, ruang minim cahaya, tampilan kontras tinggi |
| **Light Navy** | Putih kebiruan bersih (`#F3F6FB` & `#FFFFFF`) dengan kartu hero navy gelap | Biru royal (`#1D4ED8` & `#1E3A8A`), hijau zamrud (`#059669`), merah mawar (`#E11D48`) | Penggunaan siang hari, layar terang di luar ruangan, tampilan dokumen bersih |

Pilihan tema otomatis tersimpan di `localStorage` (`keenvault_theme_v2`), sehingga saat halaman di-refresh atau dibuka kembali, tema yang kamu pilih tetap bertahan.

### Tipografi Angka (`tabular-nums`)

Semua nominal Rupiah (`Rp`), persentase progress celengan, estimasi hari, dan angka di tabel menggunakan properti `font-variant-numeric: tabular-nums`. Artinya, setiap digit angka memiliki lebar yang konsisten sehingga deretan nominal sejajar vertikal dengan rapi dan tidak "bergoyang" saat angka diperbarui.

---

## 3. Fitur Lengkap Aplikasi

### A. Ringkasan Keuangan (`Home`)

Halaman utama menyajikan gambaran cepat kondisi keuanganmu dalam empat kartu ringkasan:

1. **Total Saldo (Kas + Vault):** Menampilkan akumulasi bersih `Pemasukan - Pengeluaran`, disertai informasi **Kas aktif** di bawahnya.
2. **Celengan (KeenVault):** Menampilkan total dana yang sedang terkumpul di seluruh pos celengan serta jumlah celengan yang terdaftar.
3. **Pemasukan:** Menampilkan total dana masuk yang sudah dicatat.
4. **Pengeluaran:** Menampilkan total dana keluar yang sudah dicatat.

Selain empat kartu utama tersebut, halaman **Home** juga menyediakan:

* **Aksi Cepat:** Tombol pintas untuk langsung mencatat **+ Pengeluaran**, **+ Pemasukan**, membuka **Celengan**, atau masuk ke **Ekspor / Impor** (`Sheets`).
* **Ringkasan Celengan:** Cuplikan celengan yang sudah dibuat lengkap dengan progress bar dan tombol cepat untuk membuka detailnya.
* **Riwayat Transaksi Terbaru:** Daftar transaksi dengan filter instan (**Semua**, **Pemasukan**, **Pengeluaran**) serta tombol hapus transaksi.

### B. Fitur Celengan (`Celenganku`)

Modul **Celengan** dirancang mendukung alur pengelolaan target tabungan secara menyeluruh:

* **Tab Status (`Berlangsung` & `Tercapai`):**
  * **Berlangsung:** Menampilkan celengan yang dana terkumpulnya masih di bawah nominal target.
  * **Tercapai:** Menampilkan celengan yang dana terkumpulnya sudah mencapai atau melampaui target.
* **Pengurutan Fleksibel:** Urutkan daftar celengan berdasarkan **Nama Tabungan**, **Nominal Target**, atau **Progress**, dengan arah **Meningkat** maupun **Menurun**.
* **Kartu Celengan Visual:**
  * Nama tabungan dan tombol ikon lonceng pengingat di sudut kanan atas.
  * Area foto/cover celengan (mendukung upload gambar opsional maksimal `1MB`, atau tampil dengan ikon placeholder minimalis jika belum dipasang).
  * Nominal target, rencana pengisian (misalnya `Rp5.000 Perhari`, `Perminggu`, atau `Perbulan`), **lingkaran progress SVG (`%`)**, serta estimasi sisa waktu (`Hari Lagi` atau `Target Tercapai`).
* **Halaman Detail Celengan:**
  * Menampilkan foto cover besar, target, rencana pengisian, lingkaran progress, **Tanggal Dibuat**, dan **Estimasi**.
  * Kartu waktu pengingat (misalnya `12:00`) lengkap dengan saklar aktif/nonaktif (*toggle*).
  * Perbandingan **Terkumpul** (warna hijau) dan **Kekurangan** (warna merah/coral).
  * Tombol cepat **+ Setor Dana** dan **- Tarik Dana**, serta **Riwayat Setor & Tarik** berwaktu.
  * Tombol **Edit** dan **Hapus** di header detail.
* **Form Buat / Edit Celengan + Kalkulator Otomatis:**
  * Pilih frekuensi rencana pengisian: **Harian**, **Mingguan**, atau **Bulanan**.
  * Masukkan **Target Tabungan** dan **Nominal Pengisian** untuk melihat estimasi jumlah hari tercapai secara otomatis.
  * Fitur **Hitung Nominal**: masukkan jumlah hari yang kamu inginkan pada kolom `Hari`, lalu klik **Hitung Nominal** agar nominal pengisian per periode dihitung otomatis.

### C. Tambah Cepat (`Tambah`)

Halaman khusus untuk mencatat transaksi baru dengan cepat:

* Pilih jenis **Pengeluaran** atau **Pemasukan** (kategori otomatis menyesuaikan atau bisa dipilih bebas: *Makan & Jajan*, *Transportasi*, *Kebutuhan Harian*, *Hiburan*, *Gaji/Pemasukan*).
* Input nominal dengan format ribuan otomatis (`Rp`) serta tombol nominal cepat (`10rb`, `25rb`, `50rb`, `100rb`).
* Pilih tanggal transaksi dan tambahkan catatan singkat.
* Terdapat pula tombol cepat ke **Target Celengan** jika ingin membuat target tabungan baru.

### D. Catatan & Integrasi Sheets (`Sheets`)

Halaman ini menjadi pusat rekap data dan pertukaran data dengan **Google Sheets** maupun **Microsoft Excel**:

* **Download CSV (Sheets/Excel):** Mengunduh file `.csv` dengan UTF-8 BOM (`\uFEFF`) agar karakter dan tanda baca terbaca dengan baik.
* **Copy untuk Google Sheets:** Menyalin data dalam format **TSV (Tab-Separated Values)** ke clipboard sehingga bisa langsung di-paste ke sel Google Sheets dengan kolom terpisah rapi.
* **Import File CSV & Paste Data:** Mendukung upload file `.csv` / `.tsv` / `.txt` atau menempelkan teks langsung dari Google Sheets/CSV, dilengkapi **tabel pratinjau** sebelum data benar-benar dimasukkan ke aplikasi.
* **Daftar Lengkap Catatan:** Menampilkan gabungan riwayat transaksi dan posisi celengan dengan filter **Semua**, **Pemasukan**, **Pengeluaran**, dan **Celengan**.

### E. Reset Data Dua Langkah

Jika ingin membersihkan seluruh catatan dan mengembalikannya ke kondisi kosong (`Rp0`), gunakan tombol **Reset Data** di halaman **Home**. Prosesnya menggunakan **konfirmasi dua langkah** agar tidak terjadi penghapusan tidak sengaja.

---

## 4. Struktur Navigasi & Alur Kerja Pengguna

### Bilah Navigasi Bawah (4 Menu Utama)

```text
+-----------------------------------------------------------------------+
|  [ Home ]        [ Celengan ]        [ Tambah ]        [ Sheets ]     |
|  Ringkasan       Target & Detail     Input Cepat       CSV / Sheets   |
+-----------------------------------------------------------------------+
```

1. **Home:** Memantau total saldo, kas aktif, total celengan, pemasukan, pengeluaran, dan transaksi terbaru.
2. **Celengan:** Mengelola daftar celengan (`Berlangsung` / `Tercapai`), membuka detail celengan, setor/tarik dana, atau membuat/mengedit target.
3. **Tambah:** Mencatat pemasukan atau pengeluaran baru secara cepat.
4. **Sheets:** Mengekspor CSV, menyalin format TSV untuk Google Sheets, mengimpor file/teks CSV, dan melihat daftar lengkap catatan.

### Contoh Alur Harian yang Direkomendasikan

1. **Awal / Pagi Hari:** Buka **Celengan**, cek progress target tabunganmu, lalu setor dana sesuai rencana pengisian (`Harian` / `Mingguan` / `Bulanan`).
2. **Sepanjang Hari:** Setiap ada uang keluar atau masuk, buka **Tambah**, isi nominal, pilih kategori, tulis catatan singkat, dan simpan.
3. **Akhir Pekan / Akhir Bulan:** Buka **Sheets**, klik **Download CSV** atau **Copy untuk Google Sheets**, lalu arsipkan ke spreadsheet pribadimu.

---

## 5. Logika Perhitungan Saldo & Celengan

Agar angka keuangan tetap transparan dan mudah dipahami, **KeenVault** memakai aturan perhitungan berikut:

* **Total Pemasukan (`pemasukan`)** = Jumlah seluruh transaksi bertipe `income`.
* **Total Pengeluaran (`pengeluaran`)** = Jumlah seluruh transaksi bertipe `expense`.
* **Total Saldo Keseluruhan (`totalKeseluruhan`)** = `pemasukan - pengeluaran`.
* **Total Tabungan Celengan (`totalCelengan`)** = Jumlah `savedAmount` dari seluruh celengan yang ada.
* **Kas Aktif (`kasAktif`)** = `totalKeseluruhan - totalCelengan`.

> **Catatan penting saat menyetor ke Celengan:**
> Setoran ke celengan dialokasikan dari **Kas aktif** yang tersedia. Jika kas aktif belum mencukupi nominal setoran yang dimasukkan, aplikasi akan menampilkan pesan peringatan agar saldo tidak minus secara tidak sengaja. Sebaliknya, menarik dana dari celengan akan mengurangi `savedAmount` celengan tersebut dan mengembalikan porsi kas aktif.

---

## 6. Integrasi Ekspor & Impor ke Google Sheets / Excel

### Cara 1: Ekspor File CSV Lalu Import ke Google Sheets

1. Buka tab **Sheets** pada menu navigasi bawah.
2. Klik tombol **Download CSV (Sheets/Excel)**. File `keenvault-sheets-YYYY-MM-DD.csv` akan terunduh.
3. Buka **Google Sheets**, buat spreadsheet baru, lalu pilih menu **File** > **Import** > **Upload**.
4. Pilih file CSV yang baru diunduh, pastikan pemisah kolom terdeteksi dengan benar, lalu klik **Import data**.

### Cara 2: Salin Cepat (Copy-Paste Langsung ke Sel Sheets)

1. Buka tab **Sheets** dan klik **Copy untuk Google Sheets**.
2. Klik sel **A1** (atau sel tujuan) di **Google Sheets**.
3. Tekan **Paste** (`Ctrl + V` / `Cmd + V` di komputer, atau **Tempel** di HP). Data akan terpecah otomatis ke kolom:
   `Tanggal` | `Jenis` | `Kategori` | `Nama/Catatan` | `Nominal` | `Saldo/Celengan`.

### Cara 3: Impor Data CSV / Teks dari Sheets ke KeenVault

1. Di tab **Sheets**, klik **Import File CSV** untuk memilih berkas `.csv`/`.tsv`/`.txt`, **atau** tempelkan baris data langsung ke kotak teks pratinjau.
2. Periksa tabel pratinjau yang muncul untuk memastikan jumlah baris dan nominal sudah sesuai.
3. Klik **Impor ke Aplikasi** untuk memasukkan data ke penyimpanan lokal.

---

## 7. Struktur Data & Penyimpanan Lokal (`localStorage`)

**KeenVault** menyimpan data di browser menggunakan `localStorage` dengan kunci utama berikut:

* `keenvault_empty_v1` — Menyimpan objek data utama `{ transactions: [...], goals: [...] }`.
* `keenvault_theme_v2` — Menyimpan preferensi tema (`"dark-navy"` atau `"light-navy"`).

### Contoh Struktur Objek Data

```json
{
  "transactions": [
    {
      "id": "tx-1732820000000-ab12",
      "type": "income",
      "amount": 1500000,
      "category": "Gaji/Pemasukan",
      "date": "2026-11-29",
      "note": "Honor proyek mingguan"
    }
  ],
  "goals": [
    {
      "id": "goal-1732820100000-cd34",
      "name": "Dana Darurat Keen",
      "targetAmount": 1000000,
      "savedAmount": 150000,
      "planFrequency": "daily",
      "planAmount": 10000,
      "reminderTime": "12:00",
      "reminderEnabled": true,
      "imageData": "",
      "createdAt": "2026-11-29",
      "history": [
        {
          "mode": "deposit",
          "amount": 150000,
          "date": "2026-11-29",
          "timestampLabel": "29 Nov 2026 • 08.00"
        }
      ]
    }
  ]
}
```

---

## 8. Panduan Menjalankan & Penggunaan Harian

### Menjalankan Secara Lokal

1. Pastikan berkas `index.html` berada di folder proyekmu.
2. Klik dua kali `index.html` untuk membukanya langsung di browser (Chrome, Edge, Safari, Firefox, atau browser mobile).
3. Tidak memerlukan instalasi paket Node.js atau server backend untuk mulai mencatat keuangan.

### Tips Menjaga Data Tetap Aman

* Karena data tersimpan di `localStorage` browser pada perangkat yang sedang digunakan, lakukan **Download CSV** secara berkala jika kamu ingin memiliki cadangan file eksternal atau memindahkannya ke perangkat lain.
* Hindari menghapus *site data* / *storage* browser untuk domain/file lokal tersebut jika belum mengekspor cadangan.

---

## 9. Kustomisasi & Pengembangan Lanjutan

Jika kamu ingin mengembangkan **KeenVault** lebih jauh, berikut beberapa ide yang natural untuk ditambahkan:

* **Sinkronisasi Cloud / Database:** Menghubungkan `saveData()` dan `loadData()` ke layanan seperti Supabase atau REST API agar catatan tersinkronisasi lintas perangkat.
* **Notifikasi Browser Terjadwal:** Mengintegrasikan Notification API saat waktu pengingat celengan tiba (ketika tab terbuka atau melalui service worker/PWA).
* **Grafik Tren Bulanan:** Menambahkan visualisasi perbandingan pemasukan dan pengeluaran per bulan di tab **Home** atau **Sheets**.
* **Kategori Kustom:** Menambah opsi kategori pengeluaran atau pemasukan sesuai kebiasaan pribadimu.

---

## 10. Pemecahan Masalah (Troubleshooting)

* **Data hilang setelah membersihkan cache/storage browser:**
  `localStorage` berada di penyimpanan lokal browser. Gunakan fitur **Import File CSV** di tab **Sheets** bila kamu sudah menyimpan file ekspor sebelumnya.
* **Tombol setor ke celengan menampilkan pesan melebihi kas aktif:**
  Pastikan kamu sudah mencatat pemasukan yang cukup (dan belum habis terpakai pengeluaran atau celengan lain), atau gunakan tombol **Maks** untuk melihat batas kas aktif yang tersedia.
* **Karakter atau koma di CSV berantakan saat dibuka:**
  Gunakan tombol **Download CSV (Sheets/Excel)** bawaan karena sudah menyertakan UTF-8 BOM dan *escaping* tanda kutip otomatis. Untuk tempel langsung ke Google Sheets, gunakan **Copy untuk Google Sheets**.
* **Foto celengan gagal diunggah:**
  Pastikan ukuran file gambar tidak melebihi **1 MB** dan berformat gambar standar (`PNG`, `JPG`, `WEBP`, dll.).

---

## 11. Catatan Penutup & Kredit

Terima kasih telah menggunakan **KeenVault** sebagai ruang catatan keuangan dan celengan pribadimu. Semoga setiap rupiah yang dicatat dan setiap target celengan yang dirintis pelan-pelan mendekatkanmu pada tujuan finansial yang diinginkan.

<div align="center">

**KeenVault** — Pencatat Keuangan &amp; Celengan  
*made by pahrixski*

</div>
