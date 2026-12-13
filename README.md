# Latihan TPA OTO Bappenas

Aplikasi latihan Tes Potensi Akademik (TPA) bergaya OTO Bappenas: 250 soal
(verbal 90, kuantitatif 100, penalaran 60) lengkap dengan kunci dan pembahasan.

## Fitur
- Simulasi penuh berwaktu: Verbal 90 mnt → Kuantitatif 90 mnt → Penalaran 50 mnt
- Latihan per subtes atau per bagian (sinonim, deret, penalaran analitis, dll.)
- Mode belajar (kunci & pembahasan langsung muncul), acak urutan soal
- Tandai ragu-ragu, navigasi nomor soal, pintasan keyboard (A–E, ← →, R)
- Hasil per bagian, pembahasan, riwayat, dan ulangi soal yang salah

Semua data latihan tersimpan di browser pengguna (localStorage); tidak ada server.

## Menjalankan
Buka `index.html` lewat server statis apa pun, misalnya:

```bash
python3 -m http.server 8000
```

Atau aktifkan **GitHub Pages**: Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Catatan
Soal dan pembahasan berasal dari buku simulasi TPA OTO Bappenas dan hanya untuk
keperluan latihan pribadi. Kunci soal Penalaran no. 58 di buku sumber tidak
konsisten; aplikasi menampilkan catatan pada soal tersebut.
