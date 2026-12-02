# CLAUDE.md

Panduan untuk Claude saat bekerja di repository ini.

## Proyek

Website belajar skill kerja: Excel, analisis data, CSR & soft skill, dari beginner hingga advance.
Prototype saat ini berupa satu file `index.html` (HTML + CSS + JS tanpa build step).

## Aturan setiap sesi (wajib)

Di awal setiap sesi, begitu tugasnya jelas:

1. **Ganti judul sesi** dengan `set_session_title` (MCP `claude-code-remote`) dengan format
   `(jenis) Judul singkat` dalam Bahasa Indonesia, agar daftar sesi rapi dan seragam. `jenis` adalah
   label jenis pekerjaan utama (sama dengan salah satu label di langkah 3). Contoh:
   - `(prototype) Website Belajar Skill Kerja dalam HTML`
   - `(dokumentasi) Rekap progres karir`
   - `(setup) Tanda status dan label tugas`
   Taruh kata terpenting di awal judul karena judul panjang terpotong di sidebar.
2. **Tanda status di depan judul**, diperbarui dengan `set_session_title`:
   - `🟡` = masih proses. Pasang di awal sesi dan setiap kali mulai mengerjakan permintaan baru.
   - `✅` = sudah selesai / resolve. Ganti di akhir giliran setelah permintaan selesai dikerjakan,
     di-commit dan di-push, dan tidak ada pekerjaan yang masih berjalan.
   Contoh: `🟡 (prototype) Website Belajar Skill Kerja dalam HTML` → `✅ (prototype) Website Belajar Skill Kerja dalam HTML`.
3. **Beri label sesi** dengan `set_session_tags`. Selalu sertakan `belajar-skill-kerja`, ditambah
   label jenis pekerjaan, misalnya `prototype`, `frontend`, `html`, `konten`, `bugfix`, `dokumentasi`.
4. Jika tugas berubah arah di tengah sesi, perbarui judul dan label agar tetap sesuai.

## Bahasa

Gunakan Bahasa Indonesia untuk balasan, isi website, dan pesan commit.
