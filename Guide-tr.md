# Shroudly: kullanım rehberi

**Shroudly**, internet sansürüyle engellenen siteleri ve uygulamaları açan, Windows, macOS ve Linux için ücretsiz ve açık kaynaklı bir masaüstü uygulamasıdır. Bir VPN değildir: arada bir sunucu yoktur, hesap açmak ya da bir şey ayarlamak gerekmez. Kapattığında bilgisayarın tamamen eskisi gibi kalır.

## Shroudly ne yapar

İnternet filtrelerinin çoğu neyi engelleyeceğine her bağlantının ilk paketine bakarak karar verir. Bu paket, açtığın sitenin adını taşır (TLS "SNI" ya da HTTP "Host"). Shroudly senin bilgisayarında küçük bir proxy çalıştırır ve bu ilk paketi filtrenin okuyamayacağı bir biçimde gönderir; gerçek site ise onu değişmeden alır. Pek çok filtre ayrıca alan adı sorgularına (DNS) sahte adreslerle cevap verir; Shroudly adları şifreli DNS ile sorgular, böylece bu sahte cevaplar sana ulaşmaz.

- **Trafiğin yine doğrudan gerçek siteye gider.** Hiçbir şey başkasının sunucusundan geçmez, hızın değişmez.
- **Neyin işe yaradığını kendisi bulur.** Engelli her site için tekniklerini sırayla dener, işe yarayanı kullanır ve hatırlar.
- **Yapabildiğini kendisi düzeltir.** Shroudly neyin engel olduğunu gördüğünde (ağında engellenen Discord ya da Roblox, Shroudly'den geçmeden açılıp takılı kalmış bir program, Gelişmiş mod gerektiren bir site), gerekeni kendisi açar ve sana tek satırla söyler. Ayarlarda bir şey aramana gerek kalmaz.
- **Engelli olmayan bağlantılara dokunmaz, onları olduğu gibi geçirir.**
- **Kalıcı hiçbir değişiklik yapmaz.** Koruma açıkken Shroudly sistem proxy'sini kendine yönlendirir; durdurduğunda, Shroudly'den çıktığında, oturumu kapattığında, hatta çökse bile önceki ayar geri gelir.

## Neleri yapamaz

- **IP adresini gizlemez.** Shroudly bir VPN değildir. Kendi kuralları ya da yaptırımlar yüzünden ülkendeki kullanıcıları kendisi reddeden bir servis seni yine reddeder. Bir site seni kendisi geri çevirdiğinde Shroudly bunu söyler, boşuna denemeye devam etmezsin.
- **Doğrudan adresi engellenmiş bir siteye ulaşamaz.** Ağ, sitenin adını değil IP adresinin kendisini engelliyorsa, yalnızca bir VPN ya da benzeri bir tünel işe yarar.

## İndirme ve kurulum

Bu bağlantılar her zaman en yeni sürümü indirir:

| Sistem | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 ve üstü** | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Kurulum (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 ve üstü** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Herhangi bir Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** kurulum dosyasını çalıştır. Windows uygulamanın bilinmeyen bir yayıncıdan geldiği uyarısını verirse **Ek bilgi → Yine de çalıştır**'ı seç.
- **macOS:** `.dmg` dosyasını aç ve Shroudly'yi Uygulamalar klasörüne sürükle. macOS açmazsa bir kez dene, sonra **Sistem Ayarları → Gizlilik ve Güvenlik**'e gidip **Yine de Aç**'ı seç.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, sonra çalıştır.

Linux için glibc 2.28 ve üstü gerekir (Debian 10, Ubuntu 18.04, Fedora 29 ve sonrası). Gelişmiş mod dışında yönetici izni gerekmez.

**Güncellemeler kendiliğinden kurulur.** Shroudly açılışta ve yarım saatte bir yeni sürüm olup olmadığına bakar, arka planda indirir ve bir sonraki yeniden başlatmada kurar. Shroudly üzerinden bir oyun ya da Discord görüşmesi sürüyorsa, onlar kapanana kadar bekler.

## İlk açılış

1. Shroudly'yi aç ve **Korumayı başlat**'a bas.
2. Engelli olan siteyi aç. İlk seferde Shroudly'nin senin ağının gerektirdiği tekniği bulması biraz sürebilir; sonrasında site hemen açılır.
3. Shroudly açtığı ya da yeniden başlattığı bir şeyle ilgili kısa bir satır gösterirse, çözüm oydu: yapman gereken başka bir şey yok.
4. Durdurmak için **Korumayı durdur**'a bas. Her şey eski haline döner.

Pencereyi kapattığında Shroudly arka planda çalışmaya devam eder; simgesi bildirim alanında (macOS'ta menü çubuğunda) durur. Korumayı açık bırakıp bırakmadığını hatırlar; böylece yeniden başlatıldığında aynı durumda açılır. **Oturum açılınca başlat** onu bilgisayarınla birlikte başlatır.

## Ayarlar

- **Dil:** uygulama sistem dilini kullanır, buradan değiştirilebilir.
- **Otomatik mod:** engelli her site için işe yarayan tekniği kendisi bulur. Açık bırak. **Atlatma stratejisi** ilk denenecek tekniktir; değiştirmen nadiren gerekir.
- **DNS zehirlenme koruması:** adları şifreli DNS ile sorgular; ağının verdiği sahte cevaplar sana ulaşmaz. Açık bırak.
- **Yönlendirme:** **Tüm siteler (önerilen)** her siteyi Shroudly'den geçirir, böylece engelli bir site önceden adını yazmana gerek kalmadan açılır; engelli olmayan sitelere dokunulmaz. **Yalnızca listedeki siteler** yalnızca bir listedeki siteleri Shroudly'den geçirir; liste kendiliğinden güncel tutulur, istersen kendi listeni yazabilirsin.
- **Discord uygulaması** (Windows, macOS): Discord uygulaması açılmadan önce güncelleme olup olmadığına bakar ve bu kontrol sistem proxy'sini yok sayar; bu yüzden filtreli bir ağda Discord "Checking for updates" (güncellemeler denetleniyor) ekranında takılı kalabilir. Bu ayar, Discord'un ayar dosyasına tek bir satır ekleyerek onu Shroudly'den geçirir; kapatınca satır silinir. Discord ağında engelliyse Shroudly bu ayarı kendisi açar ve takılı kalmış bir Discord'u yeniden başlatır; zaten çalışan bir Discord'a dokunmaz.
- **Oyunlar ve uygulamalar (Roblox)** (Windows, macOS): bazı programlar sistem proxy'sini yok sayar ama `HTTPS_PROXY` ayarına uyar; Roblox, Roblox Studio ve bunların kurulum programları da bunlardandır. Bu ayar onları Shroudly'den geçirir. Roblox ağında engelliyse Shroudly bu ayarı kendisi açar; Roblox Player ya da kurulum programı Shroudly'den geçmeden açılmışsa onu kendi üzerinden yeniden başlatır. Roblox Studio'yu Shroudly asla kapatmaz, çünkü içinde kaydedilmemiş çalışman olabilir: Shroudly isterse çalışmanı kaydet, Studio'yu kapatıp yeniden aç.
- **Gelişmiş mod** (Windows x64, Linux): bağlantıların yalnızca başına değil tamamına bakan ağlar için. Doğrudan paketler üzerinde çalışır, bu yüzden hiçbir proxy ayarına uymayan programlara da ulaşır. Bir site gerektirdiğinde Shroudly onu kendisi açar ve önce nedenini söyler; bilgisayarın yönetici izni isteyince onayla. Kapatıldığında ya da Shroudly'den çıktığında yaptığı her şeyi geri alır.
- Kendin kapattığın bir ayar iki hafta boyunca kapalı kalır; sonrasında aynı sorun yeniden çıkarsa Shroudly onu tekrar açabilir.
- **Site testi:** bir sitenin adresini yaz; Shroudly bütün teknikleri dener ve onu neyin engellediğini, hangi tekniğin işe yaradığını ya da seni sitenin kendisinin reddettiğini söyler.
- **Güncellemeleri otomatik kur**, **Bildirimleri göster**, **Canlı sayıma beni de kat** (çalışan kopyaların anonim sayımı; Gizlilik bölümüne bak), **Sistem tepsisine küçült** ve **Bildirim alanında simge göster**: simge gizliyken pencereyi açmak için Shroudly'yi yeniden aç.
- **Shroudly'den çık:** korumayı durdurur ve bütün ayarları eski haline getirir.

## Bir şey açılmıyorsa

Sırayla dene; sorunların çoğu bunlardan birinde çözülür.

1. **Güncelle.** **Hakkında** sayfasındaki sürümü en son sürümle karşılaştır.
2. **Aynı anda tek araç kullan.** Başka atlatma araçları ve VPN'ler (GoodbyeDPI, zapret, SplitWire, WARP, VPN uygulamaları) aynı bağlantıları ya da sistem proxy'sini değiştirir. Shroudly birini gördüğünde **Kayıtlar**'a yazar. Diğerlerini kapat, sonra **Korumayı başlat**'a yeniden bas.
3. **Korumayı açık bırak.** Her durdurup başlatma, bağlı uygulamaların bağlantısını koparır.
4. **Shroudly'nin işini bitirmesine izin ver.** Discord, Roblox ve Roblox Studio için de gerekeni kendisi açar ve bunu tek satırla söyler. Bilgisayarın **Gelişmiş mod** için izin isterse onayla. Shroudly Roblox Studio'yu yeniden açmanı isterse önce çalışmanı kaydet.
5. **Bir program hiçbir proxy ayarına uymuyor:** **Gelişmiş mod**'u aç (Windows x64, Linux). Programın kullandığı alan adları DNS'te de engelliyse, sisteminin DNS'ini şifreli bir DNS'e çevir; örneğin `1.1.1.1` kullan ve HTTPS üzerinden DNS'i aç.
6. **Hâlâ olmuyorsa:** **Site testi**'ni kullan. Verdiği cevap sorunun ne olduğunu söyler.

## Mesajlar ne demek

| Mesaj | Anlamı |
|----|----|
| *burada engelli, … ile açıldı* | Site ağında engelli ve Shroudly onu açan tekniği buldu. Yapacak bir şey yok. |
| *Discord bu ağda engelli …* / *Roblox bu ağda engelli …* | Shroudly o uygulamanın ihtiyaç duyduğunu kendisi açtı. Yapacak bir şey yok. |
| *Roblox bağlanamıyordu …* | Shroudly, Roblox'u kendi üzerinden yeniden başlattı. Oyununa yeniden katıl. |
| *Roblox Studio, Shroudly onu kendi üzerinden geçiremeden açılmış …* | Çalışmanı kaydet, Roblox Studio'yu kapatıp yeniden aç. |
| *… bu ağda Gelişmiş mod gerektiriyor …* | Bilgisayarın izin isteyince onayla. |
| *hiçbir yöntemle açılmadı* | Bütün teknikler reddedildi. Bu kadar derinden filtreleyen ağlarda **Gelişmiş mod** genelde işe yarar. |
| *bağlanıyor, sonra ağ bağlantıyı kesiyor* | Ağ bağlantının başlamasına izin verip sonra kesiyor. **Gelişmiş mod** yardımcı olabilir. Sitenin adresinin kendisi engelliyse yalnızca bir VPN işe yarar. |
| *cevap vermiyor ama sitenin geri kalanı Shroudly üzerinden çalışıyor* | Geri kalanı çalışan bir sitenin tek bir adresi (bir API, bir izleme servisi) cevap vermiyor. Engel değil, yapacak bir şey yok. |
| *bağlantıyı sunucunun kendisi reddetti* | Bağlantıyı ağ değil, sitenin kendisi reddetti. Engel değil. |
| *Ayrıca çalışıyor: …* | Aynı anda başka bir atlatma aracı ya da VPN çalışıyor. Birini kapat. |
| *Başka bir program sistem proxy'sini değiştirdi* | Bir VPN ya da başka bir araç sistem proxy'sini devraldı. Onu kapat ya da Shroudly'yi yeniden sistem proxy'si yapan düğmeye bas. |
| *Şifreli DNS bu ağda engelleniyor* | Shroudly kendiliğinden başka yollar denemeye devam eder; biri işe yarayana kadar bazı siteler yavaş açılabilir. |

## Gizlilik

Shroudly kişisel veri toplamaz, hesap da yoktur. İletişim kurduğu yerler yalnızca şunlardır:

- **Canlı sayım:** yalnızca **Canlı sayıma beni de kat** açıksa ve yalnızca koruma açıkken; uygulama her açıldığında değişen rastgele bir sayı. Adres ya da başka bir bilgi saklanmaz.
- **GitHub:** güncellemeler ve engelli siteler listesi için.
- **Şifreli DNS sunucuları** (Cloudflare, Google, Quad9 gibi): **DNS zehirlenme koruması** açıkken adları sorgulamak için.
- **Discord'un güncelleme sunucuları:** yalnızca **Discord uygulaması** açıksa; Discord'un kendisinin soracağı şeyin aynısını sorar.
- **Sitenin kendisi:** **Site testi**'ni kullandığında ya da bir site sürekli kesildiğinde bir kez; seni sitenin kendisinin geri çevirip çevirmediğini görmek için ana sayfasına sıradan bir istek.
- **Discord ya da Roblox:** yalnızca koruma açıkken ve yalnızca o uygulama yüklüyse, en fazla altı saatte bir; ağının onları engelleyip engellemediğini anlamak için bir ad sorgusu ve sunucularına bir bağlantı, uygulamanın kendisinin yaptıklarının aynısı. Seninle ilgili hiçbir şey gönderilmez.

Hangi engelli sitenin hangi teknikle açıldığı yalnızca senin bilgisayarında, sınırlı bir süre hatırlanır ve hiçbir yere gönderilmez. Her servisin gizlilik politikasının bağlantılarıyla birlikte tam açıklama [README](https://github.com/umutxyp/Shroudly#privacy)'de.

## Sorun bildirme

1. En yeni sürümde olduğundan ve başka bir atlatma aracının ya da VPN'in çalışmadığından emin ol.
2. Sorunu tekrar oluştur, sonra **Kayıtlar**'ı aç ve oturumun başından sorunun sonrasına kadar her şeyi kopyala.
3. <https://github.com/umutxyp/Shroudly/issues/new> adresinden bir sorun kaydı (issue) aç. Hangi site ya da programın çalışmadığını, işletim sistemini ve internet sağlayıcını yaz, kayıtları yapıştır. Kayıtlarda açtığın sitelerin adları geçer; paylaşmak istemediklerini sil.

**Güvenlik sorunlarını** (kullanıcılara zarar verebilecek her şeyi) herkese açık bildirme. <https://github.com/umutxyp/Shroudly/security/advisories/new> adresinden gizli olarak bildir.

## Güvenlik ve resmi kaynaklar

Shroudly yalnızca bu projenin [Sürümler sayfasında](https://github.com/umutxyp/Shroudly/releases) ve <https://shroudly.codeshare.me> adresinde yayınlanır. Her sürüm, herkese açık kaynak koddan GitHub Actions ile derlenir ve her paket yayınlanmadan önce ait olduğu sistemde kurulup çalıştırılarak denenir. Shroudly'yi asla başka bir yerden indirme. Projeden hiç kimse senden şifre, token ya da gönderdiği bir dosyayı çalıştırmanı istemez.

## Hakkında

Shroudly, çevrimiçi topluluklar için yazılım geliştiren ve bu yazılımların temel kısmını ücretsiz tutan **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd) tarafından yapılır. Geliştiricisi **[Umut Bayraktar](https://github.com/umutxyp)**'dır. Kaynak kodu MIT lisansıyla açıktır.

Motoru `shroudly-core`, C dilinde sıfırdan yazılmıştır. Teknikleri GoodbyeDPI ve zapret'in arkasındaki açık araştırmalardan yararlanır ve bağımsız olarak yeniden yazılmıştır; motor, sansür kurumlarının engelleme sayfalarını [OONI](https://ooni.org/)'nin açık verileriyle tanır. Proje sayfası: <https://codeshare.me/projects/shroudly>.

*Shroudly — Görünmez. Durdurulamaz.*
