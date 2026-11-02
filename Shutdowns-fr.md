# Coupures d’internet : ce qui marche encore

Parfois, un pays ne bloque pas des sites un par un : il coupe la connexion avec le reste du monde, tandis que les sites hébergés dans le pays continuent de fonctionner. Shroudly le remarque tout seul et affiche **« Seul le réseau de ce pays fonctionne »**. Cette page explique ce que cela veut dire, ce que Shroudly peut et ne peut pas faire dans ce cas, et ce que vous pouvez préparer.

## Ce qu’est une coupure

- **Filtrage :** certains sites et applis sont bloqués, le reste d’internet fonctionne. C’est ce que Shroudly contourne chaque jour.
- **Réseau national seulement :** la connexion avec le reste du monde est coupée. Les sites et applis hébergés dans le pays (banques, actualités locales, messageries locales) s’ouvrent encore ; rien à l’étranger ne s’ouvre. Shroudly le vérifie en ouvrant des sites connus du pays avec leurs vrais certificats : la page de connexion d’un hôtel ou d’un café n’est donc pas prise pour cela.
- **Coupure totale :** plus rien ne fonctionne, pas même les sites du pays.

Aucune appli ne peut créer une connexion qui n’existe pas. Les techniques de Shroudly passent les filtres qui inspectent le trafic ; elles ne peuvent pas rouvrir une route coupée. Quand le monde revient, Shroudly reprend tout seul : vous n’avez rien à redémarrer.

## Ce qui aide encore quand seul le réseau national fonctionne

Une coupure tranche les connexions ordinaires du pays avec le monde, mais rarement toutes : certains centres de données, entreprises et connexions (et les liaisons satellite) peuvent encore l’atteindre. En passant par l’un d’eux, vous pouvez l’atteindre aussi.

### Votre propre serveur

Si vous avez l’adresse d’un serveur qui atteint encore le monde, Shroudly peut tout envoyer par lui.

1. Obtenez son lien de quelqu’un en qui vous avez confiance. Shroudly accepte les liens `socks5://…`, `http://…` et Shadowsocks `ss://…`, ceux qui circulent pour cela.
2. **Ordinateur :** Réglages → Serveur et partage → **Votre propre serveur**. **Android :** Réglages → Avancé → **Votre propre serveur**. **iPhone, iPad:** Réglages → **Votre propre serveur**.
3. Collez le lien et appuyez sur **Utiliser**. Shroudly ouvre d’abord un site par ce serveur et vous dit s’il fonctionne, et sinon pourquoi (pas de réponse, mauvais mot de passe, un serveur qui ne laisse passer aucun site).

Tant qu’il est réglé, chaque site passe par ce serveur, et les techniques de Shroudly s’appliquent toujours sur le chemin. Si le serveur cesse de fonctionner, la fenêtre principale le dit ; **Ne plus l’utiliser** le désactive.

Le serveur peut voir quels sites vous ouvrez (pas ce que vous y lisez, qui reste chiffré). N’utilisez qu’un serveur dont vous faites confiance au propriétaire.

### Partager ma connexion

Si **votre** connexion atteint encore le monde (un autre fournisseur, un lieu de travail, un centre de données, une liaison satellite), vous pouvez laisser des personnes de confiance l’utiliser via Shroudly.

1. Ordinateur : Réglages → Serveur et partage → **Partager ma connexion**, et activez-le. Votre système peut demander si Shroudly peut accepter des connexions : autorisez-le.
2. Shroudly affiche un lien (`ss://…`). Copiez-le et donnez-le aux personnes de confiance : par une messagerie qui fonctionne dans le pays, en personne ou sur un papier.
3. Elles le mettent dans **Votre propre serveur** de Shroudly (ordinateur ou Android), ou dans n’importe quelle appli Shadowsocks (v2rayNG, Hiddify, Shadowrocket, sing-box et d’autres).

- **Sur le même réseau** (le même Wi-Fi, le même bâtiment), le lien fonctionne tout de suite.
- **Par internet**, il ne fonctionne que si votre routeur ouvre un accès (Shroudly le lui demande par UPnP) et si votre fournisseur vous donne une adresse à vous. Beaucoup de connexions mobiles et certaines connexions fixes partagent une adresse entre de nombreux clients ; alors seules les personnes du même réseau peuvent l’utiliser, et Shroudly le dit.
- **Nouveau lien** crée un nouveau lien et arrête aussitôt l’ancien, si un lien est arrivé chez quelqu’un qui ne devait pas l’avoir.

Ce qu’elles ouvrent sort par **votre** connexion. Ne donnez le lien qu’à des personnes de confiance : vous pourriez être tenu responsable de ce qui en est fait. Shroudly n’enregistre rien de ce qu’elles ouvrent, seulement combien de personnes sont connectées en ce moment. Les personnes qui utilisent le lien ne peuvent jamais atteindre votre ordinateur ni votre réseau domestique (routeur, imprimantes, autres appareils), seulement des sites sur internet.

## Se préparer avant une coupure

- **Installez Shroudly maintenant et gardez-le à jour.** Pendant une coupure, sa page de téléchargement à l’étranger est injoignable.
- **Gardez l’installateur.** Enregistrez l’APK Android et l’installateur de votre ordinateur sur votre téléphone, votre ordinateur et une clé USB. Donnez des copies à votre famille et à vos amis : un APK peut passer de téléphone en téléphone sans internet (Bluetooth, câble, appli de partage à proximité). Sur Android, À propos → **Partager Shroudly** le fait pour vous (avec l’APK de GitHub).
- **Gardez des liens prêts.** Si quelqu’un de confiance gère un serveur, obtenez son lien avant d’en avoir besoin.
- **Sachez qui peut partager.** Des amis dont la connexion pourrait tenir (un autre fournisseur, le travail, un centre de données) peuvent activer **Partager ma connexion** pour vous.
- **Messagerie sans internet :** [Briar](https://briarproject.org/) envoie des messages par Bluetooth et Wi-Fi entre téléphones proches, sans aucun internet. Installez-le tant que vous le pouvez.
- **Enregistrez ce dont vous pourriez avoir besoin :** cartes hors ligne, documents importants, contacts.

## Quand plus rien ne fonctionne

- **Briar** garde les téléphones proches en contact sans internet.
- **Toosheh** ([toosheh.org](https://www.toosheh.org/)) envoie des nouvelles et des fichiers par la télévision satellite ordinaire : avec une parabole et un récepteur, vous recevez sans aucune connexion internet. Il ne fait que recevoir ; vous ne pouvez rien renvoyer avec.
- **La radio et la télévision satellite** continuent d’apporter des nouvelles de l’extérieur.

## Internet par satellite

L’internet par satellite (Starlink et d’autres) ne passe pas par le réseau du pays : une coupure nationale ne le coupe donc pas. Mais l’antenne et son usage peuvent être illégaux là où vous vivez, son signal peut être localisé, et les terminaux et « VPN satellite » sont souvent vendus très cher, parfois par des escrocs. Si vous y pensez, connaissez d’abord la loi et le risque ; payez peu et testez avant de payer davantage. Quelqu’un qui a une connexion satellite peut utiliser **Partager ma connexion** pour laisser quelques personnes de confiance à proximité s’en servir.

## Autres outils

[Tor Browser](https://www.torproject.org/) (avec les ponts Snowflake), [Psiphon](https://psiphon.ca/) et [Lantern](https://lantern.io/) sont des outils gratuits contre la censure, issus d’autres projets. Comme Shroudly, ils ont besoin d’une connexion vers l’extérieur ; pendant une coupure où seul le réseau national fonctionne, ils ne marchent que là où une telle connexion existe encore.

## Aider les personnes des pays censurés

- **Windows, macOS, Linux** (Réglages → Serveur et partage → **Aider les personnes des pays censurés**): Tant que c’est activé, des personnes de pays qui censurent internet utilisent un peu de la connexion de cet ordinateur pour passer les blocages. C’est sans risque pour vous : elles ne peuvent atteindre ni cet ordinateur ni votre réseau, ce qu’elles ouvrent reste chiffré, et les sites qu’elles ouvrent ne voient jamais votre adresse. Rien n’est enregistré, et votre connexion n’est utilisée que pendant qu’on aide quelqu’un. Comment ça marche : elles passent par Snowflake, du réseau Tor ; ce qu’elles ouvrent sort donc par les serveurs de Tor, pas par les vôtres.
- **Android** (À propos → **Aider les personnes des pays censurés**): Les personnes des pays qui censurent internet peuvent utiliser un peu de la connexion de ce téléphone pour passer les blocages. Sur un téléphone, c’est une application gratuite faite pour cela qui s’en charge, et c’est là qu’on l’active ou la désactive : Conduit de Psiphon, ou le Kindness Mode d’Orbot. C’est sans risque pour vous : elles ne peuvent atteindre ni votre téléphone ni votre réseau, et les sites qu’elles ouvrent ne voient jamais votre adresse.
- **iPhone, iPad** (À propos → **Aider les personnes des pays censurés**): Les personnes des pays qui censurent internet peuvent utiliser un peu de la connexion de cet appareil pour passer les blocages. Sur iPhone et iPad, c’est l’application gratuite Conduit de Psiphon qui s’en charge, et c’est là qu’on l’active ou la désactive. C’est sans risque pour vous : elles ne peuvent atteindre ni votre appareil ni votre réseau, et les sites qu’elles ouvrent ne voient jamais votre adresse.

## Sécurité

- Pendant une coupure, l’internet du pays est étroitement surveillé. Ce que vous envoyez par les applis et sites nationaux peut être lu par les autorités.
- Shroudly n’envoie jamais rien sur vous à personne (voir le [guide](Guide-fr#confidentialité)). Le serveur choisi dans **Votre propre serveur** voit quels sites vous ouvrez ; les personnes avec qui vous partagez utilisent votre connexion.
- Téléchargez Shroudly uniquement depuis ses [pages officielles](Guide-fr#sécurité-et-sources-officielles), ou prenez-le chez quelqu’un de confiance qui l’a fait.

[← Retour au guide](Guide-fr)
