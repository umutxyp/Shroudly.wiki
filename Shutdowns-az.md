# İnternet kəsintiləri: hələ nə işləyir

Bəzən ölkə saytları bir-bir bloklamır, dünyanın qalan hissəsi ilə bağlantını kəsir, ölkə daxilində yerləşən saytlar isə işləməyə davam edir. Shroudly bunu özü hiss edir və **“Yalnız bu ölkənin şəbəkəsi işləyir”** deyir. Bu səhifə bunun nə demək olduğunu, Shroudly-nin o zaman nə edə bildiyini və nə edə bilmədiyini, əvvəlcədən nəyi hazırlaya biləcəyinizi izah edir.

## Kəsinti nədir

- **Filtrləmə:** bəzi saytlar və tətbiqlər bloklanıb, internetin qalan hissəsi işləyir. Shroudly hər gün bunu keçir.
- **Yalnız milli şəbəkə:** dünyanın qalan hissəsi ilə bağlantı kəsilib. Ölkə daxilində yerləşən saytlar və tətbiqlər (banklar, yerli xəbərlər, yerli messencerlər) hələ açılır; xaricdəki heç nə açılmır. Shroudly bunu ölkə daxilindəki tanınmış saytları əsl sertifikatları ilə açaraq yoxlayır, buna görə otel və ya kafenin giriş səhifəsi bununla qarışdırılmır.
- **Tam kəsinti:** heç nə işləmir, ölkə daxilindəki saytlar belə.

Heç bir tətbiq mövcud olmayan bağlantı yarada bilməz. Shroudly-nin texnikaları trafiki yoxlayan filtrləri keçir; kəsilmiş yolu yenidən aça bilməz. Dünya qayıdanda Shroudly özü davam edir: heç nəyi yenidən başlatmağa ehtiyac yoxdur.

## Yalnız milli şəbəkə işləyəndə hələ nə kömək edir

Kəsinti ölkənin dünya ilə adi bağlantılarını kəsir, amma nadir hallarda hamısını: bəzi məlumat mərkəzləri, şirkətlər və bağlantılar (və peyk bağlantıları) hələ dünyaya çata bilər. Onlardan biri vasitəsilə siz də çata bilərsiniz.

### Öz serveriniz

Hələ dünyaya çatan bir serverin ünvanı sizdə varsa, Shroudly hər şeyi onun vasitəsilə göndərə bilər.

1. Onun linkini etibar etdiyiniz birindən alın. Shroudly bunun üçün əldən-ələ ötürülən `socks5://…`, `http://…` və Shadowsocks `ss://…` linklərini qəbul edir.
2. **Kompüter:** Ayarlar → Server və paylaşım → **Öz serveriniz**. **Android:** Ayarlar → Əlavə → **Öz serveriniz**. **iPhone, iPad:** Ayarlar → **Öz serveriniz**.
3. Linki yapışdırın və **İstifadə et** düyməsini basın. Shroudly əvvəlcə onun vasitəsilə bir sayt açır və işləyib-işləmədiyini, işləmirsə səbəbini deyir (cavab vermir, şifrə səhvdir, saytları ötürməyən server).

Ayarlandığı müddətdə hər sayt o serverdən keçir və ora gedən yolda Shroudly-nin öz texnikaları da işləyir. Server işləməyi dayandırsa, əsas pəncərə bunu deyir; **İstifadəni dayandır** onu söndürür.

Server hansı saytları açdığınızı görə bilər (orada nə oxuduğunuzu yox; o şifrəli qalır). Yalnız sahibinə etibar etdiyiniz serverdən istifadə edin.

### Bağlantımı paylaş

**Sizin** bağlantınız hələ dünyaya çatırsa (başqa provayder, iş yeri, məlumat mərkəzi, peyk bağlantısı), etibar etdiyiniz insanların onu Shroudly vasitəsilə istifadə etməsinə icazə verə bilərsiniz.

1. Kompüter: Ayarlar → Server və paylaşım → **Bağlantımı paylaş** və onu açın. Sisteminiz Shroudly-nin bağlantıları qəbul etməsinə icazə verib-verməyəcəyinizi soruşa bilər: icazə verin.
2. Shroudly bir link (`ss://…`) göstərir. Onu kopyalayın və etibar etdiyiniz insanlara verin: ölkə daxilində işləyən messencerlə, üzbəüz və ya kağıza yazaraq.
3. Onlar onu Shroudly-də (kompüter və ya Android) **Öz serveriniz** bölməsinə, ya da istənilən Shadowsocks tətbiqinə (v2rayNG, Hiddify, Shadowrocket, sing-box və başqaları) daxil edirlər.

- **Eyni şəbəkədə** (eyni Wi-Fi, eyni bina) link dərhal işləyir.
- **İnternet üzərindən** yalnız router giriş yolu açanda (Shroudly bunu UPnP ilə istəyir) və provayderiniz sizə öz ünvanınızı verəndə işləyir. Bir çox mobil və bəzi ev bağlantıları bir ünvanı çoxlu müştəri arasında bölüşdürür; onda yalnız eyni şəbəkədəki insanlar istifadə edə bilər və Shroudly bunu deyir.
- **Yeni link** yeni link yaradır və köhnəsini dərhal dayandırır, əgər link getməməli olduğu birinə gedibsə.

Onların açdıqları **sizin** bağlantınızdan çıxır. Linki yalnız etibar etdiyiniz insanlara verin: onunla edilənlərə görə məsuliyyət daşıya bilərsiniz. Shroudly onların nə açdığı barədə heç bir qeyd saxlamır, yalnız hazırda neçə nəfərin qoşulu olduğunu bilir. Linkdən istifadə edənlər heç vaxt kompüterinizə və ya ev şəbəkənizə (router, printerlər, digər cihazlar) çata bilməz, yalnız internetdəki saytlara.

## Kəsintidən əvvəl hazırlaşın

- **Shroudly-ni indi quraşdırın və yenilənmiş saxlayın.** Kəsinti zamanı onun xaricdəki yükləmə səhifəsinə çatmaq olmur.
- **Quraşdırma faylını saxlayın.** Android APK-nı və kompüteriniz üçün quraşdırma faylını telefonunuzda, kompüterinizdə və USB fləşdə saxlayın. Ailənizə və dostlarınıza nüsxə verin: APK internetsiz telefondan telefona keçə bilər (Bluetooth, kabel, yaxında paylaşma tətbiqi). Android-də Haqqında → **Shroudly-ni paylaş** bunu sizin üçün edir (GitHub-dan olan APK-da).
- **Linkləri hazır saxlayın.** Etibar etdiyiniz birinin serveri varsa, ehtiyac yaranmamış linkini alın.
- **Kimin paylaşa biləcəyini bilin.** Bağlantısı açıq qala biləcək dostlar (başqa provayder, iş, məlumat mərkəzi) sizin üçün **Bağlantımı paylaş** funksiyasını aça bilər.
- **İnternetsiz mesajlaşma:** [Briar](https://briarproject.org/) heç bir internet olmadan yaxındakı telefonlar arasında Bluetooth və Wi-Fi ilə mesaj göndərir. İmkan varkən quraşdırın.
- **Lazım ola biləcəkləri saxlayın:** oflayn xəritələr, vacib sənədlər, kontaktlar.

## Heç nə işləməyəndə

- **Briar** yaxındakı telefonları internetsiz əlaqədə saxlayır.
- **Toosheh** ([toosheh.org](https://www.toosheh.org/)) xəbərləri və faylları adi peyk televiziyası ilə göndərir: antena və qəbuledici ilə heç bir internet bağlantısı olmadan qəbul edirsiniz. O yalnız qəbul edir; onunla geri heç nə göndərə bilməzsiniz.
- **Radio və peyk televiziyası** xaricdən xəbər gətirməyə davam edir.

## Peyk interneti

Peyk interneti (Starlink və başqaları) ölkənin şəbəkəsindən keçmir, buna görə milli kəsinti onu kəsmir. Amma antena və ondan istifadə yaşadığınız yerdə qanunsuz ola bilər, siqnalının yeri müəyyən edilə bilər, terminallar və “peyk VPN-ləri” çox vaxt yüksək qiymətə, bəzən fırıldaqçılar tərəfindən satılır. Bunu düşünürsünüzsə, əvvəlcə qanunu və riski bilin; az ödəyin və daha çox ödəməzdən əvvəl sınayın. Peyk bağlantısı olan biri **Bağlantımı paylaş** ilə yaxındakı bir neçə etibarlı insanın ondan istifadə etməsinə icazə verə bilər.

## Digər alətlər

[Tor Browser](https://www.torproject.org/) (Snowflake körpüləri ilə), [Psiphon](https://psiphon.ca/) və [Lantern](https://lantern.io/) başqa layihələrin pulsuz senzura əleyhinə alətləridir. Shroudly kimi onların da işləməsi üçün xaricə hansısa bağlantı lazımdır; yalnız milli şəbəkənin işlədiyi kəsintidə onlar yalnız belə bağlantının hələ mövcud olduğu yerdə işləyir.

## Senzuralı ölkələrdəki insanlara kömək et

- **Windows, macOS, Linux** (Ayarlar → Server və paylaşım → **Senzuralı ölkələrdəki insanlara kömək et**): Bu açıq olduqca, interneti senzura edən ölkələrdəki insanlar blokları keçmək üçün bu kompüterin bağlantısının kiçik bir hissəsindən istifadə edir. Sizin üçün təhlükəsizdir: onlar bu kompüterə və ya şəbəkənizə çata bilmir, açdıqları şifrəli qalır, açdıqları saytlar isə heç vaxt sizin ünvanınızı görmür. Heç nə qeydə alınmır və bağlantınız yalnız kiməsə kömək edilərkən istifadə olunur. Necə işləyir: onlar Tor şəbəkəsinin Snowflake-i vasitəsilə gəlir, buna görə açdıqları sizin deyil, Tor-un serverlərindən çıxır.
- **Android** (Haqqında → **Senzuralı ölkələrdəki insanlara kömək et**): İnterneti senzura edən ölkələrdəki insanlar blokları keçmək üçün bu telefonun bağlantısının kiçik bir hissəsindən istifadə edə bilər. Telefonda bunu məhz bunun üçün hazırlanmış pulsuz bir tətbiq edir, açıb-söndürmək də oradadır: Psiphon-un Conduit-i və ya Orbot-un Kindness Mode-u. Sizin üçün təhlükəsizdir: onlar telefonunuza və ya şəbəkənizə çata bilmir, açdıqları saytlar isə heç vaxt sizin ünvanınızı görmür.
- **iPhone, iPad** (Haqqında → **Senzuralı ölkələrdəki insanlara kömək et**): İnterneti senzura edən ölkələrdəki insanlar blokları keçmək üçün bu cihazın bağlantısının kiçik bir hissəsindən istifadə edə bilər. iPhone və iPad-də bunu Psiphon-un pulsuz Conduit tətbiqi edir, açıb-söndürmək də oradadır. Sizin üçün təhlükəsizdir: onlar cihazınıza və ya şəbəkənizə çata bilmir, açdıqları saytlar isə heç vaxt sizin ünvanınızı görmür.

## Təhlükəsizlik

- Kəsinti zamanı ölkə daxilindəki internet yaxından izlənilir. Yerli tətbiqlər və saytlar vasitəsilə göndərdiklərinizi səlahiyyətlilər oxuya bilər.
- Shroudly sizin haqqınızda heç kimə heç nə göndərmir ([bələdçiyə](Guide-az#məxfilik) baxın). **Öz serveriniz** bölməsində seçdiyiniz server hansı saytları açdığınızı görür; paylaşdığınız insanlar sizin bağlantınızdan istifadə edir.
- Shroudly-ni yalnız [rəsmi səhifələrindən](Guide-az#təhlükəsizlik-və-rəsmi-mənbələr) yükləyin, ya da bunu etmiş, etibar etdiyiniz birindən alın.

[← Bələdçiyə qayıt](Guide-az)
