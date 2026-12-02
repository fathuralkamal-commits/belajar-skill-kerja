# CLAUDE.md

Panduan untuk Claude saat bekerja di repository ini.

## Proyek

Website belajar skill kerja: Excel, analisis data, CSR & soft skill, dari beginner hingga advance.
Prototype saat ini berupa satu file `index.html` (HTML + CSS + JS tanpa build step).

## Aturan setiap sesi (wajib)

Di awal setiap sesi, begitu tugasnya jelas:

1. **Ganti judul sesi** dengan `set_session_title` (MCP `claude-code-remote`) menjadi judul singkat
   berbahasa Indonesia yang menggambarkan tugasnya, misalnya `Prototype website Belajar Skill Kerja (HTML)`.
2. **Beri label sesi** dengan `set_session_tags`. Selalu sertakan `belajar-skill-kerja`, ditambah
   label jenis pekerjaan, misalnya `prototype`, `frontend`, `html`, `konten`, `bugfix`, `dokumentasi`.
3. Jika tugas berubah arah di tengah sesi, perbarui judul dan label agar tetap sesuai.

## Bahasa

Gunakan Bahasa Indonesia untuk balasan, isi website, dan pesan commit.
