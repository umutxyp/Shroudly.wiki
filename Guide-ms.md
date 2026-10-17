# Shroudly: panduan pengguna

**Shroudly** ialah aplikasi desktop percuma dan sumber terbuka untuk Windows, macOS dan Linux yang membuka laman web dan aplikasi yang disekat oleh penapisan internet. Ia bukan VPN: tiada pelayan perantara, tiada akaun dan tiada apa-apa yang perlu ditetapkan. Apabila anda menutupnya, komputer anda kekal sama seperti sebelumnya.

## Apa yang Shroudly lakukan

Kebanyakan penapis internet menentukan apa yang hendak disekat dengan membaca paket pertama setiap sambungan. Paket itu membawa nama laman yang anda buka (TLS "SNI" atau HTTP "Host"). Shroudly menjalankan proksi kecil pada komputer anda sendiri dan menghantar paket pertama itu dalam bentuk yang tidak dapat dibaca oleh penapis, manakala laman sebenar menerimanya tanpa sebarang perubahan. Banyak penapis juga menjawab carian nama domain (DNS) dengan alamat palsu; Shroudly mencari nama domain melalui DNS tersulit, jadi jawapan palsu itu tidak lagi sampai kepada anda.

- **Trafik anda tetap dihantar terus ke laman sebenar.** Tiada apa-apa yang melalui pelayan orang lain, jadi kelajuan kekal sama.
- **Ia mencari sendiri cara yang berkesan.** Bagi setiap laman yang disekat, Shroudly mencuba tekniknya satu demi satu, menggunakan teknik yang berjaya dan mengingatinya.
- **Ia membetulkan sendiri apa yang boleh dibetulkannya.** Apabila Shroudly nampak apa yang menghalang (Discord atau Roblox disekat pada rangkaian anda, program yang tersekat kerana dibuka tanpa melalui Shroudly, laman yang memerlukan Mod Lanjutan), ia menghidupkan apa yang diperlukan dan memberitahu anda dalam satu baris. Anda tidak perlu mencari apa-apa dalam tetapan.
- **Sambungan yang tidak disekat dibiarkan lalu tanpa diusik.**
- **Ia tidak mengubah apa-apa secara kekal.** Semasa perlindungan dihidupkan, Shroudly menghalakan proksi sistem kepada dirinya sendiri; apabila anda menghentikannya, keluar daripada aplikasi, log keluar, malah jika ia ranap sekalipun, tetapan sebelumnya akan dipulihkan.

## Apa yang tidak dapat dilakukannya

- **Ia tidak menyembunyikan alamat IP anda.** Shroudly bukan VPN. Perkhidmatan yang menolak pengguna dari negara anda atas keputusannya sendiri (kerana peraturannya sendiri atau sanksi) tetap akan menolak anda. Shroudly memberitahu anda apabila laman itu sendiri yang menolak anda, supaya anda tidak terus mencuba.
- **Ia tidak dapat mencapai alamat yang disekat sepenuhnya.** Jika rangkaian menyekat alamat IP laman itu sendiri, bukan namanya, hanya VPN atau terowong yang serupa dapat menembusinya.

## Muat turun dan pasang

Pautan ini sentiasa memuat turun versi terbaharu:

| Sistem | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 atau lebih baharu** | [Pemasang (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Pemasang (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 atau lebih baharu** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Mana-mana Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** jalankan pemasang. Jika Windows memberi amaran bahawa aplikasi ini daripada penerbit yang tidak diketahui, pilih **Maklumat lanjut → Jalankan juga** (More info → Run anyway).
- **macOS:** buka fail `.dmg` dan seret Shroudly ke dalam folder Aplikasi. Jika macOS tidak mahu membukanya, cuba buka sekali, kemudian pergi ke **Seting Sistem → Privasi & Keselamatan** (System Settings → Privacy & Security) dan pilih **Buka Juga** (Open Anyway).
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, kemudian jalankannya.

Linux memerlukan glibc 2.28 atau lebih baharu (Debian 10, Ubuntu 18.04, Fedora 29 atau yang lebih baharu). Hak pentadbir tidak diperlukan, kecuali untuk Mod Lanjutan.

**Kemas kini dipasang dengan sendirinya.** Shroudly menyemak versi baharu semasa ia bermula dan setiap setengah jam, memuat turunnya di latar belakang dan memasangnya apabila ia dimulakan semula pada kali seterusnya. Jika permainan atau panggilan Discord sedang berjalan melalui Shroudly, ia akan menunggu sehingga semuanya ditutup.

## Penggunaan kali pertama

1. Buka Shroudly dan tekan **Mulakan perlindungan**.
2. Buka laman yang disekat tadi. Pada kali pertama, Shroudly mungkin memerlukan sedikit masa untuk mencari teknik yang diperlukan oleh rangkaian anda; selepas itu, laman itu terbuka serta-merta.
3. Jika Shroudly menunjukkan satu baris ringkas tentang sesuatu yang dihidupkan atau dimulakan semula olehnya, itulah penyelesaiannya: tiada apa-apa lagi yang perlu dilakukan.
4. Untuk berhenti, tekan **Hentikan perlindungan**. Semuanya dikembalikan seperti asal.

Shroudly terus berjalan di latar belakang apabila anda menutup tetingkapnya, dengan ikon di kawasan pemberitahuan (bar menu pada macOS). Ia mengingati sama ada anda membiarkan perlindungan dihidupkan, jadi ia kembali dalam keadaan yang sama selepas dimulakan semula. **Mulakan semasa log masuk** memulakannya bersama-sama komputer anda.

## Tetapan

- **Bahasa:** aplikasi mengikut bahasa sistem anda, dan bahasanya boleh ditukar di sini.
- **Mod auto:** mencari sendiri teknik yang berkesan bagi setiap laman yang disekat. Biarkan dihidupkan. **Strategi pintasan** ialah teknik yang dicuba dahulu; anda jarang perlu mengubahnya.
- **Anti-keracunan DNS:** mencari nama domain melalui DNS tersulit, supaya jawapan palsu daripada rangkaian anda tidak sampai kepada anda. Biarkan dihidupkan.
- **Penghalaan:** **Semua laman (disyorkan)** menghantar setiap laman melalui Shroudly, jadi laman yang disekat dapat dibuka tanpa anda perlu menamakannya terlebih dahulu; laman yang tidak disekat dibiarkan lalu tanpa diusik. **Hanya laman tersenarai** menghantar hanya laman dalam senarai melalui Shroudly; senarai itu dikemas kini secara automatik, dan anda juga boleh menulis senarai anda sendiri.
- **Aplikasi Discord** (Windows, macOS): aplikasi Discord menyemak kemas kini sebelum dibuka, dan semakan itu mengabaikan proksi sistem, jadi pada rangkaian yang ditapis, Discord boleh tersekat pada "Menyemak kemas kini" ("Checking for updates"). Tetapan ini menyalurkan Discord melalui Shroudly dengan menambah satu baris pada fail tetapan Discord; mematikannya akan membuang baris itu. Shroudly menghidupkannya sendiri apabila Discord disekat pada rangkaian anda, dan memulakan semula Discord yang tersekat; Discord yang sudah berfungsi dibiarkan tanpa diusik.
- **Permainan dan aplikasi (Roblox)** (Windows, macOS): sesetengah program mengabaikan proksi sistem tetapi mengikut tetapan `HTTPS_PROXY`, termasuk Roblox, Roblox Studio dan pemasangnya. Tetapan ini menghantar program tersebut melalui Shroudly. Shroudly menghidupkannya sendiri apabila Roblox disekat pada rangkaian anda, dan memulakan semula aplikasi Roblox atau pemasangnya melalui dirinya jika salah satunya dibuka tanpa melalui Shroudly. Roblox Studio tidak pernah ditutup oleh Shroudly, kerana mungkin ada kerja yang belum disimpan: jika Shroudly meminta, simpan kerja anda, tutup Studio dan buka semula.
- **Mod Lanjutan** (Windows x64, Linux): untuk rangkaian yang memantau keseluruhan sambungan, bukan sekadar cara ia bermula. Mod ini beroperasi terus pada paket itu sendiri, jadi ia turut meliputi program yang mengabaikan semua tetapan proksi. Shroudly menghidupkannya sendiri apabila sesebuah laman memerlukannya, dan memberitahu anda sebabnya terlebih dahulu; benarkan apabila komputer anda meminta kebenaran pentadbir. Ia membuat asal semua perubahannya apabila dimatikan atau apabila anda keluar daripada aplikasi.
- Suis yang anda matikan sendiri kekal dimatikan selama dua minggu; selepas itu, Shroudly mungkin menghidupkannya semula jika masalah yang sama berulang.
- **Uji laman:** masukkan alamat laman; Shroudly mencuba setiap teknik pada laman itu dan memberitahu anda apa yang menyekatnya, teknik mana yang berkesan, atau bahawa laman itu sendiri yang menolak anda.
- **Pasang kemas kini secara automatik**, **Tunjukkan pemberitahuan**, **Kira saya dalam jumlah pengguna dalam talian** (kiraan tanpa nama bilangan Shroudly yang sedang berjalan; lihat Privasi), **Minimumkan ke dulang** dan **Tunjukkan ikon di kawasan pemberitahuan**: apabila ikon disembunyikan, mulakan Shroudly sekali lagi untuk membuka tetingkapnya.
- **Keluar daripada Shroudly:** menghentikan perlindungan dan memulihkan semua tetapan.

## Apabila sesuatu tidak dapat dibuka

Cuba langkah-langkah ini mengikut urutan; kebanyakan masalah selesai pada salah satu daripadanya.

1. **Kemas kini.** Bandingkan versi pada halaman **Perihal** dengan keluaran terkini.
2. **Gunakan satu alat pada satu masa.** Alat pintasan dan VPN lain (GoodbyeDPI, zapret, SplitWire, WARP, aplikasi VPN) mengubah sambungan yang sama atau proksi sistem. Shroudly mencatatnya dalam **Log** apabila ia mengesan alat sebegini. Tutup alat lain itu, kemudian tekan **Mulakan perlindungan** sekali lagi.
3. **Biarkan perlindungan dihidupkan.** Setiap kali perlindungan dihentikan dan dimulakan, aplikasi yang sedang bersambung akan terganggu.
4. **Biarkan Shroudly menyelesaikannya.** Ia menghidupkan sendiri apa yang diperlukan, termasuk untuk Discord, Roblox dan Roblox Studio, dan memberitahu anda dalam satu baris. Jika komputer anda meminta kebenaran untuk **Mod Lanjutan**, benarkannya. Jika Shroudly meminta anda membuka semula Roblox Studio, simpan kerja anda terlebih dahulu.
5. **Program mengabaikan semua tetapan proksi:** hidupkan **Mod Lanjutan** (Windows x64, Linux). Jika nama domain yang digunakan oleh program itu juga disekat dalam DNS, tetapkan DNS sistem anda kepada DNS tersulit, contohnya `1.1.1.1` dengan DNS over HTTPS dihidupkan.
6. **Masih tidak berjaya:** gunakan **Uji laman**. Jawapannya menunjukkan apa masalahnya.

## Maksud mesej

| Mesej | Maksud |
|----|----|
| *disekat di sini, dibuka dengan …* | Laman ini disekat pada rangkaian anda dan Shroudly telah menemui teknik yang dapat membukanya. Tiada apa-apa yang perlu dilakukan. |
| *Discord disekat pada rangkaian ini …* / *Roblox disekat pada rangkaian ini …* | Shroudly telah menghidupkan sendiri apa yang diperlukan oleh aplikasi itu. Tiada apa-apa yang perlu dilakukan. |
| *Roblox tidak dapat bersambung …* | Shroudly telah memulakan semula Roblox melalui dirinya. Sertai permainan anda sekali lagi. |
| *Roblox Studio telah dibuka sebelum Shroudly sempat menghalakannya …* | Simpan kerja anda, tutup Roblox Studio dan buka semula. |
| *… memerlukan Mod Lanjutan pada rangkaian ini …* | Benarkan apabila komputer anda meminta kebenaran. |
| *tidak dapat dibuka dengan sebarang kaedah* | Setiap teknik ditolak. **Mod Lanjutan** biasanya membantu pada rangkaian yang menapis sedalam ini. |
| *bersambung, kemudian rangkaian memutuskannya* | Rangkaian membenarkan sambungan bermula, kemudian menghentikannya. **Mod Lanjutan** mungkin membantu. Jika alamat laman itu sendiri disekat, hanya VPN dapat menembusinya. |
| *tidak menjawab, sedangkan bahagian lain laman berfungsi melalui Shroudly* | Satu alamat bagi laman yang selebihnya berfungsi (contohnya API atau penjejak) tidak menjawab. Ini bukan sekatan; tiada apa-apa yang perlu dilakukan. |
| *pelayan sendiri menolak sambungan* | Laman itu sendiri, bukan rangkaian, yang menolak sambungan. Ini bukan sekatan. |
| *Turut berjalan: …* | Alat pintasan atau VPN lain sedang berjalan pada masa yang sama. Tutup salah satu daripadanya. |
| *Program lain telah mengubah proksi sistem* | VPN atau alat lain telah mengambil alih proksi sistem. Tutup alat itu, atau tekan butang yang menetapkan Shroudly semula sebagai proksi sistem. |
| *DNS tersulit disekat pada rangkaian ini* | Shroudly terus mencuba laluan lain dengan sendirinya; sehingga salah satu daripadanya berjaya, sesetengah laman mungkin perlahan. |

## Privasi

Shroudly tidak mengumpul data peribadi dan tidak memerlukan akaun. Satu-satunya pihak yang dihubunginya ialah:

- **Kiraan langsung**, hanya jika **Kira saya dalam jumlah pengguna dalam talian** dihidupkan dan hanya semasa perlindungan dihidupkan: nombor rawak yang berubah setiap kali aplikasi dimulakan. Tiada alamat atau butiran lain yang disimpan.
- **GitHub**, untuk kemas kini dan untuk senarai laman yang disekat.
- **Pelayan DNS tersulit** (seperti Cloudflare, Google dan Quad9) untuk mencari nama domain, semasa **Anti-keracunan DNS** dihidupkan.
- **Pelayan kemas kini Discord**, hanya apabila **Aplikasi Discord** dihidupkan, dengan bertanyakan perkara yang betul-betul sama seperti yang akan ditanya oleh Discord sendiri.
- **Laman itu sendiri**, sekali, apabila anda menggunakan **Uji laman** atau apabila sambungan ke sesebuah laman berulang kali terputus: satu permintaan biasa untuk halaman depannya, bagi melihat sama ada laman itu sendiri yang menolak anda.
- **Discord atau Roblox**, hanya semasa perlindungan dihidupkan dan hanya jika aplikasi itu dipasang, paling kerap sekali setiap enam jam: satu carian nama domain dan satu sambungan ke pelayan mereka, sama seperti yang dibuat oleh aplikasi itu sendiri, untuk mengetahui sama ada rangkaian anda menyekatnya. Tiada apa-apa tentang anda yang dihantar.

Maklumat tentang teknik yang membuka setiap laman yang disekat hanya disimpan pada komputer anda, untuk tempoh yang terhad, dan tidak pernah dihantar ke mana-mana. Penerangan penuh, berserta pautan ke dasar privasi setiap perkhidmatan, terdapat dalam [README](https://github.com/umutxyp/Shroudly#privacy).

## Melaporkan masalah

1. Pastikan anda menggunakan versi terbaharu dan tiada alat pintasan atau VPN lain yang sedang berjalan.
2. Cetuskan masalah itu, kemudian buka **Log** dan salin semuanya dari permulaan sesi hingga selepas masalah berlaku.
3. Buka issue di <https://github.com/umutxyp/Shroudly/issues/new>. Nyatakan laman atau program yang gagal, sistem pengendalian anda dan penyedia internet anda, kemudian tampal log tersebut. Log mengandungi nama laman yang anda buka; buang mana-mana yang anda tidak mahu kongsi.

**Masalah keselamatan** (apa-apa sahaja yang boleh membahayakan pengguna) tidak patut dilaporkan secara terbuka. Laporkannya secara peribadi di <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Keselamatan dan sumber rasmi

Shroudly hanya diterbitkan di [halaman Releases](https://github.com/umutxyp/Shroudly/releases) projek ini dan di <https://shroudly.codeshare.me>. Setiap keluaran dibina daripada kod sumber awam oleh GitHub Actions, dan setiap pakej dipasang dan dijalankan pada sistemnya sendiri sebelum diterbitkan. Jangan sekali-kali memuat turun Shroudly dari tempat lain. Tiada sesiapa daripada projek ini akan meminta kata laluan atau token anda, atau meminta anda menjalankan fail yang mereka hantar.

## Perihal

Shroudly dihasilkan oleh **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), yang membina perisian untuk komuniti dalam talian dan mengekalkan bahagian terasnya percuma. Ia dibangunkan oleh **[Umut Bayraktar](https://github.com/umutxyp)**. Kod sumbernya di bawah lesen MIT.

Enjinnya, `shroudly-core`, ditulis dari awal dalam bahasa C. Teknik-tekniknya, yang dilaksanakan semula secara bebas, berasaskan penyelidikan awam di sebalik GoodbyeDPI dan zapret, dan ia mengenal pasti halaman sekatan pihak penapis berdasarkan data terbuka [OONI](https://ooni.org/). Halaman projek terdapat di <https://codeshare.me/projects/shroudly>.

*Shroudly — Tidak kelihatan. Tidak terhalang.*
