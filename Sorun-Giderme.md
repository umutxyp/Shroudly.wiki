# Sorun Giderme

Sırayla dene; sorunların çoğu bunlardan birinde çözülüyor.

1. **Güncelle.** Shroudly kendini günceller; **Hakkında** sekmesindeki sürümü [son sürümle](https://github.com/umutxyp/Shroudly/releases/latest) karşılaştır.
2. **Aynı anda tek araç.** Başka atlatma araçları ve VPN'ler (GoodbyeDPI, zapret, SplitWire, WARP, bir VPN uygulaması…) aynı bağlantıları ya da sistem proxy'sini değiştirir. Shroudly birini görünce **Kayıtlar**'a yazar ("Ayrıca çalışıyor…", "Başka bir program sistem proxy'sini değiştirdi"). Diğerlerini kapatıp **Başlat**'a tekrar bas.
3. **Korumayı açık bırak.** Her Durdur/Başlat bağlı uygulamaları koparır. Shroudly hangi sitenin hangi teknikle açıldığını hatırlar, yani başlatmak hızlıdır; ama ortada kopan bağlantının yeniden bağlanması gerekir.
4. **Discord uygulaması "Güncellemeler denetleniyor"da mı takılıyor?** Ayarlar'dan **Discord uygulaması** ayarını aç (Windows, macOS), sonra Discord'u kapatıp yeniden aç. Discord'un güncelleyicisi sistem proxy'sini yok sayar; bu mod onu taşır.
5. **Roblox ya da başka bir oyun bağlanmıyor mu?** Ayarlar'dan **Oyunlar ve uygulamalar (Roblox)** ayarını aç ve oyunu yeniden başlat (Windows, macOS). Sistem proxy'sini yok sayıp `HTTPS_PROXY`'yi okuyan programlar böyle Shroudly'den geçer.
6. **İkisini de yok sayan bir program** (hiç proxy kullanmıyor): ona yalnızca **Gelişmiş mod** (Windows x64, Linux; yönetici izni ister) ulaşabilir, çünkü doğrudan paketler üzerinde çalışır. Programın adresleri DNS'te de engelliyse sistem DNS'ini şifreli bir DNS'e çevir (Windows 11: Ayarlar → Ağ ve İnternet → bağlantın → DNS sunucusu ataması → Düzenle → El ile → `1.1.1.1`, HTTPS üzerinden DNS **Açık**).
7. **Hâlâ açılmıyor mu?** Ayarlar → **Site testi**: siteyi yaz; Shroudly bütün teknikleri dener ve neyin engellediğini söyler. Bazı servisler ülkeni kendisi reddeder; test bunu da söyler, IP adresini değiştirmeyen hiçbir araç bunu aşamaz.

Bunlar işe yaramazsa: [[Sorun Bildirme|Sorun-Bildirme]].

## Mesajlar ne demek

| Mesaj | Anlamı |
|---|---|
| *tlsrec-sni ile açıldı (2 deneme)* | Site ağında engelli, Shroudly onu açan tekniği buldu. Sorun yok. |
| *hiçbir yöntemle açılmadı* | Bütün teknikler reddedildi. Daha derinden filtreleyen ağlarda **Gelişmiş mod** genelde işe yarar. |
| *bağlanıyor, sonra ağ bağlantıyı kesiyor* | Ağ bağlantının başlamasına izin verip sonra kesiyor. Gelişmiş mod yardımcı olabilir; sitenin adresi engelliyse yalnızca VPN geçer. |
| *cevap vermiyor ama sitenin geri kalanı çalışıyor* | Çalışan bir sitenin bir adresi bu istemciye cevap vermiyor (bir API, bir izleyici). Engel değil, yapacak bir şey yok. |
| *bağlantıyı sunucunun kendisi reddetti* | Bağlantıyı ağ değil, sitenin kendisi reddetti. Engel değil. |
| *Başka bir program sistem proxy'sini değiştirdi* | Bir VPN ya da başka bir araç devraldı. Onu kapat ya da Shroudly'yi tekrar ayarlayan düğmeye bas. |
