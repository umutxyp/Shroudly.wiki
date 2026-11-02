# Pemutusan internet: apa yang masih berfungsi

Terkadang sebuah negara tidak memblokir situs satu per satu, tetapi memutus koneksi ke seluruh dunia, sementara situs yang di-hosting di dalam negeri tetap berjalan. Shroudly menyadarinya sendiri dan mengatakan **“Hanya jaringan negara ini yang berfungsi”**. Halaman ini menjelaskan apa artinya, apa yang bisa dan tidak bisa dilakukan Shroudly saat itu, dan apa yang bisa Anda siapkan sebelumnya.

## Apa itu pemutusan

- **Penyaringan:** sebagian situs dan aplikasi diblokir, sisa internet berfungsi. Inilah yang dilewati Shroudly setiap hari.
- **Hanya jaringan nasional:** koneksi ke seluruh dunia terputus. Situs dan aplikasi yang di-hosting di dalam negeri (bank, berita lokal, aplikasi pesan lokal) masih terbuka; tidak ada yang dari luar negeri terbuka. Shroudly memeriksanya dengan membuka situs dalam negeri yang terkenal beserta sertifikat aslinya, sehingga halaman masuk hotel atau kafe tidak disangka sebagai hal ini.
- **Pemutusan total:** tidak ada yang berfungsi, bahkan situs di dalam negeri.

Tidak ada aplikasi yang bisa membuat koneksi yang tidak ada. Teknik Shroudly melewati penyaring yang memeriksa lalu lintas; teknik itu tidak bisa membuka kembali jalur yang sudah diputus. Saat dunia kembali, Shroudly melanjutkan sendiri: Anda tidak perlu memulai ulang apa pun.

## Apa yang masih membantu saat hanya jaringan nasional yang berfungsi

Pemutusan memotong koneksi biasa negara ke dunia, tetapi jarang semuanya: sebagian pusat data, perusahaan, dan sambungan (serta tautan satelit) mungkin masih terhubung ke luar. Melalui salah satunya, Anda pun bisa terhubung.

### Server sendiri

Jika Anda punya alamat server yang masih terhubung ke dunia, Shroudly bisa mengirim semuanya lewat server itu.

1. Dapatkan tautannya dari orang yang Anda percayai. Shroudly menerima tautan `socks5://…`, `http://…`, dan Shadowsocks `ss://…`, jenis yang dibagikan untuk keperluan ini.
2. **Komputer:** Pengaturan → Server dan berbagi → **Server sendiri**. **Android:** Pengaturan → Lanjutan → **Server sendiri**. **iPhone, iPad:** Pengaturan → **Server sendiri**.
3. Tempel tautannya dan tekan **Gunakan**. Shroudly lebih dulu membuka sebuah situs lewat server itu dan memberi tahu apakah berfungsi, dan jika tidak, alasannya (tidak menjawab, kata sandi salah, server yang tidak meneruskan situs).

Selama diatur, setiap situs lewat server tersebut, dan teknik Shroudly sendiri tetap bekerja di jalan menuju ke sana. Jika server berhenti berfungsi, jendela utama memberi tahu; **Berhenti memakai** mematikannya.

Server itu bisa melihat situs apa yang Anda buka (bukan apa yang Anda baca di sana; itu tetap terenkripsi). Gunakan hanya server yang pemiliknya Anda percayai.

### Bagikan koneksi saya

Jika koneksi **Anda** masih terhubung ke dunia (penyedia lain, tempat kerja, pusat data, tautan satelit), Anda bisa mengizinkan orang yang Anda percayai memakainya lewat Shroudly.

1. Komputer: Pengaturan → Server dan berbagi → **Bagikan koneksi saya**, lalu nyalakan. Sistem Anda mungkin bertanya apakah Shroudly boleh menerima koneksi: izinkan.
2. Shroudly menampilkan tautan (`ss://…`). Salin dan berikan kepada orang yang Anda percayai: lewat aplikasi pesan yang berfungsi di dalam negeri, langsung, atau di secarik kertas.
3. Mereka memasukkannya ke **Server sendiri** di Shroudly (komputer atau Android), atau ke aplikasi Shadowsocks apa pun (v2rayNG, Hiddify, Shadowrocket, sing-box, dan lainnya).

- **Di jaringan yang sama** (Wi-Fi yang sama, gedung yang sama) tautan langsung berfungsi.
- **Lewat internet** tautan hanya berfungsi bila router Anda membuka jalan masuk (Shroudly memintanya lewat UPnP) dan penyedia Anda memberi alamat milik Anda sendiri. Banyak koneksi seluler dan sebagian koneksi rumah berbagi satu alamat di antara banyak pelanggan; maka hanya orang di jaringan yang sama yang bisa memakainya, dan Shroudly memberi tahu.
- **Tautan baru** membuat tautan baru dan langsung menghentikan yang lama, jika sebuah tautan sampai ke orang yang tidak seharusnya.

Apa yang mereka buka keluar lewat koneksi **Anda**. Berikan tautan hanya kepada orang yang Anda percayai: Anda bisa dimintai tanggung jawab atas apa yang dilakukan dengannya. Shroudly tidak mencatat apa pun yang mereka buka, hanya berapa orang yang terhubung saat ini. Orang yang memakai tautan tidak pernah bisa menjangkau komputer atau jaringan rumah Anda (router, printer, perangkat lain), hanya situs di internet.

## Bersiaplah sebelum pemutusan

- **Pasang Shroudly sekarang dan tetap perbarui.** Selama pemutusan, halaman unduhannya di luar negeri tidak bisa dijangkau.
- **Simpan berkas pemasangnya.** Simpan APK Android dan pemasang untuk komputer Anda di ponsel, komputer, dan flashdisk. Berikan salinan kepada keluarga dan teman: APK bisa berpindah dari ponsel ke ponsel tanpa internet (Bluetooth, kabel, aplikasi berbagi jarak dekat). Di Android, Tentang → **Bagikan Shroudly** melakukannya untuk Anda (pada APK dari GitHub).
- **Siapkan tautan.** Jika orang yang Anda percayai punya server, ambil tautannya sebelum Anda membutuhkannya.
- **Ketahui siapa yang bisa berbagi.** Teman yang koneksinya mungkin tetap hidup (penyedia lain, kantor, pusat data) bisa menyalakan **Bagikan koneksi saya** untuk Anda.
- **Pesan tanpa internet:** [Briar](https://briarproject.org/) mengirim pesan lewat Bluetooth dan Wi-Fi antarponsel yang berdekatan, tanpa internet sama sekali. Pasanglah selagi bisa.
- **Simpan yang mungkin Anda perlukan:** peta luring, dokumen penting, kontak.

## Saat tidak ada yang berfungsi

- **Briar** menjaga ponsel yang berdekatan tetap terhubung tanpa internet.
- **Toosheh** ([toosheh.org](https://www.toosheh.org/)) mengirim berita dan berkas lewat siaran TV satelit biasa: dengan parabola dan penerima, Anda menerima tanpa koneksi internet apa pun. Ia hanya menerima; Anda tidak bisa mengirim apa pun kembali dengannya.
- **Radio dan TV satelit** terus membawa kabar dari luar.

## Internet satelit

Internet satelit (Starlink dan lainnya) tidak lewat jaringan negara, jadi pemutusan nasional tidak memotongnya. Namun parabola dan penggunaannya bisa ilegal di tempat Anda tinggal, sinyalnya bisa dilacak lokasinya, dan perangkat serta “VPN satelit” sering dijual dengan harga tinggi, terkadang oleh penipu. Jika Anda mempertimbangkannya, pahami dulu hukum dan risikonya; bayar sedikit dan uji sebelum membayar lebih. Orang yang punya koneksi satelit bisa memakai **Bagikan koneksi saya** agar beberapa orang tepercaya di dekatnya ikut memakainya.

## Alat lain

[Tor Browser](https://www.torproject.org/) (dengan jembatan Snowflake), [Psiphon](https://psiphon.ca/), dan [Lantern](https://lantern.io/) adalah alat antisensor gratis dari proyek lain. Seperti Shroudly, alat-alat itu butuh koneksi ke luar; selama pemutusan yang hanya menyisakan jaringan nasional, alat-alat itu hanya berfungsi di tempat koneksi semacam itu masih ada.

## Bantu orang di negara yang disensor

- **Windows, macOS, Linux** (Pengaturan → Server dan berbagi → **Bantu orang di negara yang disensor**): Selama ini menyala, orang di negara yang menyensor internet memakai sedikit koneksi komputer ini untuk menembus blokir. Ini aman bagi Anda: mereka tidak bisa menjangkau komputer ini atau jaringan Anda, yang mereka buka tetap terenkripsi, dan situs yang mereka buka tidak pernah melihat alamat Anda. Tidak ada yang dicatat, dan koneksi Anda hanya dipakai saat seseorang sedang dibantu. Cara kerjanya: mereka datang lewat Snowflake milik jaringan Tor, jadi yang mereka buka keluar dari server Tor, bukan dari server Anda.
- **Android** (Tentang → **Bantu orang di negara yang disensor**): Orang di negara yang menyensor internet bisa memakai sedikit koneksi ponsel ini untuk menembus blokir. Di ponsel, ini dilakukan oleh aplikasi gratis yang dibuat khusus untuk itu, dan Anda menyalakan serta mematikannya di sana: Conduit dari Psiphon, atau Kindness Mode di Orbot. Ini aman bagi Anda: mereka tidak bisa menjangkau ponsel atau jaringan Anda, dan situs yang mereka buka tidak pernah melihat alamat Anda.
- **iPhone, iPad** (Tentang → **Bantu orang di negara yang disensor**): Orang di negara yang menyensor internet bisa memakai sedikit koneksi perangkat ini untuk menembus blokir. Di iPhone dan iPad, ini dilakukan oleh aplikasi gratis Conduit dari Psiphon, dan Anda menyalakan serta mematikannya di sana. Ini aman bagi Anda: mereka tidak bisa menjangkau perangkat atau jaringan Anda, dan situs yang mereka buka tidak pernah melihat alamat Anda.

## Keamanan

- Selama pemutusan, internet di dalam negeri diawasi ketat. Apa yang Anda kirim lewat aplikasi dan situs dalam negeri bisa dibaca oleh pihak berwenang.
- Shroudly tidak pernah mengirim apa pun tentang Anda kepada siapa pun (lihat [panduan](Guide-id#privasi)). Server yang Anda pilih di **Server sendiri** melihat situs apa yang Anda buka; orang yang Anda ajak berbagi memakai koneksi Anda.
- Unduh Shroudly hanya dari [halaman resminya](Guide-id#keamanan-dan-sumber-resmi), atau dapatkan dari orang tepercaya yang melakukannya.

[← Kembali ke panduan](Guide-id)
