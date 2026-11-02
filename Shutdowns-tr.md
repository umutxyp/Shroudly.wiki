# İnternet kesintileri: hâlâ ne işe yarar

Bazen bir ülke siteleri tek tek engellemez, dünyanın geri kalanıyla bağlantıyı keser; ülke içinde barındırılan siteler ise çalışmaya devam eder. Shroudly bunu kendiliğinden fark eder ve **"Sadece ülkenin kendi ağı çalışıyor"** der. Bu sayfa bunun ne demek olduğunu, o sırada Shroudly'nin neyi yapıp neyi yapamayacağını ve önceden neler hazırlayabileceğini anlatır.

## Kesinti nedir

- **Filtreleme:** bazı siteler ve uygulamalar engellidir, internetin geri kalanı çalışır. Shroudly'nin her gün aştığı şey budur.
- **Sadece ulusal ağ:** dünyanın geri kalanıyla bağlantı kesiktir. Ülke içinde barındırılan siteler ve uygulamalar (bankalar, yerel haberler, yerel mesajlaşma uygulamaları) hâlâ açılır; yurt dışındaki hiçbir şey açılmaz. Shroudly bunu ülke içindeki bilinen siteleri gerçek sertifikalarıyla açarak kontrol eder; böylece bir otelin ya da kafenin giriş sayfası bununla karıştırılmaz.
- **Tam kesinti:** hiçbir şey çalışmaz, ülke içindeki siteler bile.

Hiçbir uygulama var olmayan bir bağlantıyı yaratamaz. Shroudly'nin teknikleri trafiği inceleyen filtreleri aşar; kesilmiş bir yolu yeniden açamaz. Dünya geri geldiğinde Shroudly kendiliğinden devam eder: hiçbir şeyi yeniden başlatman gerekmez.

## Sadece ulusal ağ çalışırken hâlâ ne işe yarar

Bir kesinti ülkenin dünyayla olan sıradan bağlantılarını keser ama nadiren hepsini: bazı veri merkezleri, şirketler ve bağlantılar (ve uydu bağlantıları) dünyaya hâlâ ulaşabilir. Onlardan biri üzerinden sen de dünyaya ulaşabilirsin.

### Kendi sunucun

Dünyaya hâlâ ulaşan bir sunucunun adresi sende varsa, Shroudly her şeyi onun üzerinden gönderebilir.

1. Bağlantısını güvendiğin birinden al. Shroudly bunun için elden ele dolaşan türden `socks5://…`, `http://…` ve Shadowsocks `ss://…` bağlantılarını kabul eder.
2. **Bilgisayar:** Ayarlar → Sunucu ve paylaşım → **Kendi sunucun**. **Android:** Ayarlar → Gelişmiş → **Kendi sunucun**. **iPhone, iPad:** Ayarlar → **Kendi sunucun**.
3. Bağlantıyı yapıştır ve **Kullan**'a bas. Shroudly önce onun üzerinden bir site açar ve çalışıp çalışmadığını, çalışmıyorsa nedenini söyler (cevap yok, şifre yanlış, site taşımayan bir sunucu).

Ayarlıyken her site o sunucudan geçer ve oraya giden yolda Shroudly'nin kendi teknikleri de çalışır. Sunucu çalışmayı bırakırsa ana pencere bunu söyler; **Kullanmayı bırak** onu kapatır.

Sunucu hangi siteleri açtığını görebilir (onlarda ne okuduğunu değil; o şifreli kalır). Yalnızca sahibine güvendiğin bir sunucu kullan.

### Bağlantımı paylaş

**Senin** bağlantın dünyaya hâlâ ulaşıyorsa (başka bir servis sağlayıcı, iş yeri, veri merkezi, uydu bağlantısı), güvendiğin kişilerin onu Shroudly üzerinden kullanmasına izin verebilirsin.

1. Bilgisayar: Ayarlar → Sunucu ve paylaşım → **Bağlantımı paylaş** ve aç. Sistemin, Shroudly'nin bağlantı kabul etmesine izin verip vermeyeceğini sorabilir: izin ver.
2. Shroudly bir bağlantı (`ss://…`) gösterir. Kopyala ve güvendiğin kişilere ver: ülke içinde çalışan bir mesajlaşma uygulamasıyla, yüz yüze ya da bir kâğıda yazarak.
3. Onlar bunu Shroudly'de (bilgisayar ya da Android) **Kendi sunucun**'a ya da herhangi bir Shadowsocks uygulamasına (v2rayNG, Hiddify, Shadowrocket, sing-box ve diğerleri) girer.

- **Aynı ağda** (aynı Wi-Fi, aynı bina) bağlantı hemen çalışır.
- **İnternet üzerinden** ancak yönlendiricin bir giriş yolu açarsa (Shroudly bunu UPnP ile ister) ve servis sağlayıcın sana kendine ait bir adres veriyorsa çalışır. Birçok mobil ve bazı ev bağlantıları tek bir adresi birçok müşteri arasında paylaştırır; o zaman yalnızca aynı ağdaki kişiler kullanabilir ve Shroudly bunu söyler.
- **Yeni bağlantı**, bir bağlantı gitmemesi gereken birine gittiyse yeni bir bağlantı oluşturur ve eskisini hemen durdurur.

Açtıkları siteler **senin** bağlantından çıkar. Bağlantıyı yalnızca güvendiğin kişilere ver: onunla yapılanlardan sorumlu tutulabilirsin. Shroudly ne açtıklarına dair hiçbir kayıt tutmaz, yalnızca şu an kaç kişinin bağlı olduğunu bilir. Bağlantıyı kullananlar bilgisayarına ya da ev ağına (yönlendiricine, yazıcılara, diğer cihazlara) asla ulaşamaz, yalnızca internetteki sitelere ulaşır.

## Kesintiden önce hazırlan

- **Shroudly'yi şimdi kur ve güncel tut.** Kesinti sırasında yurt dışındaki indirme sayfasına ulaşılamaz.
- **Kurulum dosyasını sakla.** Android APK'sını ve bilgisayarının kurulum dosyasını telefonunda, bilgisayarında ve bir USB bellekte tut. Ailene ve arkadaşlarına kopya ver: bir APK internet olmadan telefondan telefona geçebilir (Bluetooth, kablo, yakın paylaşım uygulaması). Android'de Hakkında → **Shroudly'yi paylaş** bunu senin için yapar (GitHub'dan indirilen APK'da).
- **Bağlantıları hazır tut.** Güvendiğin biri bir sunucu işletiyorsa, ihtiyacın olmadan önce bağlantısını al.
- **Kimin paylaşabileceğini bil.** Bağlantısı açık kalabilecek arkadaşlar (başka bir servis sağlayıcı, iş, veri merkezi) senin için **Bağlantımı paylaş**'ı açabilir.
- **İnternetsiz mesajlaşma:** [Briar](https://briarproject.org/), hiç internet olmadan yakındaki telefonlar arasında Bluetooth ve Wi-Fi ile mesaj gönderir. Hâlâ yapabiliyorken kur.
- **Gerekebilecekleri kaydet:** çevrimdışı haritalar, önemli belgeler, kişiler.

## Hiçbir şey çalışmadığında

- **Briar**, yakındaki telefonları internet olmadan birbirine bağlı tutar.
- **Toosheh** ([toosheh.org](https://www.toosheh.org/)) haberleri ve dosyaları sıradan uydu TV yayınıyla gönderir: bir çanak anten ve bir alıcıyla, hiç internet bağlantısı olmadan alabilirsin. Yalnızca alır; onunla geri hiçbir şey gönderemezsin.
- **Radyo ve uydu TV** dışarıdan haber getirmeye devam eder.

## Uydu interneti

Uydu interneti (Starlink ve diğerleri) ülkenin ağından geçmez, bu yüzden ulusal bir kesinti onu kesmez. Ama çanak ve kullanımı yaşadığın yerde yasa dışı olabilir, sinyalinin yeri tespit edilebilir; terminaller ve "uydu VPN'leri" çoğu zaman yüksek fiyatlarla, bazen dolandırıcılar tarafından satılır. Düşünüyorsan önce yasayı ve riski öğren; az öde ve daha fazlasını ödemeden önce dene. Uydu bağlantısı olan biri, yakındaki birkaç güvendiği kişinin onu kullanması için **Bağlantımı paylaş**'ı açabilir.

## Diğer araçlar

[Tor Browser](https://www.torproject.org/) (Snowflake köprüleriyle), [Psiphon](https://psiphon.ca/) ve [Lantern](https://lantern.io/) başka projelerin ücretsiz sansür aşma araçlarıdır. Shroudly gibi onların da çalışmak için dışarıya bir bağlantıya ihtiyacı vardır; sadece ulusal ağın çalıştığı bir kesintide yalnızca böyle bir bağlantının hâlâ var olduğu yerde çalışırlar.

## Sansürlü ülkelerdeki insanlara yardım et

- **Windows, macOS, Linux** (Ayarlar → Sunucu ve paylaşım → **Sansürlü ülkelerdeki insanlara yardım et**): Bu açıkken, interneti sansürlenen ülkelerdeki insanlar engelleri aşmak için bu bilgisayarın bağlantısının küçük bir kısmını kullanır. Senin için güvenli: bu bilgisayara ya da ağına ulaşamazlar, açtıkları şeyler şifreli kalır ve açtıkları siteler senin adresini hiçbir zaman görmez. Hiçbir şey kaydedilmez; bağlantın yalnızca biri yardım alırken kullanılır. Nasıl çalışır: Tor ağının Snowflake'i üzerinden gelirler; açtıkları şeyler senin değil, Tor'un sunucularından çıkar.
- **Android** (Hakkında → **Sansürlü ülkelerdeki insanlara yardım et**): İnterneti sansürlenen ülkelerdeki insanlar engelleri aşmak için bu telefonun bağlantısının küçük bir kısmını kullanabilir. Telefonda bunu, bunun için yapılmış ücretsiz bir uygulama yapar; açıp kapatması da orada: Psiphon'un Conduit'i ya da Orbot'un Kindness Mode'u. Senin için güvenli: telefonuna ya da ağına ulaşamazlar, açtıkları siteler senin adresini hiçbir zaman görmez.
- **iPhone, iPad** (Hakkında → **Sansürlü ülkelerdeki insanlara yardım et**): İnterneti sansürlenen ülkelerdeki insanlar engelleri aşmak için bu cihazın bağlantısının küçük bir kısmını kullanabilir. iPhone ve iPad'de bunu Psiphon'un ücretsiz Conduit uygulaması yapar; açıp kapatması da orada. Senin için güvenli: cihazına ya da ağına ulaşamazlar, açtıkları siteler senin adresini hiçbir zaman görmez.

## Güvenlik

- Kesinti sırasında ülke içindeki internet yakından izlenir. Yerli uygulamalar ve siteler üzerinden gönderdiklerin yetkililer tarafından okunabilir.
- Shroudly senin hakkında hiç kimseye hiçbir şey göndermez ([rehbere](Guide-tr#gizlilik) bak). **Kendi sunucun**'da seçtiğin sunucu hangi siteleri açtığını görür; paylaştığın kişiler senin bağlantını kullanır.
- Shroudly'yi yalnızca [resmî sayfalarından](Guide-tr#güvenlik-ve-resmi-kaynaklar) indir ya da indirmiş, güvendiğin birinden al.

[← Rehbere dön](Guide-tr)
