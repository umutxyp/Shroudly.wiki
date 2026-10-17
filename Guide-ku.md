# Shroudly: rêbernameya bikarhêneran

**Shroudly** ji bo Windows, macOS û Linux sepaneke sermaseyê ya belaş û çavkanîvekirî ye ku malper û sepanên ku bi sansûra înternetê hatine astengkirin vedike. Ew ne VPN e: di navberê de ti server tune, ne hesab pêwîst e, ne jî tiştek ku were mîhengkirin. Gava tu wê bigirî, komputera te tam wekî berê dimîne.

## Shroudly çi dike

Piraniya fîltreyên înternetê bi xwendina pakêta yekem a her girêdanê biryar didin ka dê çi asteng bikin. Ew pakêt navê malpera ku tu vedikî hildigire (TLS "SNI" an HTTP "Host"). Shroudly li ser komputera te bi xwe proksiyeke biçûk dixebitîne û wê pakêta yekem bi şiklekî dişîne ku fîltre nikare bixwîne, lê malpera rastîn wê bê guhertin distîne. Gelek fîltre herwiha bi navnîşanên sexte bersiva lêpirsînên navan (DNS) didin; Shroudly navan bi DNS-a şîfrekirî dipirse, ji ber vê yekê ew bersivên sexte êdî nagihîjin te.

- **Trafîka te hîn jî rasterast diçe malpera rastîn.** Tiştek di ser serverê kesekî din re derbas nabe, ji ber vê yekê lez wekî xwe dimîne.
- **Tiştê ku dixebite bi xwe dibîne.** Ji bo her malpereke astengkirî, Shroudly rêbazên xwe yek bi yek diceribîne, ya ku dixebite bikar tîne û wê di bîra xwe de digire.
- **Tiştê ku ji destê wê tê bi xwe çareser dike.** Gava Shroudly bibîne ka çi rê digire (Discord an Roblox li ser tora te astengkirî ye, bernameyek bêyî Shroudly vebûye û asê maye, malperek Moda pêşketî hewce dike), tiştê hewce bi xwe çalak dike û di rêzekê de ji te re dibêje. Ne hewce ye tu di mîhengan de li tiştekî bigerî.
- **Girêdanên ku ne astengkirî ne, bê destwerdan derbas dibin.**
- **Tiştekî bi awayekî mayînde naguherîne.** Dema parastin vekirî be, Shroudly xwe dike proksiya pergalê; gava tu wê rawestînî, ji Shroudly derkevî, ji hesabê xwe derkevî, an jî heke Shroudly ji nişkê ve têk biçe jî, mîhenga berê tê vegerandin.

## Çi nikare bike

- **Navnîşana te ya IP venaşêre.** Shroudly ne VPN e. Xizmeteke ku bi xwe (ji ber qaîdeyên xwe an sanksiyonan) bikarhênerên welatê te red dike, dîsa jî te red dike. Gava malperek bi xwe te red bike, Shroudly vê yekê ji te re dibêje, da ku tu bêhûde hewl nedî.
- **Nikare bigihîje navnîşaneke ku bi tevahî hatiye astengkirin.** Heke tor ne navê malperê, lê navnîşana IP ya wê bi xwe asteng bike, tenê VPN an tunelek mîna wê dikare derbas bibe.

## Daxistin û sazkirin

Ev lînk her tim guhertoya herî nû dadixînin:

| Pergal | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 an nûtir** | [Sazker (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Sazker (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 an nûtir** | [Intel Mac (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Her cure Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** sazkerê bixebitîne. Heke Windows hişyarî bide ku sepan ji weşanerekî nenas e, bi rêzê **Zêdetir agahî (More info) → Dîsa jî bixebitîne (Run anyway)** hilbijêre.
- **macOS:** pelê `.dmg` veke û Shroudly bikişîne nav peldanka Applications. Heke macOS wê venake, carekê biceribîne, paşê here **Mîhengên Pergalê (System Settings) → Nepenîtî û Ewlehî (Privacy & Security)** û **Dîsa jî Veke (Open Anyway)** hilbijêre.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage`, paşê wê bixebitîne.

Linux glibc 2.28 an nûtir hewce dike (Debian 10, Ubuntu 18.04, Fedora 29 an nûtir). Mafên rêveberiyê tenê ji bo Moda pêşketî hewce ne.

**Nûvekirin bi xwe saz dibin.** Shroudly dema dest pê dike û her nîv saetê li guhertoyeke nû digere, wê di paşxanê de dadixîne û cara din ku ji nû ve dest pê bike saz dike. Heke lîstikek an banga Discordê di ser Shroudly re diçe, Shroudly li bendê dimîne heta ku ew werin girtin.

## Destpêka yekem

1. Shroudly veke û li ser **Parastinê dest pê bike** bitikîne.
2. Malpera ku astengkirî bû veke. Cara yekem dibe ku Shroudly hinekî dem bixwaze da ku rêbaza ku tora te hewce dike bibîne; piştî wê malper yekser vedibe.
3. Heke Shroudly rêzeke kurt li ser tiştekî ku çalak kir an ji nû ve da destpêkirin nîşan bide, çareserî ew bû: ne hewce ye tu tiştekî din bikî.
4. Ji bo rawestandinê li ser **Parastinê rawestîne** bitikîne. Her tişt vedigere rewşa xwe ya berê.

Gava tu pencereya wê bigirî, Shroudly di paşxanê de dixebite û îkona wê li qada agahdariyan (li ser macOS-ê di darikê menuyê de) dimîne. Ew ji bîr nake ka te parastin vekirî hiştibû an na, ji ber vê yekê piştî ji nû ve destpêkirinê bi heman awayî vedigere. **Bi têketinê re veke** wê digel komputera te dide destpêkirin.

## Mîheng

- **Ziman:** sepan zimanê pergala te dişopîne û tu dikarî zimên li vir biguherînî.
- **Moda xweber:** ji bo her malpereke astengkirî bi xwe rêbazeke ku dixebite dibîne. Vekirî bihêle. **Stratejiya derbaskirinê** ew rêbaz e ku pêşî tê ceribandin; kêm caran hewce dike ku tu wê biguherînî.
- **Dijî jehrkirina DNS:** navan bi DNS-a şîfrekirî dipirse, da ku bersivên sexte yên tora te negihîjin te. Vekirî bihêle.
- **Rêkirin:** **Hemû malper (tê pêşniyarkirin)** her malperê di ser Shroudly re dişîne, ji ber vê yekê malpereke astengkirî bêyî ku tu pêşî navê wê binivîsî dixebite; malperên ku ne astengkirî ne bê destwerdan derbas dibin. **Tenê malperên di lîsteyê de** tenê malperên ku di lîsteyekê de ne di ser Shroudly re dişîne; lîste bi xweber tê nûkirin, û tu dikarî lîsteya xwe jî binivîsî.
- **Sepana Discord** (Windows, macOS): sepana Discord berî ku vebe li nûvekirinan digere, û ev kontrol proksiya pergalê paşguh dike, ji ber vê yekê li ser toreke fîltrekirî Discord dikare li ser "Checking for updates" (nûvekirin têne kontrolkirin) asê bimîne. Ev mîheng bi zêdekirina rêzekê li pelê mîhengên Discordê, wê di ser Shroudly re dişîne; gava tu wê neçalak bikî, ew rêz tê jêbirin. Gava Discord li ser tora te astengkirî be, Shroudly vê mîhengê bi xwe çalak dike û Discordeke asêmayî ji nû ve dide destpêkirin; destê xwe nade Discordeke ku jixwe dixebite.
- **Lîstik û sepan (Roblox)** (Windows, macOS): hin bername proksiya pergalê paşguh dikin lê mîhenga `HTTPS_PROXY` dişopînin; Roblox, Roblox Studio û sazkerên wan jî ji wan in. Ev mîheng wan di ser Shroudly re dişîne. Gava Roblox li ser tora te astengkirî be, Shroudly vê mîhengê bi xwe çalak dike, û heke Roblox an sazkera wê bêyî Shroudly hatibe vekirin, wê di ser xwe re ji nû ve dide destpêkirin. Shroudly ti carî Roblox Studio nagire, ji ber ku dibe ku karê netomarkirî tê de hebe: heke Shroudly bixwaze, karê xwe hilîne, Studio bigire û dîsa veke.
- **Moda pêşketî** (Windows x64, Linux): ji bo toran e ku ne tenê destpêka girêdanan, lê girêdanan bi tevahî dişopînin. Ew rasterast li ser pakêtan bi xwe dixebite, ji ber vê yekê digihîje bernameyên ku her mîhengeke proksiyê paşguh dikin jî. Gava malperek wê hewce bike, Shroudly wê bi xwe çalak dike û pêşî sedemê dibêje; dema komputera te destûra rêveberiyê bixwaze, destûr bide. Dema ew neçalak bibe an tu ji Shroudly derkevî, her tiştê ku kiriye betal dike.
- Mîhengeke ku tu bi xwe neçalak bikî du hefteyan neçalak dimîne; piştî wê, heke heman pirsgirêk dîsa derkeve, dibe ku Shroudly wê dîsa çalak bike.
- **Malperekê biceribîne:** navnîşana malperekê binivîse; Shroudly hemû rêbazan li ser wê diceribîne û ji te re dibêje ka çi wê asteng dike, kîjan rêbaz dixebite, an jî ku malper bi xwe te red dike.
- **Nûvekirinan bi xweber saz bike**, **Agahdariyan nîşan bide**, **Min jî têxe hejmara zindî** (hejmartineke bênav a kopiyên ku dixebitin; li beşa Nepenîtiyê binêre), **Biçûk bike nav sîniyê** û **Îkonê li qada agahdariyan nîşan bide**: dema îkon veşartî be, ji bo vekirina pencereyê Shroudly dîsa bide destpêkirin.
- **Ji Shroudly derkeve:** parastinê radiwestîne û hemû mîhengan vedigerîne rewşa berê.

## Gava tiştek venebe

Van gavan bi rêzê biceribîne; piraniya pirsgirêkan bi yek ji wan çareser dibin.

1. **Nûve bike.** Guhertoya ku li rûpela **Derbarê** xuya dike bi weşana herî dawî re bide ber hev.
2. **Di carekê de tenê amûrekê bikar bîne.** Amûrên din ên derbaskirinê û VPN (GoodbyeDPI, zapret, SplitWire, WARP, sepanên VPN) heman girêdanan an proksiya pergalê diguherînin. Gava Shroudly yekê ji wan bibîne, vê yekê di **Tomar** de dinivîse. Yên din bigire, paşê dîsa li ser **Parastinê dest pê bike** bitikîne.
3. **Parastinê vekirî bihêle.** Her rawestandin û destpêkirineke nû girêdana sepanên girêdayî qut dike.
4. **Bihêle Shroudly karê xwe biqedîne.** Ew tiştê hewce bi xwe çalak dike, ji bo Discord, Roblox û Roblox Studio jî, û di rêzekê de vê yekê dibêje. Heke komputera te ji bo **Moda pêşketî** destûr bixwaze, destûr bide. Heke Shroudly ji te bixwaze ku tu Roblox Studio dîsa vekî, pêşî karê xwe hilîne.
5. **Bernameyek her mîhengeke proksiyê paşguh dike:** **Moda pêşketî** çalak bike (Windows x64, Linux). Heke navên bernameyê di DNS-ê de jî astengkirî bin, DNS-a pergala xwe bike DNS-eke şîfrekirî, wek mînak `1.1.1.1`, û DNS di ser HTTPS re (DNS over HTTPS) çalak bike.
6. **Heke hîn jî tiştek neguhere:** **Malperekê biceribîne** bikar bîne. Bersiva wê dibêje ka pirsgirêk çi ye.

## Wateya peyaman

| Peyam | Wate |
|----|----|
| *li vir astengkirî ye, bi … vebû* | Malper li ser tora te astengkirî ye û Shroudly rêbaza ku wê vedike dît. Ne hewce ye tu tiştekî bikî. |
| *Discord li ser vê torê astengkirî ye …* / *Roblox li ser vê torê astengkirî ye …* | Shroudly tiştê ku ew sepan hewce dike bi xwe çalak kir. Ne hewce ye tu tiştekî bikî. |
| *Roblox nikarîbû derbas bibe …* | Shroudly Roblox di ser xwe re ji nû ve da destpêkirin. Dîsa tevlî lîstika xwe bibe. |
| *Roblox Studio berî ku Shroudly bikaribe wê di ser xwe re bişîne hat vekirin …* | Karê xwe hilîne, Roblox Studio bigire û dîsa veke. |
| *… li ser vê torê Moda pêşketî hewce dike …* | Dema komputera te destûrê bipirse, destûr bide. |
| *bi tu rêbazê venebû* | Hemû rêbaz hatin redkirin. Li ser torên ku ewqas kûr fîltre dikin, **Moda pêşketî** bi gelemperî dibe alîkar. |
| *girê dide, paşê tor wê qut dike* | Tor destûrê dide ku girêdan dest pê bike û paşê wê radiwestîne. **Moda pêşketî** dikare bibe alîkar. Heke navnîşana malperê bi xwe astengkirî be, tenê VPN derbas dibe. |
| *bersiv nade, lê beşa mayî ya malperê bi Shroudly dixebite* | Malper bi giştî dixebite, lê navnîşanek wê (API, şopîner) bersiv nade. Ev ne astengkirin e; ne hewce ye tu tiştekî bikî. |
| *serverê bi xwe girêdan red kir* | Ne tor, lê malper bi xwe girêdan red kir. Ev ne astengkirin e. |
| *Ev jî dixebitin: …* | Di heman demê de amûreke din a derbaskirinê an VPN dixebite. Yekê ji wan bigire. |
| *Bernameyeke din proksiya pergalê guhert* | VPN an amûreke din proksiya pergalê xist destê xwe. Wê bigire, an jî li ser bişkoka ku Shroudly dîsa dike proksiya pergalê bitikîne. |
| *DNS-a şîfrekirî li ser vê torê astengkirî ye* | Shroudly bi xwe berdewam dike ku rêyên din biceribîne; heta ku yek ji wan derbas bibe, dibe ku hin malper hêdî vebin. |

## Nepenîtî

Shroudly daneyên kesane berhev nake û hesab jî tune. Ew tenê bi van re têkilî datîne:

- **Hejmara zindî**, tenê heke **Min jî têxe hejmara zindî** vekirî be û tenê dema parastin vekirî be: hejmareke rasthatî ku her cara sepan dest pê dike diguhere. Ti navnîşan an hûrguliyeke din nayê tomarkirin.
- **GitHub**, ji bo nûvekirinan û lîsteya malperên astengkirî.
- **Serverên DNS-a şîfrekirî** (wek Cloudflare, Google û Quad9), ji bo pirsîna navan, dema **Dijî jehrkirina DNS** vekirî be.
- **Serverên nûvekirinê yên Discordê**, tenê dema **Sepana Discord** vekirî be; tam heman tiştî dipirse ku Discord bi xwe dê bipirsiya.
- **Malper bi xwe**, carekê, dema tu **Malperekê biceribîne** bikar tînî an dema girêdana malperekê dubare tê qutkirin: daxwazeke asayî ji bo rûpela wê ya sereke, da ku diyar bibe ka malper bi xwe te red dike an na.
- **Discord an Roblox**, tenê dema parastin vekirî be û tenê heke ew sepan sazkirî be, herî zêde her şeş saetan carekê: lêgerîneke navê wan û girêdanek bi serverê wan re, wekî ku sepan bi xwe dike, da ku diyar bibe ka tora te wan asteng dike an na. Tiştek li ser te nayê şandin.

Kîjan rêbazê kîjan malpera astengkirî vekir, tenê li ser komputera te û ji bo demeke sînordar tê tomarkirin û ti carî ji derekê re nayê şandin. Danasîna tevahî, bi lînkên polîtîkaya nepenîtiyê ya her xizmetekê re, di [README](https://github.com/umutxyp/Shroudly#privacy) de ye.

## Ragihandina pirsgirêkê

1. Piştrast bike ku guhertoya herî nû li ba te ye û ti amûreke din a derbaskirinê an VPN naxebite.
2. Pirsgirêkê dubare bike, paşê **Tomar** veke û her tiştî ji destpêka danişînê heta piştî pirsgirêkê kopî bike.
3. Li <https://github.com/umutxyp/Shroudly/issues/new> pirsgirêkeke nû (issue) veke. Binivîse ka kîjan malper an bername naxebite, pergala xebitandinê û pêşkêşkera înternetê ya te çi ye, û tomarê bizeliqîne. Di tomarê de navên malperên ku te vekirine hene; yên ku tu naxwazî parve bikî jê bibe.

**Pirsgirêkên ewlehiyê** (her tiştê ku dikare zirarê bide bikarhêneran) divê bi eşkereyî neyên ragihandin. Wan bi awayekî veşartî li <https://github.com/umutxyp/Shroudly/security/advisories/new> ragihîne.

## Ewlehî û çavkaniyên fermî

Shroudly tenê li ser [rûpela weşanan a vê projeyê](https://github.com/umutxyp/Shroudly/releases) û li <https://shroudly.codeshare.me> tê weşandin. Her weşan bi GitHub Actions ji koda çavkaniyê ya vekirî tê çêkirin, û her pakêt berî weşandinê li ser pergala xwe tê sazkirin û destpêkirin. Ji bo daxistina Shroudly ti carî çavkaniyeke din bikar neyne. Ti kes ji projeyê ti carî şîfre, token an jî xebitandina pelekî ku ew dişîne ji te naxwaze.

## Derbarê projeyê

Shroudly ji aliyê **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd) ve tê çêkirin; ew pargîdaniyek e ku ji bo civakên serhêl nermalavê çêdike û beşa wê ya bingehîn belaş dihêle. Pêşdebirê wê **[Umut Bayraktar](https://github.com/umutxyp)** e. Koda çavkaniyê di bin lîsansa MIT de ye.

Motora wê, `shroudly-core`, ji sifirê bi zimanê C hatiye nivîsandin. Rêbazên wê li ser lêkolînên giştî yên li pişt GoodbyeDPI û zapret ava dibin û bi serbixwetî ji nû ve hatine pêkanîn; ew rûpelên astengkirinê yên sansûrkeran jî bi daneyên vekirî yên [OONI](https://ooni.org/) nas dike. Rûpela projeyê: <https://codeshare.me/projects/shroudly>.

*Shroudly — Nayê dîtin. Nayê rawestandin.*
