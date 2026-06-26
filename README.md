# UAS_PemrogramanMobile_smt4
## Nama: Novellysna Nurziska
## Nim: 312410131
## Kelas: I241A

## Link ClickUp: https://app.clickup.com/90181887809/v/l/6-901817836509-1

# 📱 Alur Antarmuka Aplikasi (UI Walkthrough) - PinkNotes

Berikut adalah penjelasan logika fitur dan visualisasi antarmuka aplikasi **PinkNotes** dari awal hingga integrasi fitur kecerdasan buatan (AI):

---

### 1. Splash Screen & Progres Data
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 48" src="https://github.com/user-attachments/assets/58d12af9-23f6-4367-9044-7e6df47fd448" />

* **Deskripsi UI**: Tampilan pembuka (*Splash Screen*) minimalis bernuansa merah muda yang memuat logo resmi PinkNotes serta indikator *loading bar* di bagian bawah. Tampilan ini berfungsi untuk menginisialisasi komponen aplikasi sebelum masuk ke menu utama.

---

### 2. Halaman Onboarding
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 49" src="https://github.com/user-attachments/assets/32ad5798-ce75-438b-a594-da93b856676c" />

* **Deskripsi UI**: Halaman pengenalan awal (*Onboarding*) yang menjelaskan fungsi dasar aplikasi kepada pengguna baru. Dilengkapi dengan ilustrasi tumpukan catatan berwarna-warni dan tombol **"Next"** untuk melanjutkan alur aplikasi.

---

### 3. Permintaan Izin Akses Lokasi (Permission Pop-up)
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 50" src="https://github.com/user-attachments/assets/4ad87069-8349-4bee-b5cc-13f67d67deb5" />

* **Deskripsi UI**: Dialog sistem Android yang meminta persetujuan pengguna untuk memberikan izin akses lokasi perangkat (*location permission*). Fitur ini wajib diizinkan agar aplikasi dapat menjalankan modul deteksi wilayah secara *real-time*.

---

### 4. Halaman Utama (Main Dashboard) & Toast Lokasi
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 50 (1)" src="https://github.com/user-attachments/assets/d74e2cff-3779-4bf2-ac3d-a80cb43f74cb" />

* **Deskripsi UI**: Dasbor utama yang menampilkan daftar catatan yang telah tersimpan dalam bentuk *card view*.
* **Fitur Lokasi**: Pada bagian header, sistem secara dinamis menampilkan logo daerah dan teks sapaan personal berbasis geolokasi, misalnya: *"Halo!!! Selamat datang warga Kecamatan Tambun Selatan!"*. Terdapat pula notifikasi *Toast* di bagian bawah bertuliskan *"Izin lokasi diberikan!"*.

---

### 5. Form Tambah Catatan Baru
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 51" src="https://github.com/user-attachments/assets/d4be657f-12f8-4f7b-a59d-b0336feb5e5a" />

* **Deskripsi UI**: Lembar kerja kosong saat pengguna menekan tombol "+" untuk membuat catatan baru. Pada bagian bawah form isi catatan, sistem mendeteksi dan mengunci lokasi pembuatan dokumen saat itu (contoh: *"Lokasi Anda: Kecamatan Tambun Selatan"*). Di atas kolom konten, tersedia tombol khusus berwarna merah muda bertuliskan **"Buat Judul Otomatis"**.

---

### 6. Input Konten Catatan
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 51 (1)" src="https://github.com/user-attachments/assets/195b9da9-7037-40d4-a2c7-88b36df52025" />

* **Deskripsi UI**: Kondisi ketika pengguna telah mengetikkan isi pemikiran atau teks catatan yang panjang ke dalam kolom *body text* (pada contoh: artikel mengenai analisis Interaksi Manusia dan Komputer), namun kolom **"Judul Catatan"** masih dikosongkan.

---

### 7. Hasil Pembuatan Judul Otomatis via Google Gemini AI
<img width="739" height="1600" alt="WhatsApp Image 2026-06-26 at 12 14 52" src="https://github.com/user-attachments/assets/9d34c094-2d0d-4df6-b87e-cac94bc9423a" />

* **Deskripsi UI**: Setelah tombol **"Buat Judul Otomatis"** ditekan, aplikasi mengirimkan teks konten tersebut ke backend Flask lokal untuk dianalisis oleh model bahasa Google Gemini AI.
* **Hasil Akhir**: Hanya dalam hitungan detik, kolom judul terisi secara otomatis dengan ringkasan yang sangat relevan, yaitu *"Analisis Faktor Manusia dalam Aplikasi"*. Proses sukses ini ditandai dengan munculnya notifikasi *Toast* hijau bertuliskan **"Judul otomatis berhasil dibuat!"**.

---

## 💡 Alur Integrasi Sistem (Cara Kerja)

1. **Frontend (Android)** menangkap teks dari form input catatan panjang saat tombol ditekan.
2. **Data Teks** dikirim via HTTP POST request ke endpoint backend lokal (`http://192.168.100.14:5055/generate-title`).
3. **Backend (Flask)** memproses kiriman tersebut menggunakan SDK Google GenAI dengan API Key yang tersimpan aman di berkas `.env`.
4. **Respon String** berupa judul ringkas dikembalikan ke Android Studio untuk langsung diset ke komponen `EditText` judul secara *real-time*.
