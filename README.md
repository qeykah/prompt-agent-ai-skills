# Skills Prompt Agent AI

Kumpulan panduan berbahasa Indonesia untuk memberi perintah yang jelas kepada agent AI, membagi tugas besar menjadi langkah kecil, memeriksa hasil dengan jujur, dan menjaga batas persetujuan manusia.

Repo ini dibuat untuk dipakai ulang. Isinya orisinal, tidak memuat data pribadi, dan tidak meminta rahasia lewat chat.

## Untuk siapa

- Pengguna yang ingin hasil agent AI lebih rapi dan bisa diperiksa.
- Pembuat konten, pengelola website, developer, dan pemilik usaha kecil.
- Tim yang ingin format perintah dan laporan yang sama.

## Cara pakai cepat

1. Baca `SKILL.md` lalu tempel isinya ke agent AI sebagai aturan kerja.
2. Isi brief memakai `template/template-brief-tugas.md`.
3. Pilih prompt dari `prompt/prompt-siap-tempel.md` atau buat sendiri dari `template/template-prompt-umum.md`.
4. Periksa hasil memakai `qc/checklist-qc.md`.
5. Minta laporan memakai `template/template-laporan-hasil.md`.

## Struktur repo

- `SKILL.md` aturan siap tempel agar agent otomatis memakai metode ini.
- `panduan/` penjelasan prinsip satu per satu.
- `template/` format kosong siap isi.
- `contoh/` contoh tugas nyata yang sudah terisi.
- `prompt/` kumpulan prompt siap tempel.
- `qc/` daftar periksa mutu dan format status jujur.
- `seo/` lima teknik SEO untuk tugas konten dan website.

## Prinsip utama

1. Perintah jelas mengalahkan perintah panjang.
2. Tugas besar dibagi menjadi tugas kecil yang bisa diuji.
3. Konteks cukup, tetapi rahasia tidak pernah dikirim lewat chat.
4. Keputusan berbiaya, publikasi, deploy, akun, penghapusan data, dan komunikasi eksternal menunggu persetujuan manusia.
5. Hasil diperiksa dengan bukti, bukan perasaan.
6. Status dilaporkan jujur: sudah dilakukan, sudah diuji, belum diuji, rencana, atau membutuhkan persetujuan.

## Aturan keamanan singkat

- Jangan kirim kata sandi, kode sekali pakai, kunci akses, atau data pembayaran lewat chat.
- Gunakan jalur aman resmi bila sebuah layanan memang membutuhkan login.
- Jangan mengarang alamat, nomor, harga, jadwal, atau bukti.
- Bila data belum tersedia, tulis belum diketahui dan sebut cara memeriksanya.

## Lisensi pemakaian

Gunakan, ubah, dan sesuaikan isi repo ini untuk kebutuhanmu. Tetap periksa hasil akhir sebelum diterbitkan atau dipakai mengambil keputusan penting.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk template prompt memilih library animasi secara tepat.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
