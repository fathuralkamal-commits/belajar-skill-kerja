# Aturan kerja untuk Claude

## Menandai sesi yang di-hold
Setiap kali pengguna meminta sebuah sesi di-hold (ditunda), Claude wajib:
1. Mengganti judul sesi dengan awalan `🟡 HOLD — ` diikuti judul aslinya.
2. Menambahkan tag `hold` dan `kuning` pada sesi tersebut.

Saat pekerjaan dilanjutkan lagi, hapus awalan `🟡 HOLD — ` dari judul serta tag `hold` dan `kuning`.
Aturan ini berlaku untuk semua sesi.
