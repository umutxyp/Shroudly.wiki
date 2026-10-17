# Shroudly : guide d'utilisation

**Shroudly** est une application de bureau gratuite et open source pour Windows, macOS et Linux qui donne accès aux sites et aux applications bloqués par la censure d'Internet. Ce n'est pas un VPN : il n'y a aucun serveur intermédiaire, aucun compte et rien à configurer. Quand vous le fermez, votre ordinateur se retrouve exactement dans l'état où il était.

## Ce que fait Shroudly

La plupart des filtres Internet décident de ce qu'ils bloquent en lisant le premier paquet de chaque connexion. Ce paquet contient le nom du site que vous ouvrez (le « SNI » de TLS ou le « Host » de HTTP). Shroudly fait tourner un petit proxy sur votre propre ordinateur et envoie ce premier paquet sous une forme que le filtre ne sait pas lire, tandis que le vrai site le reçoit tel quel. De nombreux filtres répondent aussi aux requêtes de noms (DNS) par de fausses adresses ; Shroudly résout les noms via un DNS chiffré, si bien que ces fausses réponses ne vous parviennent plus.

- **Votre trafic va toujours directement au vrai site.** Rien ne passe par le serveur de quelqu'un d'autre, la vitesse reste donc la même.
- **Shroudly trouve tout seul ce qui fonctionne.** Pour chaque site bloqué, il essaie ses techniques l'une après l'autre, utilise celle qui fonctionne et la retient.
- **Shroudly corrige tout seul ce qu'il peut.** Quand Shroudly voit ce qui gêne (Discord ou Roblox bloqué sur votre réseau, un programme ouvert sans passer par lui et resté coincé, un site qui a besoin du mode Avancé), il active ce qu'il faut et vous le dit en une ligne. Vous n'avez rien à chercher dans les réglages.
- **Les connexions qui ne sont pas bloquées passent sans être modifiées.**
- **Shroudly ne modifie rien de façon permanente.** Tant que la protection est active, il fait pointer le proxy système vers lui-même ; quand vous désactivez la protection, quittez Shroudly, fermez votre session, ou même s'il plante, le réglage précédent est rétabli.

## Ce que Shroudly ne peut pas faire

- **Il ne masque pas votre adresse.** Shroudly n'est pas un VPN. Un service qui refuse de lui-même les utilisateurs de votre pays (en raison de ses propres règles ou de sanctions) continuera de vous refuser. Shroudly vous indique quand un site vous rejette lui-même, pour que vous n'insistiez pas inutilement.
- **Il ne peut pas atteindre une adresse bloquée purement et simplement.** Si le réseau bloque l'adresse IP du site elle-même, et non son nom, seul un VPN ou un tunnel similaire permet de passer.

## Téléchargement et installation

Ces liens téléchargent toujours la version la plus récente :

| Système | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 ou plus récent** | [Programme d'installation (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Programme d'installation (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 ou plus récent** | [Mac Intel (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Toute distribution Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows :** lancez le programme d'installation. Si Windows vous avertit que l'application provient d'un éditeur inconnu, choisissez **Informations complémentaires → Exécuter quand même**.
- **macOS :** ouvrez le `.dmg` et faites glisser Shroudly dans le dossier Applications. Si macOS refuse de l'ouvrir, essayez une fois, puis allez dans **Réglages Système → Confidentialité et sécurité** et choisissez **Ouvrir quand même**.
- **Debian / Ubuntu :** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch :** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL :** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE :** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage :** `chmod +x Shroudly-*.AppImage`, puis lancez le fichier.

Linux nécessite glibc 2.28 ou une version plus récente (Debian 10, Ubuntu 18.04, Fedora 29 ou ultérieur). Aucun droit d'administrateur n'est nécessaire, sauf pour le mode Avancé.

**Les mises à jour s'installent toutes seules.** Shroudly vérifie s'il existe une nouvelle version au démarrage puis toutes les demi-heures, la télécharge en arrière-plan et l'installe à son prochain redémarrage. Si un jeu ou un appel Discord passe par Shroudly, la mise à jour attend qu'ils soient terminés.

## Premier démarrage

1. Ouvrez Shroudly et cliquez sur **Activer la protection**.
2. Ouvrez le site qui était bloqué. La première fois, Shroudly peut avoir besoin d'un instant pour trouver la technique qu'exige votre réseau ; ensuite, le site s'ouvre immédiatement.
3. Si Shroudly affiche une courte ligne sur quelque chose qu'il a activé ou redémarré, c'était la solution : vous n'avez rien d'autre à faire.
4. Pour arrêter, cliquez sur **Désactiver la protection**. Tout redevient comme avant.

Shroudly continue de fonctionner en arrière-plan quand vous fermez sa fenêtre, avec une icône dans la zone de notification (la barre des menus sur macOS). Il se souvient si vous avez laissé la protection activée et revient donc dans le même état après un redémarrage. **Lancer à l’ouverture de session** le démarre en même temps que votre ordinateur.

## Les réglages

- **Langue :** l'application suit la langue de votre système ; vous pouvez la changer ici.
- **Mode auto :** trouve tout seul une technique qui fonctionne pour chaque site bloqué. Laissez-le activé. **Stratégie de contournement** désigne la technique par laquelle il commence ; vous aurez rarement besoin de la changer.
- **Anti-empoisonnement DNS :** résout les noms via un DNS chiffré, pour que les fausses réponses de votre réseau ne vous parviennent pas. Laissez-le activé.
- **Routage :** **Tous les sites (recommandé)** fait passer tous les sites par Shroudly, si bien qu'un site bloqué fonctionne sans que vous ayez à l'indiquer au préalable ; les sites qui ne sont pas bloqués passent sans être modifiés. **Uniquement les sites listés** ne fait passer par Shroudly que les sites d'une liste ; cette liste est tenue à jour automatiquement, et vous pouvez écrire la vôtre.
- **App Discord** (Windows, macOS) : l'application Discord recherche des mises à jour avant de s'ouvrir, et cette vérification ignore le proxy système ; sur un réseau filtré, Discord peut donc rester bloqué sur la recherche de mises à jour (« Checking for updates »). Ce réglage fait passer Discord par Shroudly en ajoutant une ligne au fichier de paramètres de Discord ; le désactiver supprime cette ligne. Shroudly l'active tout seul quand Discord est bloqué sur votre réseau, et redémarre un Discord resté coincé ; un Discord qui fonctionne déjà n'est pas touché.
- **Jeux et applis (Roblox)** (Windows, macOS) : certains programmes ignorent le proxy système mais respectent le paramètre `HTTPS_PROXY`, dont Roblox, Roblox Studio et leurs programmes d'installation. Ce réglage les fait passer par Shroudly. Shroudly l'active tout seul quand Roblox est bloqué sur votre réseau ; si Roblox Player ou son programme d'installation a été ouvert sans passer par lui, il le relance en le faisant passer par lui. Shroudly ne ferme jamais Roblox Studio, car il peut contenir du travail non enregistré : si Shroudly vous le demande, enregistrez votre travail, fermez Studio et rouvrez-le.
- **Mode Avancé** (Windows x64, Linux) : pour les réseaux qui surveillent les connexions dans leur intégralité, et pas seulement leur début. Il agit directement sur les paquets, ce qui lui permet d'atteindre aussi les programmes qui ignorent tout réglage de proxy. Shroudly l'active tout seul quand un site en a besoin, en vous expliquant d'abord pourquoi ; autorisez-le quand votre ordinateur demande les droits d'administrateur. Il annule tout quand il est désactivé ou que vous quittez Shroudly.
- Un réglage que vous désactivez vous-même reste désactivé pendant deux semaines ; ensuite, Shroudly peut le réactiver si le même problème revient.
- **Tester un site :** saisissez l'adresse d'un site ; Shroudly essaie toutes les techniques sur ce site et vous dit ce qui le bloque, quelle technique fonctionne, ou bien que le site vous refuse lui-même.
- **Installer les mises à jour automatiquement**, **Afficher les notifications**, **Me compter dans le total en direct** (un décompte anonyme des copies en cours d'exécution ; voir Confidentialité), **Réduire dans la barre système** et **Afficher l'icône dans la zone de notification** : quand l'icône est masquée, relancez Shroudly pour ouvrir sa fenêtre.
- **Quitter Shroudly :** désactive la protection et rétablit tous les réglages.

## Quand quelque chose ne s'ouvre pas

Suivez ces étapes dans l'ordre ; la plupart des problèmes se règlent à l'une d'elles.

1. **Mettez à jour.** Comparez la version affichée sur la page **À propos** avec la dernière version publiée.
2. **Un seul outil à la fois.** Les autres outils de contournement et les VPN (GoodbyeDPI, zapret, SplitWire, WARP, applications VPN) modifient les mêmes connexions ou le proxy système. Lorsque Shroudly en détecte un, il l'indique dans le **Journal**. Fermez les autres, puis cliquez de nouveau sur **Activer la protection**.
3. **Laissez la protection activée.** Chaque arrêt et redémarrage interrompt les applications connectées.
4. **Laissez Shroudly terminer.** Il active tout seul ce qu'il faut, y compris pour Discord, Roblox et Roblox Studio, et vous le dit en une ligne. Si votre ordinateur demande une autorisation pour le **Mode Avancé**, accordez-la. Si Shroudly vous demande de rouvrir Roblox Studio, enregistrez d'abord votre travail.
5. **Un programme ignore tout réglage de proxy :** activez le **Mode Avancé** (Windows x64, Linux). Si les noms utilisés par le programme sont aussi bloqués au niveau du DNS, configurez un DNS chiffré sur votre système, par exemple `1.1.1.1` avec le DNS sur HTTPS activé.
6. **Toujours rien :** utilisez **Tester un site**. Sa réponse vous dit d'où vient le problème.

## Ce que signifient les messages

| Message | Signification |
|----|----|
| *bloqué ici, ouvert avec …* | Le site est bloqué sur votre réseau et Shroudly a trouvé la technique qui l'ouvre. Rien à faire. |
| *Discord est bloqué sur ce réseau …* / *Roblox est bloqué sur ce réseau …* | Shroudly a activé tout seul ce dont cette application a besoin. Rien à faire. |
| *Roblox ne passait pas …* | Shroudly a redémarré Roblox en le faisant passer par lui. Rejoignez à nouveau votre partie. |
| *Roblox Studio a été ouvert avant que Shroudly puisse le faire passer par lui …* | Enregistrez votre travail, fermez Roblox Studio et rouvrez-le. |
| *… a besoin du mode Avancé sur ce réseau …* | Autorisez-le quand votre ordinateur vous le demande. |
| *ne s’est ouvert par aucune méthode* | Toutes les techniques ont été refusées. Sur les réseaux qui filtrent aussi profondément, le **Mode Avancé** aide généralement. |
| *se connecte, puis le réseau coupe la connexion* | Le réseau laisse la connexion commencer, puis l'interrompt. Le **Mode Avancé** peut aider. Si l'adresse du site elle-même est bloquée, seul un VPN permet de passer. |
| *ne répond pas, alors que le reste du site fonctionne via Shroudly* | Une adresse d'un site qui fonctionne par ailleurs (une API, un traceur) ne répond pas. Ce n'est pas un blocage ; rien à faire. |
| *le serveur a lui-même refusé la connexion* | C'est le site, et non le réseau, qui a refusé la connexion. Ce n'est pas un blocage. |
| *Également en cours : …* | Un autre outil de contournement ou un VPN tourne en même temps. Fermez l'un des deux. |
| *Un autre programme a modifié le proxy système* | Un VPN ou un autre outil a pris le contrôle du proxy système. Fermez-le, ou cliquez sur le bouton qui remet Shroudly en place. |
| *Le DNS chiffré est bloqué sur ce réseau* | Shroudly continue d'essayer d'autres voies de lui-même ; tant qu'aucune ne passe, certains sites peuvent être lents. |

## Confidentialité

Shroudly ne collecte aucune donnée personnelle et n'utilise aucun compte. Les seuls services qu'il contacte sont :

- **Le total en direct**, uniquement si **Me compter dans le total en direct** est activé et seulement tant que la protection est active : un nombre aléatoire qui change à chaque démarrage de l'application. Aucune adresse ni aucune autre information n'est conservée.
- **GitHub**, pour les mises à jour et pour la liste des sites bloqués.
- **Des résolveurs DNS chiffrés** (comme Cloudflare, Google et Quad9), pour résoudre les noms, tant que l'**Anti-empoisonnement DNS** est activé.
- **Les serveurs de mise à jour de Discord**, uniquement si **App Discord** est activé, en demandant exactement ce que Discord lui-même demanderait.
- **Le site lui-même**, une seule fois, quand vous utilisez **Tester un site** ou quand la connexion à un site est coupée à répétition : une simple requête vers sa page d'accueil, pour voir si c'est le site lui-même qui vous rejette.
- **Discord ou Roblox**, uniquement tant que la protection est active et seulement si l'application est installée, au plus une fois toutes les six heures : une requête de nom et une connexion à leur serveur, les mêmes que celles que fait l'application elle-même, pour savoir si votre réseau les bloque. Rien vous concernant n'est envoyé.

La technique qui a permis d'ouvrir chaque site bloqué est mémorisée uniquement sur votre ordinateur, pour une durée limitée, et n'est jamais envoyée nulle part. La description complète, avec les liens vers la politique de confidentialité de chaque service, se trouve dans le [README](https://github.com/umutxyp/Shroudly#privacy).

## Signaler un problème

1. Vérifiez que vous avez la dernière version et qu'aucun autre outil de contournement ni aucun VPN ne tourne.
2. Reproduisez le problème, puis ouvrez le **Journal** et copiez tout, du début de la session jusqu'après le problème.
3. Créez un ticket (issue) sur <https://github.com/umutxyp/Shroudly/issues/new>. Indiquez quel site ou quel programme ne fonctionne pas, votre système d'exploitation et votre fournisseur d'accès à Internet, et collez le journal. Le journal contient les noms des sites que vous avez ouverts ; supprimez ceux que vous ne souhaitez pas partager.

**Les problèmes de sécurité** (tout ce qui pourrait nuire aux utilisateurs) ne doivent pas être signalés publiquement. Signalez-les en privé sur <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Sécurité et sources officielles

Shroudly est publié uniquement sur la [page Releases](https://github.com/umutxyp/Shroudly/releases) de ce projet et sur <https://shroudly.codeshare.me>. Chaque version est compilée à partir du code source public par GitHub Actions, et chaque paquet est installé et lancé sur le système auquel il est destiné avant d'être publié. Ne téléchargez jamais Shroudly ailleurs. Aucun membre du projet ne vous demandera jamais de mot de passe ou de jeton, ni d'exécuter un fichier qu'il vous aurait envoyé.

## À propos

Shroudly est conçu par **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), qui crée des logiciels pour les communautés en ligne et en garde le cœur gratuit. Il est développé par **[Umut Bayraktar](https://github.com/umutxyp)**. Le code source est publié sous licence MIT.

Son moteur, `shroudly-core`, est écrit en C à partir de zéro. Ses techniques, réimplémentées de façon indépendante, s'appuient sur les recherches publiques à l'origine de GoodbyeDPI et de zapret, et il reconnaît les pages de blocage des censeurs grâce aux données ouvertes d'[OONI](https://ooni.org/). La page du projet se trouve à l'adresse <https://codeshare.me/projects/shroudly>.

*Shroudly — Invisible. Imparable.*
