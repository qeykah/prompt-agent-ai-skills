# Konteks dan Brief

Konteks yang cukup membuat agent berhenti menebak. Konteks yang berlebihan membuat perintah sulit dibaca. Berikan yang relevan saja.

## Konteks yang biasanya dibutuhkan

- Latar singkat: ini untuk apa dan kenapa dibuat.
- Penerima hasil dan tingkat pengetahuannya.
- Contoh yang disukai dan contoh yang dihindari.
- Data sumber yang boleh dipakai.
- Batasan merek, gaya, waktu, dan biaya.
- Keputusan yang sudah final dan tidak perlu dibahas ulang.

## Konteks yang tidak boleh dikirim

- Kata sandi dan kode sekali pakai.
- Kunci akses layanan.
- Data pembayaran lengkap.
- Dokumen identitas yang tidak relevan dengan tugas.
- Data pribadi orang lain tanpa izin.

Bila tugas membutuhkan login, gunakan jalur aman resmi. Agent tidak meminta rahasia lewat chat.

## Brief satu halaman

Brief yang baik menjawab tujuh pertanyaan:

1. Apa yang dibuat.
2. Untuk siapa.
3. Kenapa dibuat.
4. Apa saja yang wajib ada.
5. Apa yang dilarang.
6. Bagaimana bentuk hasilnya.
7. Bagaimana keberhasilan dinilai.

Gunakan `template/template-brief-tugas.md` agar tidak ada yang terlewat.

## Asumsi dinyatakan terbuka

Bila sebagian konteks belum diketahui, agent menuliskan asumsinya di awal laporan. Asumsi yang terlihat bisa dikoreksi. Asumsi yang disembunyikan menjadi kesalahan di akhir.

## Memperbarui konteks

Bila keputusan berubah di tengah jalan, nyatakan perubahan itu secara eksplisit: mana yang diganti, mana yang tetap. Jangan berharap agent menebak dari nada percakapan.
