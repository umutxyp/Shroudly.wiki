# Shroudly: istifadə bələdçisi

**Shroudly** internet senzurası ilə bloklanan saytları və tətbiqləri açan, Windows, macOS və Linux üçün pulsuz və açıq mənbəli masaüstü tətbiqidir. VPN deyil: arada heç bir server yoxdur, hesab açmaq və ya nəyisə ayarlamaq lazım deyil. Onu bağlayanda kompüterin tam əvvəlki vəziyyətində qalır.

## Shroudly nə edir

İnternet filtrlərinin çoxu nəyi bloklayacağına hər bağlantının ilk paketini oxuyaraq qərar verir. Bu paket açdığın saytın adını daşıyır (TLS "SNI" və ya HTTP "Host"). Shroudly sənin öz kompüterində kiçik bir proksi işə salır və həmin ilk paketi filtrin oxuya bilməyəcəyi formada göndərir, real sayt isə onu dəyişməmiş şəkildə alır. Bir çox filtr həm də ad sorğularına (DNS) saxta ünvanlarla cavab verir; Shroudly adları şifrələnmiş DNS vasitəsilə sorğulayır, buna görə də həmin saxta cavablar artıq sənə çatmır.

- **Trafikin yenə də birbaşa real sayta gedir.** Heç nə başqasının serverindən keçmir, buna görə də sürət dəyişmir.
- **Nəyin işlədiyini özü tapır.** Bloklanan hər sayt üçün Shroudly üsullarını bir-bir sınayır, işləyən üsuldan istifadə edir və onu yadda saxlayır.
- **Bacardığını özü düzəldir.** Shroudly nəyin mane olduğunu görəndə (şəbəkəndə Discord və ya Roblox bloklanıb, hansısa proqram Shroudly-dən yan keçərək açılıb ilişib qalıb, hansısa sayta Təkmil rejim lazımdır), lazım olanı özü aktiv edir və bunu bir sətirlə sənə deyir. Ayarlarda heç nə axtarmağa ehtiyac yoxdur.
- **Bloklanmayan bağlantılar toxunulmadan ötürülür.**
- **Heç nəyi birdəfəlik dəyişmir.** Qoruma açıq olanda Shroudly sistem proksisini özünə yönləndirir; qorumanı dayandıranda, tətbiqdən çıxanda, istifadəçi hesabından çıxanda, hətta Shroudly çöksə belə, əvvəlki ayar geri qaytarılır.

## Nələri edə bilmir

- **IP ünvanını gizlətmir.** Shroudly VPN deyil. Sənin ölkəndən olan istifadəçiləri özü (öz qaydalarına görə və ya sanksiyalar səbəbindən) qəbul etməyən xidmət səni yenə də qəbul etməyəcək. Sayt səni özü geri çevirəndə Shroudly bunu sənə bildirir ki, boş yerə cəhd etməyə davam etməyəsən.
- **Tamamilə bloklanmış ünvana çata bilmir.** Şəbəkə saytın adını deyil, IP ünvanının özünü bloklayırsa, yalnız VPN və ya oxşar tunel keçə bilir.

## Yükləmə və quraşdırma

Bu keçidlər həmişə ən yeni versiyanı yükləyir:

| Sistem | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 və daha yeni** | [Quraşdırıcı (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Quraşdırıcı (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 və daha yeni** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **İstənilən Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** quraşdırıcını işə sal. Windows tətbiqin naməlum naşirdən olduğu barədə xəbərdarlıq etsə, ardıcıl olaraq **Ətraflı məlumat (More info) → Hər halda işə sal (Run anyway)** üzərinə klik et.
- **macOS:** `.dmg` faylını aç və Shroudly-ni Applications qovluğuna sürüklə. macOS onu açmasa, bir dəfə açmağa cəhd et, sonra **Sistem Ayarları (System Settings) → Məxfilik və Təhlükəsizlik (Privacy & Security)** bölməsinə keç və **Hər halda aç (Open Anyway)** düyməsini bas.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, sonra faylı işə sal.

Linux üçün glibc 2.28 və ya daha yeni versiya lazımdır (Debian 10, Ubuntu 18.04, Fedora 29 və ya sonrakılar). Təkmil rejim istisna olmaqla, administrator hüquqları lazım deyil.

**Yeniləmələr avtomatik quraşdırılır.** Shroudly açılanda və hər yarım saatdan bir yeni versiyanın olub-olmadığını yoxlayır, onu arxa planda yükləyir və növbəti dəfə yenidən başladılanda quraşdırır. Shroudly üzərindən oyun və ya Discord zəngi gedirsə, onlar bağlanana qədər gözləyir.

## İlk işə salma

1. Shroudly-ni aç və **Qorumanı başlat** düyməsini bas.
2. Bloklanmış saytı aç. İlk dəfə Shroudly-nin şəbəkənə lazım olan üsulu tapması bir az vaxt ala bilər; bundan sonra sayt dərhal açılır.
3. Shroudly aktiv etdiyi və ya yenidən başlatdığı bir şey haqqında qısa sətir göstərirsə, problem elə bununla həll olunub: başqa heç nə etməyə ehtiyac yoxdur.
4. Dayandırmaq üçün **Qorumanı dayandır** düyməsini bas. Hər şey əvvəlki vəziyyətinə qayıdır.

Pəncərəsini bağlayanda Shroudly arxa planda işləməyə davam edir, nişanı isə bildiriş sahəsində (macOS-da menyu zolağında) qalır. Qorumanı açıq qoyub-qoymadığını yadda saxlayır, buna görə də yenidən başladıqdan sonra eyni vəziyyətdə qayıdır. **Girişdə başlat** onu kompüterinlə birlikdə işə salır.

## Ayarlar

- **Dil:** tətbiq sistemin dilindən istifadə edir, dili burada dəyişmək olar.
- **Avtomatik rejim:** bloklanan hər sayt üçün işləyən üsulu özü tapır. Açıq saxla. **Yan keçmə strategiyası** ilk sınanan üsuldur; onu dəyişmək nadir hallarda lazım olur.
- **DNS zəhərlənməsindən qoruma:** adları şifrələnmiş DNS vasitəsilə sorğulayır, beləliklə şəbəkənin verdiyi saxta cavablar sənə çatmır. Açıq saxla.
- **Marşrutlaşdırma:** **Bütün saytlar (tövsiyə olunur)** hər saytı Shroudly üzərindən keçirir, beləliklə bloklanmış sayt onun adını əvvəlcədən yazmasan da işləyir; bloklanmayan saytlar toxunulmadan ötürülür. **Yalnız siyahıdakı saytlar** yalnız siyahıdakı saytları Shroudly üzərindən keçirir; siyahı avtomatik olaraq yenilənir, öz siyahını da yaza bilərsən.
- **Discord tətbiqi** (Windows, macOS): Discord tətbiqi açılmazdan əvvəl yeniləmələri yoxlayır və bu yoxlama sistem proksisini nəzərə almır, buna görə də filtrlənən şəbəkədə Discord "Checking for updates" (yeniləmələr yoxlanılır) ekranında ilişib qala bilər. Bu ayar Discord-un ayarlar faylına bir sətir əlavə etməklə onu Shroudly üzərindən keçirir; ayarı söndürəndə həmin sətir silinir. Discord şəbəkəndə bloklananda Shroudly bu ayarı özü aktiv edir və ilişib qalmış Discord-u yenidən başladır; artıq işləyən Discord-a toxunmur.
- **Oyunlar və tətbiqlər (Roblox)** (Windows, macOS): bəzi proqramlar sistem proksisini nəzərə almır, amma `HTTPS_PROXY` ayarına əməl edir; Roblox, Roblox Studio və onların quraşdırıcıları da bunlardandır. Bu ayar onları Shroudly üzərindən keçirir. Roblox şəbəkəndə bloklananda Shroudly bu ayarı özü aktiv edir, Roblox və ya onun quraşdırıcısı Shroudly-dən yan keçərək açılıbsa, onu öz üzərindən yenidən başladır. Shroudly Roblox Studio-nu heç vaxt bağlamır, çünki orada yadda saxlanmamış iş ola bilər: Shroudly xahiş etsə, işini yadda saxla, Studio-nu bağla və yenidən aç.
- **Təkmil rejim** (Windows x64, Linux): bağlantıların yalnız necə başladığına deyil, bütövlükdə necə getdiyinə baxan şəbəkələr üçündür. Birbaşa paketlərin özü ilə işləyir, buna görə də heç bir proksi ayarına əməl etməyən proqramlara da çatır. Hansısa sayta lazım olanda Shroudly onu özü aktiv edir və əvvəlcə səbəbini deyir; kompüterin administrator icazəsi istəyəndə icazə ver. Söndürüləndə və ya tətbiqdən çıxanda etdiyi hər şeyi geri qaytarır.
- Özün söndürdüyün ayar iki həftə söndürülmüş qalır; bundan sonra eyni problem yenidən yaranarsa, Shroudly onu yenidən aktiv edə bilər.
- **Sayt testi:** saytın ünvanını yaz; Shroudly bütün üsulları onun üzərində sınayır və saytı nəyin blokladığını, hansı üsulun işlədiyini və ya saytın səni özünün rədd etdiyini deyir.
- **Yeniləmələri avtomatik quraşdır**, **Bildirişləri göstər**, **Məni də canlı saya əlavə et** (işləyən nüsxələrin anonim sayı; Məxfilik bölməsinə bax), **Treyə kiçilt** və **Bildiriş sahəsində nişanı göstər**: nişan gizli olanda pəncərəni açmaq üçün Shroudly-ni yenidən işə sal.
- **Shroudly-dən çıx:** qorumanı dayandırır və bütün ayarları əvvəlki vəziyyətinə qaytarır.

## Nəsə açılmırsa

Bunları ardıcıllıqla yoxla; problemlərin çoxu onlardan birində həll olunur.

1. **Yenilə.** **Haqqında** səhifəsindəki versiyanı ən son buraxılışla müqayisə et.
2. **Eyni anda yalnız bir alətdən istifadə et.** Digər yan keçmə alətləri və VPN-lər (GoodbyeDPI, zapret, SplitWire, WARP, VPN tətbiqləri) eyni bağlantıları və ya sistem proksisini dəyişir. Shroudly onlardan birini görəndə bunu **Qeydlər** bölməsinə yazır. Digərlərini bağla, sonra **Qorumanı başlat** düyməsini yenidən bas.
3. **Qorumanı açıq saxla.** Hər dəfə dayandırıb yenidən başlatmaq qoşulu tətbiqlərin bağlantısını kəsir.
4. **Qoy Shroudly işini bitirsin.** Discord, Roblox və Roblox Studio üçün də lazım olanı özü aktiv edir və bunu bir sətirlə deyir. Kompüterin **Təkmil rejim** üçün icazə istəsə, icazə ver. Shroudly Roblox Studio-nu yenidən açmağı xahiş etsə, əvvəlcə işini yadda saxla.
5. **Proqram heç bir proksi ayarına əməl etmir:** **Təkmil rejim** ayarını aktiv et (Windows x64, Linux). Proqramın adları DNS-də də bloklanıbsa, sisteminin DNS-ini şifrələnmiş DNS-ə dəyiş, məsələn, HTTPS üzərindən DNS aktiv edilmiş `1.1.1.1`.
6. **Yenə də alınmırsa:** **Sayt testi** funksiyasından istifadə et. Onun cavabı problemin nə olduğunu deyir.

## Mesajlar nə deməkdir

| Mesaj | Mənası |
|----|----|
| *burada bloklanıb, … ilə açıldı* | Sayt sənin şəbəkəndə bloklanıb və Shroudly onu açan üsulu tapıb. Heç nə etməyə ehtiyac yoxdur. |
| *Discord bu şəbəkədə bloklanıb …* / *Roblox bu şəbəkədə bloklanıb …* | Shroudly həmin tətbiqə lazım olanı özü aktiv edib. Heç nə etməyə ehtiyac yoxdur. |
| *Roblox qoşula bilmirdi …* | Shroudly Roblox-u öz üzərindən yenidən başladıb. Oyununa yenidən qoşul. |
| *Roblox Studio, Shroudly onu öz üzərindən keçirməyə macal tapmamış açılıb …* | İşini yadda saxla, Roblox Studio-nu bağla və yenidən aç. |
| *… üçün bu şəbəkədə Təkmil rejim lazımdır …* | Kompüterin icazə soruşanda icazə ver. |
| *heç bir üsulla açılmadı* | Bütün üsullar rədd edildi. Bu qədər dərindən filtrləyən şəbəkələrdə adətən **Təkmil rejim** kömək edir. |
| *qoşulur, sonra şəbəkə bağlantını kəsir* | Şəbəkə bağlantının başlamasına icazə verir, sonra onu kəsir. **Təkmil rejim** kömək edə bilər. Saytın ünvanının özü bloklanıbsa, yalnız VPN keçə bilir. |
| *cavab vermir, saytın qalan hissəsi isə Shroudly vasitəsilə işləyir* | Qalan hissəsi işləyən saytın bir ünvanı (API, izləyici) cavab vermir. Bu bloklama deyil; heç nə etməyə ehtiyac yoxdur. |
| *bağlantını serverin özü rədd etdi* | Bağlantını şəbəkə deyil, saytın özü rədd etdi. Bu bloklama deyil. |
| *Həmçinin işləyir: …* | Eyni vaxtda başqa yan keçmə aləti və ya VPN işləyir. Onlardan birini bağla. |
| *Başqa proqram sistem proksisini dəyişdi* | VPN və ya başqa alət sistem proksisini ələ keçirib. Onu bağla və ya Shroudly-ni yenidən sistem proksisi kimi təyin edən düyməni bas. |
| *Bu şəbəkədə şifrələnmiş DNS bloklanıb* | Shroudly özü başqa yolları sınamağa davam edir; onlardan biri keçənə qədər bəzi saytlar yavaş açıla bilər. |

## Məxfilik

Shroudly şəxsi məlumat toplamır, hesab da yoxdur. Onun əlaqə saxladığı yeganə yerlər bunlardır:

- **Canlı say**, yalnız **Məni də canlı saya əlavə et** açıq olduqda və yalnız qoruma açıq olarkən: tətbiq hər dəfə başlayanda dəyişən təsadüfi bir ədəd. Heç bir ünvan və ya başqa məlumat saxlanılmır.
- **GitHub**, yeniləmələr və bloklanmış saytların siyahısı üçün.
- **Şifrələnmiş DNS serverləri** (məsələn, Cloudflare, Google və Quad9), **DNS zəhərlənməsindən qoruma** açıq olarkən adları sorğulamaq üçün.
- **Discord-un yeniləmə serverləri**, yalnız **Discord tətbiqi** açıq olduqda; Discord-un özünün soruşacağı şeyin eynisini soruşur.
- **Saytın özü**, **Sayt testi** funksiyasından istifadə edəndə və ya saytla bağlantı dəfələrlə kəsiləndə bir dəfə: saytın səni özünün geri çevirib-çevirmədiyini görmək üçün onun ana səhifəsinə adi bir sorğu.
- **Discord və ya Roblox**, yalnız qoruma açıq olarkən və yalnız həmin tətbiq quraşdırılıbsa, ən çoxu altı saatda bir dəfə: şəbəkənin onları bloklayıb-bloklamadığını öyrənmək üçün tətbiqin özünün etdiyi kimi bir ad sorğusu və onların serverinə bir bağlantı. Sənin haqqında heç nə göndərilmir.

Hansı bloklanmış saytın hansı üsulla açıldığı yalnız sənin kompüterində, məhdud müddət ərzində yadda saxlanılır və heç yerə göndərilmir. Hər xidmətin məxfilik siyasətinə keçidlərlə birlikdə tam təsvir [README](https://github.com/umutxyp/Shroudly#privacy) faylındadır.

## Problemi bildirmək

1. Ən yeni versiyanın quraşdırıldığından və başqa yan keçmə alətinin və ya VPN-in işləmədiyindən əmin ol.
2. Problemi təkrarla, sonra **Qeydlər** bölməsini aç və sessiyanın əvvəlindən problemdən sonrakı ana qədər hər şeyi kopyala.
3. <https://github.com/umutxyp/Shroudly/issues/new> ünvanında yeni müraciət (issue) yarat. Hansı saytın və ya proqramın işləmədiyini, əməliyyat sistemini və internet provayderini yaz, qeydləri yapışdır. Qeydlərdə açdığın saytların adları olur; paylaşmaq istəmədiklərini sil.

**Təhlükəsizlik problemləri** (istifadəçilərə zərər verə biləcək hər şey) barədə hamının görə biləcəyi yerdə məlumat verilməməlidir. Onları <https://github.com/umutxyp/Shroudly/security/advisories/new> ünvanında məxfi şəkildə bildir.

## Təhlükəsizlik və rəsmi mənbələr

Shroudly yalnız bu layihənin [Buraxılışlar səhifəsində](https://github.com/umutxyp/Shroudly/releases) və <https://shroudly.codeshare.me> ünvanında dərc olunur. Hər buraxılış açıq mənbə kodundan GitHub Actions ilə yığılır və hər paket dərc olunmazdan əvvəl öz sistemində quraşdırılıb işə salınır. Shroudly-ni heç vaxt başqa yerdən yükləmə. Layihədən heç kim heç vaxt səndən parol, token istəməyəcək və ya göndərdiyi faylı işə salmağını xahiş etməyəcək.

## Haqqında

Shroudly onlayn icmalar üçün proqram təminatı hazırlayan və onun əsasını pulsuz saxlayan **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd) tərəfindən yaradılır. Onu **[Umut Bayraktar](https://github.com/umutxyp)** inkişaf etdirir. Mənbə kodu MIT lisenziyası ilə yayımlanır.

Onun mühərriki `shroudly-core` C dilində sıfırdan yazılıb. Üsulları GoodbyeDPI və zapret-in arxasında duran açıq tədqiqatlara əsaslanır və müstəqil şəkildə yenidən yazılıb; senzura orqanlarının bloklama səhifələrini isə [OONI](https://ooni.org/)-nin açıq məlumatları əsasında tanıyır. Layihə səhifəsi: <https://codeshare.me/projects/shroudly>.

*Shroudly — Görünməz. Dayandırılmaz.*
