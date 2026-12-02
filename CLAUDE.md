# Panduan untuk Claude

## Format judul sesi

Setiap judul sesi wajib memakai format:

```
<tanda status> (<label>) <judul tugas>
```

**Tanda status** (di kiri judul):

| Tanda | Arti |
|-------|------|
| 🟡 | Masih proses |
| ✅ | Sudah selesai |

**Label** (tepat di sebelah tanda status, sebelum judul; pilih yang paling sesuai):

| Label | Dipakai untuk |
|-------|---------------|
| (fitur) | Halaman, komponen, atau kemampuan baru |
| (bug) | Memperbaiki sesuatu yang rusak |
| (konten) | Menambah atau mengubah materi belajar |
| (desain) | Tampilan, gaya, tata letak |
| (refactor) | Merapikan kode tanpa mengubah perilaku |
| (dokumentasi) | README, panduan, catatan |
| (setup) | Konfigurasi, tooling, aturan kerja |

Contoh:

- `🟡 (fitur) Halaman materi Excel level 1`
- `✅ (bug) Tombol navigasi tidak bisa diklik`

Aturan:

1. Di awal sesi, ganti judul sesi ke format di atas dengan tanda 🟡
   (pakai tool `set_session_title`).
2. Setelah semua pekerjaan sesi selesai (sudah di-commit dan di-push),
   ganti tanda 🟡 menjadi ✅.
3. Kalau sesi berlanjut dengan pekerjaan baru setelah ✅, kembalikan ke 🟡.
