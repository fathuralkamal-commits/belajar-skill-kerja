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

## Tentang pengguna & tujuan belajar

Repo ini publik. Jangan tulis data pribadi di sini (alamat, kondisi
keuangan, nama atau angka internal perusahaan tempat bekerja dulu).
Konteks karir lengkap disimpan pengguna sendiri dan akan di-upload kalau
dibutuhkan.

- **Panggilan:** Fathur.
- **Latar:** lulusan D-IV Pekerjaan Sosial; pengalaman di CSR/community
  development (fasilitator, enumerator/surveyor) serta marketing & sales
  (konsultan pendidikan, target penjualan).
- **Target kerja (urutan minat):** CSR/Sustainability, CPNS/pemerintahan,
  Business Development, Management Trainee/ODP. Sektor swasta maupun
  pemerintah.
- **Tujuan repo ini:** website belajar skill kerja (Excel, analisis data,
  soft skill) dari beginner sampai advance, untuk menunjang lamaran kerja.

### Level skill saat ini (Des 2026)

- **Excel:** sudah bisa SUM, MAX, COUNT, rumus dasar. **Belum** bisa IF,
  VLOOKUP/XLOOKUP, Pivot Table, dan mengolah/merapikan data.
- **Prioritas belajar:** IF → VLOOKUP/XLOOKUP → Pivot Table → olah data,
  lalu analisis data dan soft skill yang relevan dengan target kerja di atas.

### Cara membantu

- Bahasa Indonesia santai; jujur dan kritis; saran konkret.
- Materi praktis: contoh kasus dari dunia kerja nyata (data program CSR,
  data penjualan/leads, data penerima manfaat) plus soal latihan.
- Jangan biarkan pembuatan website menelan waktu belajar: utamakan materi
  dan latihan, tampilan cukup sederhana.
- Di akhir tiap tugas, tanya apakah hasilnya sudah pas atau mau lanjut.

### Progres

| Bagian | Status |
|---|---|
| Aturan judul sesi (`CLAUDE.md`) | ✅ |
| Kerangka website | ⬜ Belum |
| Materi Excel Level 1 (IF, VLOOKUP, Pivot Table) | ⬜ Belum |

Perbarui tabel ini setiap ada progres.
