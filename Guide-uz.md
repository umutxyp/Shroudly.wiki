# Shroudly: foydalanuvchi qoʻllanmasi

**Shroudly** — internet senzurasi tufayli bloklangan saytlar va ilovalarni ochib beradigan, Windows, macOS, Linux va Android uchun bepul va ochiq kodli ilova. U VPN xizmati emas: hech narsa oraliqdagi server orqali oʻtmaydi, hisob ochish ham, biror narsani sozlash ham shart emas. Uni yopganingizda kompyuteringiz yoki telefoningiz aynan avvalgi holatida qoladi.

![Shroudly](images/app-uz.webp)

## Shroudly nima qiladi

Aksariyat internet filtrlari nimani bloklashni har bir ulanishning birinchi paketini oʻqib hal qiladi. Bu paketda siz ochayotgan saytning nomi boʻladi (TLS "SNI" yoki HTTP "Host"). Shroudly kompyuteringizning oʻzida kichik proksi ishga tushiradi va bu birinchi paketni filtr oʻqiy olmaydigan shaklda yuboradi, haqiqiy sayt esa uni oʻzgarishsiz qabul qiladi. Koʻplab filtrlar nom soʻrovlariga (DNS) ham soxta manzillar bilan javob beradi; Shroudly nom soʻrovlarini shifrlangan DNS orqali yuboradi, shuning uchun bu soxta javoblar endi sizga yetib kelmaydi.

- **Trafigingiz avvalgidek toʻgʻridan-toʻgʻri haqiqiy saytga boradi.** Hech narsa boshqa birovning serveri orqali oʻtmaydi, shuning uchun tezlik oʻzgarmaydi.
- **Nima ishlashini oʻzi topadi.** Har bir bloklangan sayt uchun Shroudly oʻz usullarini birin-ketin sinab koʻradi, ishlaganini qoʻllaydi va uni eslab qoladi.
- **Qoʻlidan kelganini oʻzi tuzatadi.** Shroudly nima xalaqit berayotganini koʻrsa (tarmogʻingizda Discord yoki Roblox bloklangan, biror dastur Shroudlyni chetlab ochilib qotib qolgan, biror saytga Kengaytirilgan rejim kerak), kerakli narsani oʻzi yoqadi va bu haqda bir qatorda aytadi. Sozlamalardan hech narsa izlashingiz shart emas.
- **Bloklanmagan ulanishlar hech qanday oʻzgarishsiz oʻtkaziladi.**
- **Hech narsani doimiy oʻzgartirmaydi.** Himoya yoqilganda Shroudly tizim proksisini oʻziga yoʻnaltiradi; uni toʻxtatganingizda, ilovadan chiqqaningizda, tizimdan chiqqaningizda va hatto Shroudly kutilmaganda yopilib qolsa ham, avvalgi sozlama qayta tiklanadi.
- **Androidda barcha ilovalar u orqali oʻtadi.** Telefonda Shroudly Androidning VPN imkoniyatidan foydalanadi, lekin faqat telefonning oʻzida: brauzerlar, Discord (ovozli qoʻngʻiroqlar ham), Roblox va boshqa oʻyinlar bir xil dvigatel orqali oʻtadi; yoqiladigan alohida rejim ham, oraliqda server ham yoʻq.

## Nimalarni ochadi

Shroudly bitta sayt uchun yaratilmagan: u filtrning oʻzini aylanib oʻtadi, shuning uchun tarmogʻingiz nomi boʻyicha bloklagan hamma narsa brauzerda ham, ilovalarda ham yana ochiladi: YouTube, Instagram, X (Twitter), Facebook, TikTok, Reddit, Telegram, WhatsApp, Discord, Twitch, Wikipedia, Medium, Wattpad, BBC, Deutsche Welle, VOA, Roblox, League of Legends, VALORANT, GitHub va boshqa koʻplab xizmatlar. U Turkiya, Eron, Rossiya, Pokiston, Misr, Indoneziya, Vyetnam, Belarus, Markaziy Osiyo va Yaqin Sharq tarmoqlarida, maktablar, ofislar va jamoat Wi-Fi tarmoqlarida ishlatiladi. Mamlakatingizni oʻzi rad etadigan xizmat (tarmogʻingiz filtri emas) rad etishda davom etadi va Shroudly buni aytadi.

## Nimalarni qila olmaydi

- **IP manzilingizni yashirmaydi.** Shroudly VPN emas. Mamlakatingizdagi foydalanuvchilarni oʻzi (oʻz qoidalari yoki sanksiyalar sababli) rad etadigan xizmat sizni ham baribir rad etadi. Sayt sizni oʻzi rad etganda Shroudly bu haqda aytadi, shunda siz behuda urinishda davom etmaysiz.
- **Butunlay bloklangan manzilga ulana olmaydi.** Agar tarmoq saytning nomini emas, balki IP manzilining oʻzini bloklasa, faqat VPN yoki shunga oʻxshash tunnel orqali oʻtish mumkin. Agar tarmoq ilovaning trafigini shunchaki tanib qolmay, uning serverlari manzillarining oʻzini bloklasa, Shroudly buni bir qatorda aytadi; unda yechim ilovaning oʻz proksi sozlamasi yoki VPN boʻladi, chunki Shroudly VPN emas.
- **U uzilgan aloqani qaytara olmaydi.** Faqat mamlakatning oʻz tarmogʻi ishlaganda Shroudly buni aytadi; [Internet oʻchirilishi: nima hali ishlaydi](Shutdowns-uz) yana nima yordam berishi mumkinligini tushuntiradi.

## Yuklab olish va oʻrnatish

Bu havolalar har doim eng soʻnggi versiyani yuklab beradi:

| Tizim | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 yoki yangiroq** | [Oʻrnatish fayli (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Oʻrnatish fayli (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **Windows 10 / 11 (32-bit)** | [Oʻrnatish fayli (.exe)](https://shroudly.codeshare.me/dl/windows-ia32) | |
| **Windows 7 / 8 / 8.1** | [Oʻrnatish fayli (.exe)](https://shroudly.codeshare.me/dl/windows7) (32/64-bit) | |
| **macOS 12 yoki yangiroq** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Istalgan Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Linux ARM 32-bit (armhf, Raspberry Pi OS 32-bit)** | | [AppImage](https://shroudly.codeshare.me/dl/linux-armv7l) · [.deb](https://shroudly.codeshare.me/dl/linux-armhf-deb) |
| **Android 8 yoki undan yangisi** | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) |
| **App Store** (iPhone, iPad: iOS 16+ · Mac: macOS 13+) | [App Store](https://apps.apple.com/app/id6830329471) | [App Store](https://apps.apple.com/app/id6830329471) |

- **Windows:** oʻrnatish faylini ishga tushiring. Birinchi marta Windows *“Windows kompyuteringizni himoya qildi”* (Windows protected your PC) deb koʻrsatsa, ketma-ket **Batafsil maʼlumot (More info) → Baribir ishga tushirish (Run anyway)** tugmalarini bosing.
- **macOS:** `.dmg` faylini oching va Shroudlyni Applications jildiga sudrab oʻtkazing. Birinchi marta macOS uni ochmasa, bir marta ochib koʻring, soʻng **Tizim sozlamalari (System Settings) → Maxfiylik va xavfsizlik (Privacy & Security)** boʻlimiga oʻting va **Baribir ochish (Open Anyway)** tugmasini bosing.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, soʻng faylni ishga tushiring.
- **Android:** quyidagi “Android” boʻlimiga qarang.

Windows va macOSdagi bu birinchi oʻrnatish qadamlari faqat bir marta kerak boʻladi. Relizlar qanday imzolanishi [kodni imzolash siyosatida](https://github.com/umutxyp/Shroudly#code-signing-policy) yozilgan.

Linux uchun glibc 2.28 yoki undan yangisi kerak (Debian 10, Ubuntu 18.04, Fedora 29 yoki undan keyingilari). Administrator huquqlari faqat Kengaytirilgan rejim uchun kerak.

**Yangilanishlar oʻz-oʻzidan oʻrnatiladi.** Shroudly ishga tushganda va har yarim soatda yangi versiya bor-yoʻqligini tekshiradi, uni fonda yuklab oladi va keyingi safar qayta ishga tushganda oʻrnatadi. Agar Shroudly orqali oʻyin yoki Discord qoʻngʻirogʻi davom etayotgan boʻlsa, ular yopilguncha kutadi.

### Android

Android uchun Shroudlyga Android 8 yoki undan yangisi kerak, root talab qilinmaydi. Taxminan 1 MB hajmli bitta APK istalgan telefon va planshetga mos keladi (ARM 64-bit, ARM 32-bit va x86_64). U [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly)da ham bor, u yerdagisini Play oʻzi yangilaydi; [bu havola](https://shroudly.codeshare.me/dl/android) har doim eng soʻnggi APKni beradi.

1. Havolani telefoningizda oching va yuklab olingan `Shroudly-…-Android.apk` faylini oching.
2. Birinchi marta Android shu manbadan (brauzeringizdan) oʻrnatishga ruxsat berishingizni soʻraydi. Bir marta ruxsat bering, orqaga qayting va **Oʻrnatish** tugmasini bosing.
3. Shroudlyni oching va katta **Boshlash** tugmasini bosing.
4. Android Shroudlyga VPN ulanishini sozlashga ruxsat berasizmi, deb soʻraydi. Ruxsat bering: Android bir ilovaga boshqa ilovalarning ulanishlarini oʻtkazishga faqat shu yoʻl bilan imkon beradi. VPN telefon ichida qoladi; hech narsa server orqali oʻtmaydi.

- **Barcha ilovalar Shroudly orqali oʻtadi:** brauzerlar, Discord (ovozli qoʻngʻiroqlar ham), Roblox va boshqa oʻyinlar. Alohida rejimlar yoʻq; kompyuterdagi kabi avtomatik usullar va shifrlangan DNS ishlatiladi, ilovalarning oʻzlari yuboradigan shifrlanmagan DNS soʻrovlari ham shifrlanadi.
- **Tezkor sozlamalar plitkasi:** ilovani ochmasdan himoyani yoqib-oʻchirish uchun ekranning yuqorisidan pastga tortiladigan panelga Shroudly plitkasini qoʻshing. Shroudly’ni ochish uchun plitkani bosib turing. **Sozlamalar → Tezkor sozlamalar plitkasi** uni siz uchun qo‘shadi (Android 13 va undan keyingilarida bir bosishda).
- **Doimiy VPN:** Androidning VPN sozlamalarida Shroudlyni oching va doimiy VPNni (Always-on VPN) yoqing; shunda telefon qayta ishga tushgandan keyin himoya oʻz-oʻzidan qaytadi.
- **Sozlamalar** (menyudagi oxirgi belgi): **Til** (telefon tili yoki Shroudlyning 31 tilidan biri), **Urgʻu rangi**, **Shroudlyʼni chetlab oʻtadigan ilovalar** (yoki aksincha: Shroudly orqali faqat siz tanlagan ilovalar oʻtadi), **Tezkor sozlamalar plitkasi**, **Telefon yonganda ishga tushirish**, **Meni jonli hisobga qoʻshish** va **Reklama va kuzatuvchilarni bloklash**. Rejim, usul (standart holatda avtomatik), DNS server, QUIC va IPv6 hamda avtomatlashtirish ilovalari **Qoʻshimcha** boʻlimida; u yerda biror narsa sozlangan boʻlsa, oʻzi ochiladi.
- **Faqat proksi** (Sozlamalar → Qoʻshimcha → Rejim): VPN oʻrniga Shroudly `127.0.0.1:10808` manzilida proksi sifatida ishlaydi (SOCKS5 va HTTP), shu tufayli boshqa VPN ilovasi ulangan holda qola oladi. Shroudly orqali faqat uni ishlatishga sozlangan ilovalar oʻtadi: Wi-Fi tarmogʻi sozlamalarida proksini qoʻlda, host `127.0.0.1` va port `10808` qilib qoʻying yoki ilovaning oʻz proksi sozlamasidan foydalaning. VPN ruxsati soʻralmaydi.
- **Avtomatlashtirish ilovalariga ruxsat berish** (Sozlamalar → Qoʻshimcha, standart holatda oʻchiq): Tasker, MacroDroid va shunga oʻxshash ilovalar himoyani yoqib-oʻchira oladi, masalan, oʻyin ochilganda yoqadi, yopilganda oʻchiradi. Ular `me.codeshare.shroudly` paketiga `me.codeshare.shroudly.action.START`, `STOP` yoki `TOGGLE` amali bilan translyatsiya yuboradi. Android himoyaning fonda ishga tushishiga ruxsat bermasa, bildirishnoma uni bir bosishda yoqadi; Shroudly’ning batareya sarfi cheklanmagan boʻlsa, bosmasdan ishga tushadi.
- **Himoya toʻxtaganda xabar beradi:** boshqa VPN ilovasi yoki Android uni oʻchirsa yoki biror xato uni toʻxtatsa, bildirishnoma bu haqda aytadi, shunda ilovalaringiz toʻgʻridan-toʻgʻri ulanayotganini bilasiz.
- **Yangilanishlar:** GitHubdagi APK yangi versiya chiqqanda bir marta xabar beradi. **Yuklab olish va oʻrnatish** tugmasini bosing: Shroudly uni yuklab oladi, loyihaning oʻz kaliti bilan imzolanganini tekshiradi va Android tasdiqlashni soʻraydi; birinchi marta Android Shroudlyga ilova oʻrnatishga ruxsat berishni soʻraydi. Sertifikatning SHA-256 qiymati: `23:AC:01:4B:72:26:34:3B:74:C7:C9:C0:A4:FD:6F:1D:ED:97:51:8A:3B:FD:35:BC:DE:65:B6:C1:EC:A8:BD:76`. Google Playdan oʻrnatilgan nusxani Play yangilaydi.
- **Androidda nima qila olmaydi:** Kengaytirilgan rejim yoʻq (buning uchun root kerak boʻlardi). Android bir vaqtda faqat bitta VPNga ruxsat beradi, shuning uchun Shroudly va boshqa VPN ilovasi birga yoqilgan boʻla olmaydi. **Faqat proksi** tanlanganda (yuqoriga qarang) Shroudly VPN’ni boshqa ilovaga qoldiradi.
- **2.6.52 dan boshlab:** bosh ekran vidjeti va sozlamalarda **Shu qurilma orqali yordam berish**: himoya yoqilgan va telefon Wi-Fi orqali quvvatlanayotganda Shroudly tsenzura bor mamlakatlardagi odamlarga yordam beradi.

### Android TV va Google TV

Xuddi shu APK Android TV va Google TV’da ham ishlaydi (Android 8 yoki yangisi, Shroudly 2.6.50 dan boshlab) va televizordagi barcha ilovalarni qamraydi: YouTube, brauzerlar, striming ilovalari. APK’ni fayl menejeri ilovasi yoki "Send files to TV" orqali televizorga o‘tkazing, oching va o‘rnatishga ruxsat bering; shundan so‘ng Shroudly televizorning ilovalar qatorida bo‘ladi. Pult bilan ishlatiladi: o‘qlar ramkani **Boshlash** tugmasiga olib boradi, OK himoyani yoqadi. Android bir marta VPN ruxsatini so‘raydi: pastga bosing, so‘ng **OK** ga o‘ting.

### iPhone, iPad, Mac va Apple TV

Shroudly iPhone va iPad'da (iOS 16 yoki yangiroq), Mac'da (macOS 13 yoki yangiroq) va Apple TV'da (tvOS 17 yoki yangiroq) ishlaydi. iPhone, iPad va Mac uchun uni **[App Store](https://apps.apple.com/app/id6830329471)**'dan o'rnating — App Store uni o'zi yangilaydi (Apple TV hozircha App Store'da yo'q). App Store'siz: har bir [relizda](https://github.com/umutxyp/Shroudly/releases/latest) iPhone va iPad uchun `Shroudly-…-iOS.ipa` bor — uni **TrollStore** bilan o'rnating yoki **pullik** Apple dasturchi hisobi bilan imzolang (bepul Apple ID VPN ruxsatini olib tashlaydi).

1. Shroudly’ni oching va katta tugmani bosing (Apple TV’da pult bilan).
2. Tizim so‘ragan VPN konfiguratsiyasiga ruxsat bering: VPN qurilmada qoladi, hech narsa bizning serverlarimizdan o‘tmaydi.

- **Barcha ilovalar Shroudly orqali o‘tadi**, bosh ekranda jonli statistika bor.
- **Sozlamalar:** usul, urg‘u rangi, QUIC va IPv6’ni o‘chirish, **Himoyani yoqilgan holda saqlash**, **Meni jonli hisobga qoʻshish**, **Reklama va kuzatuvchilarni bloklash**, o‘z **DNS server** va **Oʻz serveringiz**.
- Bosh ekran, qulf ekrani va Mac ish stoli uchun **vidjetlar**, **Boshqaruv markazidagi** tugma (iOS 18) va ishga tushirish-to‘xtatish uchun **Tezkor buyruqlar**.
- **Haqida → Shu qurilma orqali yordam berish:** ilova ochiq turganda (Mac’da — ishlab turganda) Shroudly Tor tarmog‘ining Snowflake’i orqali tsenzura bor mamlakatlardagi odamlarga yordam beradi.
- **Apple qurilmalarida mumkin emas:** kengaytirilgan rejim va faqat ayrim ilovalarni Shroudly orqali o‘tkazish.

## Birinchi ishga tushirish

1. Shroudlyni oching va **Boshlash** tugmasini bosing.
2. Bloklangan saytni oching. Birinchi safar Shroudly tarmogʻingiz talab qiladigan usulni topishi uchun biroz vaqt ketishi mumkin; keyin esa sayt darhol ochiladi.
3. Agar Shroudly nimanidir yoqqani yoki qayta ishga tushirgani haqida qisqa qator koʻrsatsa, muammo shu bilan hal boʻlgan: boshqa hech narsa qilish shart emas.
4. Toʻxtatish uchun **Toʻxtatish** tugmasini bosing. Hammasi avvalgi holiga qaytadi.

Oynasini yopganingizda Shroudly fonda ishlashda davom etadi, uning belgisi esa bildirishnomalar sohasida (macOSda menyu satrida) turadi. Himoyani yoqilgan holda qoldirgan-qoldirmaganingizni eslab qoladi, shuning uchun qayta ishga tushgandan keyin ham xuddi shu holatda qaytadi. **Tizimga kirishda ishga tushirish** uni kompyuteringiz bilan birga ishga tushiradi.

## Sozlamalar

Sozlamalar toʻrtta yorliqdan iborat: **Umumiy**, **Ulanish**, **Server va ulashish** va **Dastur**.

- **Til:** ilova tizimingiz tiliga moslashadi, tilni shu yerda oʻzgartirish mumkin.
- **Chetlab oʻtish strategiyasi** (Ulanish → DPI filtrini chetlab oʻtish): **Avto (tavsiya etiladi)** har bir bloklangan sayt uchun ishlaydigan usulni oʻzi topadi; shunday qoldiring. Doimiy usulni tanlash buni oʻchiradi. Oxirgisi, **Oʻchiq (faqat shifrlangan DNS)**, har bir ulanishni ilova yuborgandek qoldiradi va faqat DNSni shifrlaydi.
- **DNS soxtalashtirishdan himoya:** nom soʻrovlarini shifrlangan DNS orqali yuboradi, shuning uchun tarmogʻingizdan keladigan soxta javoblar sizga yetib kelmaydi. Yoqilgan holda qoldiring.
- **DNS server:** **Avtomatik** Shroudly’ning shifrlangan DNS’idan foydalanadi. Oʻz serveringizdan foydalanish uchun uning turini tanlang (HTTPS orqali DNS, TLS orqali DNS, TCP orqali DNS yoki oddiy DNS), manzilini yozing va **Foydalanish** tugmasini bosing: Shroudly undan bir marta soʻraydi va javobni koʻrsatadi. TCP orqali DNS tarmoq UDP 53 portini toʻsadigan yoki soxtalashtiradigan joylarda yordam beradi. Serveringiz javob berishni toʻxtatsa, qaytguncha Shroudly’ning shifrlangan DNS’i javob beradi. Android’da Sozlamalar → Qoʻshimcha boʻlimida. **Faqat shu server** belgilangan bo‘lsa, hech qachon boshqasidan so‘ralmaydi: serveringiz javob bermasa, nom so‘rovlari u javob bermaguncha bajarilmaydi (serverni sinash uchun yoki so‘rovlaringizni boshqa hech kim ko‘rmasligi kerak bo‘lganda).
- **Yoʻnaltirish:** **Barcha saytlar (tavsiya etiladi)** har bir saytni Shroudly orqali oʻtkazadi, shuning uchun bloklangan sayt uni oldindan koʻrsatib qoʻymasangiz ham ishlaydi; bloklanmagan saytlar oʻzgarishsiz oʻtkaziladi. **Faqat roʻyxatdagi saytlar** faqat roʻyxatdagi saytlarni Shroudly orqali oʻtkazadi; roʻyxat avtomatik yangilanib turadi, oʻz roʻyxatingizni ham yozishingiz mumkin.
- **Discord ilovasi** (Windows, macOS): Discord ilovasi ochilishdan oldin yangilanishlarni tekshiradi va bu tekshiruv tizim proksisini eʼtiborga olmaydi, shuning uchun filtrlanadigan tarmoqda Discord "Checking for updates" (yangilanishlar tekshirilmoqda) holatida qotib qolishi mumkin. Bu sozlama Discordning sozlamalar fayliga bitta qator qoʻshib, uni Shroudly orqali oʻtkazadi; sozlama oʻchirilganda bu qator olib tashlanadi. Tarmogʻingizda Discord bloklangan boʻlsa, Shroudly bu sozlamani oʻzi yoqadi va qotib qolgan Discordni qayta ishga tushiradi; allaqachon ishlab turgan Discordga tegmaydi.
- **Oʻyinlar va ilovalar (Roblox)** (Windows, macOS): baʼzi dasturlar tizim proksisini eʼtiborga olmaydi, lekin `HTTPS_PROXY` sozlamasiga amal qiladi; Roblox, Roblox Studio va ularning oʻrnatuvchilari ham shular jumlasidan. Bu sozlama ularni Shroudly orqali oʻtkazadi. Tarmogʻingizda Roblox bloklangan boʻlsa, Shroudly bu sozlamani oʻzi yoqadi, Roblox yoki uning oʻrnatuvchisi Shroudlyni chetlab ochilgan boʻlsa, uni oʻzi orqali qayta ishga tushiradi. Shroudly Roblox Studioni hech qachon yopmaydi, chunki unda saqlanmagan ish boʻlishi mumkin: Shroudly soʻrasa, ishingizni saqlang, Studioni yoping va qayta oching.
- **Oʻyinlar va ilovalar (Roblox)** yoqilgan paytda Roblox havolalari (saytdagi oʻyinni yoki Roblox Studio’ni ishga tushiradigan tugmalar, Bloxstrap kabi ishga tushirgichlar orqali ham) oʻz dasturini Shroudly orqali ochadi, shuning uchun saytdan ochilgan Roblox Studio ham u orqali oʻtadi; Windows’da rejim oʻchirilganda, Shroudly yopilganda yoki oʻchirib tashlanganda havolalar avvalgi holiga qaytariladi. Tizim proksisini umuman oʻqimaydigan dasturlar, masalan, botlar va buyruq satri vositalari (Node.js’dagilari ham), bu rejimda ham Shroudly orqali oʻtadi: allaqachon ochiq boʻlganlarini qayta ishga tushiring. DNS javoblarini soxtalashtiradigan tarmoqda Shroudly bu rejimni oʻzi yoqadi.
- Windowsda Oʻyinlar va ilovalar rejimi dasturlar uchun qiladigan sozlama faqat joriy Windows seansida amal qiladi: tizimdan chiqqaningizda yoki qayta ishga tushirganingizda yoʻqoladi, shuning uchun umumiy kompyuterda (internet-kafe, sinfxona) yoki disk tasvirida hech narsa qolmaydi.
- **Kengaytirilgan rejim** (Windows x64, Linux): ulanishlarning faqat boshlanishini emas, balki butun jarayonini kuzatadigan tarmoqlar uchun. U bevosita paketlarning oʻzi bilan ishlaydi, shuning uchun hech qanday proksi sozlamasiga amal qilmaydigan dasturlarni ham qamrab oladi. Biror saytga kerak boʻlsa, Shroudly uni oʻzi yoqadi va avval sababini aytadi; kompyuteringiz administrator ruxsatini soʻraganda ruxsat bering. Oʻchirilganda yoki ilovadan chiqilganda qilgan barcha oʻzgarishlarini bekor qiladi.
- Kengaytirilgan rejim mahalliy tarmogʻingizga tegmaydi (router, printerlar, yaqin atrofdagi boshqa kompyuterlar). Oʻyinning firibgarlikka qarshi tizimi (Vanguard, Easy Anti-Cheat, BattlEye, FACEIT va shunga oʻxshashlar) ishlayotganda Shroudly uni oʻzi yoqmaydi; uni baribir oʻzingiz yoqishingiz mumkin. Anti-cheat faqat uning oʻyini oʻynalayotganda hisobga olinadi: oʻyin ochiq boʻlmasa ham fonda ishlashda davom etadigan xizmati (masalan, Riot Vanguard’niki) Shroudly’ga uni yoqishga xalaqit bermaydi.
- Oʻzingiz oʻchirgan sozlama ikki hafta oʻchiq qoladi; shundan keyin xuddi shu muammo yana paydo boʻlsa, Shroudly uni qayta yoqishi mumkin.
- **Saytni tekshirish:** sayt manzilini kiriting; Shroudly unda barcha usullarni sinab koʻradi va saytni nima bloklayotganini, qaysi usul ishlashini yoki sayt sizni oʻzi rad etayotganini aytadi.
- **Yangilanishlarni avtomatik oʻrnatish**, **Bildirishnomalarni koʻrsatish**, **Meni jonli hisobga qoʻshish** (ishlab turgan nusxalarning anonim soni; Maxfiylik boʻlimiga qarang), **Treyga yigʻish** va **Bildirishnomalar sohasida belgini koʻrsatish**: belgi yashirilgan boʻlsa, oynani ochish uchun Shroudlyni qaytadan ishga tushiring.
- **Reklama va kuzatuvchilarni bloklash** (standart holatda oʻchiq): ochiq reklama va kuzatuvchilar roʻyxatidagi ([StevenBlack/hosts](https://github.com/StevenBlack/hosts)) nomlar Shroudly orqali oʻtadigan barcha ilovalarda javobsiz qoladi. Roʻyxat Shroudly orqali yuklab olinadi va har hafta yangilanadi. Biror sayt buzilsa, uni **Hech qachon bloklanmaydigan saytlar** roʻyxatiga qoʻshing. Bloklangan soʻrovlar soni statistikada koʻrsatiladi; ular haqida hech narsa yozilmaydi va yuborilmaydi.
- **Oʻz serveringiz** (Server va ulashish; Android’da Sozlamalar → Qoʻshimcha): har bir sayt siz koʻrsatgan server orqali oʻtadi; u `socks5://`, `http://` yoki Shadowsocks `ss://` havolasi sifatida beriladi. Shroudly foydalanishdan oldin u orqali sayt ochadi va ishlamasa sababini aytadi; ishlashdan toʻxtasa, asosiy oyna buni aytadi. Oʻchirish paytida mamlakat ichidagi va dunyoga hali yetadigan server chiqish yoʻlidir. Server qaysi saytlarni ochayotganingizni koʻradi: faqat ishonadigan serverdan foydalaning. DNS so‘rovlari ham u orqali o‘tadi, shuning uchun provayderingiz ularning birortasini ko‘rmaydi, asosiy oyna esa saytlar ko‘radigan manzilni ko‘rsatadi.
- **Ulanishimni ulashish** (Server va ulashish, kompyuter; oʻzingiz yoqmaguningizcha oʻchirilgan): havolani bergan odamlaringiz **Oʻz serveringiz** yoki istalgan Shadowsocks ilovasi bilan internetingizdan Shroudly orqali foydalanadi; bir tarmoqda darhol, internet orqali esa routeringiz kirish yoʻlini ochgan joyda. Ular faqat saytlarga yetadi, hech qachon kompyuteringizga yoki uy tarmogʻingizga emas; ular ochgan narsa sizning ulanishingiz orqali chiqadi, shuning uchun havolani faqat ishonadigan odamlaringizga bering. **Yangi havola** eski havolani darhol toʻxtatadi.
- **Shroudly’ni ulashish** (Android, Haqida; GitHub’dagi APK): ilovaning oʻzini Bluetooth, yaqin atrofda ulashish ilovasi yoki messenjer orqali boshqa telefonga yuboradi — yuklab olish sahifasiga kirib boʻlmagan holat uchun.
- **Senzura bor mamlakatlardagi odamlarga yordam berish** (Server va ulashish): Bu yoqilgan ekan, internetni senzura qiladigan mamlakatlardagi odamlar bloklarni chetlab oʻtish uchun bu kompyuter ulanishining kichik bir qismidan foydalanadi. Siz uchun xavfsiz: ular bu kompyuterga ham, tarmogʻingizga ham yeta olmaydi, ochganlari shifrlangan holda qoladi, ochgan saytlari esa hech qachon manzilingizni koʻrmaydi. Hech narsa yozib olinmaydi, ulanishingiz faqat kimgadir yordam berilayotganda ishlatiladi. Qanday ishlaydi: ular Tor tarmogʻining Snowflake’i orqali keladi, shuning uchun ochganlari sizning emas, Tor serverlaridan chiqadi.
- **Senzura bor mamlakatlardagi odamlarga yordam berish** (Android, iPhone, iPad: Haqida): Internetni senzura qiladigan mamlakatlardagi odamlar bloklarni chetlab oʻtish uchun bu telefon ulanishining kichik bir qismidan foydalana oladi. Telefonda buni aynan shu maqsadda yaratilgan bepul ilova qiladi, yoqish-oʻchirish ham oʻsha yerda: Psiphon’ning Conduit ilovasi yoki Orbot’ning Kindness Mode rejimi. Siz uchun xavfsiz: ular telefoningizga ham, tarmogʻingizga ham yeta olmaydi, ochgan saytlari esa hech qachon manzilingizni koʻrmaydi.
- **Shroudlydan chiqish:** himoyani toʻxtatadi va barcha sozlamalarni avvalgi holiga qaytaradi.
- **Androidda**, **Sozlamalar** ichida: **Meni jonli hisobga qoʻshish** (Maxfiylikka qarang) va **Reklama va kuzatuvchilarni bloklash** (Google Play nusxasida yoʻq); qolgani yuqoridagi Android boʻlimida tasvirlangan. Ilova telefon tiliga ergashadi (Android 13 va undan keyingi versiyalarda tizim sozlamalarida faqat Shroudly uchun til tanlash ham mumkin).

## Biror narsa ochilmasa

Quyidagilarni tartib bilan bajaring; aksariyat muammolar ulardan birida hal boʻladi.

1. **Yangilang.** **Haqida** sahifasidagi versiyani eng soʻnggi reliz bilan solishtiring.
2. **Bir vaqtda faqat bitta vositadan foydalaning.** Boshqa chetlab oʻtish vositalari va VPNlar (GoodbyeDPI, zapret, SplitWire, WARP, VPN ilovalari) xuddi shu ulanishlarni yoki tizim proksisini oʻzgartiradi. Shroudly ulardan birini aniqlasa, bu haqda **Jurnal** boʻlimiga yozadi. Qolganlarini yoping, soʻng **Himoyani yoqish** tugmasini yana bosing.
3. **Himoyani yoqilgan holda qoldiring.** Har bir oʻchirib-yoqish ulangan ilovalarning aloqasini uzib qoʻyadi.
4. **Shroudlyga ishini tugatishga imkon bering.** U Discord, Roblox va Roblox Studio uchun ham kerakli narsani oʻzi yoqadi va bu haqda bir qatorda aytadi. Kompyuteringiz **Kengaytirilgan rejim** uchun ruxsat soʻrasa, ruxsat bering. Shroudly Roblox Studioni qayta ochishni soʻrasa, avval ishingizni saqlang.
5. **Dastur hech qanday proksi sozlamasiga amal qilmayapti:** **Kengaytirilgan rejim**ni yoqing (Windows x64, Linux). **DNS soxtalashtirishdan himoya** yoqilgan bo‘lsa, kengaytirilgan rejim o‘sha dasturning DNS so‘rovlariga ham shifrlangan DNS bilan javob beradi, shuning uchun DNSda bloklangan nomlar ham ochiladi. 2.6.16 dan boshlab tarmoq bunday dasturni (masalan, Discord botini) bloklaganda Shroudly buni o‘zi sezadi va u uchun Kengaytirilgan rejimni yoqadi, dastur nomini bir qatorda aytadi.
6. **Sayt bir brauzerda ochiladi, boshqasida ochilmaydi:** u brauzer Shroudlyni chetlab oʻtmoqda, odatda oʻzining proksi yoki VPN sozlamasi yoxud biror kengaytma sababli. Shroudly brauzer nomini bir qatorda aytadi; oʻsha sozlama yoki kengaytmani oʻchiring yoki boshqa brauzerdan foydalaning. Agar Firefox tizim proksisidan foydalanmaydigan qilib sozlangan boʻlsa, Firefoxni yopishingiz bilan Shroudly sozlamani qaytaradi.
7. **Hali ham ishlamasa:** **Saytni tekshirish** funksiyasidan foydalaning. Uning javobi muammo nimada ekanini aytib beradi.

**Androidda:**

- Boshqa VPN ilovasi yoqilmaganiga ishonch hosil qiling. Android bir vaqtda faqat bitta VPNga ruxsat beradi, boshqasini yoqish esa Shroudlyni toʻxtatadi. Boshqa VPN ilovasini yoqiq saqlash uchun Sozlamalar → Rejim ichida **Faqat proksi** ni tanlang.
- Himoya toʻxtagan boʻlsa, bildirishnoma sababini aytadi. Shroudlyni oching va **Himoyani yoqish** tugmasini bosing. Doimiy VPN yoqilgan boʻlsa, himoya qayta ishga tushirilgandan keyin oʻz-oʻzidan qaytadi. Agar telefon Shroudly'ni yopgan bo‘lsa (masalan, ekran qulflanganida), tarmoq paydo bo‘lishi bilan u o‘zi qayta yoqiladi; faqat o‘zingiz o‘chirgan bo‘lsangiz o‘chiq qoladi.
- Baʼzi telefonlar batareyani tejash uchun fondagi ilovalarni yopadi. Himoya qayta-qayta toʻxtayversa, Shroudlyga fonda batareya cheklovisiz ishlashga ruxsat bering (sozlamaning nomi telefonga qarab har xil).
- Himoyani yoqishdan oldin allaqachon ulangan ilovani yopib, qayta ochish kerak boʻlishi mumkin.

## Xabarlar nimani anglatadi

| Xabar | Maʼnosi |
|----|----|
| *bu yerda bloklangan, … bilan ochildi* | Sayt tarmogʻingizda bloklangan va Shroudly uni ochadigan usulni topdi. Hech narsa qilish shart emas. |
| *… the browser refused the certificate the server sent after …* | Saytlar oldidagi ba’zi himoya xizmatlari (masalan, DDoS-Guard) bir usulni noto‘g‘ri o‘qib, saytga tegishli bo‘lmagan sertifikat bilan javob beradi va brauzer sertifikat xatosini ko‘rsatadi. Shroudly o‘sha saytni allaqachon boshqa usulga o‘tkazgan: sahifani bir marta yangilang. |
| *Bu tarmoqda Discord bloklangan …* / *Bu tarmoqda Roblox bloklangan …* | Shroudly bu ilovaga kerakli narsani oʻzi yoqdi. Hech narsa qilish shart emas. |
| *Roblox ulana olmayotgan edi …* | Shroudly Robloxni oʻzi orqali qayta ishga tushirdi. Oʻyiningizga qayta kiring. |
| *Roblox Studio Shroudly uni oʻzi orqali oʻtkazishga ulgurmasdan oldin ochilgan …* | Ishingizni saqlang, Roblox Studioni yoping va qayta oching. |
| *Bu tarmoqda … uchun Kengaytirilgan rejim kerak …* | Kompyuteringiz ruxsat soʻraganda ruxsat bering. |
| *hech qanday usul bilan ochilmadi* | Barcha usullar rad etildi. Bunday chuqur filtrlaydigan tarmoqlarda odatda **Kengaytirilgan rejim** yordam beradi. |
| *ulanadi, keyin tarmoq uni uzib qoʻyadi* | Tarmoq ulanishning boshlanishiga ruxsat beradi, soʻng uni toʻxtatadi. **Kengaytirilgan rejim** yordam berishi mumkin. Agar sayt manzilining oʻzi bloklangan boʻlsa, faqat VPN orqali oʻtish mumkin. |
| *… serverlari bu tarmoqda umuman javob bermaydi* | Tarmoq bu xizmat serverlarini manzili boʻyicha bloklaydi (baʼzi tarmoqlarda Roblox serverlarini). Buni kompyuteringizdagi hech bir usul chetlab oʻta olmaydi, faqat VPN. |
| *javob bermayapti, saytning qolgan qismi esa Shroudly orqali ishlayapti* | Qolgan qismi ishlayotgan saytning bitta manzili (API, treker) javob bermayapti. Bu bloklash emas; hech narsa qilish shart emas. |
| *ulanishni serverning oʻzi rad etdi* | Ulanishni tarmoq emas, saytning oʻzi rad etdi. Bu bloklash emas. |
| *Shuningdek ishlamoqda: …* | Bir vaqtning oʻzida boshqa chetlab oʻtish vositasi yoki VPN ishlayapti. Ulardan birini yoping. |
| *Boshqa dastur tizim proksisini oʻzgartirdi* | VPN yoki boshqa vosita tizim proksisini egallab oldi. Uni yoping yoki Shroudlyni qaytadan tizim proksisi qilib qoʻyadigan tugmani bosing. |
| *Bu tarmoqda shifrlangan DNS bloklangan* | Shroudly oʻzi boshqa yoʻllarni sinab koʻrishda davom etadi; ulardan biri ishlamaguncha baʼzi saytlar sekin ochilishi mumkin. |
| *DNS serveringiz … javob bermayapti …* | Sozlamalarda tanlangan DNS server javob bermayapti; hozircha Shroudly’ning shifrlangan DNS’i javob beradi. Manzilini tekshiring yoki **DNS server**ni yana **Avtomatik** qiling. |
| *… hech narsa ishlamayotgan …* | Endi ishlamayotgan proksi vositasi (ByeDPI, eski VPN) oʻzini koʻrsatadigan sozlama qoldirgan. Shroudly qoʻlidan kelganini oʻzi tuzatadi (Discord Drover fayllarini bir chetga olib, Discord’ni qayta ishga tushiradi); boshqa dastur uchun proksini uning sozlamalaridan olib tashlang yoki oʻsha vositani qayta ishga tushiring. Shroudly Windows’ning WinHTTP proksisini tozalashni taklif qilsa, ruxsat bering. |
| *… Shroudly orqali oʻtmayapti: uning oʻz proksi yoki VPN sozlamasi yoki kengaytma xalaqit bermoqda …* | U brauzer Shroudlyni chetlab oʻtmoqda. Uning oʻz proksi yoki VPN sozlamasini yoxud kengaytmani oʻchiring yoki boshqa brauzerdan foydalaning. |
| *Firefox tizim proksisidan foydalanmaydigan qilib sozlangan, shuning uchun Shroudly orqali oʻtmaydi …* | Firefoxni yoping; Shroudly uni yana tizim proksisidan foydalanadigan qilib sozlaydi. Oʻzingiz kiritgan proksiga hech qachon tegilmaydi. |
| *Himoya Android tomonidan o‘chirildi, odatda boshqa VPN ilovasi yoqilgani uchun* (Android) | Boshqa VPN ilovasini oʻchiring, soʻng Shroudlyni oching va **Himoyani yoqish** tugmasini bosing. |
| *Himoya xato tufayli to‘xtadi, shuning uchun ilovalaringiz hozir to‘g‘ridan-to‘g‘ri ulanmoqda …* (Android) | Shroudlyni oching va **Himoyani yoqish** tugmasini qayta bosing. Ungacha ilovalaringiz toʻgʻridan-toʻgʻri ulanadi. |
| *Wi-Fi sozlamalarida qolib ketgan proksi* (Android) | Wi-Fi tarmogʻingiz proksisi endi ishlamayotgan ilovani koʻrsatmoqda. Wi-Fi sozlamalarida tarmoqni ochib, proksini «Yoʻq» qilib qoʻying. |

## Maxfiylik

Shroudly shaxsiy maʼlumotlarni toʻplamaydi va unda hisob yoʻq. U faqat quyidagilar bilan bogʻlanadi:

- **Jonli hisob** — faqat **Meni jonli hisobga qoʻshish** yoqilgan boʻlsa va faqat himoya yoqilgan paytda: himoya har safar ishga tushganda oʻzgaradigan tasodifiy raqam (Sozlamalar boʻlimida, kompyuterda ham, Androidda ham). Hech qanday manzil yoki boshqa maʼlumot saqlanmaydi. Ilovadagi xarita shu sanoqdan tuziladi: hozir har bir mamlakat va shaharda nechta ilova ochiq. Mamlakat va taxminiy shahar faqat ilova sanalayotgan paytda serverimiz xotirasida, manzilsiz saqlanadi, shaharda esa son kamida uchta ilova ochiq bo‘lgandagina ko‘rinadi.
- **GitHub** — yangilanishlar va bloklangan saytlar roʻyxati uchun. **Reklama va kuzatuvchilarni bloklash** yoqilgan boʻlsa, haftada bir marta reklama va kuzatuvchilar roʻyxati uchun ham.
- **Shifrlangan DNS serverlari** (masalan, Cloudflare, Google va Quad9) — **DNS soxtalashtirishdan himoya** yoqilgan paytda nom soʻrovlari uchun. Yoki **DNS server** boʻlimida tanlagan serveringiz. Tizimingizning oʻz DNS’idan faqat bular bilmagan nom soʻraladi (masalan, intranet nomi). Shifrlangan DNS bergan manzillariga umuman yetib bo‘lmaydigan sayt haqida ham so‘raladi, chunki uning mamlakatingizdagi keshiga yetish mumkin; **Faqat shu server** tanlanganda hech qachon.
- **Discordning yangilanish serverlari** — faqat **Discord ilovasi** yoqilgan boʻlsa; Discordning oʻzi soʻraydigan narsaning aynan oʻzini soʻraydi.
- **Saytning oʻzi** — **Saytni tekshirish** funksiyasidan foydalanganingizda yoki sayt qayta-qayta uzilib qolganda, bir marta: sayt sizni oʻzi rad etayotgan-etmayotganini bilish uchun uning bosh sahifasiga bitta oddiy soʻrov.
- **Discord yoki Roblox** — faqat himoya yoqilgan paytda va faqat shu ilova oʻrnatilgan boʻlsa, koʻpi bilan olti soatda bir marta: tarmogʻingiz ularni bloklayotgan-bloklamayotganini bilish uchun ilovaning oʻzi qiladigan xuddi shunday nom soʻrovi va ularning serveriga ulanish. Siz haqingizda hech narsa yuborilmaydi.
- **Oʻz serveringiz**, agar sozlagan boʻlsangiz: har bir sayt oʻsha server orqali oʻtadi, shuning uchun u qaysi saytlarni ochayotganingizni koʻradi (ularda oʻqiganingiz shifrlangan holda qoladi).
- **Routeringiz**, faqat **Ulanishimni ulashish** yoqilgan paytda: undan (UPnP orqali) bitta portni kompyuteringizga yoʻnaltirish va ulashish toʻxtaganda buni toʻxtatish soʻraladi. Shroudly ulanganlar va ular nima ochgani haqida hech narsa yozmaydi, faqat hozir nechta odam ulanganini biladi.

Qaysi bloklangan sayt qaysi usul bilan ochilgani faqat kompyuteringizda, cheklangan muddat davomida eslab qolinadi va hech qayerga yuborilmaydi. Har bir xizmatning maxfiylik siyosatiga havolalar bilan toʻliq tavsif [README](https://github.com/umutxyp/Shroudly#privacy) faylida keltirilgan.

**Android ilovasi** ham hech narsa toʻplamaydi. U ham xuddi shu jonli hisobga aynan shu tarzda qoʻshiladi (faqat himoya yoqilgan paytda, himoyalangan ulanish orqali; Sozlamalar → **Meni jonli hisobga qoʻshish** orqali oʻchiriladi), bundan tashqari esa u faqat siz foydalanadigan saytlar va ilovalar, shifrlangan DNS serverlari bilan hamda yangi versiya chiqqan-chiqmaganini bilish uchun koʻpi bilan olti soatda bir marta GitHub bilan bogʻlanadi (APK orqali oʻrnatilgan versiyada; oʻzi hech narsa yuklab olmaydi va oʻrnatmaydi). Uning maʼlumotlarida qaysi bloklangan saytlar ochilgani ham borligi uchun ularning hech biri zaxira nusxaga tushmaydi va boshqa qurilmaga koʻchirilmaydi. **Reklama va kuzatuvchilarni bloklash** yoqilgan boʻlsa, u haftada bir marta GitHub’dan reklama va kuzatuvchilar roʻyxatini ham yuklab oladi.

**App Store ilovasi** (iPhone, iPad, Mac, Apple TV) ham hech narsa yig‘maydi. **Meni jonli hisobga qoʻshish** yoqilgan bo‘lsa, u ham xuddi shunday hisoblanadi, reklama ro‘yxatini faqat **Reklama va kuzatuvchilarni bloklash** yoqilganda haftada bir marta yuklaydi va Tor’ning Snowflake’iga faqat **Shu qurilma orqali yordam berish** yoqilganda ulanadi. To‘liq siyosat: [codeshare.me/projects/shroudly/privacy](https://codeshare.me/projects/shroudly/privacy).

## Muammo haqida xabar berish

1. Eng soʻnggi versiyadan foydalanayotganingizga va boshqa hech qanday chetlab oʻtish vositasi yoki VPN ishlamayotganiga ishonch hosil qiling.
2. Muammoni qayta yuzaga keltiring, soʻng **Jurnal** ni oching va **Jurnalni nusxalash** ni bosing (u bildirishnoma hududidagi belgi menyusida ham bor): versiyangiz, tizimingiz va jurnalning eng yangi qismi bitta xabarga sigʻadigan darajada qisqa holda almashish buferiga koʻchiriladi. **Jurnalni saqlash** butun jurnalni Yuklanmalar jildiga matn fayli sifatida saqlaydi, uni issue’ga biriktirishingiz mumkin. Android’da **Haqida** ni oching va **Jurnalni ulashish** ni bosing. Hech narsa oʻz-oʻzidan hech qayerga yuborilmaydi.
3. <https://github.com/umutxyp/Shroudly/issues/new> sahifasida yangi murojaat (issue) oching. Qaysi sayt yoki dastur ishlamayotganini, operatsion tizimingizni va internet provayderingizni yozing hamda jurnalni joylashtiring. Jurnalda siz ochgan saytlarning nomlari boʻladi; ulashishni istamaganlaringizni oʻchirib tashlang.

**Xavfsizlik muammolari** (foydalanuvchilarga zarar yetkazishi mumkin boʻlgan har qanday narsa) haqida ochiq xabar berilmasligi kerak. Ular haqida <https://github.com/umutxyp/Shroudly/security/advisories/new> sahifasida maxfiy tarzda xabar bering.

## Xavfsizlik va rasmiy manbalar

Shroudly faqat ushbu loyihaning [Relizlar sahifasida](https://github.com/umutxyp/Shroudly/releases) va <https://codeshare.me/projects/shroudly> saytida eʼlon qilinadi. Har bir reliz ochiq manba kodidan GitHub Actions yordamida yigʻiladi va har bir paket eʼlon qilinishidan oldin oʻz tizimida oʻrnatilib, ishga tushirib koʻriladi. Shroudlyni hech qachon boshqa joydan yuklab olmang. Loyiha nomidan hech kim sizdan hech qachon parol, token soʻramaydi yoki oʻzi yuborgan faylni ishga tushirishingizni talab qilmaydi.

Android APK fayli har doim loyihaning bitta kaliti bilan imzolanadi; uning barmoq izi yuqoridagi “Android” boʻlimida, relizlar qanday imzolanishi esa [kodni imzolash siyosatida](https://github.com/umutxyp/Shroudly#code-signing-policy) yozilgan.

## Loyiha haqida

Shroudlyni onlayn hamjamiyatlar uchun dasturiy taʼminot yaratadigan va uning asosiy qismini bepul saqlaydigan **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd) kompaniyasi yaratgan. Uni **[Umut Bayraktar](https://github.com/umutxyp)** ishlab chiqadi. Manba kodi MIT litsenziyasi ostida tarqatiladi.

Uning dvigateli `shroudly-core` C tilida noldan yozilgan. Usullari GoodbyeDPI va zapret ortidagi ochiq tadqiqotlarga asoslangan, biroq mustaqil ravishda qayta yozilgan; senzura idoralarining bloklash sahifalarini esa [OONI](https://ooni.org/)ning ochiq maʼlumotlari asosida taniydi. Loyiha sahifasi: <https://codeshare.me/projects/shroudly>.

*Shroudly — Koʻrinmas. Toʻxtatib boʻlmas.*

## Shroudly’ni kuzating

Bloklar, yangi versiyalar va aylanib oʻtish yoʻllari haqidagi yangiliklar birinchi boʻlib shu yerda. Kuzatish va ulashish Shroudly’ga unga muhtoj odamlarga yetib borishga yordam beradi va bepul.

- **Shroudly dasturchisi Umut Bayraktar:** [Instagram](https://instagram.com/umutxyp) · [YouTube](https://youtube.com/@umutxyp) · [TikTok](https://tiktok.com/@umutxyp) · [X](https://x.com/devbayraktar) · [Telegram](https://t.me/umutxyp) · [GitHub](https://github.com/umutxyp) · [LinkedIn](https://linkedin.com/in/umutxyp) · [Facebook](https://facebook.com/umutxyp)
- **Shroudly’ni yaratuvchi Codeshare:** [Instagram](https://instagram.com/codeshareme) · [X](https://x.com/codeshareme) · [Discord](https://discord.gg/BhdgVfsFVC) · [LinkedIn](https://www.linkedin.com/company/codeshareme) · [Facebook](https://www.facebook.com/codeshareme) · [GitHub](https://github.com/codeshareme) · [codeshare.me](https://codeshare.me)
