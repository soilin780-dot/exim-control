# EXIM Control — Monitoring Kegiatan Harian REALTIME

Aplikasi web untuk pencatatan kegiatan harian pegawai dan pemantauan pengisian oleh administrator.

## Aplikasi aktif
- **Buka aplikasi:** https://vpulphkwelragaduavek.supabase.co/functions/v1/exim-app
- **Endpoint kesehatan:** https://vpulphkwelragaduavek.supabase.co/functions/v1/exim-app/_health

## Akun dan peran
| Nama | Email | Peran |
|---|---|---|
| Idris | idris@ptsheeloil.com | ADMIN |
| Desnita | customofficer@ptsheeloil.com | PEGAWAI |
| Syukri | syukri@ptsheeloil.com | PEGAWAI |
| Jessica | jessica@ptsheeloil.com | PEGAWAI |

Password setiap akun bersifat pribadi dan tidak ditulis di source code. Jika password tidak diketahui, gunakan **Lupa password?** di halaman login.

## Alur penggunaan
1. Pegawai login dengan email dan password akun masing-masing.
2. Pegawai mengisi tanggal, kegiatan, target/output, realisasi, status, serta kendala/tindak lanjut.
3. Data disimpan di Supabase dan tetap tersedia setelah browser ditutup.
4. Idris sebagai admin dapat melihat seluruh laporan serta status **Sudah diisi / Belum diisi** untuk tanggal yang dipilih.
5. Perubahan dikirim ke layar pengguna melalui Supabase Realtime.
6. Riwayat dapat difilter, diedit sesuai hak akses, diekspor ke CSV/JSON, dan dicetak menjadi PDF.

## Format laporan
- B. MONITORING KEGIATAN DAN REALISASI HARIAN
- C. STANDAR KOLABORASI TIM
- D. EVALUASI
- Pengesahan: Disusun oleh, Diperiksa oleh, Disetujui oleh.

## Struktur teknis
- `index.html`: antarmuka aplikasi.
- `database/setup.sql`: baseline tabel, trigger, grants, dan kebijakan RLS.
- `public.profiles`: pemetaan akun Auth ke nama dan peran.
- `public.monitoring_kegiatan`: catatan harian, unik per tanggal dan nama.
- `private.is_admin()`: pemeriksaan peran admin yang tidak diekspos melalui Data API.
- Supabase Edge Function menyajikan aplikasi agar tidak bergantung pada GitHub Pages.

## Keamanan
Pegawai hanya dapat membaca dan mengubah catatannya sendiri. Admin dapat melihat dan mengelola catatan seluruh anggota. Jangan pernah menaruh service-role key atau password pengguna di file HTML.
