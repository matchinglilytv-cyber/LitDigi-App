# Catatan Pembaruan LitDigi Android & Platform Web

Seluruh pembaruan aplikasi Android dan layanan web **LitDigi** (`https://litdigi.com`) tercatat pada halaman ini.

---

## v1.9.0 (3 Desember 2026)

### Baru & Ditingkatkan
- **Update Timpa Langsung Tanpa Uninstall (Permanent Signing Keystore + In-App Updater):** Migrasi ke sertifikat rilis PKCS12 permanen (SHA-256 `9C:43:BD:F1:...`, valid hingga 2054) serta penambahan modul `AppUpdater` (`REQUEST_INSTALL_PACKAGES` + `FileProvider`) dan tombol **Cek Pembaruan APK** di menu *Pengaturan* bawah. Mulai `v1.9.0` dan seterusnya, pembaruan APK dapat langsung ditimpa tanpa menghapus aplikasi maupun data login.
- **Peringatan Izin Notifikasi Awal Aplikasi:** Dialog informatif otomatis muncul saat pertama kali membuka APK apabila izin notifikasi Android belum aktif.
- **Siaran Push Instan Tanpa Delay + Override + Anti-Spam (`5 pesan / 30 detik`):** Pengiriman Web Push paralel (`curl_multi`), siaran paksa ke semua pengguna via *Live Broadcast Banner* (`GET /push/live-poll`) tanpa menunggu user menyalakan sakelar push, serta pembatas anti-spam sliding-window maksimal 5 pesan per 30 detik (`HTTP 429`).
- **Hapus Pesan Sistem & Sosial (Satu per Satu atau Hapus Semua):** Pengguna kini dapat menghapus pesan sistem maupun sosial satu per satu atau membersihkan seluruh tab/kotak masuk melalui `POST /pesan/delete` & `POST /pesan/delete-all`.
- **Deteksi Akun & Aplikasi Real-Time di Panel Admin:** Penambahan `getDeviceAppContextJson()` pada bridge APK dan kartu deteksi langsung di Panel Admin untuk memantau akun aktif, versi APK, perangkat Android, serta status notifikasi/FCM.

---

## v1.8.0 (3 Desember 2026)

### Baru & Ditingkatkan
- **Perbaikan Notifikasi Perangkat (APK & Web):** Menambahkan status izin notifikasi native (`getNotificationStatusJson`), pembukaan otomatis Pengaturan Notifikasi Android bila izin sempat ditolak permanen, sinkronisasi otomatis saat kembali ke aplikasi (`onResume`), perbaikan deteksi sesi login pada bridge JS, serta fallback notifikasi browser yang mulus (termasuk Brave).
- **Navigasi Bawah 5-Tab & Pusat Pengaturan Aplikasi:** Navigasi bawah kini terdiri dari **Beranda, Karya, Tulis, Pesan (dengan badge belum dibaca), dan Pengaturan**. Panel **Pengaturan & Tampilan** menghimpun profil, notifikasi & kategori push, kotak pesan, tema **Terang / Gelap / AMOLED**, Eye-Care, ukuran teks baca, Mode Webtoon, getar haptik, dan perpustakaan offline dalam satu ketukan.
- **Pembatasan Games / Arcade Khusus Role Beta Tester:** Menu Games dihilangkan dari bar utama APK agar tampilan tetap bersih; hanya terbuka bagi pemegang role **Beta Tester** (atau Admin) dan memberi notifikasi jelas bila diakses tanpa akses.
- **Panel Admin Mobile-First (Gulir Tanpa Cari):** Penambahan direktori fitur admin vertikal dan bar tab geser horizontal di perangkat mobile agar admin cukup menggulir dan mengetuk fitur tanpa mengetik pencarian, disertai pembungkus tabel anti-overflow.

---

## v1.7.0 (3 Desember 2026)

### Baru & Ditingkatkan
- **Push Notification Dual-Channel (Web + APK):** Pemisahan saluran notifikasi prioritas tinggi (*Karya & Bab Baru Penulis* dan *Pengumuman & Pembaruan LitDigi*), pembersihan tag HTML notifikasi, polling latar belakang 15 menit, serta preferensi kategori notifikasi per pengguna.
- **Unifikasi Border Admin & LitShop:** Sinkronisasi dua arah katalog 9 border animasi WebP antara panel pengelola dan etalase LitShop.

---

## v1.6.0 (3 Desember 2026)

### Baru & Ditingkatkan
- **Brankas Kode Redeem Interaktif:** Pembaruan antarmuka penukaran kode hadiah beranimasi dengan klaim instan ke akun pengguna, termasuk hadiah LitCoin, EXP, serta border dan banner WebP eksklusif lengkap dengan umpan balik haptik di Android.
- **Catatan Rilis & Pembaruan Terintegrasi:** Daftar pembaruan versi website dan aplikasi kini terhubung langsung agar pengguna selalu melihat informasi rilis terkini.
- **Dukungan Mode Pemeliharaan Lintas Web & APK:** Saat layanan sedang dalam perbaikan atau pembaruan sistem, pengguna melihat layar pemberitahuan pemeliharaan yang informatif tanpa halaman error kosong di aplikasi Android.
- **Peningkatan Stabilitas Background Sync:** Pekerja sinkronisasi notifikasi di Android menyesuaikan kondisi pemeliharaan server secara aman.

---

## v1.5.0 (2 Desember 2026)

### Baru & Ditingkatkan
- **Sinkronisasi Widget & Pintasan Aplikasi:** Widget *Home Screen* serta pintasan aplikasi Android kini menyesuaikan secara dinamis dengan status akun dan layanan yang aktif.
- **Dukungan Penuh Benefit Keanggotaan:** Pembaruan sistem penghargaan aktivitas membaca dan pengalaman komunitas agar terintegrasi mulus antara website dan aplikasi Android.
- **Antarmuka Lebih Bersih & Fokus:** Penyederhanaan menu, catatan pembaruan, dan tautan masuk sesuai hak fitur masing-masing akun.

---

## v1.4.0 (2 Desember 2026)

### Baru & Ditingkatkan
- **Banner Profil Animasi Eksklusif LitShop:** Hadirnya 4 banner profil animasi ringan (*Aurora Wave*, *Cyber Grid*, *Ember Sparks*, dan *Golden Quill*) lengkap dengan pratinjau langsung serta label *Tier* dan efek visual di LitShop.
- **Kebijakan Banner Animasi Resmi:** Banner animasi WebP tersedia eksklusif melalui LitShop; pengunggahan banner animasi langsung dari folder perangkat dibatasi khusus akun resmi pengelola `@litdigi.com`.
- **Redesign 9 Siluet Border Avatar (v2):** Seluruh border avatar (*Netherwing: Castorice*, *Aurora Pulse*, *Sakura Drift*, *Cyber Neon*, *Eclipse Gold*, *Patron Halo*, *Firefly*, *Dragonfire*, dan *Hollow Purple*) diperbarui dengan siluet unik serta kontras optimal di Mode Gelap maupun Terang.
- **Kompatibilitas Pilih Berkas di Android:** Pembaruan pemilih berkas di aplikasi Android agar pemilihan foto profil, banner, dan sampul karya lintas format bekerja stabil di berbagai tipe ponsel Android.
- **Perbaikan Nama Berkas Ekspor Naskah:** Penyesuaian penamaan otomatis saat mengekspor naskah yang memuat karakter tanda baca.

---

## v1.3.0 (1 Desember 2026)

### Baru & Ditingkatkan
- **Pengingat Baca Harian & Target Baca:** Atur jadwal pengingat membaca harian lengkap dengan target durasi langsung di aplikasi Android.
- **Gestur Kecerahan & Ketuk Sembunyikan Menu Baca:** Geser tepi kiri layar saat membaca untuk mengatur kecerahan dan ketuk halaman untuk mode fokus bebas gangguan.
- **Filter Cahaya Biru (*Eye-Care*):** Pilihan lapisan warna hangat untuk kenyamanan membaca jangka panjang.
- **Bab *Early Access* & Jadwal Publikasi Kreator:** Penulis dapat menjadwalkan rilis karya secara otomatis, meninjau analitik retensi pembaca, serta menyediakan akses awal bab memakai LitCoin.
- **Halaman Info Pembaruan Baru:** Tampilan catatan rilis dengan filter kategori serta perapian antarmuka halaman baca.

---

## v1.2.0 (1 Desember 2026)

### Peluncuran Ekosistem Terpadu
- **LitDigi Arcade & LitShop:** Rilis 4 minigame harian penghasil LitCoin (*Katla Sastra*, *Quote Rush*, *Detektif Origen*, *Word Scramble*), fitur Tip Penulis, dan kosmetik profil bergerak.
- **Zen Reading 2.0 & Proteksi Anti-Plagiat 4 Lapis:** Dukungan Mode AMOLED, Auto-Scroll, Audio Reader Bahasa Indonesia, kunci biometrik draf penulis, proteksi tangkapan layar, pemblokiran salin teks karya, penyimpanan offline privat, serta watermark dinamis.
- **Berbagi & Ekspor Lintas Aplikasi Android:** Terima dokumen langsung ke Studio Tulis LitDigi, ekspor draf dari ponsel, widget *Home Screen*, dan notifikasi pembaruan.
