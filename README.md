# Latihan Psikotes LPK Jepang

Latihan psikotes berbahasa Indonesia dalam satu file `index.html`. Tidak memakai CDN, server, atau proses build.

## Isi

| Bagian | Jumlah | Penilaian |
|---|---|---|
| Numerik | 15 soal | 2 poin per jawaban benar |
| Verbal | 15 soal | 2 poin per jawaban benar |
| Logika | 10 soal | 2 poin per jawaban benar |
| Deret Angka | 10 soal | 2 poin per jawaban benar |
| Kepribadian | 20 pernyataan, skala 1-4 | Profil persen, tidak masuk skor |
| Kraepelin | 90 detik, terpisah | Jumlah dijawab, benar, akurasi, kecepatan, stabilitas |

Kategori skor: 85-100 Sangat Baik, 70-84 Baik, 55-69 Cukup, di bawah 55 Perlu Latihan. Batas ini untuk latihan, bukan standar resmi LPK.

## Deploy ke GitHub Pages

### Lewat browser

1. Masuk ke GitHub, buka <https://github.com/new>.
2. Isi nama repo `psikotes-lpk`, pilih **Public**, lalu klik **Create repository**. (GitHub Pages untuk repo privat memerlukan paket berbayar.)
3. Klik **uploading an existing file**, unggah `index.html` dan `README.md`, lalu klik **Commit changes**.
4. Buka **Settings > Pages**.
5. Pada **Source** pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu sampai alamat situs muncul di halaman yang sama:
   `https://USERNAME.github.io/psikotes-lpk/`

### Lewat terminal

Buat dulu repo kosong `psikotes-lpk` di GitHub, lalu jalankan dari folder ini (ganti `USERNAME`):

```bash
git init -b main
git add index.html README.md
git commit -m "Latihan psikotes LPK"
git remote add origin https://github.com/USERNAME/psikotes-lpk.git
git push -u origin main
```

Lanjutkan dengan langkah 4 sampai 6 di atas.

### Memperbarui

Unggah ulang `index.html` atau `git push` perubahan. Jika tampilan lama masih muncul, muat ulang halaman tanpa cache.

## Mengubah soal

Buka `index.html` dan cari `const BANK`. Format tiap soal:

```js
["Pertanyaan", ["pilihan A", "pilihan B", "pilihan C", "pilihan D"], "B", "Pembahasan"]
```

Pernyataan kepribadian ada di `const PERNYATAAN`. Nilai `true` di akhir menandai pernyataan bernada kebalikan, yang nilainya dibalik saat dihitung. Jika susunan soal berubah, ganti juga `NAMA_SIMPAN` (misalnya menjadi `psikotes-lpk-v2`) agar progres lama tidak terbaca di soal baru.

## Penyimpanan data

Nama, jawaban, dan hasil hanya disimpan di `localStorage` browser peserta dan tidak dikirim ke mana pun. Karena itu, pengelola tidak menerima hasil peserta. Waktu tes tetap berjalan ketika halaman ditutup atau dimuat ulang.

Kunci jawaban ada di kode sumber halaman, jadi paket ini cocok untuk latihan, bukan seleksi resmi.
