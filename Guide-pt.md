# Shroudly: guia de uso

O **Shroudly** é um aplicativo gratuito e de código aberto para Windows, macOS, Linux e Android que abre sites e aplicativos bloqueados pela censura na internet. Ele não é um serviço de VPN: nada passa por um servidor no meio, não há conta e nada para configurar. Quando você fecha o Shroudly, seu computador ou celular fica exatamente como estava.

![Shroudly](images/app-pt.webp)

## O que o Shroudly faz

A maioria dos filtros de internet decide o que bloquear lendo o primeiro pacote de cada conexão. Esse pacote leva o nome do site que você está abrindo (o “SNI” do TLS ou o “Host” do HTTP). O Shroudly roda um pequeno proxy no seu próprio computador e envia esse primeiro pacote num formato que o filtro não consegue ler, enquanto o site real o recebe sem alteração. Muitos filtros também respondem às consultas de nomes (DNS) com endereços falsos; o Shroudly consulta os nomes por DNS criptografado, então essas respostas falsas não chegam mais até você.

- **Seu tráfego continua indo direto para o site real.** Nada passa por servidores de terceiros, então a velocidade continua a mesma.
- **O Shroudly descobre sozinho o que funciona.** Para cada site bloqueado, ele testa suas técnicas uma após a outra, usa a que funciona e se lembra dela.
- **O Shroudly resolve sozinho o que puder.** Quando o Shroudly percebe o que está atrapalhando (Discord ou Roblox bloqueado na sua rede, um programa que foi aberto sem passar por ele e ficou travado, um site que precisa do modo Avançado), ele ativa o que for preciso e avisa você em uma linha. Você não precisa procurar nada nos ajustes.
- **Conexões que não estão bloqueadas passam sem nenhuma alteração.**
- **Ele não muda nada de forma permanente.** Enquanto a proteção está ativa, o Shroudly aponta o proxy do sistema para si mesmo; quando você para a proteção, sai do Shroudly, encerra a sessão ou mesmo se ele travar, a configuração anterior é restaurada.
- **No Android, todos os apps passam por ele.** No celular, o Shroudly usa o recurso de VPN do Android, mas só dentro do próprio aparelho: navegadores, Discord (inclusive chamadas de voz), Roblox e outros jogos passam todos pelo mesmo motor, sem modos para ativar e sem servidor no meio.

## O que ele abre

O Shroudly não foi feito para um único site: ele passa pelo próprio filtro, então tudo o que a sua rede bloqueia pelo nome volta a abrir, no navegador e nos apps: YouTube, Instagram, X (Twitter), Facebook, TikTok, Reddit, Telegram, WhatsApp, Discord, Twitch, Wikipedia, Medium, Wattpad, BBC, Deutsche Welle, VOA, Roblox, League of Legends, VALORANT, GitHub e muitos outros. É usado em redes como as da Turquia, Irã, Rússia, Paquistão, Egito, Indonésia, Vietnã, Belarus, Ásia Central e Oriente Médio, e em escolas, escritórios e Wi-Fi públicos. Um serviço que recusa o seu país por conta própria (não o filtro da sua rede) continua recusando, e o Shroudly avisa você.

## O que o Shroudly não consegue fazer

- **Ele não esconde seu endereço.** O Shroudly não é uma VPN. Um serviço que recusa por conta própria usuários do seu país (por regras próprias ou por sanções) continua recusando você. O Shroudly avisa quando um site recusa você por conta própria, para que você não fique tentando à toa.
- **Ele não alcança um endereço bloqueado por completo.** Se a rede bloqueia o próprio endereço IP do site, e não o nome dele, só uma VPN ou um túnel parecido consegue passar. Quando uma rede bloqueia os próprios endereços dos servidores de um aplicativo, e não só reconhece o tráfego dele, o Shroudly avisa isso em uma linha: aí o caminho é a configuração de proxy do próprio aplicativo ou uma VPN, porque o Shroudly não é uma VPN.
- **Ele não traz de volta uma conexão cortada.** Quando só a rede do próprio país funciona, o Shroudly avisa; [Apagões de internet: o que ainda funciona](Shutdowns-pt) explica o que ainda pode ajudar.

## Download e instalação

Estes links sempre baixam a versão mais recente:

| Sistema | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 ou mais recente** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **Windows 10 / 11 (32-bit)** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-ia32) | |
| **Windows 7 / 8 / 8.1** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows7) (32/64-bit) | |
| **macOS 12 ou mais recente** | [Mac Intel (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Qualquer Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Linux ARM 32-bit (armhf, Raspberry Pi OS 32-bit)** | | [AppImage](https://shroudly.codeshare.me/dl/linux-armv7l) · [.deb](https://shroudly.codeshare.me/dl/linux-armhf-deb) |
| **Android 8 ou mais recente** | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) |
| **App Store** (iPhone, iPad: iOS 16+ · Mac: macOS 13+) | [App Store](https://apps.apple.com/app/id6830329471) | [App Store](https://apps.apple.com/app/id6830329471) |

- **Windows:** execute o instalador. Na primeira vez, se o Windows mostrar *“O Windows protegeu o computador”*, escolha **Mais informações → Executar assim mesmo**.
- **macOS:** abra o `.dmg` e arraste o Shroudly para a pasta Aplicativos. Na primeira vez, se o macOS não deixar abrir, tente uma vez e depois vá em **Ajustes do Sistema → Privacidade e Segurança** e escolha **Abrir Mesmo Assim**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage` e depois execute o arquivo.
- **Android:** veja a seção Android mais abaixo.

Esses passos da primeira instalação no Windows e no macOS só são necessários uma vez. A forma como as versões são assinadas está descrita na [política de assinatura de código](https://github.com/umutxyp/Shroudly#code-signing-policy).

O Linux precisa da glibc 2.28 ou mais recente (Debian 10, Ubuntu 18.04, Fedora 29 ou posteriores). Não é necessária permissão de administrador, exceto para o modo Avançado.

**As atualizações se instalam sozinhas.** O Shroudly verifica se há uma versão nova ao iniciar e a cada meia hora, baixa a atualização em segundo plano e a instala na próxima vez que for reiniciado. Se um jogo ou uma chamada do Discord estiver passando pelo Shroudly, ele espera até que sejam encerrados.

### Android

O Shroudly para Android precisa do Android 8 ou mais recente e não exige root. Um único APK de cerca de 1 MB serve para qualquer celular ou tablet (ARM de 64 bits, ARM de 32 bits e x86_64). Ele também está no [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly), que o mantém atualizado; [este link](https://shroudly.codeshare.me/dl/android) sempre baixa o APK mais recente.

1. Abra o link no celular e abra o arquivo baixado `Shroudly-…-Android.apk`.
2. Na primeira vez, o Android pede que você permita instalações desta fonte (o seu navegador). Permita uma vez, volte e toque em **Instalar**.
3. Abra o Shroudly e toque no botão grande **Iniciar**.
4. O Android pergunta se o Shroudly pode configurar uma conexão VPN. Permita: essa é a única forma pela qual o Android deixa um app levar as conexões dos outros apps. A VPN fica no celular; nada passa por um servidor.

- **Todos os apps passam pelo Shroudly:** navegadores, Discord (inclusive chamadas de voz), Roblox e outros jogos. Não há modos separados; são usadas as mesmas técnicas automáticas e o mesmo DNS criptografado do computador, e as consultas DNS sem criptografia que os próprios apps fazem também passam a ser criptografadas.
- **Bloco das Configurações rápidas:** adicione o bloco do Shroudly ao painel que você puxa do alto da tela para ligar e desligar a proteção sem abrir o app. Toque e segure o bloco para abrir o Shroudly. **Configurações → Bloco de Configurações rápidas** o adiciona para você (com um toque no Android 13 e posteriores).
- **VPN sempre ativa:** nas configurações de VPN do Android, abra o Shroudly e ative a VPN sempre ativa; assim, a proteção volta sozinha depois que o celular reinicia.
- **Ajustes** (o último ícone do menu): **Idioma** (o do celular ou qualquer um dos 31 do Shroudly), **Cor de destaque**, **Apps que não passam pelo Shroudly** (ou o contrário: só os apps escolhidos passam pelo Shroudly), **Bloco de Configurações rápidas**, **Iniciar quando o telefone ligar**, **Me incluir na contagem ao vivo** e **Bloquear anúncios e rastreadores**. O modo, a técnica (automática por padrão), o servidor DNS, QUIC e IPv6 e os apps de automação ficam em **Avançado**, que se abre sozinho quando há algo ajustado ali.
- **Só proxy** (Ajustes → Avançado → Modo): em vez da VPN, o Shroudly funciona como proxy em `127.0.0.1:10808` (SOCKS5 e HTTP), assim outro app de VPN pode continuar conectado. Só passam pelo Shroudly os apps configurados para usá-lo: deixe o proxy da rede Wi-Fi em manual com host `127.0.0.1` e porta `10808`, ou use a configuração de proxy do próprio app. Nenhuma permissão de VPN é pedida.
- **Permitir apps de automação** (Ajustes → Avançado, desligado por padrão): Tasker, MacroDroid e apps parecidos podem ligar e desligar a proteção, por exemplo ao abrir e fechar um jogo. Eles enviam um broadcast para o pacote `me.codeshare.shroudly` com a ação `me.codeshare.shroudly.action.START`, `STOP` ou `TOGGLE`. Se o Android não deixar a proteção iniciar em segundo plano, uma notificação a liga com um toque; com o uso de bateria do Shroudly sem restrição, ela inicia sem o toque.
- **Ele avisa quando a proteção para:** se outro app de VPN ou o Android a desligar, ou se um erro a interromper, uma notificação avisa, para você saber que seus apps estão se conectando diretamente.
- **Atualizações:** o APK do GitHub avisa uma vez quando sai uma versão nova. Toque em **Baixar e instalar**: o Shroudly a baixa, confere se está assinada com a chave do projeto e o Android pede sua confirmação; na primeira vez, o Android pede que você permita ao Shroudly instalar apps. O SHA-256 do certificado é `23:AC:01:4B:72:26:34:3B:74:C7:C9:C0:A4:FD:6F:1D:ED:97:51:8A:3B:FD:35:BC:DE:65:B6:C1:EC:A8:BD:76`. Uma cópia do Google Play é atualizada pelo Play.
- **O que ele não faz no Android:** o modo Avançado não está disponível (precisaria de root). O Android só permite uma VPN por vez, então o Shroudly e outro app de VPN não podem ficar ligados ao mesmo tempo. Com **Só proxy** (veja acima), o Shroudly deixa a VPN para o outro app.
- **Desde a 2.6.52:** um widget para o ecrã principal e **Ajudar por este dispositivo** nas Definições: o Shroudly ajuda pessoas em países censurados enquanto a proteção está ligada e o telefone carrega no Wi-Fi.

### Android TV e Google TV

O mesmo APK funciona na Android TV e na Google TV (Android 8 ou mais recente, desde o Shroudly 2.6.50) e abrange todas as apps da TV: YouTube, navegadores, apps de streaming. Passe o APK para a TV com uma app de ficheiros ou com o "Send files to TV", abra-o e permita a instalação; o Shroudly fica então na fila de apps da TV. Usa-se com o controlo remoto: as setas levam um contorno até **Iniciar** e OK liga a proteção. O Android pede uma vez para permitir a VPN: carregue para baixo e depois vá até **OK**.

### iPhone, iPad, Mac e Apple TV

O Shroudly funciona no iPhone e iPad (iOS 16 ou mais recente), no Mac (macOS 13 ou mais recente) e na Apple TV (tvOS 17 ou mais recente). No iPhone, iPad e Mac, baixe-o na **[App Store](https://apps.apple.com/app/id6830329471)**, que o mantém atualizado (a Apple TV ainda não está na App Store). Sem a App Store, cada [versão](https://github.com/umutxyp/Shroudly/releases/latest) traz `Shroudly-…-iOS.ipa` para iPhone e iPad: instale com o **TrollStore** ou assine com uma conta de desenvolvedor Apple **paga** (um Apple ID gratuito remove a permissão de VPN).

1. Abra o Shroudly e toque no botão grande (na Apple TV, carregue com o comando).
2. Permita a configuração de VPN que o sistema pede: a VPN fica no dispositivo e nada passa por um servidor nosso.

- **Todas as apps passam pelo Shroudly**, com estatísticas ao vivo no ecrã principal.
- **Definições:** a técnica, a cor de destaque, QUIC e IPv6 desligados, **Manter a proteção ligada**, **Contar-me no total ao vivo**, **Bloquear anúncios e rastreadores**, o seu próprio **servidor DNS** e **O seu próprio servidor**.
- **Widgets** no ecrã principal, no ecrã bloqueado e na secretária do Mac, um botão no **Centro de controlo** (iOS 18) e **Atalhos** para iniciar e parar.
- **Sobre → Ajudar por este dispositivo:** enquanto a app está aberta (num Mac, enquanto está em execução), o Shroudly ajuda pessoas em países censurados através do Snowflake do Tor.
- **Não é possível em dispositivos Apple:** o modo avançado e enviar só algumas apps pelo Shroudly.

## Primeiro uso

1. Abra o Shroudly e clique em **Iniciar**.
2. Abra o site que estava bloqueado. Na primeira vez, o Shroudly pode levar um instante para encontrar a técnica de que a sua rede precisa; depois disso, o site abre na hora.
3. Se o Shroudly mostrar uma linha curta sobre algo que ele ativou ou reiniciou, essa foi a solução: não é preciso fazer mais nada.
4. Para parar, clique em **Parar**. Tudo volta a ser como era.

O Shroudly continua rodando em segundo plano quando você fecha a janela dele, com um ícone na área de notificação (na barra de menus, no macOS). Ele lembra se você deixou a proteção ativada, então volta do mesmo jeito depois de uma reinicialização. Com **Abrir ao iniciar sessão**, ele é aberto junto com o seu computador.

## Os ajustes

Os ajustes têm quatro abas: **Geral**, **Conexão**, **Servidor e compartilhamento** e **Programa**.

- **Idioma:** o app segue o idioma do seu sistema, e você pode mudá-lo aqui.
- **Estratégia de evasão** (Conexão → Evasão de DPI): **Automática (recomendada)** encontra sozinha uma técnica que funcione para cada site bloqueado; deixe assim. Escolher uma técnica fixa desliga isso. A última, **Desligado (só DNS criptografado)**, deixa cada conexão como o app a enviou e só criptografa o DNS.
- **DNS antienvenenamento:** consulta os nomes por DNS criptografado, para que as respostas falsas da sua rede não cheguem até você. Deixe-o ativado.
- **Servidor DNS:** **Automático** usa o DNS criptografado do Shroudly. Para usar um servidor seu, escolha o tipo (DNS sobre HTTPS, DNS sobre TLS, DNS sobre TCP ou DNS simples), digite o endereço e toque em **Usar**: o Shroudly consulta uma vez e mostra a resposta. DNS sobre TCP ajuda onde a rede bloqueia ou falsifica a porta UDP 53. Se o seu servidor parar de responder, o DNS criptografado do Shroudly responde até ele voltar. No Android fica em Ajustes → Avançado. Com **Somente este servidor** marcado, nenhum outro é consultado: se o seu servidor não responder, as consultas falham até que ele responda (para testar um servidor, ou quando ninguém mais pode ver suas consultas).
- **Roteamento:** **Todos os sites (recomendado)** faz todos os sites passarem pelo Shroudly, assim um site bloqueado funciona sem que você precise indicá-lo antes; os sites que não estão bloqueados passam sem alteração. **Apenas sites da lista** faz passar pelo Shroudly somente os sites de uma lista; a lista é mantida atualizada automaticamente, e você pode escrever a sua.
- **App do Discord** (Windows, macOS): o aplicativo do Discord procura atualizações antes de abrir, e essa verificação ignora o proxy do sistema; por isso, numa rede filtrada, o Discord pode ficar travado procurando atualizações (“Checking for updates”). Este ajuste faz o Discord passar pelo Shroudly adicionando uma linha ao arquivo de configurações do Discord; ao desativá-lo, a linha é removida. O Shroudly ativa esse ajuste sozinho quando o Discord está bloqueado na sua rede e reinicia um Discord que esteja travado; um Discord que já funciona fica como está.
- **Jogos e apps (Roblox)** (Windows, macOS): alguns programas ignoram o proxy do sistema, mas seguem a configuração `HTTPS_PROXY`; entre eles estão o Roblox, o Roblox Studio e os instaladores deles. Este ajuste faz esses programas passarem pelo Shroudly. O Shroudly ativa esse ajuste sozinho quando o Roblox está bloqueado na sua rede e abre de novo o Roblox Player ou o instalador, agora passando por ele, se algum deles tiver sido aberto por fora. O Shroudly nunca fecha o Roblox Studio, porque ele pode ter trabalho não salvo: se o Shroudly pedir, salve seu trabalho, feche o Studio e abra de novo.
- Enquanto **Jogos e apps (Roblox)** está ligado, os links do Roblox (os botões do site que iniciam um jogo ou o Roblox Studio, também por iniciadores como o Bloxstrap) abrem o programa pelo Shroudly, então o Roblox Studio aberto pelo site também passa por ele; no Windows eles voltam a ser como eram quando o modo é desligado ou o Shroudly é fechado ou desinstalado. Programas que nunca leem o proxy do sistema, como bots e ferramentas de linha de comando (inclusive os de Node.js), também passam pelo Shroudly nesse modo: reinicie os que já estavam abertos. Numa rede que falsifica respostas de DNS, o Shroudly liga esse modo sozinho.
- No Windows, a configuração que o modo Jogos e apps cria para os programas vale só para a sessão atual do Windows: ela some quando você encerra a sessão ou reinicia, então nada fica para trás num computador compartilhado (uma lan house, uma sala de aula) nem numa imagem de disco.
- **Modo Avançado** (Windows x64, Linux): para redes que acompanham as conexões inteiras, e não só o começo delas. Ele trabalha diretamente nos pacotes, por isso alcança também programas que ignoram qualquer configuração de proxy. O Shroudly ativa esse modo sozinho quando um site precisa dele e antes explica por quê; permita quando o computador pedir permissão de administrador. Ele desfaz tudo quando é desativado ou quando você sai do Shroudly.
- O modo Avançado não mexe na sua rede local (o roteador, as impressoras, outros computadores por perto). O Shroudly não ativa esse modo sozinho enquanto o anti-cheat de um jogo (Vanguard, Easy Anti-Cheat, BattlEye, FACEIT e parecidos) estiver rodando; você ainda pode ativá-lo por conta própria. Um anti-cheat só conta enquanto o jogo dele está sendo jogado: um serviço dele que continua rodando em segundo plano sem nenhum jogo aberto (o do Riot Vanguard, por exemplo) não impede que o Shroudly o ligue.
- Um ajuste que você mesmo desativa fica desligado por duas semanas; depois disso, o Shroudly pode ativá-lo de novo se o mesmo problema voltar.
- **Testar um site:** digite o endereço de um site; o Shroudly testa todas as técnicas nele e diz o que o bloqueia, qual técnica funciona ou se é o próprio site que está recusando você.
- **Instalar atualizações automaticamente**, **Mostrar notificações**, **Me incluir na contagem ao vivo** (uma contagem anônima das cópias em execução; veja Privacidade), **Minimizar para a bandeja** e **Mostrar ícone na área de notificação**: quando o ícone está oculto, abra o Shroudly de novo para ver a janela dele.
- **Bloquear anúncios e rastreadores** (desligado por padrão): nomes de uma lista pública de anúncios e rastreadores ([StevenBlack/hosts](https://github.com/StevenBlack/hosts)) ficam sem resposta, em todo app que passa pelo Shroudly. A lista é baixada pelo Shroudly e atualizada toda semana. Se um site quebrar, adicione-o em **Sites que nunca são bloqueados**. O número de consultas bloqueadas aparece nas estatísticas; nada sobre elas é registrado ou enviado.
- **Seu próprio servidor** (Servidor e compartilhamento; no Android, Ajustes → Avançado): todos os sites passam por um servidor que você indicar, como link `socks5://`, `http://` ou Shadowsocks `ss://`. O Shroudly abre antes um site por ele e diz por que, se não funcionar; a janela principal avisa se ele parar de funcionar. Num apagão, um servidor dentro do país que ainda alcança o mundo é uma saída. O servidor vê quais sites você abre: use só um de confiança. As consultas DNS também passam por ele, por isso o seu fornecedor não vê nenhuma, e a janela principal mostra o endereço que os sites veem.
- **Compartilhar minha conexão** (Servidor e compartilhamento, computador; desligado até você ligar): as pessoas a quem você der o link usam sua internet pelo Shroudly, com **Seu próprio servidor** ou qualquer app de Shadowsocks, na hora na mesma rede, e pela internet onde o seu roteador abrir uma entrada. Elas alcançam só sites, nunca seu computador nem sua rede de casa; o que abrem sai pela sua conexão, então dê o link só a pessoas de confiança. **Novo link** encerra o link antigo na hora.
- **Compartilhar o Shroudly** (Android, Sobre; o APK do GitHub): manda o próprio app para outro celular por Bluetooth, um app de compartilhamento por proximidade ou um mensageiro, para quando a página de download não pode ser acessada.
- **Ajudar pessoas em países com censura** (Servidor e compartilhamento): Enquanto isto estiver ativado, pessoas em países que censuram a internet usam um pouco da conexão deste computador para passar pelos bloqueios. É seguro para você: elas não conseguem chegar a este computador nem à sua rede, o que abrem continua criptografado, e os sites que abrem nunca veem o seu endereço. Nada é registrado, e a sua conexão só é usada enquanto alguém está sendo ajudado. Como funciona: elas chegam pelo Snowflake da rede Tor, então o que abrem sai pelos servidores do Tor, não pelos seus.
- **Ajudar pessoas em países com censura** (Android, iPhone, iPad: Sobre): Pessoas em países que censuram a internet podem usar um pouco da conexão deste celular para passar pelos bloqueios. No celular, quem faz isso é um app gratuito feito para isso, e é lá que você liga e desliga: o Conduit do Psiphon ou o Kindness Mode do Orbot. É seguro para você: elas não conseguem chegar ao seu celular nem à sua rede, e os sites que abrem nunca veem o seu endereço.
- **Sair do Shroudly:** para a proteção e restaura todas as configurações.
- **No Android**, em **Ajustes**: **Me incluir na contagem ao vivo** (veja Privacidade) e **Bloquear anúncios e rastreadores** (não na cópia do Google Play); o resto está na seção Android acima. O app segue o idioma do celular (a partir do Android 13 você também pode escolher um idioma só para o Shroudly nas configurações do sistema).

## Quando algo não abre

Siga estes passos na ordem; a maioria dos problemas se resolve em um deles.

1. **Atualize.** Compare a versão mostrada na página **Sobre** com a versão mais recente publicada.
2. **Use uma ferramenta de cada vez.** Outras ferramentas de contorno e VPNs (GoodbyeDPI, zapret, SplitWire, WARP, apps de VPN) alteram as mesmas conexões ou o proxy do sistema. O Shroudly avisa em **Registros** quando detecta uma delas. Feche as outras e clique em **Iniciar proteção** de novo.
3. **Deixe a proteção ativada.** Cada vez que você para e inicia a proteção, os apps conectados são interrompidos.
4. **Deixe o Shroudly terminar.** Ele ativa sozinho o que for preciso, inclusive para o Discord, o Roblox e o Roblox Studio, e avisa em uma linha. Se o computador pedir permissão para o **Modo Avançado**, permita. Se o Shroudly pedir para você reabrir o Roblox Studio, salve seu trabalho antes.
5. **Um programa ignora qualquer configuração de proxy:** ative o **Modo Avançado** (Windows x64, Linux). Com o **DNS antienvenenamento** ativado, o modo avançado também responde com DNS criptografado às consultas DNS desse programa, então nomes bloqueados no DNS também abrem. Desde a 2.6.16, o Shroudly percebe sozinho quando a sua rede bloqueia um programa assim (um bot do Discord, por exemplo) e ativa o modo Avançado para ele, dizendo o nome do programa em uma linha.
6. **O site abre em um navegador e não em outro:** esse navegador está passando por fora do Shroudly, normalmente por causa de uma configuração própria de proxy ou VPN ou de uma extensão. O Shroudly diz o nome do navegador em uma linha; desative essa configuração ou extensão, ou use outro navegador. Se o Firefox estiver configurado para não usar o proxy do sistema, o Shroudly restaura a configuração assim que você fecha o Firefox.
7. **Ainda não funciona:** use **Testar um site**. A resposta dele diz qual é o problema.

**No Android:**

- Verifique se nenhum outro app de VPN está ligado. O Android só permite uma VPN por vez, e ligar outra faz o Shroudly parar. Para manter outro app de VPN ligado, escolha **Só proxy** em Ajustes → Modo.
- Se a proteção parou, uma notificação diz o motivo. Abra o Shroudly e toque em **Iniciar proteção**. Com a VPN sempre ativa ligada, ela volta sozinha depois de reiniciar. Se o telefone fechou o Shroudly (com a tela bloqueada, por exemplo), ele volta sozinho assim que houver rede; só fica desligado se você o desligou.
- Alguns celulares fecham apps em segundo plano para economizar bateria. Se a proteção parar o tempo todo, deixe o Shroudly rodar em segundo plano sem restrições de bateria (o nome dessa configuração muda de um celular para outro).
- Um app que já estava conectado antes de você iniciar a proteção pode precisar ser fechado e aberto de novo.

## O que as mensagens significam

| Mensagem | Significado |
|----|----|
| *bloqueado aqui, aberto com …* | O site está bloqueado na sua rede e o Shroudly encontrou a técnica que o abre. Não é preciso fazer nada. |
| *… the browser refused the certificate the server sent after …* | Alguns serviços de proteção à frente dos sites (o DDoS-Guard, por exemplo) leem mal uma técnica e respondem com um certificado que não é do site, e o navegador mostra um erro de certificado. O Shroudly já passou esse site para outra técnica: recarregue a página uma vez. |
| *O Discord está bloqueado nesta rede …* / *O Roblox está bloqueado nesta rede …* | O Shroudly ativou sozinho o que esse app precisa. Não é preciso fazer nada. |
| *O Roblox não estava conseguindo se conectar …* | O Shroudly reiniciou o Roblox, que agora passa por ele. Entre no jogo de novo. |
| *O Roblox Studio foi aberto cedo demais para passar pelo Shroudly …* | Salve seu trabalho, feche o Roblox Studio e abra de novo. |
| *… precisa do modo Avançado nesta rede …* | Permita quando o computador pedir. |
| *não abriu com nenhum método* | Todas as técnicas foram recusadas. Em redes que filtram tão a fundo, o **Modo Avançado** costuma ajudar. |
| *conecta e depois a rede corta* | A rede deixa a conexão começar e depois a interrompe. O **Modo Avançado** pode ajudar. Se o próprio endereço do site estiver bloqueado, só uma VPN consegue passar. |
| *Os servidores do … não respondem de jeito nenhum nesta rede* | A rede bloqueia os servidores desse serviço pelo endereço (os do Roblox, em algumas redes). Nenhuma técnica no seu computador contorna isso; só uma VPN. |
| *não responde, enquanto o resto do site funciona através do Shroudly* | Um endereço de um site que, fora isso, funciona (uma API, um rastreador) não responde. Não é um bloqueio; não é preciso fazer nada. |
| *o próprio servidor recusou a conexão* | Foi o site, e não a rede, que recusou a conexão. Não é um bloqueio. |
| *Também em execução: …* | Outra ferramenta de contorno ou VPN está rodando ao mesmo tempo. Feche uma das duas. |
| *Outro programa alterou o proxy do sistema* | Uma VPN ou outra ferramenta assumiu o proxy do sistema. Feche-a ou clique no botão que coloca o Shroudly de volta como proxy do sistema. |
| *O DNS criptografado está bloqueado nesta rede* | O Shroudly continua tentando outros caminhos por conta própria; até que algum funcione, alguns sites podem ficar lentos. |
| *Seu servidor DNS … não responde …* | O servidor DNS escolhido nas configurações não responde; enquanto isso, o DNS criptografado do Shroudly responde. Confira o endereço ou volte **Servidor DNS** para **Automático**. |
| *… onde nada está rodando* | Uma ferramenta de proxy que não está mais rodando (ByeDPI, uma VPN antiga) deixou uma configuração apontando para ela. O Shroudly corrige o que pode sozinho (move os arquivos do Discord Drover para o lado e reinicia o Discord); para outro programa, remova o proxy das configurações dele ou inicie a ferramenta de novo. Se o Shroudly oferecer limpar o proxy WinHTTP do Windows, permita. |
| *O … não passa pelo Shroudly: um ajuste de proxy ou VPN próprio, ou uma extensão, está no caminho …* | Esse navegador está passando por fora do Shroudly. Desative a configuração própria de proxy ou VPN dele, ou a extensão, ou use outro navegador. |
| *O Firefox está configurado para não usar o proxy do sistema, então não passa pelo Shroudly …* | Feche o Firefox; o Shroudly volta a configurá-lo para usar o proxy do sistema. Um proxy que você mesmo digitou nunca é alterado. |
| *O Android desligou a proteção, geralmente porque outro app de VPN foi ativado* (Android) | Desligue o outro app de VPN, depois abra o Shroudly e toque em **Iniciar proteção**. |
| *A proteção parou por causa de um erro, então seus apps estão se conectando diretamente …* (Android) | Abra o Shroudly e toque em **Iniciar proteção** de novo. Até lá, seus apps se conectam diretamente. |
| *Proxy esquecido nas configurações de Wi-Fi* (Android) | O proxy da sua rede Wi-Fi aponta para um app que não está mais rodando. Nas configurações de Wi-Fi, abra a rede e defina o proxy como Nenhum. |

## Privacidade

O Shroudly não coleta dados pessoais e não tem contas. Ele só se comunica com:

- **A contagem ao vivo**, só se **Me incluir na contagem ao vivo** estiver ativado e só enquanto a proteção estiver ativa: um número aleatório que muda toda vez que a proteção é iniciada (em Ajustes, no computador e no Android). Nenhum endereço nem qualquer outro dado é armazenado. O mapa do app vem desta contagem: quantos apps estão abertos agora em cada país e cidade. O país e a cidade aproximada ficam só na memória do nosso servidor enquanto o app é contado, sem endereço, e uma cidade só mostra um número a partir de três apps abertos.
- **GitHub**, para as atualizações e para a lista de sites bloqueados. Com **Bloquear anúncios e rastreadores** ligado, também a lista de anúncios e rastreadores, uma vez por semana.
- **Resolvedores de DNS criptografado** (como Cloudflare, Google e Quad9), para consultar nomes, enquanto o **DNS antienvenenamento** estiver ativado. Ou o servidor que você escolheu em **Servidor DNS**. O DNS do próprio sistema só é consultado sobre um nome que estes não conhecem (um nome de intranet, por exemplo). Ele também é consultado sobre um site cujos endereços do DNS criptografado não chegam a lugar nenhum, porque o cache dele no seu país pode funcionar; nunca com **Somente este servidor**.
- **Os servidores de atualização do Discord**, só com **App do Discord** ativado, pedindo exatamente o que o próprio Discord pediria.
- **O próprio site**, uma única vez, quando você usa **Testar um site** ou quando a conexão com um site é cortada repetidamente: uma requisição comum à página inicial dele, para ver se é o próprio site que está recusando você.
- **Discord ou Roblox**, só enquanto a proteção estiver ativa e só se o app estiver instalado, no máximo uma vez a cada seis horas: uma consulta de nome e uma conexão ao servidor deles, as mesmas que o próprio app faz, para saber se a sua rede os bloqueia. Nada sobre você é enviado.
- **Seu próprio servidor**, se você configurou um: todos os sites passam por esse servidor, então ele vê quais sites você abre (o que você lê neles continua criptografado).
- **Seu roteador**, só enquanto **Compartilhar minha conexão** estiver ligado: ele recebe o pedido (UPnP) de encaminhar uma porta para o seu computador, e de parar quando o compartilhamento parar. O Shroudly não registra as pessoas que se conectam nem o que elas abrem, só quantas estão conectadas agora.

A técnica que abriu cada site bloqueado fica guardada só no seu computador, por um tempo limitado, e nunca é enviada para lugar nenhum. A descrição completa, com links para a política de privacidade de cada serviço, está no [README](https://github.com/umutxyp/Shroudly#privacy).

**O app para Android** também não coleta nada. Ele entra na mesma contagem ao vivo exatamente do mesmo jeito (só enquanto a proteção estiver ativa, pela conexão protegida; desative em Ajustes → **Me incluir na contagem ao vivo**) e, fora isso, só se comunica com os sites e apps que você usa, com os resolvedores de DNS criptografado e, no máximo uma vez a cada seis horas, com o GitHub, para ver se saiu uma versão nova (na versão instalada pelo APK; ele nunca baixa nem instala nada sozinho). Nada dele entra em backup nem é copiado para outro aparelho, porque os dados dele incluem quais sites bloqueados foram abertos. Com **Bloquear anúncios e rastreadores** ligado, também baixa do GitHub a lista de anúncios e rastreadores uma vez por semana.

**A app da App Store** (iPhone, iPad, Mac, Apple TV) também não recolhe nada. É contada da mesma forma quando **Contar-me no total ao vivo** está ligado, transfere a lista de anúncios uma vez por semana apenas com **Bloquear anúncios e rastreadores** ligado e só contacta o Snowflake do Tor com **Ajudar por este dispositivo** ligado. A política completa: [codeshare.me/projects/shroudly/privacy](https://codeshare.me/projects/shroudly/privacy).

## Como relatar um problema

1. Confira se você está com a versão mais recente e se nenhuma outra ferramenta de contorno ou VPN está rodando.
2. Faça o problema acontecer, depois abra **Registros** e toque em **Copiar registros** (também está no menu do ícone na área de notificação): sua versão, seu sistema e a parte mais recente do registro vão para a área de transferência, curtos o bastante para uma só mensagem. **Salvar registros** salva o registro inteiro como arquivo de texto na sua pasta Downloads, para anexar a um issue. No Android, abra **Sobre** e toque em **Compartilhar registros**. Nada é enviado a lugar nenhum sozinho.
3. Abra uma issue em <https://github.com/umutxyp/Shroudly/issues/new>. Informe qual site ou programa está falhando, seu sistema operacional e seu provedor de internet, e cole o registro. O registro contém os nomes dos sites que você abriu; apague os que você não quiser compartilhar.

**Problemas de segurança** (qualquer coisa que possa prejudicar os usuários) não devem ser relatados publicamente. Relate-os de forma privada em <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Segurança e fontes oficiais

O Shroudly é publicado somente na [página de Releases](https://github.com/umutxyp/Shroudly/releases) deste projeto e em <https://codeshare.me/projects/shroudly>. Cada versão é compilada a partir do código-fonte público pelo GitHub Actions, e cada pacote é instalado e iniciado no sistema ao qual se destina antes de ser publicado. Nunca baixe o Shroudly de nenhum outro lugar. Ninguém do projeto jamais vai pedir uma senha ou um token a você, nem que você execute um arquivo enviado por ele.

O APK para Android é sempre assinado com a mesma chave do projeto; a impressão digital dela está na seção Android, mais acima, e a [política de assinatura de código](https://github.com/umutxyp/Shroudly#code-signing-policy) explica como as versões são assinadas.

## Sobre o Shroudly

O Shroudly é feito pela **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), que cria software para comunidades online e mantém o núcleo desse software gratuito. Ele é desenvolvido por **[Umut Bayraktar](https://github.com/umutxyp)**. O código-fonte está sob a licença MIT.

O motor dele, `shroudly-core`, foi escrito do zero em C. Suas técnicas, reimplementadas de forma independente, se baseiam na pesquisa pública por trás do GoodbyeDPI e do zapret, e ele reconhece as páginas de bloqueio dos censores usando os dados abertos do [OONI](https://ooni.org/). A página do projeto fica em <https://codeshare.me/projects/shroudly>.

*Shroudly — Invisível. Imparável.*

## Siga o Shroudly

Notícias sobre bloqueios, novas versões e formas de passar, em primeira mão. Seguir e compartilhar é como o Shroudly chega a quem precisa, e não custa nada.

- **Umut Bayraktar, o desenvolvedor do Shroudly:** [Instagram](https://instagram.com/umutxyp) · [YouTube](https://youtube.com/@umutxyp) · [TikTok](https://tiktok.com/@umutxyp) · [X](https://x.com/devbayraktar) · [Telegram](https://t.me/umutxyp) · [GitHub](https://github.com/umutxyp) · [LinkedIn](https://linkedin.com/in/umutxyp) · [Facebook](https://facebook.com/umutxyp)
- **Codeshare, quem faz o Shroudly:** [Instagram](https://instagram.com/codeshareme) · [X](https://x.com/codeshareme) · [Discord](https://discord.gg/BhdgVfsFVC) · [LinkedIn](https://www.linkedin.com/company/codeshareme) · [Facebook](https://www.facebook.com/codeshareme) · [GitHub](https://github.com/codeshareme) · [codeshare.me](https://codeshare.me)
