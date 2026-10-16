# Shroudly: foydalanuvchi qoʻllanmasi

**Shroudly** — internet senzurasi tufayli bloklangan saytlar va ilovalarni ochib beradigan, Windows, macOS va Linux uchun bepul va ochiq kodli kompyuter ilovasi. U VPN emas: oraliqda hech qanday server yoʻq, hisob ochish ham, biror narsani sozlash ham shart emas. Uni yopganingizda kompyuteringiz aynan avvalgi holatida qoladi.

## Shroudly nima qiladi

Aksariyat internet filtrlari nimani bloklashni har bir ulanishning birinchi paketini oʻqib hal qiladi. Bu paketda siz ochayotgan saytning nomi boʻladi (TLS "SNI" yoki HTTP "Host"). Shroudly kompyuteringizning oʻzida kichik proksi ishga tushiradi va bu birinchi paketni filtr oʻqiy olmaydigan shaklda yuboradi, haqiqiy sayt esa uni oʻzgarishsiz qabul qiladi. Koʻplab filtrlar nom soʻrovlariga (DNS) ham soxta manzillar bilan javob beradi; Shroudly nom soʻrovlarini shifrlangan DNS orqali yuboradi, shuning uchun bu soxta javoblar endi sizga yetib kelmaydi.

- **Trafigingiz avvalgidek toʻgʻridan-toʻgʻri haqiqiy saytga boradi.** Hech narsa boshqa birovning serveri orqali oʻtmaydi, shuning uchun tezlik oʻzgarmaydi.
- **Nima ishlashini oʻzi topadi.** Har bir bloklangan sayt uchun Shroudly oʻz usullarini birin-ketin sinab koʻradi, ishlaganini qoʻllaydi va uni eslab qoladi.
- **Bloklanmagan ulanishlar hech qanday oʻzgarishsiz oʻtkaziladi.**
- **Hech narsani doimiy oʻzgartirmaydi.** Himoya yoqilganda Shroudly tizim proksisini oʻziga yoʻnaltiradi; uni toʻxtatganingizda, ilovadan chiqqaningizda, tizimdan chiqqaningizda va hatto Shroudly kutilmaganda yopilib qolsa ham, avvalgi sozlama qayta tiklanadi.

## Nimalarni qila olmaydi

- **IP manzilingizni yashirmaydi.** Shroudly VPN emas. Mamlakatingizdagi foydalanuvchilarni oʻzi (oʻz qoidalari yoki sanksiyalar sababli) rad etadigan xizmat sizni ham baribir rad etadi. Sayt sizni oʻzi rad etganda Shroudly bu haqda aytadi, shunda siz behuda urinishda davom etmaysiz.
- **Butunlay bloklangan manzilga ulana olmaydi.** Agar tarmoq saytning nomini emas, balki IP manzilining oʻzini bloklasa, faqat VPN yoki shunga oʻxshash tunnel orqali oʻtish mumkin.

## Yuklab olish va oʻrnatish

Bu havolalar har doim eng soʻnggi versiyani yuklab beradi:

| Tizim | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 yoki yangiroq** | [Oʻrnatish fayli (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Oʻrnatish fayli (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 yoki yangiroq** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Istalgan Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** oʻrnatish faylini ishga tushiring. Agar Windows ilova nomaʼlum noshirdan ekani haqida ogohlantirsa, ketma-ket **Batafsil maʼlumot (More info) → Baribir ishga tushirish (Run anyway)** tugmalarini bosing.
- **macOS:** `.dmg` faylini oching va Shroudlyni Applications jildiga sudrab oʻtkazing. Agar macOS uni ochmasa, bir marta ochib koʻring, soʻng **Tizim sozlamalari (System Settings) → Maxfiylik va xavfsizlik (Privacy & Security)** boʻlimiga oʻting va **Baribir ochish (Open Anyway)** tugmasini bosing.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, soʻng faylni ishga tushiring.

Linux uchun glibc 2.28 yoki undan yangisi kerak (Debian 10, Ubuntu 18.04, Fedora 29 yoki undan keyingilari). Administrator huquqlari faqat Kengaytirilgan rejim uchun kerak.

**Yangilanishlar oʻz-oʻzidan oʻrnatiladi.** Shroudly ishga tushganda va har yarim soatda yangi versiya bor-yoʻqligini tekshiradi, uni fonda yuklab oladi va keyingi safar qayta ishga tushganda oʻrnatadi. Agar Shroudly orqali oʻyin yoki Discord qoʻngʻirogʻi davom etayotgan boʻlsa, ular yopilguncha kutadi.

## Birinchi ishga tushirish

1. Shroudlyni oching va **Himoyani yoqish** tugmasini bosing.
2. Bloklangan saytni oching. Birinchi safar Shroudly tarmogʻingiz talab qiladigan usulni topishi uchun biroz vaqt ketishi mumkin; keyin esa sayt darhol ochiladi.
3. Toʻxtatish uchun **Himoyani oʻchirish** tugmasini bosing. Hammasi avvalgi holiga qaytadi.

Oynasini yopganingizda Shroudly fonda ishlashda davom etadi, uning belgisi esa bildirishnomalar sohasida (macOSda menyu satrida) turadi. Himoyani yoqilgan holda qoldirgan-qoldirmaganingizni eslab qoladi, shuning uchun qayta ishga tushgandan keyin ham xuddi shu holatda qaytadi. **Tizimga kirishda ishga tushirish** uni kompyuteringiz bilan birga ishga tushiradi.

## Sozlamalar

- **Til:** ilova tizimingiz tiliga moslashadi, tilni shu yerda oʻzgartirish mumkin.
- **Avto rejim:** har bir bloklangan sayt uchun ishlaydigan usulni oʻzi topadi. Yoqilgan holda qoldiring. **Chetlab oʻtish strategiyasi** — birinchi sinab koʻriladigan usul; uni oʻzgartirishga kamdan-kam ehtiyoj boʻladi.
- **DNS soxtalashtirishdan himoya:** nom soʻrovlarini shifrlangan DNS orqali yuboradi, shuning uchun tarmogʻingizdan keladigan soxta javoblar sizga yetib kelmaydi. Yoqilgan holda qoldiring.
- **Yoʻnaltirish:** **Barcha saytlar (tavsiya etiladi)** har bir saytni Shroudly orqali oʻtkazadi, shuning uchun bloklangan sayt uni oldindan koʻrsatib qoʻymasangiz ham ishlaydi; bloklanmagan saytlar oʻzgarishsiz oʻtkaziladi. **Faqat roʻyxatdagi saytlar** faqat roʻyxatdagi saytlarni Shroudly orqali oʻtkazadi; roʻyxat avtomatik yangilanib turadi, oʻz roʻyxatingizni ham yozishingiz mumkin.
- **Discord ilovasi** (Windows, macOS): Discord ilovasi ochilishdan oldin yangilanishlarni tekshiradi va bu tekshiruv tizim proksisini eʼtiborga olmaydi, shuning uchun filtrlanadigan tarmoqda Discord "Checking for updates" (yangilanishlar tekshirilmoqda) holatida qotib qolishi mumkin. Bu sozlama Discordning sozlamalar fayliga bitta qator qoʻshib, uni Shroudly orqali oʻtkazadi; sozlama oʻchirilganda bu qator olib tashlanadi. Sozlamani yoqqandan keyin Discordni qayta ishga tushiring.
- **Oʻyinlar va ilovalar (Roblox)** (Windows, macOS): baʼzi dasturlar tizim proksisini eʼtiborga olmaydi, lekin `HTTPS_PROXY` sozlamasiga amal qiladi; Roblox va uning oʻrnatuvchisi ham shular jumlasidan. Bu sozlama ularni Shroudly orqali oʻtkazadi. Allaqachon ochiq boʻlgan dasturlarni qayta ishga tushirish kerak. **Robloxni ochish** tugmasi Robloxni Shroudly orqali ishga tushiradi; Windowsda **Robloxni oʻrnatish** tugmasi Robloxning oʻz oʻrnatuvchisini Shroudly orqali yuklab oladi, uning Roblox tomonidan imzolanganini tekshiradi va ishga tushiradi.
- **Kengaytirilgan rejim** (Windows x64, Linux): ulanishlarning faqat boshlanishini emas, balki butun jarayonini kuzatadigan tarmoqlar uchun. U bevosita paketlarning oʻzi bilan ishlaydi, shuning uchun hech qanday proksi sozlamasiga amal qilmaydigan dasturlarni ham qamrab oladi. Yoqilayotganda administrator ruxsatini soʻraydi, oʻchirilganda yoki ilovadan chiqilganda qilgan barcha oʻzgarishlarini bekor qiladi.
- **Saytni tekshirish:** sayt manzilini kiriting; Shroudly unda barcha usullarni sinab koʻradi va saytni nima bloklayotganini, qaysi usul ishlashini yoki sayt sizni oʻzi rad etayotganini aytadi.
- **Yangilanishlarni avtomatik oʻrnatish**, **Bildirishnomalarni koʻrsatish**, **Meni jonli hisobga qoʻshish** (ishlab turgan nusxalarning anonim soni; Maxfiylik boʻlimiga qarang), **Treyga yigʻish** va **Bildirishnomalar sohasida belgini ko'rsatish**: belgi yashirilgan boʻlsa, oynani ochish uchun Shroudlyni qaytadan ishga tushiring.
- **Shroudlydan chiqish:** himoyani toʻxtatadi va barcha sozlamalarni avvalgi holiga qaytaradi.

## Biror narsa ochilmasa

Quyidagilarni tartib bilan bajaring; aksariyat muammolar ulardan birida hal boʻladi.

1. **Yangilang.** **Haqida** sahifasidagi versiyani eng soʻnggi reliz bilan solishtiring.
2. **Bir vaqtda faqat bitta vositadan foydalaning.** Boshqa chetlab oʻtish vositalari va VPNlar (GoodbyeDPI, zapret, SplitWire, WARP, VPN ilovalari) xuddi shu ulanishlarni yoki tizim proksisini oʻzgartiradi. Shroudly ulardan birini aniqlasa, bu haqda **Jurnal** boʻlimiga yozadi. Qolganlarini yoping, soʻng **Himoyani yoqish** tugmasini yana bosing.
3. **Himoyani yoqilgan holda qoldiring.** Har bir oʻchirib-yoqish ulangan ilovalarning aloqasini uzib qoʻyadi.
4. **Discord ilovasi "Checking for updates" holatida qotib qoldi:** **Discord ilovasi** sozlamasini yoqing, soʻng Discordni qayta ishga tushiring.
5. **Oʻyin yoki dastur ulana olmayapti:** **Oʻyinlar va ilovalar (Roblox)** sozlamasini yoqing va dasturni qayta ishga tushiring.
6. **Dastur hech qanday proksi sozlamasiga amal qilmayapti:** **Kengaytirilgan rejim**ni yoqing (Windows x64, Linux). Agar dasturning nomlari DNSda ham bloklangan boʻlsa, tizimingizning DNS sozlamasini shifrlangan DNSga oʻzgartiring, masalan, HTTPS orqali DNS yoqilgan `1.1.1.1`.
7. **Hali ham ishlamasa:** **Saytni tekshirish** funksiyasidan foydalaning. Uning javobi muammo nimada ekanini aytib beradi.

## Xabarlar nimani anglatadi

| Xabar | Maʼnosi |
|----|----|
| *bu yerda bloklangan, … bilan ochildi* | Sayt tarmogʻingizda bloklangan va Shroudly uni ochadigan usulni topdi. Hech narsa qilish shart emas. |
| *hech qanday usul bilan ochilmadi* | Barcha usullar rad etildi. Bunday chuqur filtrlaydigan tarmoqlarda odatda **Kengaytirilgan rejim** yordam beradi. |
| *ulanadi, keyin tarmoq uni uzib qoʻyadi* | Tarmoq ulanishning boshlanishiga ruxsat beradi, soʻng uni toʻxtatadi. **Kengaytirilgan rejim** yordam berishi mumkin. Agar sayt manzilining oʻzi bloklangan boʻlsa, faqat VPN orqali oʻtish mumkin. |
| *javob bermayapti, saytning qolgan qismi esa Shroudly orqali ishlayapti* | Qolgan qismi ishlayotgan saytning bitta manzili (API, treker) javob bermayapti. Bu bloklash emas; hech narsa qilish shart emas. |
| *ulanishni serverning o'zi rad etdi* | Ulanishni tarmoq emas, saytning oʻzi rad etdi. Bu bloklash emas. |
| *Shuningdek ishlamoqda: …* | Bir vaqtning oʻzida boshqa chetlab oʻtish vositasi yoki VPN ishlayapti. Ulardan birini yoping. |
| *Boshqa dastur tizim proksisini oʻzgartirdi* | VPN yoki boshqa vosita tizim proksisini egallab oldi. Uni yoping yoki Shroudlyni qaytadan tizim proksisi qilib qoʻyadigan tugmani bosing. |
| *Bu tarmoqda shifrlangan DNS bloklangan* | Shroudly oʻzi boshqa yoʻllarni sinab koʻrishda davom etadi; ulardan biri ishlamaguncha baʼzi saytlar sekin ochilishi mumkin. |

## Maxfiylik

Shroudly shaxsiy maʼlumotlarni toʻplamaydi va unda hisob yoʻq. U faqat quyidagilar bilan bogʻlanadi:

- **Jonli hisob** — faqat **Meni jonli hisobga qoʻshish** yoqilgan boʻlsa va faqat himoya yoqilgan paytda: ilova har safar ishga tushganda oʻzgaradigan tasodifiy raqam. Hech qanday manzil yoki boshqa maʼlumot saqlanmaydi.
- **GitHub** — yangilanishlar va bloklangan saytlar roʻyxati uchun.
- **Shifrlangan DNS serverlari** (masalan, Cloudflare, Google va Quad9) — **DNS soxtalashtirishdan himoya** yoqilgan paytda nom soʻrovlari uchun.
- **Discordning yangilanish serverlari** — faqat **Discord ilovasi** yoqilgan boʻlsa; Discordning oʻzi soʻraydigan narsaning aynan oʻzini soʻraydi.
- **Saytning oʻzi** — **Saytni tekshirish** funksiyasidan foydalanganingizda yoki sayt qayta-qayta uzilib qolganda, bir marta: sayt sizni oʻzi rad etayotgan-etmayotganini bilish uchun uning bosh sahifasiga bitta oddiy soʻrov.

Qaysi bloklangan sayt qaysi usul bilan ochilgani faqat kompyuteringizda, cheklangan muddat davomida eslab qolinadi va hech qayerga yuborilmaydi. Har bir xizmatning maxfiylik siyosatiga havolalar bilan toʻliq tavsif [README](https://github.com/umutxyp/Shroudly#privacy) faylida keltirilgan.

## Muammo haqida xabar berish

1. Eng soʻnggi versiyadan foydalanayotganingizga va boshqa hech qanday chetlab oʻtish vositasi yoki VPN ishlamayotganiga ishonch hosil qiling.
2. Muammoni qayta yuzaga keltiring, soʻng **Jurnal** boʻlimini oching va seans boshidan muammo yuz bergandan keyingacha boʻlgan hamma narsani nusxalang.
3. <https://github.com/umutxyp/Shroudly/issues/new> sahifasida yangi murojaat (issue) oching. Qaysi sayt yoki dastur ishlamayotganini, operatsion tizimingizni va internet provayderingizni yozing hamda jurnalni joylashtiring. Jurnalda siz ochgan saytlarning nomlari boʻladi; ulashishni istamaganlaringizni oʻchirib tashlang.

**Xavfsizlik muammolari** (foydalanuvchilarga zarar yetkazishi mumkin boʻlgan har qanday narsa) haqida ochiq xabar berilmasligi kerak. Ular haqida <https://github.com/umutxyp/Shroudly/security/advisories/new> sahifasida maxfiy tarzda xabar bering.

## Xavfsizlik va rasmiy manbalar

Shroudly faqat ushbu loyihaning [Relizlar sahifasida](https://github.com/umutxyp/Shroudly/releases) va <https://shroudly.codeshare.me> saytida eʼlon qilinadi. Har bir reliz ochiq manba kodidan GitHub Actions yordamida yigʻiladi va har bir paket eʼlon qilinishidan oldin oʻz tizimida oʻrnatilib, ishga tushirib koʻriladi. Shroudlyni hech qachon boshqa joydan yuklab olmang. Loyiha nomidan hech kim sizdan hech qachon parol, token soʻramaydi yoki oʻzi yuborgan faylni ishga tushirishingizni talab qilmaydi.

## Loyiha haqida

Shroudlyni onlayn hamjamiyatlar uchun dasturiy taʼminot yaratadigan va uning asosiy qismini bepul saqlaydigan **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd) kompaniyasi yaratgan. Uni **[Umut Bayraktar](https://github.com/umutxyp)** ishlab chiqadi. Manba kodi MIT litsenziyasi ostida tarqatiladi.

Uning dvigateli `shroudly-core` C tilida noldan yozilgan. Usullari GoodbyeDPI va zapret ortidagi ochiq tadqiqotlarga asoslangan, biroq mustaqil ravishda qayta yozilgan; senzura idoralarining bloklash sahifalarini esa [OONI](https://ooni.org/)ning ochiq maʼlumotlari asosida taniydi. Loyiha sahifasi: <https://codeshare.me/projects/shroudly>.

*Shroudly — Koʻrinmas. Toʻxtatib boʻlmas.*
