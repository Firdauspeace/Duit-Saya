# Duit Saya

Aplikasi web progresif (PWA) untuk rekod kewangan peribadi dalam Ringgit Malaysia: rekod duit masuk/keluar, bajet bulanan, matlamat simpanan, komitmen bulanan dan kalkulator pinjaman kereta, motor dan rumah. Hanya HTML, CSS dan JavaScript; tiada kebergantungan luar.

## Privasi
Semua rekod disimpan dalam storan pelayar pada peranti sahaja. Tiada data dihantar ke mana-mana pelayan. Gunakan **Tetapan > Muat turun sandaran** secara berkala.

## GitHub Pages
Fail aplikasi berada di root repository. Di Settings > Pages, pilih Deploy from a branch, branch `main` dan folder `/(root)`.

## Pemasangan
Buka pautan HTTPS di Chrome Android dan tekan **Pasang app**, atau di Safari iOS pilih **Kongsi > Add to Home Screen**. Selepas muatan pertama, app boleh digunakan tanpa internet.

Rekod dalam app yang dipasang berasingan daripada rekod pelayar. Untuk pindahkan rekod, muat turun sandaran di tempat lama dan pulihkan dalam app.

## v1.3.0
- Halaman **Laporan**: carta bar, garis dan pai (1 lajur), tapis bulan/julat.
- **Tetapan**: Bajet, Mata wang, Tema (cerah/gelap/auto + 5 warna), Kategori, Eksport PDF, Peringatan, Data & sandaran, Tentang.
- Eksport PDF melalui "Simpan sebagai PDF" pada dialog cetak.
- Peringatan: dalam app + fail kalendar .ics untuk notifikasi bila app ditutup.

## v1.4.0
- **Rekod ikut bulan**: semua transaksi diasingkan ikut bulan (boleh buka/tutup), dengan jumlah masuk, keluar dan baki bagi setiap bulan. Butang "Bulan dipilih" untuk paparan satu bulan seperti dahulu.

## v1.5.0
- Rekod dalam setiap bulan diasingkan pula **ikut hari**: setiap hari ada tajuk (tarikh, nama hari, bilangan rekod) serta jumlah masuk/keluar hari itu.

## v1.6.0
- **Bil / Komitmen bulanan**: butang tick ❎ Belum bayar / ✅ Dah bayar. Tekan sekali untuk tanda dah bayar (rekod belanja ditambah automatik); tekan ✅ untuk batal. Ada bar kemajuan "x/y dibayar".

## v1.7.0
- **Betulkan baki** di Utama: butang ✏️ pada kad "Baki aliran tunai". Masukkan baki sebenar; beza disimpan sebagai pelarasan (ikut ruang & bulan) tanpa mengubah jumlah masuk/keluar atau laporan. Boleh buang pelarasan bila-bila masa.

## v1.8.0
- Komitmen bulanan: dua butang kecil **✅ Dah bayar** / **❎ Belum bayar** pada setiap bil (yang aktif diserlahkan).

## v1.9.0
- Komitmen bulanan: folder/tab **Semua · Belum bayar · Dah bayar** dengan bilangan bil. Pilihan tab diingat.

## v1.9.1
- Betulkan susun atur di telefon: senario pinjaman disimpan dan rekod bertajuk panjang tidak lagi tersepit.

## v1.10.0
- Komitmen sebagai **template**: label 🔁 "setiap bulan" / "hingga <bulan>" pada setiap bil; butang ‹ bulan lepas / bulan depan › di halaman Bil; panel "Tamat bulan lepas" dengan butang **Sambung** untuk teruskan bil yang tamat.

## v1.11.0
- **Belanja ikut kategori** (Utama & Laporan): tekan kategori untuk lihat senarai rekod di dalamnya (tarikh, butiran, kaedah, amaun) dan pautan "Lihat di Rekod".

## v1.12.0
- Butang **🏷️ Kategori** pada "Belanja ikut kategori" di Utama: tambah, edit dan padam kategori terus dari dashboard (kategori asal disembunyikan dan boleh dipapar semula).

## v1.13.0
- Butang **📲 Pasang** di Utama: Android/Chrome terus keluar kotak install (sekali tekan). iPhone/iPad: panduan visual di skrin dengan anak panah ke butang Kongsi; jika dibuka dalam WhatsApp/Instagram, ada butang salin pautan untuk buka di Safari. Banner yang disembunyikan muncul semula selepas 14 hari.

## v1.14.0 — Imbas resit
- **Butang kamera di tengah** bar bawah (telefon). Bajet, Pinjaman dan Tetapan dipindah ke butang **Lagi**.
- **Imbas resit**: pilih **Imbas AI** (Google Cloud Vision OCR) atau **Imbas asas** (Tesseract, dalam telefon), dan sumber **Kamera / Galeri / PDF**, atau **Buang** gambar yang dipilih.
- **Tingkatkan resit pudar**: gambar diproses (regangan kontras + ambang adaptif) dan versi **dijana** yang jelas disimpan bersama gambar asal.
- **Simpan auto**: kedai, tarikh, jumlah, kategori, kaedah bayaran dan senarai item dibaca, dan rekod belanja ditambah terus ke Rekod (ikon 🧾 pada rekod membuka resit).
- **Halaman Resit**: folder ikut bulan, kategori dan folder sendiri, carian, edit butiran, muat turun gambar, padam.
- **Tetapan → Imbas resit**: kunci Cloud Vision (disimpan dalam telefon sahaja, tidak dalam sandaran), cara mendapatkan kunci, dan sandaran/pulih resit (termasuk gambar).
- Resit disimpan dalam IndexedDB pada peranti. Log masuk Google/emel dan segerak cloud akan datang (Fasa 2, perlukan projek Firebase).

## v1.15.0 — Log masuk & segerak resit ke cloud
- **Log masuk dengan Google** atau **emel + kata laluan** (Daftar / Log masuk / Lupa kata laluan) melalui Firebase Authentication.
- **Segerak resit ke Firestore** (`users/{uid}/receipts` dan `users/{uid}/receiptImages`): resit baru, edit dan padam dihantar automatik; resit dari telefon lain dimuat turun, dan gambarnya diambil bila dibuka. Folder resit juga disegerak.
- Gambar dimampatkan (bawah ~900 KB setiap resit) supaya muat dalam Firestore pada pelan Spark (percuma) tanpa Cloud Storage.
- Rekod belanja (transaksi) **tidak** disegerak. Resit dari telefon lain ditanda "Belum dalam Rekod"; tekan Simpan untuk menambahnya.
- Peraturan keselamatan Firestore ada dalam `firestore.rules`: setiap pengguna hanya boleh membaca dan menulis data sendiri.

## v1.16.0 — Imbas AI tanpa kunci, log masuk Google sahaja
- **Imbas AI kini guna Gemini melalui Firebase AI Logic** (projek Firebase yang sama). Tiada kunci Cloud Vision perlu disalin. AI membaca kedai, tarikh, jumlah, item, kategori dan kaedah bayaran terus dari gambar.
- Jika AI belum diaktifkan, had percuma dicapai atau tiada internet, app **terus guna Imbas asas** secara automatik.
- Kunci Cloud Vision dan log masuk emel dibuang. Log masuk **Google sahaja**; butang log masuk juga ada dalam tetingkap Imbas resit.
- Firebase SDK dinaik taraf ke 13.4.0 (modul ES, dimuat bila perlu).

## v1.17.0
- **Bahasa / Language:** pilihan Bahasa Melayu, English atau Auto (ikut bahasa telefon) di Tetapan → Bahasa.
- Semua menu, butang, mesej, laporan, PDF, CSV, notifikasi dan nama bulan/hari diterjemah. Nama kategori asal turut diterjemah; nama rekod, nota dan kategori yang anda tulis sendiri kekal seperti asal.

## v1.18.0
- **Kad saya** di halaman Utama: tambah kad bank atau e-dompet dengan nama, baki dan 4 digit akhir (pilihan). Jumlah semua kad dipaparkan.
- Setiap kad boleh pilih **saiz** (Kecil, Sederhana, Besar) dan **wallpaper** (8 warna atau gambar sendiri; saiz disyorkan 1000 × 630 px, dipotong automatik).
- Tekan kad untuk edit atau padam. Kad dipisahkan ikut ruang Peribadi/Bisnes dan turut disimpan dalam fail sandaran.

## v1.19.0
- **Bayar guna kad:** borang rekod ada pilihan "Bayar guna / masuk ke" (💵 Tunai atau mana-mana kad). Belanja guna kad menolak baki kad itu; pendapatan ke kad menambah bakinya. Edit atau padam rekod membetulkan baki kad secara automatik.
- **Baki tunai:** bila ada kad, kad hero di Utama dikira daripada rekod tunai sahaja. Duit masuk/keluar, Laporan dan Bajet tetap mengira semua rekod.
- Rekod yang dibayar guna kad menunjukkan 💳 nama kad di halaman Rekod.

## v1.20.0
- **💵 Duit Cash** (dulu "Baki aliran tunai"): duit di tangan, baki berjalan (tidak bermula semula setiap bulan). Tekan ✏️ untuk tetapkan jumlah sebenar.
- **Kaedah bayaran** dalam borang rekod dan bil kini terus pilih **💵 Duit Cash** atau **💳 kad**. Duit Cash tolak/tambah duit di tangan; kad tolak/tambah baki kad itu. Tukar kaedah atau kad pada rekod lama dan baki dibetulkan terus.
- Bil yang ditetapkan kepada kad: butang "Dah bayar" terus tolak baki kad itu.
