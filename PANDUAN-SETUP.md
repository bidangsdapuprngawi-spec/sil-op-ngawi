# Panduan Setup SIL-OP Mandiri

Sistem Informasi Laporan
Kegiatan Operasi dan Pemeliharaan Jaringan Irigasi
Dinas Pekerjaan Umum dan Penataan Ruang Kabupaten Ngawi

## Isi Paket
- `index.html` : aplikasi lengkap satu file, tanpa ketergantungan CDN.
- `PANDUAN-SETUP.md` : panduan ini.
- `Logo-Ngawi.png` : logo Kabupaten Ngawi, sudah termasuk dan harus tetap satu folder dengan `index.html`.

## 1. Menjalankan Aplikasi
1. Simpan `index.html` di folder khusus.
2. Buka file tersebut di browser, atau upload ke hosting statis seperti GitHub Pages atau Netlify.
3. Saat pertama dibuka, buat **Admin Pertama**.
4. Pengguna lain kemudian memakai menu **Daftar**. Role awal selalu User.
5. Admin dapat mengubah role menjadi Verifikator atau Admin dari menu Manajemen User.

Aplikasi tetap berjalan dalam mode lokal tanpa Telegram. Data dan foto terkompres disimpan di IndexedDB browser perangkat tersebut.

## 2. Membuat Bot Telegram
1. Buka Telegram, cari **@BotFather**.
2. Kirim `/newbot`, ikuti perintahnya, lalu simpan **BOT_TOKEN**.
3. Buat channel baru dan pastikan bersifat **pribadi/private**.
4. Tambahkan bot sebagai **Administrator** channel.
5. Berikan izin **Post Messages**, **Edit Messages**, dan **Delete Messages**.

## 3. Mendapatkan CHANNEL_ID
1. Pastikan bot sudah menjadi admin channel.
2. Kirim satu pesan percobaan ke channel.
3. Buka alamat berikut di browser, ganti bagian token dengan token bot Anda:

   `https://api.telegram.org/bot<BOT_TOKEN>/getUpdates`

4. Cari bagian `channel_post`, lalu `chat`, lalu `id`.
5. Nilai CHANNEL_ID biasanya diawali `-100`, contoh `-1001234567890`.
6. Bila hasil kosong, kirim pesan baru ke channel setelah bot menjadi admin, lalu ulangi.

## 4. Menghubungkan Aplikasi ke Telegram
1. Login sebagai Admin.
2. Buka menu **Pengaturan Telegram**.
3. Isi BOT_TOKEN dan CHANNEL_ID.
4. Klik **Simpan Pengaturan**, lalu **Tes Koneksi**.
5. Klik **Sinkronisasi Sekarang**.
6. Buat satu laporan uji dengan Foto 100%, lalu periksa foto dan pesan data masuk ke channel pribadi.

Setiap data dikirim dengan penanda:
- `#SILOP_USERS`
- `#SILOP_LAPORAN`
- `#SILOP_BERITA`
- `#SILOP_INFORMASI`
- `#SILOP_PESAN`
- `#SILOP_ARSIP_PESAN`
- `#SILOP_NOTIFIKASI`

Foto dikirim memakai `sendPhoto`, dan `file_id` Telegram disimpan pada record.

## 5. Keamanan
- BOT_TOKEN hanya disimpan di browser perangkat yang mengatur Telegram.
- Jangan bagikan BOT_TOKEN kepada pengguna biasa.
- Channel wajib pribadi.
- Bot hanya menjadi admin di channel SIL-OP tersebut.
- Ganti token melalui BotFather bila token pernah tersebar.
- Lakukan Backup berkala dari menu **Backup & Restore**.

## 6. Keterbatasan Telegram yang Perlu Dipahami
Bot API Telegram tidak dapat membaca seluruh riwayat channel secara bebas seperti database biasa. Karena itu aplikasi memakai:
- penyimpanan lokal perangkat sebagai sumber kerja utama,
- pengiriman record ke channel,
- `getUpdates` untuk sinkronisasi masuk,
- Export dan Import Index Sinkronisasi untuk pindah perangkat,
- Backup JSON untuk pemulihan.

Untuk pemakaian banyak perangkat, tentukan perangkat Admin utama untuk sinkronisasi dan lakukan Export Index secara berkala.

## 7. Alur Pengguna
- **User**: input laporan, edit laporan sendiri saat menunggu verifikasi atau ditolak, membaca berita dan informasi, berkirim pesan.
- **Verifikator**: menerima, mengedit, atau menolak laporan dengan alasan dan saran tindak lanjut.
- **Admin**: seluruh hak Verifikator, manajemen user, berita, informasi, reset password, pemulihan email, backup dan restore, pengaturan Telegram.

Foto laporan:
- Foto 0% sebelum pekerjaan: opsional.
- Foto 50% saat dikerjakan: opsional.
- Foto 100% hasil pekerjaan: wajib.

## 8. Lupa Sandi dan Pemulihan Email
- User memakai menu Lupa Sandi, permintaan masuk ke Admin sebagai pesan dan notifikasi.
- Admin mereset password dari Manajemen User dan menyampaikan password sementara secara langsung.
- Bila user kehilangan akses email, Admin mengganti email dari Manajemen User setelah verifikasi identitas manual.

## 9. Backup dan Restore
1. Admin membuka menu Backup & Restore.
2. Klik Backup Semua Data untuk mengunduh JSON.
3. Untuk restore, pilih file JSON, periksa pratinjau jumlah data.
4. Isi tahun bila hanya laporan tahun tertentu yang ingin dipulihkan, atau kosongkan untuk semua tahun.
5. Data dengan ID sama hanya diganti bila versi backup lebih baru.

## 10. Checklist Pengujian
- [ ] Buat Admin Pertama
- [ ] Registrasi User dan login
- [ ] Admin mengubah satu User menjadi Verifikator
- [ ] Input laporan dengan Foto 100%
- [ ] Verifikator menerima laporan
- [ ] Verifikator menolak laporan dan User menerima pesan tindak lanjut
- [ ] User memperbaiki laporan yang ditolak
- [ ] Admin membuat Berita dengan foto
- [ ] Admin membuat Informasi dengan link
- [ ] Kirim Pesan dan periksa Notifikasi
- [ ] Rekap Semua dengan filter UPTD dan karyawan
- [ ] Hasil Laporan Keseluruhan dan unduh CSV
- [ ] Backup lalu Restore
- [ ] Tes Koneksi Telegram
- [ ] Laporan uji masuk ke channel Telegram
- [ ] Tampilan dibuka dari HP
