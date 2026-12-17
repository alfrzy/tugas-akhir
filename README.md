# Tugas Akhir — Sistem Penilaian Esai Otomatis

Aplikasi web untuk ujian esai dengan penilaian otomatis berbasis **TF-IDF dan Cosine Similarity**. Dosen membuat mata kuliah dan ujian beserta kunci jawaban, mahasiswa mengerjakan soal esai secara online, lalu sistem menilai jawaban mahasiswa dengan membandingkan kemiripannya terhadap kunci jawaban. Proyek ini dibuat sebagai tugas akhir (skripsi) oleh Alifatur Al Farizi.

## Fitur

Aplikasi memiliki tiga role pengguna:

### Admin
- Mengelola daftar pengguna (termasuk menghapus pengguna).
- Mengelola mata kuliah: membuat mata kuliah dan menugaskan dosen pengampu (*assign tutor*).

### Dosen
- Mengelola mata kuliah yang diampu (tambah, ubah, hapus).
- Membuat dan mengelola ujian (*exam*) per mata kuliah, lengkap dengan soal esai, kunci jawaban, dan durasi pengerjaan.
- Melihat daftar mahasiswa peserta.
- Melihat hasil ujian per mahasiswa, termasuk rincian jawaban dan nilai tiap soal.
- Memverifikasi dan mempublikasikan nilai (*publish score*) setelah memeriksa hasil penilaian otomatis.

### Mahasiswa
- Melihat mata kuliah yang diikuti dan bergabung (*join*) ke mata kuliah yang tersedia.
- Mengerjakan ujian esai secara online dengan batas durasi.
- Melihat hasil ujian setelah nilai dipublikasikan dosen.

### Penilaian Otomatis
Saat mahasiswa mengumpulkan jawaban, sistem memproses teks jawaban dan kunci jawaban melalui tahapan NLP bahasa Indonesia:

1. **Preprocessing** — pembersihan teks.
2. **Tokenizing** unigram.
3. **Stopword removal** menggunakan Sastrawi (menghapus kata umum seperti "yang", "adalah", "di").
4. **Stemming** menggunakan Sastrawi (mengubah kata berimbuhan menjadi kata dasar).
5. **Pembobotan TF-IDF** dan perhitungan **Cosine Similarity** antara jawaban mahasiswa dan kunci jawaban.

Skor kemiripan (0–1) dikonversi menjadi nilai 0–100 per soal, lalu dirata-rata menjadi nilai total ujian. Rekam jejak perhitungan (*calculation log*) disimpan pada setiap jawaban sehingga proses penilaian dapat ditelusuri, dan dosen tetap dapat memverifikasi hasil sebelum nilai dipublikasikan.

## Teknologi

- **PHP 8.3+** dengan **Laravel 13**
- **Livewire 4** + **Flux** untuk antarmuka
- **Laravel Fortify** untuk autentikasi (termasuk two-factor authentication)
- **Sastrawi** untuk stemming dan stopword removal bahasa Indonesia
- **Tailwind CSS 4** + **Vite** untuk aset frontend
- **SQLite** sebagai database bawaan (dapat diganti MySQL lewat konfigurasi `.env`)

## Prasyarat

- PHP >= 8.3 beserta ekstensi yang dibutuhkan Laravel
- Composer
- Node.js dan npm

## Instalasi & Menjalankan

```bash
# 1. Clone repository
git clone https://github.com/alfrzy/tugas-akhir.git
cd tugas-akhir

# 2. Install dependensi dan siapkan aplikasi
composer install
cp .env.example .env
php artisan key:generate

# 3. Jalankan migrasi database
php artisan migrate

# 4. Install dan build aset frontend
npm install
npm run build

# 5. Jalankan server pengembangan
php artisan serve
```

Aplikasi dapat diakses di `http://localhost:8000`.

Untuk pengembangan dengan hot-reload aset, jalankan juga `npm run dev` di terminal terpisah, atau gunakan script bawaan:

```bash
composer run dev
```

> Catatan: secara bawaan `.env.example` menggunakan SQLite. Jika ingin memakai MySQL, ubah `DB_CONNECTION` menjadi `mysql` dan sesuaikan `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di file `.env`, lalu jalankan ulang `php artisan migrate`.

## Struktur Proyek

```
tugas-akhir/
├── app/
│   ├── Http/Controllers/
│   │   ├── Admin/          # Pengelolaan pengguna & mata kuliah
│   │   ├── Dosen/          # Mata kuliah, ujian, mahasiswa, hasil
│   │   ├── Mahasiswa/      # Ikut mata kuliah & pengerjaan ujian
│   │   └── Auth/           # Registrasi pengguna
│   ├── Livewire/           # Komponen Livewire
│   └── Models/             # User, Subject, Student, Exam, Question,
│                           # Submission, Answer
├── database/
│   ├── migrations/         # Skema tabel (users, subjects, exams,
│   │                       # questions, submissions, answers, dll.)
│   └── seeders/
├── resources/              # View Blade dan aset frontend
├── routes/
│   ├── web.php             # Route utama (admin, dosen, mahasiswa)
│   └── settings.php        # Route pengaturan akun
└── tests/                  # Pengujian (Pest)
```

## Catatan

- Role pengguna (`admin`, `dosen`, `mahasiswa`) disimpan pada tabel `users` dan ditegakkan melalui middleware pada setiap grup route.
- Logika inti penilaian otomatis (preprocessing, TF-IDF, dan Cosine Similarity) berada di `app/Http/Controllers/Mahasiswa/CourseController.php`.
- Nilai hasil penilaian otomatis bersifat awal: dosen memeriksa dan mempublikasikan nilai akhir melalui menu hasil ujian.
