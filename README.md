# Eksperimen Operasi Dasar pada Sinyal dan Citra

## 1. Identitas Mahasiswa
* **Nama:** Adam Rizqi Aghnisyahputra
* **Mata Kuliah:** Pengolahan Sinyal Digital

---

## 2. Deskripsi Singkat Project
Project ini merupakan eksperimen berbasis Python untuk mengimplementasikan dan menganalisis operasi dasar pada sinyal 1D (diskrit) dan citra 2D. Fokus utama dari proyek ini adalah memahami bagaimana operasi sederhana seperti penjumlahan, penggeseran, dan amplifikasi mendasari konsep pemrosesan yang lebih besar, seperti prinsip superposisi dan pengujian sistem linier (homogenitas dan additivitas). Proyek ini diselesaikan untuk memenuhi tugas individu mata kuliah Pengolahan Sinyal Digital.

---

## 3. Library yang Digunakan
Proyek ini dibangun menggunakan ekosistem Python dengan beberapa pustaka utama berikut:
* **NumPy:** Untuk manipulasi array multidimensi dan komputasi numerik sinyal/citra.
* **Matplotlib:** Untuk visualisasi plot sinyal diskrit, penampilan citra, dan grafik histogram.
* **OpenCV (opencv-python):** Untuk membaca, melakukan operasi matriks (clipping/translasi), dan pemrosesan citra 2D.

---

## 4. Cara Menjalankan Notebook
Anda dapat menjalankan file eksperimen ini di lingkungan lokal atau menggunakan platform berbasis cloud seperti Google Colab.

### Opsi A: Menggunakan Google Colab (Rekomendasi)
1. Unggah file `notebook/operasi_sinyal_citra.ipynb` ke Google Drive Anda.
2. Buka file tersebut menggunakan **Google Colab**.
3. Pastikan Anda mengunggah sampel citra Anda ke direktori kerja Colab dengan nama `image.jpg` (atau sesuaikan jalur *path* gambar di dalam kode).
4. Pilih menu **Runtime > Run all** untuk mengeksekusi seluruh sel kode.

### Opsi B: Menggunakan Environment Lokal
1. *Clone* repositori ini ke komputer Anda:
   ```bash
   git clone [https://github.com/DUMPREEZ73254/operasi---dasar---sinyal---citra-.git]
   cd operasi-dasar-sinyal-citra

##  5. Struktur Folder Project
Struktur direktori diatur secara modular sebagai berikut:

operasi-dasar-sinyal-citra/
├── notebook/
│   └── operasi_sinyal_citra.ipynb   # File notebook eksperimen utama
├── images/
│   └── citra_yang_digunakan.jpg     # Sampel citra untuk eksperimen 2D
├── report/
│   └── laporan.pdf                  # Laporan teknis formal (Max 8 halaman)
├── README.md                        # Dokumentasi utama proyek
└── requirements.txt                 # Daftar dependencies library Python

## 6. Ringkasan Hasil Eksperimen

### A: Operasi pada Sinyal 1D
Penjumlahan: Menggabungkan sinyal sinus x1[n] dengan unit step x2[n] menghasilkan efek DC offset, di mana amplitudo sinyal terangkat sebesar +1 unit mulai dari indeks n ⪰ 5.

Penggeseran (Time Shifting): Nilai k positif (k=4) berhasil menunda sinyal (delay / geser ke kanan), sedangkan k negatif (k=-3) mempercepat sinyal (advance / geser ke kiri).

Amplifikasi: Pengali skalar α > 1$ menguatkan amplitudo, 0 < α < 1$ melemahkan amplitudo, dan α = -1 membalik fase sinyal secara vertikal (180º).

### B: Operasi pada Citra 2D
Penjumlahan Citra: Menjumlahkan dua matriks citra meningkatkan kecerahan (brightness). Metode clipping OpenCV memotong nilai >255 menjadi jenuh (putih polos), sedangkan metode normalisasi mempertahankan detail dengan memetakan ulang skala piksel secara proporsional.

Penggeseran (Translasi): Menggeser posisi koordinat objek di dalam frame gambar dan memunculkan area kosong berwarna hitam homogen di area yang ditinggalkan.

Amplifikasi Citra: Mengalikan piksel dengan konstanta $\alpha$ mengubah kontras dan kecerahan secara simultan, yang dibuktikan secara visual lewat perenggangan grafik histogram citra.

### C: Uji Sistem Linier
Sistem T1(x) = 2x terbukti memenuhi sifat Homogenitas dan Additivitas, sehingga dikategorikan sebagai Sistem Linier.

Sistem T2(x) = x^2 terbukti gagal memenuhi kedua sifat tersebut karena memunculkan komponen kuadratik, sehingga dikategorikan sebagai Sistem Non-Linier

## 7. Kesimpulan Singkat
Operasi dasar pemrosesan seperti penjumlahan, penggeseran, dan amplifikasi bukan sekadar manipulasi matematis sederhana, melainkan pilar utama dalam membangun sistem pengolahan sinyal digital yang lebih kompleks. Pengujian linearitas membuktikan bahwa kepatuhan terhadap prinsip superposisi sangat penting agar suatu sistem dapat diprediksi perilakunya, bersifat komutatif saat dihubungkan secara cascade, serta tidak menimbulkan distorsi frekuensi baru yang tidak diinginkan dalam aplikasi dunia nyata.