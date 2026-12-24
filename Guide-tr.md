# Shroudly: kullanım rehberi

**Shroudly**, internet sansürüyle engellenen siteleri ve uygulamaları açan, Windows, macOS, Linux ve Android için ücretsiz ve açık kaynaklı bir uygulamadır. Bir VPN hizmeti değildir: hiçbir şey aradaki bir sunucudan geçmez, hesap açmak ya da bir şey ayarlamak gerekmez. Kapattığında bilgisayarın ya da telefonun tamamen eskisi gibi kalır.

![Shroudly](images/app-tr.webp)

## Shroudly ne yapar

İnternet filtrelerinin çoğu neyi engelleyeceğine her bağlantının ilk paketine bakarak karar verir. Bu paket, açtığın sitenin adını taşır (TLS "SNI" ya da HTTP "Host"). Shroudly senin bilgisayarında küçük bir proxy çalıştırır ve bu ilk paketi filtrenin okuyamayacağı bir biçimde gönderir; gerçek site ise onu değişmeden alır. Pek çok filtre ayrıca alan adı sorgularına (DNS) sahte adreslerle cevap verir; Shroudly adları şifreli DNS ile sorgular, böylece bu sahte cevaplar sana ulaşmaz.

- **Trafiğin yine doğrudan gerçek siteye gider.** Hiçbir şey başkasının sunucusundan geçmez, hızın değişmez.
- **Neyin işe yaradığını kendisi bulur.** Engelli her site için tekniklerini sırayla dener, işe yarayanı kullanır ve hatırlar.
- **Yapabildiğini kendisi düzeltir.** Shroudly neyin engel olduğunu gördüğünde (ağında engellenen Discord ya da Roblox, Shroudly'den geçmeden açılıp takılı kalmış bir program, Gelişmiş mod gerektiren bir site), gerekeni kendisi açar ve sana tek satırla söyler. Ayarlarda bir şey aramana gerek kalmaz.
- **Engelli olmayan bağlantılara dokunmaz, onları olduğu gibi geçirir.**
- **Kalıcı hiçbir değişiklik yapmaz.** Koruma açıkken Shroudly sistem proxy'sini kendine yönlendirir; durdurduğunda, Shroudly'den çıktığında, oturumu kapattığında, hatta çökse bile önceki ayar geri gelir.
- **Android'de her uygulama ondan geçer.** Telefonda Shroudly, Android'in VPN özelliğini kullanır ama yalnızca telefonun içinde: tarayıcılar, Discord (sesli görüşmeler de), Roblox ve diğer oyunlar aynı motordan geçer; açılacak ayrı bir mod yoktur, arada bir sunucu da yoktur.

## Neleri açar

Shroudly tek bir site için yapılmadı: engelin kendisini aşar, bu yüzden ağınızın adıyla engellediği her şey yeniden açılır, tarayıcıda da uygulamalarda da: YouTube, Instagram, X (Twitter), Facebook, TikTok, Reddit, Telegram, WhatsApp, Discord, Twitch, Wikipedia, Medium, Wattpad, BBC, Deutsche Welle, VOA, Roblox, League of Legends, VALORANT, GitHub ve çok daha fazlası. Türkiye, İran, Rusya, Pakistan, Mısır, Endonezya, Vietnam, Belarus, Orta Asya ve Orta Doğu'daki ağlarda, okullarda, iş yerlerinde ve ortak Wi-Fi'larda kullanılıyor. Sizin ülkenizi kendisi reddeden bir hizmet (ağınızın engeli değil) yine reddeder; Shroudly bunu size söyler.

## Neleri yapamaz

- **IP adresini gizlemez.** Shroudly bir VPN değildir. Kendi kuralları ya da yaptırımlar yüzünden ülkendeki kullanıcıları kendisi reddeden bir servis seni yine reddeder. Bir site seni kendisi geri çevirdiğinde Shroudly bunu söyler, boşuna denemeye devam etmezsin.
- **Doğrudan adresi engellenmiş bir siteye ulaşamaz.** Ağ, sitenin adını değil IP adresinin kendisini engelliyorsa, yalnızca bir VPN ya da benzeri bir tünel işe yarar. Ağ bir uygulamanın trafiğini tanımakla kalmayıp sunucularının adreslerinin kendisini engelliyorsa, Shroudly bunu tek satırla söyler; o zaman çözüm uygulamanın kendi proxy ayarı ya da bir VPN'dir, çünkü Shroudly bir VPN değildir.
- **Kesilmiş bir bağlantıyı geri getiremez.** Sadece ülkenin kendi ağı çalıştığında Shroudly bunu söyler; [İnternet kesintileri: hâlâ ne işe yarar](Shutdowns-tr) hâlâ neyin işe yarayabileceğini anlatır.

## İndirme ve kurulum

Bu bağlantılar her zaman en yeni sürümü indirir:

| Sistem | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 ve üstü** | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **Windows 10 / 11 (32-bit)** | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-ia32) | |
| **Windows 7 / 8 / 8.1** | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows7) (32/64-bit) | |
| **macOS 12 ve üstü** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Herhangi bir Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Linux ARM 32-bit (armhf, Raspberry Pi OS 32-bit)** | | [AppImage](https://shroudly.codeshare.me/dl/linux-armv7l) · [.deb](https://shroudly.codeshare.me/dl/linux-armhf-deb) |
| **Android 8 ve üstü** | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) |
| **App Store** (iPhone, iPad: iOS 16+ · Mac: macOS 13+) | [App Store](https://apps.apple.com/app/id6830329471) | [App Store](https://apps.apple.com/app/id6830329471) |

- **Windows:** kurulum dosyasını çalıştır. İlk seferde Windows *"Windows bilgisayarınızı korudu"* derse **Ek bilgi → Yine de çalıştır**'ı seç.
- **macOS:** `.dmg` dosyasını aç ve Shroudly'yi Uygulamalar klasörüne sürükle. İlk seferde macOS açmazsa bir kez dene, sonra **Sistem Ayarları → Gizlilik ve Güvenlik**'e gidip **Yine de Aç**'ı seç.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, sonra çalıştır.
- **Android:** aşağıdaki Android bölümüne bak.

Windows ve macOS'taki bu ilk kurulum adımları yalnızca bir kez gerekir. Sürümlerin nasıl imzalandığı [kod imzalama politikasında](https://github.com/umutxyp/Shroudly#code-signing-policy) anlatılıyor.

Linux için glibc 2.28 ve üstü gerekir (Debian 10, Ubuntu 18.04, Fedora 29 ve sonrası). Gelişmiş mod dışında yönetici izni gerekmez.

**Güncellemeler kendiliğinden kurulur.** Shroudly açılışta ve yarım saatte bir yeni sürüm olup olmadığına bakar, arka planda indirir ve bir sonraki yeniden başlatmada kurar. Shroudly üzerinden bir oyun ya da Discord görüşmesi sürüyorsa, onlar kapanana kadar bekler.

### Android

Android için Shroudly, Android 8 ve üstünü ister; root gerekmez. Yaklaşık 1 MB'lık tek bir APK her telefona ve tablete uyar (ARM 64 bit, ARM 32 bit ve x86_64). [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly)'de de var; oradan kurulanı Play kendisi günceller; [bu bağlantı](https://shroudly.codeshare.me/dl/android) her zaman en yeni APK'yı verir.

1. Bağlantıyı telefonunda aç ve inen `Shroudly-…-Android.apk` dosyasını aç.
2. İlk seferde Android, bu kaynaktan (tarayıcından) yüklemeye izin vermeni ister. Bir kez izin ver, geri dön ve **Yükle**'ye dokun.
3. Shroudly'yi aç ve büyük **Başlat** düğmesine dokun.
4. Android, Shroudly'nin bir VPN bağlantısı kurmasına izin verip vermediğini sorar. İzin ver: Android'in bir uygulamanın diğer uygulamaların bağlantılarını taşımasına izin verdiği tek yol budur. VPN telefonun içinde kalır; hiçbir şey bir sunucudan geçmez.

- **Her uygulama Shroudly'den geçer:** tarayıcılar, Discord (sesli görüşmeler de), Roblox ve diğer oyunlar. Ayrı modlar yoktur; bilgisayardakiyle aynı otomatik teknikler ve şifreli DNS kullanılır, uygulamaların kendi yaptığı şifresiz DNS sorguları da şifrelenir.
- **Hızlı Ayarlar kutucuğu:** ekranın üstünden aşağı çektiğin panele Shroudly kutucuğunu ekle; korumayı uygulamayı açmadan açıp kapatabilirsin. Kutucuğa basılı tutunca Shroudly açılır. **Ayarlar → Hızlı Ayarlar karosu** bunu senin yerine ekler (Android 13 ve sonrasında tek dokunuşla).
- **Her zaman açık VPN:** Android'in VPN ayarlarında Shroudly'yi aç ve Her zaman açık VPN'i etkinleştir; böylece telefon yeniden başladıktan sonra koruma kendiliğinden geri gelir.
- **Ayarlar** (menüdeki son simge): **Dil** (telefonun dili ya da Shroudly'nin 31 dilinden biri), **Vurgu rengi**, **Shroudly'yi atlayan uygulamalar** (ya da tersi: yalnızca seçtiğin uygulamalar Shroudly'den geçer), **Hızlı Ayarlar karosu**, **Telefon açılınca başlat**, **Canlı sayıma beni de kat** ve **Reklamları ve izleyicileri engelle**. Mod, teknik (varsayılan olarak otomatik), DNS sunucusu, QUIC ve IPv6 ile otomasyon uygulamaları **Gelişmiş** altında; orada bir şey ayarlıysa kendiliğinden açılır.
- **Yalnızca proxy** (Ayarlar → Gelişmiş → Mod): Shroudly VPN yerine `127.0.0.1:10808` adresinde proxy olarak çalışır (SOCKS5 ve HTTP), böylece başka bir VPN uygulaması bağlı kalabilir. Yalnızca bunu kullanacak şekilde ayarlanan uygulamalar Shroudly'den geçer: Wi-Fi ağının proxy ayarını elle yap, sunucuya `127.0.0.1`, porta `10808` yaz ya da bir uygulamanın kendi proxy ayarını kullan. VPN izni istenmez.
- **Otomasyon uygulamalarına izin ver** (Ayarlar → Gelişmiş, varsayılan olarak kapalı): Tasker, MacroDroid ve benzeri uygulamalar korumayı açıp kapatabilir; örneğin bir oyun açılınca açar, kapanınca kapatır. `me.codeshare.shroudly` paketine `me.codeshare.shroudly.action.START`, `STOP` ya da `TOGGLE` eylemiyle bir yayın gönderirler. Android korumanın arka planda başlamasına izin vermezse bir bildirim tek dokunuşla açar; Shroudly'nin pil kullanımı kısıtlamasız yapılırsa dokunmaya gerek kalmaz.
- **Koruma durduğunda haber verir:** başka bir VPN uygulaması ya da Android onu kapatırsa veya bir hata onu durdurursa bir bildirim bunu söyler; böylece uygulamalarının doğrudan bağlandığını bilirsin.
- **Güncellemeler:** GitHub'dan indirilen APK yeni sürüm çıktığında bunu bir kez söyler. **İndir ve kur** düğmesine dokun: Shroudly sürümü indirir, projenin kendi anahtarıyla imzalandığını kontrol eder ve Android onay ister; ilk seferde Android, Shroudly'nin uygulama yüklemesine izin vermeni ister. Sertifikanın SHA-256 değeri `23:AC:01:4B:72:26:34:3B:74:C7:C9:C0:A4:FD:6F:1D:ED:97:51:8A:3B:FD:35:BC:DE:65:B6:C1:EC:A8:BD:76`. Google Play'den kurulan kopyayı Play günceller.
- **Android'de yapamadıkları:** Gelişmiş mod yoktur (root gerektirirdi). Android aynı anda yalnızca bir VPN'e izin verir, bu yüzden Shroudly ile başka bir VPN uygulaması birlikte açık olamaz. **Yalnızca proxy** seçiliyken (yukarıya bak) Shroudly VPN'i diğer uygulamaya bırakır.
- **2.6.52'den beri:** bir ana ekran widget'ı ve Ayarlar'da **Bu cihaz üzerinden yardım et**: koruma açıkken ve telefon Wi-Fi'de şarj olurken Shroudly sansürlü ülkelerdeki insanlara yardım eder.

### Android TV ve Google TV

Aynı APK Android TV ve Google TV'de de çalışır (Android 8 veya üstü, Shroudly 2.6.50'den itibaren) ve TV'deki her uygulamayı kapsar: YouTube, tarayıcılar, yayın uygulamaları. APK'yı bir dosya yöneticisi uygulamasıyla ya da "Send files to TV" ile TV'ye aktarın, açın ve kuruluma izin verin; Shroudly artık TV'nin uygulama satırındadır. Kumandayla kullanılır: oklar bir çerçeveyi **Başlat** düğmesine taşır, OK korumayı açar. Android bir kez VPN izni ister: aşağı basın, sonra **OK**'e gelin.

### iPhone, iPad, Mac ve Apple TV

Shroudly iPhone ve iPad'de (iOS 16 ve üstü), Mac'te (macOS 13 ve üstü) ve Apple TV'de (tvOS 17 ve üstü) çalışır. iPhone, iPad ve Mac için **[App Store](https://apps.apple.com/app/id6830329471)**'dan indir; App Store onu kendisi günceller (Apple TV henüz App Store'da değil). App Store olmadan: her [sürüm](https://github.com/umutxyp/Shroudly/releases/latest) iPhone ve iPad için `Shroudly-…-iOS.ipa` dosyasını taşır; onu **TrollStore** ile kur ya da **ücretli** bir Apple geliştirici hesabıyla imzala (ücretsiz Apple Kimliği VPN iznini kaldırır).

1. Shroudly'yi açın ve büyük düğmeye dokunun (Apple TV'de kumandayla basın).
2. Sistemin istediği VPN yapılandırmasına izin verin: VPN cihazda kalır, hiçbir şey bizim bir sunucumuzdan geçmez.

- **Her uygulama Shroudly'den geçer**; ana ekranda canlı istatistikler vardır.
- **Ayarlar:** teknik, vurgu rengi, QUIC ve IPv6'yı kapatma, **Korumayı açık tut**, **Canlı sayıma beni de kat**, **Reklamları ve izleyicileri engelle**, kendi **DNS sunucun** ve **Kendi sunucun**.
- Ana ekran, kilit ekranı ve Mac masaüstü için **widget'lar**, **Denetim Merkezi** düğmesi (iOS 18) ve başlatıp durdurmak için **Kısayollar**.
- **Hakkında → Bu cihaz üzerinden yardım et:** uygulama açıkken (Mac'te çalıştığı sürece) Shroudly, Tor'un Snowflake'i üzerinden sansürlü ülkelerdeki insanlara yardım eder.
- **Apple cihazlarında olmayanlar:** Gelişmiş mod ve yalnızca bazı uygulamaları Shroudly'den geçirmek.

## İlk açılış

1. Shroudly'yi aç ve **Başlat**'a bas.
2. Engelli olan siteyi aç. İlk seferde Shroudly'nin senin ağının gerektirdiği tekniği bulması biraz sürebilir; sonrasında site hemen açılır.
3. Shroudly açtığı ya da yeniden başlattığı bir şeyle ilgili kısa bir satır gösterirse, çözüm oydu: yapman gereken başka bir şey yok.
4. Durdurmak için **Durdur**'a bas. Her şey eski haline döner.

Pencereyi kapattığında Shroudly arka planda çalışmaya devam eder; simgesi bildirim alanında (macOS'ta menü çubuğunda) durur. Korumayı açık bırakıp bırakmadığını hatırlar; böylece yeniden başlatıldığında aynı durumda açılır. **Oturum açılınca başlat** onu bilgisayarınla birlikte başlatır.

## Ayarlar

Ayarlar dört sekmeden oluşur: **Genel**, **Bağlantı**, **Sunucu ve paylaşım** ve **Uygulama**.

- **Dil:** uygulama sistem dilini kullanır, buradan değiştirilebilir.
- **Atlatma stratejisi** (Bağlantı → DPI atlatma): **Otomatik (önerilen)**, engelli her site için işe yarayan tekniği kendisi bulur; öyle bırak. Sabit bir teknik seçmek bunu kapatır. Sonuncusu, **Kapalı (yalnızca şifreli DNS)**, her bağlantıyı uygulamanın gönderdiği gibi bırakır ve yalnızca DNS'i şifreler.
- **DNS zehirlenme koruması:** adları şifreli DNS ile sorgular; ağının verdiği sahte cevaplar sana ulaşmaz. Açık bırak.
- **DNS sunucusu:** **Otomatik**, Shroudly'nin şifreli DNS'ini kullanır. Kendi sunucunu kullanmak için türünü seç (HTTPS üzerinden DNS, TLS üzerinden DNS, TCP üzerinden DNS ya da düz DNS), adresini yaz ve **Kullan**'a bas: Shroudly ona bir kez sorar ve cevabı gösterir. TCP üzerinden DNS, ağın UDP 53 portunu engellediği ya da sahte cevap verdiği yerlerde işe yarar. Sunucun cevap vermeyi keserse, geri gelene kadar Shroudly'nin şifreli DNS'i cevap verir. Android'de Ayarlar → Gelişmiş altındadır. **Yalnızca bu sunucu** işaretliyse başka hiçbir sunucuya sorulmaz: sunucun cevap vermezse ad sorguları o cevap verene kadar başarısız olur (bir sunucuyu denemek için ya da sorgularını başka kimsenin görmemesi gerektiğinde).
- **Yönlendirme:** **Tüm siteler (önerilen)** her siteyi Shroudly'den geçirir, böylece engelli bir site önceden adını yazmana gerek kalmadan açılır; engelli olmayan sitelere dokunulmaz. **Yalnızca listedeki siteler** yalnızca bir listedeki siteleri Shroudly'den geçirir; liste kendiliğinden güncel tutulur, istersen kendi listeni yazabilirsin.
- **Discord uygulaması** (Windows, macOS): Discord uygulaması açılmadan önce güncelleme olup olmadığına bakar ve bu kontrol sistem proxy'sini yok sayar; bu yüzden filtreli bir ağda Discord "Checking for updates" (güncellemeler denetleniyor) ekranında takılı kalabilir. Bu ayar, Discord'un ayar dosyasına tek bir satır ekleyerek onu Shroudly'den geçirir; kapatınca satır silinir. Discord ağında engelliyse Shroudly bu ayarı kendisi açar ve takılı kalmış bir Discord'u yeniden başlatır; zaten çalışan bir Discord'a dokunmaz.
- **Oyunlar ve uygulamalar (Roblox)** (Windows, macOS): bazı programlar sistem proxy'sini yok sayar ama `HTTPS_PROXY` ayarına uyar; Roblox, Roblox Studio ve bunların kurulum programları da bunlardandır. Bu ayar onları Shroudly'den geçirir. Roblox ağında engelliyse Shroudly bu ayarı kendisi açar; Roblox Player ya da kurulum programı Shroudly'den geçmeden açılmışsa onu kendi üzerinden yeniden başlatır. Roblox Studio'yu Shroudly asla kapatmaz, çünkü içinde kaydedilmemiş çalışman olabilir: Shroudly isterse çalışmanı kaydet, Studio'yu kapatıp yeniden aç.
- **Oyunlar ve uygulamalar (Roblox)** açıkken Roblox'un bağlantıları (sitede bir oyunu ya da Roblox Studio'yu başlatan düğmeler, Bloxstrap gibi başlatıcılar üzerinden olanlar da) programlarını Shroudly üzerinden açar; böylece siteden açılan Roblox Studio da Shroudly'den geçer. Windows'ta bu bağlantılar mod kapatılınca, Shroudly kapanınca ya da kaldırılınca eski hâline getirilir. Sistem proxy'sini hiç okumayan programlar da (botlar ve komut satırı araçları, Node.js ile yazılanlar dahil) bu modda Shroudly'den geçer: zaten açık olanları yeniden başlat. DNS yanıtlarını sahteleyen bir ağda Shroudly bu modu kendiliğinden açar.
- Windows'ta Oyunlar ve uygulamalar modunun programlar için yaptığı ayar yalnızca o anki Windows oturumunda geçerlidir: oturumu kapattığında ya da yeniden başlattığında silinir, böylece ortak kullanılan bir bilgisayarda (internet kafe, sınıf) ya da bir disk imajında geride hiçbir şey kalmaz.
- **Gelişmiş mod** (Windows x64, Linux): bağlantıların yalnızca başına değil tamamına bakan ağlar için. Doğrudan paketler üzerinde çalışır, bu yüzden hiçbir proxy ayarına uymayan programlara da ulaşır. Bir site gerektirdiğinde Shroudly onu kendisi açar ve önce nedenini söyler; bilgisayarın yönetici izni isteyince onayla. Kapatıldığında ya da Shroudly'den çıktığında yaptığı her şeyi geri alır.
- Gelişmiş mod yerel ağına dokunmaz (modem, yazıcılar, yakındaki diğer bilgisayarlar). Bir oyunun hile koruması (Vanguard, Easy Anti-Cheat, BattlEye, FACEIT ve benzerleri) çalışırken Shroudly onu kendiliğinden açmaz; istersen kendin açabilirsin. Hile koruması yalnızca oyunu oynanırken sayılır: oyun açık değilken arka planda çalışmaya devam eden servisi (örneğin Riot Vanguard'ınki) Shroudly'nin onu açmasını engellemez.
- Kendin kapattığın bir ayar iki hafta boyunca kapalı kalır; sonrasında aynı sorun yeniden çıkarsa Shroudly onu tekrar açabilir.
- **Site testi:** bir sitenin adresini yaz; Shroudly bütün teknikleri dener ve onu neyin engellediğini, hangi tekniğin işe yaradığını ya da seni sitenin kendisinin reddettiğini söyler.
- **Güncellemeleri otomatik kur**, **Bildirimleri göster**, **Canlı sayıma beni de kat** (çalışan kopyaların anonim sayımı; Gizlilik bölümüne bak), **Sistem tepsisine küçült** ve **Bildirim alanında simge göster**: simge gizliyken pencereyi açmak için Shroudly'yi yeniden aç.
- **Reklamları ve izleyicileri engelle** (varsayılan olarak kapalı): herkese açık bir reklam ve izleyici listesindeki ([StevenBlack/hosts](https://github.com/StevenBlack/hosts)) adlar, Shroudly'den geçen her uygulamada yanıtsız kalır. Liste Shroudly üzerinden indirilir ve haftada bir yenilenir. Bir site bozulursa onu **Hiç engellenmeyecek siteler** listesine ekle. Engellenen sorguların sayısı istatistiklerde görünür; bunlarla ilgili hiçbir şey kaydedilmez ya da gönderilmez.
- **Kendi sunucun** (Sunucu ve paylaşım; Android'de Ayarlar → Gelişmiş): her site belirttiğin bir sunucudan geçer; `socks5://`, `http://` ya da Shadowsocks `ss://` bağlantısı olarak verilir. Shroudly kullanmadan önce onun üzerinden bir site açar ve çalışmazsa nedenini söyler; çalışmayı bırakırsa ana pencere bunu söyler. Kesintide, ülke içinde olup dünyaya hâlâ ulaşan bir sunucu bir çıkış yoludur. Sunucu hangi siteleri açtığını görür: yalnızca güvendiğin birini kullan. DNS sorguları da onun üzerinden gider, böylece sağlayıcınız hiçbirini görmez; ana pencere de sitelerin gördüğü adresi gösterir.
- **Bağlantımı paylaş** (Sunucu ve paylaşım, bilgisayar; sen açana kadar kapalı): bağlantısını verdiğin kişiler **Kendi sunucun** ya da herhangi bir Shadowsocks uygulamasıyla senin internetini Shroudly üzerinden kullanır; aynı ağda hemen, internet üzerinden ise yönlendiricin bir giriş yolu açtığında. Yalnızca sitelere ulaşabilirler, bilgisayarına ya da ev ağına asla; açtıkları senin bağlantından çıkar, bu yüzden bağlantıyı yalnızca güvendiğin kişilere ver. **Yeni bağlantı** eski bağlantıyı hemen bitirir.
- **Shroudly'yi paylaş** (Android, Hakkında; GitHub'dan indirilen APK): uygulamanın kendisini Bluetooth, yakın paylaşım uygulaması ya da bir mesajlaşma uygulamasıyla başka bir telefona gönderir; indirme sayfasına ulaşılamadığında işe yarar.
- **Sansürlü ülkelerdeki insanlara yardım et** (Sunucu ve paylaşım): Bu açıkken, interneti sansürlenen ülkelerdeki insanlar engelleri aşmak için bu bilgisayarın bağlantısının küçük bir kısmını kullanır. Senin için güvenli: bu bilgisayara ya da ağına ulaşamazlar, açtıkları şeyler şifreli kalır ve açtıkları siteler senin adresini hiçbir zaman görmez. Hiçbir şey kaydedilmez; bağlantın yalnızca biri yardım alırken kullanılır. Nasıl çalışır: Tor ağının Snowflake'i üzerinden gelirler; açtıkları şeyler senin değil, Tor'un sunucularından çıkar.
- **Sansürlü ülkelerdeki insanlara yardım et** (Android, iPhone, iPad: Hakkında): İnterneti sansürlenen ülkelerdeki insanlar engelleri aşmak için bu telefonun bağlantısının küçük bir kısmını kullanabilir. Telefonda bunu, bunun için yapılmış ücretsiz bir uygulama yapar; açıp kapatması da orada: Psiphon'un Conduit'i ya da Orbot'un Kindness Mode'u. Senin için güvenli: telefonuna ya da ağına ulaşamazlar, açtıkları siteler senin adresini hiçbir zaman görmez.
- **Shroudly'den çık:** korumayı durdurur ve bütün ayarları eski haline getirir.
- **Android'de**, **Ayarlar** içinde: **Canlı sayıma beni de kat** (Gizlilik bölümüne bak) ve **Reklamları ve izleyicileri engelle** (Google Play kopyasında yok); gerisi yukarıdaki Android bölümünde anlatılıyor. Uygulama telefonun dilini izler (Android 13 ve sonrasında sistem ayarlarından yalnızca Shroudly için bir dil de seçebilirsin).

## Bir şey açılmıyorsa

Sırayla dene; sorunların çoğu bunlardan birinde çözülür.

1. **Güncelle.** **Hakkında** sayfasındaki sürümü en son sürümle karşılaştır.
2. **Aynı anda tek araç kullan.** Başka atlatma araçları ve VPN'ler (GoodbyeDPI, zapret, SplitWire, WARP, VPN uygulamaları) aynı bağlantıları ya da sistem proxy'sini değiştirir. Shroudly birini gördüğünde **Kayıtlar**'a yazar. Diğerlerini kapat, sonra **Korumayı başlat**'a yeniden bas.
3. **Korumayı açık bırak.** Her durdurup başlatma, bağlı uygulamaların bağlantısını koparır.
4. **Shroudly'nin işini bitirmesine izin ver.** Discord, Roblox ve Roblox Studio için de gerekeni kendisi açar ve bunu tek satırla söyler. Bilgisayarın **Gelişmiş mod** için izin isterse onayla. Shroudly Roblox Studio'yu yeniden açmanı isterse önce çalışmanı kaydet.
5. **Bir program hiçbir proxy ayarına uymuyor:** **Gelişmiş mod**'u aç (Windows x64, Linux). **DNS zehirlenme koruması** açıkken Gelişmiş mod o programın DNS sorgularını da şifreli DNS ile cevaplar; DNS'te engellenen adlar da açılır. 2.6.16'dan beri ağın böyle bir programı (örneğin bir Discord botunu) engellediğini Shroudly kendisi fark eder ve onun için Gelişmiş modu açar; programın adını tek satırda söyler.
6. **Site bir tarayıcıda açılıyor, diğerinde açılmıyor:** o tarayıcı Shroudly'nin etrafından dolaşıyordur; genellikle kendi proxy ya da VPN ayarı veya bir eklenti yüzünden. Shroudly tarayıcının adını tek satırla söyler; o ayarı ya da eklentiyi kapat veya başka bir tarayıcı kullan. Firefox sistem proxy'sini kullanmayacak şekilde ayarlıysa, Firefox'u kapattığında Shroudly ayarı geri alır.
7. **Hâlâ olmuyorsa:** **Site testi**'ni kullan. Verdiği cevap sorunun ne olduğunu söyler.

**Android'de:**

- Başka bir VPN uygulamasının açık olmadığından emin ol. Android aynı anda tek bir VPN'e izin verir ve başka birini açmak Shroudly'yi durdurur. Başka bir VPN uygulamasını açık tutmak için Ayarlar → Mod altında **Yalnızca proxy** seçeneğini seç.
- Koruma durduysa nedenini bir bildirim söyler. Shroudly'yi aç ve **Korumayı başlat**'a dokun. Her zaman açık VPN açıksa koruma yeniden başlatmadan sonra kendiliğinden geri gelir. Shroudly'yi telefon kapattıysa (örneğin ekran kilitliyken), ağ gelir gelmez kendiliğinden geri açılır; yalnızca sen kapattıysan kapalı kalır.
- Bazı telefonlar pil tasarrufu için arka plandaki uygulamaları kapatır. Koruma sürekli duruyorsa Shroudly'nin arka planda pil kısıtlaması olmadan çalışmasına izin ver (ayarın adı telefona göre değişir).
- Korumayı başlatmadan önce zaten bağlı olan bir uygulamayı kapatıp yeniden açman gerekebilir.

## Mesajlar ne demek

| Mesaj | Anlamı |
|----|----|
| *burada engelli, … ile açıldı* | Site ağında engelli ve Shroudly onu açan tekniği buldu. Yapacak bir şey yok. |
| *… the browser refused the certificate the server sent after …* | Sitelerin önündeki bazı koruma hizmetleri (örneğin DDoS-Guard) bir tekniği yanlış okuyup siteye ait olmayan bir sertifikayla cevap verir, tarayıcı da sertifika hatası gösterir. Shroudly o siteyi zaten başka bir tekniğe geçirdi: sayfayı bir kez yenileyin. |
| *Discord bu ağda engelli …* / *Roblox bu ağda engelli …* | Shroudly o uygulamanın ihtiyaç duyduğunu kendisi açtı. Yapacak bir şey yok. |
| *Roblox bağlanamıyordu …* | Shroudly, Roblox'u kendi üzerinden yeniden başlattı. Oyununa yeniden katıl. |
| *Roblox Studio, Shroudly onu kendi üzerinden geçiremeden açılmış …* | Çalışmanı kaydet, Roblox Studio'yu kapatıp yeniden aç. |
| *… bu ağda Gelişmiş mod gerektiriyor …* | Bilgisayarın izin isteyince onayla. |
| *hiçbir yöntemle açılmadı* | Bütün teknikler reddedildi. Bu kadar derinden filtreleyen ağlarda **Gelişmiş mod** genelde işe yarar. |
| *bağlanıyor, sonra ağ bağlantıyı kesiyor* | Ağ bağlantının başlamasına izin verip sonra kesiyor. **Gelişmiş mod** yardımcı olabilir. Sitenin adresinin kendisi engelliyse yalnızca bir VPN işe yarar. |
| *… sunucuları bu ağda hiç cevap vermiyor* | Ağ o servisin sunucularını adresinden engelliyor (bazı ağlarda Roblox'unkileri). Bunu bilgisayardaki hiçbir teknik aşamaz; yalnızca bir VPN aşar. |
| *cevap vermiyor ama sitenin geri kalanı Shroudly üzerinden çalışıyor* | Geri kalanı çalışan bir sitenin tek bir adresi (bir API, bir izleme servisi) cevap vermiyor. Engel değil, yapacak bir şey yok. |
| *bağlantıyı sunucunun kendisi reddetti* | Bağlantıyı ağ değil, sitenin kendisi reddetti. Engel değil. |
| *Ayrıca çalışıyor: …* | Aynı anda başka bir atlatma aracı ya da VPN çalışıyor. Birini kapat. |
| *Başka bir program sistem proxy'sini değiştirdi* | Bir VPN ya da başka bir araç sistem proxy'sini devraldı. Onu kapat ya da Shroudly'yi yeniden sistem proxy'si yapan düğmeye bas. |
| *Şifreli DNS bu ağda engelleniyor* | Shroudly kendiliğinden başka yollar denemeye devam eder; biri işe yarayana kadar bazı siteler yavaş açılabilir. |
| *DNS sunucun … cevap vermiyor …* | Ayarlarda seçtiğin DNS sunucusu cevap vermiyor; bu arada Shroudly'nin şifreli DNS'i cevap veriyor. Adresini kontrol et ya da **DNS sunucusu**'nu yeniden **Otomatik** yap. |
| *… hiçbir şeyin çalışmadığı …* | Artık çalışmayan bir proxy aracı (ByeDPI, eski bir VPN) kendisini gösteren bir ayar bırakmış. Shroudly elinden geleni kendisi düzeltir (Discord Drover'ın dosyalarını kenara taşır ve Discord'u yeniden başlatır); başka bir program için proxy'yi onun ayarlarından kaldır ya da o aracı yeniden çalıştır. Shroudly Windows'un WinHTTP proxy'sini temizlemeyi önerirse izin ver. |
| *… Shroudly üzerinden geçmiyor: tarayıcının kendi proxy ya da VPN ayarı veya bir eklenti araya giriyor …* | O tarayıcı Shroudly'nin etrafından dolaşıyor. Kendi proxy ya da VPN ayarını veya eklentiyi kapat ya da başka bir tarayıcı kullan. |
| *Firefox sistem proxy'sini kullanmayacak şekilde ayarlanmış, bu yüzden Shroudly'den geçmiyor …* | Firefox'u kapat; Shroudly onu sistem proxy'sini kullanacak şekilde geri ayarlar. Kendi girdiğin bir proxy'ye asla dokunulmaz. |
| *Koruma Android tarafından kapatıldı; genellikle başka bir VPN uygulaması açıldığı için* (Android) | Diğer VPN uygulamasını kapat, sonra Shroudly'yi aç ve **Korumayı başlat**'a dokun. |
| *Koruma bir hata nedeniyle durdu, bu yüzden uygulamalarınız şu anda doğrudan bağlanıyor …* (Android) | Shroudly'yi aç ve yeniden **Korumayı başlat**'a dokun. O zamana kadar uygulamaların doğrudan bağlanır. |
| *Wi-Fi ayarlarında geride kalmış proxy* (Android) | Wi-Fi ağının proxy'si artık çalışmayan bir uygulamayı gösteriyor. Wi-Fi ayarlarında ağı açıp Proxy'yi Yok yap. |

## Gizlilik

Shroudly kişisel veri toplamaz, hesap da yoktur. İletişim kurduğu yerler yalnızca şunlardır:

- **Canlı sayım:** yalnızca **Canlı sayıma beni de kat** açıksa ve yalnızca koruma açıkken; koruma her başladığında değişen rastgele bir sayı (Ayarlar içinde, bilgisayarda da Android'de de). Adres ya da başka bir bilgi saklanmaz. Uygulamadaki harita bu sayımdan çıkar: şu anda her ülkede ve şehirde kaç uygulamanın açık olduğu. Ülke ve yaklaşık şehir, uygulama sayıldığı sürece yalnızca sunucumuzun belleğinde, adres olmadan durur; bir şehirde sayı ancak en az üç uygulama açıksa görünür.
- **GitHub:** güncellemeler ve engelli siteler listesi için. **Reklamları ve izleyicileri engelle** açıkken haftada bir reklam ve izleyici listesi için de.
- **Şifreli DNS sunucuları** (Cloudflare, Google, Quad9 gibi): **DNS zehirlenme koruması** açıkken adları sorgulamak için. Ya da **DNS sunucusu** altında seçtiğin sunucu. Sisteminin kendi DNS'ine yalnızca bunların bilmediği bir ad sorulur (örneğin bir intranet adı). Şifreli DNS'in verdiği adreslere hiç ulaşılamayan bir site için de sorulur, çünkü o sitenin ülkendeki önbelleğine ulaşılabilir; **Yalnızca bu sunucu** seçiliyken asla.
- **Discord'un güncelleme sunucuları:** yalnızca **Discord uygulaması** açıksa; Discord'un kendisinin soracağı şeyin aynısını sorar.
- **Sitenin kendisi:** **Site testi**'ni kullandığında ya da bir site sürekli kesildiğinde bir kez; seni sitenin kendisinin geri çevirip çevirmediğini görmek için ana sayfasına sıradan bir istek.
- **Discord ya da Roblox:** yalnızca koruma açıkken ve yalnızca o uygulama yüklüyse, en fazla altı saatte bir; ağının onları engelleyip engellemediğini anlamak için bir ad sorgusu ve sunucularına bir bağlantı, uygulamanın kendisinin yaptıklarının aynısı. Seninle ilgili hiçbir şey gönderilmez.
- **Kendi sunucun**, bir tane ayarladıysan: her site o sunucudan geçer, bu yüzden hangi siteleri açtığını görür (onlarda ne okuduğun şifreli kalır).
- **Yönlendiricin**, yalnızca **Bağlantımı paylaş** açıkken: bir portu bilgisayarına yönlendirmesi (UPnP) ve paylaşım bitince bunu bırakması istenir. Shroudly bağlananların ya da ne açtıklarının kaydını tutmaz, yalnızca şu an kaç kişinin bağlı olduğunu bilir.

Hangi engelli sitenin hangi teknikle açıldığı yalnızca senin bilgisayarında, sınırlı bir süre hatırlanır ve hiçbir yere gönderilmez. Her servisin gizlilik politikasının bağlantılarıyla birlikte tam açıklama [README](https://github.com/umutxyp/Shroudly#privacy)'de.

**Android uygulaması** da hiçbir veri toplamaz. Aynı canlı sayıma tam olarak aynı şekilde katılır (yalnızca koruma açıkken, korumalı bağlantı üzerinden; Ayarlar → **Canlı sayıma beni de kat** ile kapatılır); bunun dışında yalnızca kullandığın sitelerle ve uygulamalarla, şifreli DNS sunucularıyla ve en fazla altı saatte bir, yeni sürüm olup olmadığına bakmak için GitHub ile iletişim kurar (APK'dan kurulan sürümde; kendiliğinden hiçbir şey indirmez ya da kurmaz). Verilerinde hangi engelli sitelerin açıldığı da bulunduğu için hiçbiri yedeklenmez ya da başka bir cihaza kopyalanmaz. **Reklamları ve izleyicileri engelle** açıkken reklam ve izleyici listesini de haftada bir GitHub'dan indirir.

**App Store uygulaması** (iPhone, iPad, Mac, Apple TV) da hiçbir şey toplamaz. **Canlı sayıma beni de kat** açıksa aynı şekilde sayılır, reklam listesini yalnızca **Reklamları ve izleyicileri engelle** açıkken haftada bir indirir, Tor'un Snowflake'ine yalnızca **Bu cihaz üzerinden yardım et** açıkken bağlanır. Politikanın tamamı: [codeshare.me/tr/projects/shroudly/privacy](https://codeshare.me/tr/projects/shroudly/privacy).

## Sorun bildirme

1. En yeni sürümde olduğundan ve başka bir atlatma aracının ya da VPN'in çalışmadığından emin ol.
2. Sorunu tekrar oluştur, sonra **Kayıtlar**'ı aç ve **Kayıtları kopyala**'ya bas (bildirim alanındaki simgenin menüsünde de var): sürümün, sistem bilgilerin ve kaydın en yeni kısmı tek bir mesaja sığacak kadar kısa olarak panoya kopyalanır. **Kayıtları kaydet**, kaydın tamamını İndirilenler klasörüne metin dosyası olarak kaydeder; bunu bir hata kaydına ekleyebilirsin. Android'de **Hakkında**'yı aç ve **Kayıtları paylaş**'a dokun. Hiçbir şey kendiliğinden bir yere gönderilmez.
3. <https://github.com/umutxyp/Shroudly/issues/new> adresinden bir sorun kaydı (issue) aç. Hangi site ya da programın çalışmadığını, işletim sistemini ve internet sağlayıcını yaz, kayıtları yapıştır. Kayıtlarda açtığın sitelerin adları geçer; paylaşmak istemediklerini sil.

**Güvenlik sorunlarını** (kullanıcılara zarar verebilecek her şeyi) herkese açık bildirme. <https://github.com/umutxyp/Shroudly/security/advisories/new> adresinden gizli olarak bildir.

## Güvenlik ve resmi kaynaklar

Shroudly yalnızca bu projenin [Sürümler sayfasında](https://github.com/umutxyp/Shroudly/releases) ve <https://codeshare.me/projects/shroudly> adresinde yayınlanır. Her sürüm, herkese açık kaynak koddan GitHub Actions ile derlenir ve her paket yayınlanmadan önce ait olduğu sistemde kurulup çalıştırılarak denenir. Shroudly'yi asla başka bir yerden indirme. Projeden hiç kimse senden şifre, token ya da gönderdiği bir dosyayı çalıştırmanı istemez.

Android APK'sı her zaman aynı proje anahtarıyla imzalanır; parmak izi yukarıdaki Android bölümünde, sürümlerin nasıl imzalandığı ise [kod imzalama politikasında](https://github.com/umutxyp/Shroudly#code-signing-policy).

## Hakkında

Shroudly, çevrimiçi topluluklar için yazılım geliştiren ve bu yazılımların temel kısmını ücretsiz tutan **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd) tarafından yapılır. Geliştiricisi **[Umut Bayraktar](https://github.com/umutxyp)**'dır. Kaynak kodu MIT lisansıyla açıktır.

Motoru `shroudly-core`, C dilinde sıfırdan yazılmıştır. Teknikleri GoodbyeDPI ve zapret'in arkasındaki açık araştırmalardan yararlanır ve bağımsız olarak yeniden yazılmıştır; motor, sansür kurumlarının engelleme sayfalarını [OONI](https://ooni.org/)'nin açık verileriyle tanır. Proje sayfası: <https://codeshare.me/projects/shroudly>.

*Shroudly — Görünmez. Durdurulamaz.*

## Shroudly'yi takip et

Engeller, yeni sürümler ve aşma yolları hakkındaki haberler önce burada. Takip etmek ve paylaşmak, Shroudly'nin ona ihtiyacı olan insanlara ulaşmasının yolu ve hiçbir şeye mal olmaz.

- **Shroudly'nin geliştiricisi Umut Bayraktar:** [Instagram](https://instagram.com/umutxyp) · [YouTube](https://youtube.com/@umutxyp) · [TikTok](https://tiktok.com/@umutxyp) · [X](https://x.com/devbayraktar) · [Telegram](https://t.me/umutxyp) · [GitHub](https://github.com/umutxyp) · [LinkedIn](https://linkedin.com/in/umutxyp) · [Facebook](https://facebook.com/umutxyp)
- **Shroudly'yi yapan Codeshare:** [Instagram](https://instagram.com/codeshareme) · [X](https://x.com/codeshareme) · [Discord](https://discord.gg/BhdgVfsFVC) · [LinkedIn](https://www.linkedin.com/company/codeshareme) · [Facebook](https://www.facebook.com/codeshareme) · [GitHub](https://github.com/codeshareme) · [codeshare.me](https://codeshare.me)
