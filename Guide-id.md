# Shroudly: panduan pengguna

**Shroudly** adalah aplikasi desktop gratis dan sumber terbuka untuk Windows, macOS, dan Linux yang membuka situs dan aplikasi yang diblokir oleh sensor internet. Shroudly bukan VPN: tidak ada server perantara, tidak perlu akun, dan tidak ada yang perlu diatur. Saat Anda menutupnya, komputer Anda tetap persis seperti sebelumnya.

## Apa yang dilakukan Shroudly

Sebagian besar filter internet menentukan apa yang diblokir dengan membaca paket pertama dari setiap koneksi. Paket itu memuat nama situs yang Anda buka (TLS "SNI" atau HTTP "Host"). Shroudly menjalankan proxy kecil di komputer Anda sendiri dan mengirim paket pertama itu dalam bentuk yang tidak bisa dibaca oleh filter, sementara situs aslinya tetap menerimanya tanpa perubahan. Banyak filter juga menjawab permintaan nama domain (DNS) dengan alamat palsu; Shroudly mencari nama domain melalui DNS terenkripsi, sehingga jawaban palsu itu tidak lagi sampai ke Anda.

- **Lalu lintas Anda tetap langsung menuju situs aslinya.** Tidak ada yang melewati server milik orang lain, jadi kecepatannya tetap sama.
- **Shroudly menemukan sendiri cara yang berhasil.** Untuk setiap situs yang diblokir, Shroudly mencoba tekniknya satu per satu, memakai yang berhasil, dan mengingatnya.
- **Shroudly memperbaiki sendiri apa yang bisa diperbaikinya.** Saat Shroudly melihat apa yang menghalangi (Discord atau Roblox diblokir di jaringan Anda, program yang tertahan karena dibuka tanpa lewat Shroudly, situs yang memerlukan Mode Lanjutan), Shroudly mengaktifkan yang diperlukan dan memberi tahu Anda dalam satu baris. Anda tidak perlu mencari apa pun di pengaturan.
- **Koneksi yang tidak diblokir diteruskan tanpa diubah sedikit pun.**
- **Tidak ada yang diubah secara permanen.** Selama perlindungan aktif, Shroudly mengarahkan proxy sistem ke dirinya sendiri; saat Anda menghentikannya, keluar dari aplikasi, log out, atau bahkan jika Shroudly mogok, pengaturan sebelumnya dikembalikan.

## Apa yang tidak bisa dilakukan

- **Shroudly tidak menyembunyikan alamat IP Anda.** Shroudly bukan VPN. Layanan yang atas kemauannya sendiri menolak pengguna dari negara Anda (karena aturannya sendiri atau karena sanksi) tetap akan menolak Anda. Shroudly memberi tahu Anda jika situs itu sendiri yang menolak Anda, jadi Anda tidak perlu terus mencoba.
- **Shroudly tidak bisa menjangkau alamat yang diblokir sepenuhnya.** Jika jaringan memblokir alamat IP situs itu sendiri, bukan namanya, hanya VPN atau terowongan serupa yang bisa menembusnya.

## Unduh dan instal

Tautan berikut selalu mengunduh versi terbaru:

| Sistem | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 atau lebih baru** | [Penginstal (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Penginstal (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 atau lebih baru** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Linux apa pun** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** jalankan penginstalnya. Jika Windows memperingatkan bahwa aplikasi ini berasal dari penerbit yang tidak dikenal, pilih **Info selengkapnya → Tetap jalankan** (More info → Run anyway).
- **macOS:** buka file `.dmg` lalu seret Shroudly ke folder Aplikasi. Jika macOS tidak mau membukanya, coba buka sekali, lalu buka **Pengaturan Sistem → Privasi & Keamanan** (System Settings → Privacy & Security) dan pilih **Tetap Buka** (Open Anyway).
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, lalu jalankan.

Linux memerlukan glibc 2.28 atau lebih baru (Debian 10, Ubuntu 18.04, Fedora 29, atau versi setelahnya). Hak administrator tidak diperlukan, kecuali untuk Mode Lanjutan.

**Pembaruan terpasang dengan sendirinya.** Shroudly memeriksa versi baru saat dijalankan dan setiap setengah jam, mengunduhnya di latar belakang, lalu memasangnya saat Shroudly dimulai ulang berikutnya. Jika ada game atau panggilan Discord yang sedang berjalan lewat Shroudly, Shroudly menunggu sampai semuanya ditutup.

## Pertama kali memakai

1. Buka Shroudly dan tekan **Mulai perlindungan**.
2. Buka situs yang tadinya diblokir. Pada kali pertama, Shroudly mungkin perlu sedikit waktu untuk menemukan teknik yang dibutuhkan jaringan Anda; setelah itu, situs langsung terbuka.
3. Jika Shroudly menampilkan satu baris singkat tentang sesuatu yang diaktifkan atau dimulai ulang olehnya, itulah perbaikannya: tidak ada lagi yang perlu dilakukan.
4. Untuk berhenti, tekan **Hentikan perlindungan**. Semuanya dikembalikan seperti semula.

Shroudly tetap berjalan di latar belakang saat Anda menutup jendelanya, dengan ikon di area notifikasi (bilah menu di macOS). Shroudly mengingat apakah Anda membiarkan perlindungan aktif, sehingga setelah dimulai ulang, keadaannya tetap sama. **Mulai saat masuk** menjalankan Shroudly bersamaan dengan komputer Anda.

## Pengaturan

- **Bahasa:** aplikasi mengikuti bahasa sistem Anda dan bisa diubah di sini.
- **Mode otomatis:** menemukan sendiri teknik yang berhasil untuk setiap situs yang diblokir. Biarkan aktif. **Strategi penembusan** adalah teknik yang dicoba pertama kali; Anda jarang perlu mengubahnya.
- **Antiperacunan DNS:** mencari nama domain melalui DNS terenkripsi, sehingga jawaban palsu dari jaringan Anda tidak sampai ke Anda. Biarkan aktif.
- **Perutean:** **Semua situs (disarankan)** mengirim setiap situs lewat Shroudly, sehingga situs yang diblokir bisa langsung dibuka tanpa perlu Anda sebutkan terlebih dulu; situs yang tidak diblokir diteruskan tanpa diubah. **Hanya situs dalam daftar** hanya mengirim situs yang ada di daftar lewat Shroudly; daftar itu diperbarui secara otomatis, dan Anda juga bisa menulis daftar sendiri.
- **Aplikasi Discord** (Windows, macOS): aplikasi Discord memeriksa pembaruan sebelum terbuka, dan pemeriksaan itu mengabaikan proxy sistem, sehingga di jaringan yang difilter Discord bisa tertahan di "Memeriksa pembaruan". Pengaturan ini membuat Discord terhubung lewat Shroudly dengan menambahkan satu baris ke file pengaturan Discord; menonaktifkannya akan menghapus baris itu. Shroudly mengaktifkannya sendiri saat Discord diblokir di jaringan Anda, dan memulai ulang Discord yang tertahan; Discord yang sudah berfungsi dibiarkan apa adanya.
- **Game dan aplikasi (Roblox)** (Windows, macOS): beberapa program mengabaikan proxy sistem tetapi mengikuti pengaturan `HTTPS_PROXY`, termasuk Roblox, Roblox Studio, dan penginstalnya. Pengaturan ini mengirim program-program itu lewat Shroudly. Shroudly mengaktifkannya sendiri saat Roblox diblokir di jaringan Anda, dan menjalankan ulang aplikasi Roblox atau penginstalnya lewat Shroudly jika salah satunya dibuka tanpa lewat Shroudly. Roblox Studio tidak pernah ditutup oleh Shroudly, karena mungkin ada pekerjaan yang belum disimpan: jika Shroudly memintanya, simpan pekerjaan Anda, tutup Studio, lalu buka lagi.
- **Mode Lanjutan** (Windows x64, Linux): untuk jaringan yang mengawasi seluruh koneksi, bukan hanya cara koneksi dimulai. Mode ini bekerja langsung pada paket-paketnya, sehingga juga menjangkau program yang mengabaikan semua pengaturan proxy. Shroudly mengaktifkannya sendiri saat sebuah situs memerlukannya, dan lebih dulu memberi tahu Anda alasannya; izinkan saat komputer Anda meminta izin administrator. Mode ini membatalkan semua perubahannya saat dinonaktifkan atau saat Anda keluar dari aplikasi.
- Sakelar yang Anda nonaktifkan sendiri tetap nonaktif selama dua minggu; setelah itu, Shroudly bisa mengaktifkannya lagi jika masalah yang sama muncul kembali.
- **Uji situs:** masukkan alamat situs; Shroudly mencoba setiap teknik pada situs itu lalu memberi tahu Anda apa yang memblokirnya, teknik mana yang berhasil, atau bahwa situs itu sendiri yang menolak Anda.
- **Pasang pembaruan secara otomatis**, **Tampilkan notifikasi**, **Hitung saya dalam jumlah pengguna online** (hitungan anonim jumlah Shroudly yang sedang berjalan; lihat Privasi), **Perkecil ke baki**, dan **Tampilkan ikon di area notifikasi**: jika ikonnya disembunyikan, jalankan Shroudly lagi untuk membuka jendelanya.
- **Keluar dari Shroudly:** menghentikan perlindungan dan mengembalikan semua pengaturan.

## Jika ada yang tidak terbuka

Coba langkah-langkah ini secara berurutan; sebagian besar masalah selesai di salah satunya.

1. **Perbarui.** Bandingkan versi di halaman **Tentang** dengan rilis terbaru.
2. **Gunakan satu alat saja dalam satu waktu.** Alat penembus blokir dan VPN lain (GoodbyeDPI, zapret, SplitWire, WARP, aplikasi VPN) mengubah koneksi yang sama atau proxy sistem. Shroudly mencatatnya di **Log** saat mendeteksi alat seperti itu. Tutup alat lainnya, lalu tekan **Mulai perlindungan** lagi.
3. **Biarkan perlindungan tetap aktif.** Setiap kali perlindungan dihentikan lalu dimulai lagi, aplikasi yang sedang terhubung akan terputus.
4. **Biarkan Shroudly menyelesaikannya.** Shroudly mengaktifkan sendiri yang diperlukan, termasuk untuk Discord, Roblox, dan Roblox Studio, lalu memberi tahu Anda dalam satu baris. Jika komputer Anda meminta izin untuk **Mode Lanjutan**, izinkan. Jika Shroudly meminta Anda membuka ulang Roblox Studio, simpan pekerjaan Anda terlebih dulu.
5. **Program mengabaikan semua pengaturan proxy:** aktifkan **Mode Lanjutan** (Windows x64, Linux). Jika nama domain yang dipakai program itu juga diblokir di DNS, ubah DNS sistem Anda ke DNS terenkripsi, misalnya `1.1.1.1` dengan DNS over HTTPS diaktifkan.
6. **Masih belum berhasil:** gunakan **Uji situs**. Jawabannya akan menunjukkan apa masalahnya.

## Arti pesan

| Pesan | Arti |
|----|----|
| *diblokir di sini, terbuka dengan …* | Situs ini diblokir di jaringan Anda dan Shroudly sudah menemukan teknik yang bisa membukanya. Tidak ada yang perlu dilakukan. |
| *Discord diblokir di jaringan ini …* / *Roblox diblokir di jaringan ini …* | Shroudly sudah mengaktifkan sendiri apa yang dibutuhkan aplikasi itu. Tidak ada yang perlu dilakukan. |
| *Roblox tidak bisa tersambung …* | Shroudly memulai ulang Roblox lewat dirinya sendiri. Masuk lagi ke game Anda. |
| *Roblox Studio sudah dibuka sebelum Shroudly sempat mengalihkannya …* | Simpan pekerjaan Anda, tutup Roblox Studio, lalu buka lagi. |
| *… perlu mode Lanjutan di jaringan ini …* | Izinkan saat komputer Anda meminta izin. |
| *tidak terbuka dengan metode apa pun* | Semua teknik ditolak. **Mode Lanjutan** biasanya membantu di jaringan yang memfilter sedalam ini. |
| *tersambung, lalu jaringan memutusnya* | Jaringan membiarkan koneksi dimulai, lalu menghentikannya. **Mode Lanjutan** mungkin membantu. Jika alamat situs itu sendiri yang diblokir, hanya VPN yang bisa menembusnya. |
| *tidak menjawab, sementara bagian lain situs berjalan lewat Shroudly* | Satu alamat dari situs yang selebihnya berfungsi (misalnya API atau pelacak) tidak menjawab. Ini bukan pemblokiran; tidak ada yang perlu dilakukan. |
| *server sendiri menolak koneksi* | Situs itu sendiri, bukan jaringan, yang menolak koneksi. Ini bukan pemblokiran. |
| *Juga berjalan: …* | Alat penembus blokir atau VPN lain sedang berjalan bersamaan. Tutup salah satunya. |
| *Program lain mengubah proxy sistem* | VPN atau alat lain mengambil alih proxy sistem. Tutup alat itu, atau tekan tombol yang memasang Shroudly kembali sebagai proxy sistem. |
| *DNS terenkripsi diblokir di jaringan ini* | Shroudly terus mencoba jalur lain dengan sendirinya; sampai salah satunya berhasil, beberapa situs mungkin lambat. |

## Privasi

Shroudly tidak mengumpulkan data pribadi dan tidak memakai akun. Satu-satunya yang dihubungi Shroudly adalah:

- **Penghitung langsung**, hanya jika **Hitung saya dalam jumlah pengguna online** aktif dan hanya selama perlindungan aktif: sebuah angka acak yang berubah setiap kali aplikasi dijalankan. Tidak ada alamat atau detail lain yang disimpan.
- **GitHub**, untuk pembaruan dan untuk daftar situs yang diblokir.
- **Server DNS terenkripsi** (seperti Cloudflare, Google, dan Quad9) untuk mencari nama domain, selama **Antiperacunan DNS** aktif.
- **Server pembaruan Discord**, hanya jika **Aplikasi Discord** aktif, dengan permintaan yang persis sama dengan yang akan dikirim Discord sendiri.
- **Situs itu sendiri**, satu kali, saat Anda menggunakan **Uji situs** atau saat sebuah situs terus-menerus diputus: satu permintaan biasa ke halaman depannya, untuk melihat apakah situs itu sendiri yang menolak Anda.
- **Discord atau Roblox**, hanya selama perlindungan aktif dan hanya jika aplikasi itu terpasang, paling sering sekali setiap enam jam: satu pencarian nama domain dan satu koneksi ke server mereka, sama seperti yang dilakukan aplikasi itu sendiri, untuk mengetahui apakah jaringan Anda memblokirnya. Tidak ada data tentang Anda yang dikirim.

Teknik yang berhasil membuka tiap situs terblokir hanya diingat di komputer Anda, untuk waktu yang terbatas, dan tidak pernah dikirim ke mana pun. Penjelasan lengkapnya, beserta tautan ke kebijakan privasi setiap layanan, ada di [README](https://github.com/umutxyp/Shroudly#privacy).

## Melaporkan masalah

1. Pastikan Anda memakai versi terbaru dan tidak ada alat penembus blokir atau VPN lain yang sedang berjalan.
2. Munculkan masalahnya, lalu buka **Log** dan salin semuanya dari awal sesi hingga setelah masalah terjadi.
3. Buka issue di <https://github.com/umutxyp/Shroudly/issues/new>. Tuliskan situs atau program mana yang gagal, sistem operasi Anda, dan penyedia internet Anda, lalu tempelkan log-nya. Log berisi nama-nama situs yang Anda buka; hapus yang tidak ingin Anda bagikan.

**Masalah keamanan** (apa pun yang bisa merugikan pengguna) jangan dilaporkan secara publik. Laporkan secara pribadi di <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Keamanan dan sumber resmi

Shroudly hanya diterbitkan di [halaman Releases](https://github.com/umutxyp/Shroudly/releases) proyek ini dan di <https://shroudly.codeshare.me>. Setiap rilis dibangun dari kode sumber publik oleh GitHub Actions, dan setiap paket dipasang serta dijalankan di sistemnya masing-masing sebelum diterbitkan. Jangan pernah mengunduh Shroudly dari tempat lain. Tidak seorang pun dari proyek ini akan meminta kata sandi atau token Anda, atau meminta Anda menjalankan file yang mereka kirim.

## Tentang

Shroudly dibuat oleh **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), yang membuat perangkat lunak untuk komunitas daring dan menjaga bagian intinya tetap gratis. Shroudly dikembangkan oleh **[Umut Bayraktar](https://github.com/umutxyp)**. Kode sumbernya menggunakan lisensi MIT.

Mesinnya, `shroudly-core`, ditulis dari nol dalam bahasa C. Teknik-tekniknya mengacu pada riset publik di balik GoodbyeDPI dan zapret, yang diimplementasikan ulang secara independen, dan Shroudly mengenali halaman blokir dari pihak penyensor berdasarkan data terbuka [OONI](https://ooni.org/). Halaman proyeknya ada di <https://codeshare.me/projects/shroudly>.

*Shroudly — Tak terlihat. Tak terhentikan.*
