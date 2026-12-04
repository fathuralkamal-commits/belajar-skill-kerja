# Panduan untuk Claude

## Aturan wajib di awal SETIAP sesi

Langkah ini dikerjakan paling pertama, sebelum mulai mengerjakan tugas.

1. **Ganti judul sesi** dengan tool `set_session_title` (MCP `claude-code-remote`)
   ke format:

   ```
   <tanda status> (<label>) <judul tugas>
   ```

2. **Beri label sesi** dengan `set_session_tags`. Selalu sertakan
   `belajar-skill-kerja`, ditambah label jenis pekerjaan (misalnya `excel`,
   `konten`, `frontend`, `dokumentasi`).
3. Setelah semua pekerjaan selesai, ganti tanda 🟡 menjadi ✅ tanpa menunggu
   diminta. Kalau ada perubahan file di repo, pastikan sudah di-commit dan
   di-push dulu. Untuk sesi tanpa perubahan repo (misalnya menyusun CV atau
   surat lamaran), ganti ke ✅ begitu hasilnya sudah diserahkan.
4. Kalau sesi berlanjut dengan pekerjaan baru setelah ✅, kembalikan ke 🟡.
   Kalau tugas berubah arah, perbarui judul dan label.
5. **Sesi di-hold (ditunda):** kalau pengguna minta sesi di-hold, ganti judul
   menjadi `🟡 HOLD — <judul asli>` dan tambahkan tag `hold` dan `kuning`.
   Saat dilanjutkan, hapus awalan `🟡 HOLD — ` serta tag `hold` dan `kuning`.

**Tanda status** (di kiri judul):

| Tanda | Arti |
|-------|------|
| 🟡 | Masih proses |
| ✅ | Sudah selesai / resolve |

**Label** (tepat di sebelah tanda status, sebelum judul; pilih yang paling sesuai):

| Label | Dipakai untuk |
|-------|---------------|
| (fitur) | Halaman, komponen, atau kemampuan baru |
| (prototype) | Prototype website |
| (bug) | Memperbaiki sesuatu yang rusak |
| (konten) | Menambah atau mengubah materi belajar |
| (desain) | Tampilan, gaya, tata letak |
| (refactor) | Merapikan kode tanpa mengubah perilaku |
| (dokumentasi) | README, panduan, catatan |
| (setup) | Konfigurasi, tooling, aturan kerja |
| (lamaran) | CV, surat lamaran, email lamaran, persiapan wawancara |

Contoh:

- `🟡 (konten) Materi dasar Excel interaktif`
- `✅ (bug) Tombol navigasi tidak bisa diklik`

Taruh kata terpenting di awal judul karena judul panjang terpotong di sidebar.

> Catatan: file ini harus ada di branch `main`. Sesi baru selalu mulai dari
> `main`, jadi aturan yang hanya ada di branch lain tidak akan terbaca.

## Bahasa

Gunakan Bahasa Indonesia untuk balasan, isi materi, dan pesan commit.

## Tentang pengguna & tujuan belajar

Repo ini publik. Jangan tulis data pribadi di sini (alamat, kondisi
keuangan, nama atau angka internal perusahaan tempat bekerja dulu).

- **Panggilan:** Fathur.
- **Latar:** lulusan D-IV Pekerjaan Sosial; pengalaman di CSR/community
  development (fasilitator, enumerator/surveyor) serta marketing & sales
  (konsultan pendidikan, target penjualan).
- **Target kerja (urutan minat):** CSR/Sustainability, CPNS/pemerintahan,
  Business Development, Management Trainee/ODP.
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
- Utamakan materi dan latihan.
- Di akhir tiap tugas, tanya apakah hasilnya sudah pas atau mau lanjut.

## Struktur repo

- `index.html` — prototype website (satu file HTML + CSS + JS, tanpa build step).
- `belajar-pribadi/` — materi interaktif untuk belajar pribadi, terpisah
  dari prototype website.
- `cpns-tracker/` — web app pelacak persiapan SKD CPNS.

Semua pekerjaan disimpan di `main`. Setelah pekerjaan di branch sesi selesai,
buat pull request ke `main` supaya sesi berikutnya bisa melihatnya.

### Progres

| Bagian | Status |
|---|---|
| Aturan judul sesi (`CLAUDE.md`) | ✅ (sudah di `main`) |
| Prototype website (`index.html`) | ✅ |
| Pelacak persiapan SKD CPNS (`cpns-tracker/index.html`) | ✅ (versi awal) |
| Materi Excel Dasar interaktif (`belajar-pribadi/excel-dasar.html`) | ✅ |
| Materi Excel Level 2 (VLOOKUP/XLOOKUP, Pivot Table) | ⬜ Belum |

Perbarui tabel ini setiap ada progres.
