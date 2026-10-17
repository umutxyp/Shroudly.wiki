# Shroudly: guia de uso

O **Shroudly** é um aplicativo de desktop gratuito e de código aberto para Windows, macOS e Linux que abre sites e aplicativos bloqueados pela censura na internet. Ele não é uma VPN: não há nenhum servidor no meio, nenhuma conta e nada para configurar. Quando você fecha o Shroudly, seu computador fica exatamente como estava.

## O que o Shroudly faz

A maioria dos filtros de internet decide o que bloquear lendo o primeiro pacote de cada conexão. Esse pacote leva o nome do site que você está abrindo (o “SNI” do TLS ou o “Host” do HTTP). O Shroudly roda um pequeno proxy no seu próprio computador e envia esse primeiro pacote num formato que o filtro não consegue ler, enquanto o site real o recebe sem alteração. Muitos filtros também respondem às consultas de nomes (DNS) com endereços falsos; o Shroudly consulta os nomes por DNS criptografado, então essas respostas falsas não chegam mais até você.

- **Seu tráfego continua indo direto para o site real.** Nada passa por servidores de terceiros, então a velocidade continua a mesma.
- **O Shroudly descobre sozinho o que funciona.** Para cada site bloqueado, ele testa suas técnicas uma após a outra, usa a que funciona e se lembra dela.
- **O Shroudly resolve sozinho o que puder.** Quando o Shroudly percebe o que está atrapalhando (Discord ou Roblox bloqueado na sua rede, um programa que foi aberto sem passar por ele e ficou travado, um site que precisa do modo Avançado), ele ativa o que for preciso e avisa você em uma linha. Você não precisa procurar nada nos ajustes.
- **Conexões que não estão bloqueadas passam sem nenhuma alteração.**
- **Ele não muda nada de forma permanente.** Enquanto a proteção está ativa, o Shroudly aponta o proxy do sistema para si mesmo; quando você para a proteção, sai do Shroudly, encerra a sessão ou mesmo se ele travar, a configuração anterior é restaurada.

## O que o Shroudly não consegue fazer

- **Ele não esconde seu endereço.** O Shroudly não é uma VPN. Um serviço que recusa por conta própria usuários do seu país (por regras próprias ou por sanções) continua recusando você. O Shroudly avisa quando um site recusa você por conta própria, para que você não fique tentando à toa.
- **Ele não alcança um endereço bloqueado por completo.** Se a rede bloqueia o próprio endereço IP do site, e não o nome dele, só uma VPN ou um túnel parecido consegue passar.

## Download e instalação

Estes links sempre baixam a versão mais recente:

| Sistema | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 ou mais recente** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 ou mais recente** | [Mac Intel (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Qualquer Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** execute o instalador. Se o Windows avisar que o aplicativo é de um editor desconhecido, escolha **Mais informações → Executar assim mesmo**.
- **macOS:** abra o `.dmg` e arraste o Shroudly para a pasta Aplicativos. Se o macOS não deixar abrir, tente uma vez e depois vá em **Ajustes do Sistema → Privacidade e Segurança** e escolha **Abrir Mesmo Assim**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage` e depois execute o arquivo.

O Linux precisa da glibc 2.28 ou mais recente (Debian 10, Ubuntu 18.04, Fedora 29 ou posteriores). Não é necessária permissão de administrador, exceto para o modo Avançado.

**As atualizações se instalam sozinhas.** O Shroudly verifica se há uma versão nova ao iniciar e a cada meia hora, baixa a atualização em segundo plano e a instala na próxima vez que for reiniciado. Se um jogo ou uma chamada do Discord estiver passando pelo Shroudly, ele espera até que sejam encerrados.

## Primeiro uso

1. Abra o Shroudly e clique em **Iniciar proteção**.
2. Abra o site que estava bloqueado. Na primeira vez, o Shroudly pode levar um instante para encontrar a técnica de que a sua rede precisa; depois disso, o site abre na hora.
3. Se o Shroudly mostrar uma linha curta sobre algo que ele ativou ou reiniciou, essa foi a solução: não é preciso fazer mais nada.
4. Para parar, clique em **Parar proteção**. Tudo volta a ser como era.

O Shroudly continua rodando em segundo plano quando você fecha a janela dele, com um ícone na área de notificação (na barra de menus, no macOS). Ele lembra se você deixou a proteção ativada, então volta do mesmo jeito depois de uma reinicialização. Com **Abrir ao iniciar sessão**, ele é aberto junto com o seu computador.

## Os ajustes

- **Idioma:** o app segue o idioma do seu sistema, e você pode mudá-lo aqui.
- **Modo automático:** encontra sozinho uma técnica que funcione para cada site bloqueado. Deixe-o ativado. **Estratégia de evasão** é a técnica pela qual ele começa; raramente você vai precisar mudá-la.
- **DNS antienvenenamento:** consulta os nomes por DNS criptografado, para que as respostas falsas da sua rede não cheguem até você. Deixe-o ativado.
- **Roteamento:** **Todos os sites (recomendado)** faz todos os sites passarem pelo Shroudly, assim um site bloqueado funciona sem que você precise indicá-lo antes; os sites que não estão bloqueados passam sem alteração. **Apenas sites da lista** faz passar pelo Shroudly somente os sites de uma lista; a lista é mantida atualizada automaticamente, e você pode escrever a sua.
- **App do Discord** (Windows, macOS): o aplicativo do Discord procura atualizações antes de abrir, e essa verificação ignora o proxy do sistema; por isso, numa rede filtrada, o Discord pode ficar travado procurando atualizações (“Checking for updates”). Este ajuste faz o Discord passar pelo Shroudly adicionando uma linha ao arquivo de configurações do Discord; ao desativá-lo, a linha é removida. O Shroudly ativa esse ajuste sozinho quando o Discord está bloqueado na sua rede e reinicia um Discord que esteja travado; um Discord que já funciona fica como está.
- **Jogos e apps (Roblox)** (Windows, macOS): alguns programas ignoram o proxy do sistema, mas seguem a configuração `HTTPS_PROXY`; entre eles estão o Roblox, o Roblox Studio e os instaladores deles. Este ajuste faz esses programas passarem pelo Shroudly. O Shroudly ativa esse ajuste sozinho quando o Roblox está bloqueado na sua rede e abre de novo o Roblox Player ou o instalador, agora passando por ele, se algum deles tiver sido aberto por fora. O Shroudly nunca fecha o Roblox Studio, porque ele pode ter trabalho não salvo: se o Shroudly pedir, salve seu trabalho, feche o Studio e abra de novo.
- **Modo Avançado** (Windows x64, Linux): para redes que acompanham as conexões inteiras, e não só o começo delas. Ele trabalha diretamente nos pacotes, por isso alcança também programas que ignoram qualquer configuração de proxy. O Shroudly ativa esse modo sozinho quando um site precisa dele e antes explica por quê; permita quando o computador pedir permissão de administrador. Ele desfaz tudo quando é desativado ou quando você sai do Shroudly.
- Um ajuste que você mesmo desativa fica desligado por duas semanas; depois disso, o Shroudly pode ativá-lo de novo se o mesmo problema voltar.
- **Testar um site:** digite o endereço de um site; o Shroudly testa todas as técnicas nele e diz o que o bloqueia, qual técnica funciona ou se é o próprio site que está recusando você.
- **Instalar atualizações automaticamente**, **Mostrar notificações**, **Me incluir na contagem ao vivo** (uma contagem anônima das cópias em execução; veja Privacidade), **Minimizar para a bandeja** e **Mostrar ícone na área de notificação**: quando o ícone está oculto, abra o Shroudly de novo para ver a janela dele.
- **Sair do Shroudly:** para a proteção e restaura todas as configurações.

## Quando algo não abre

Siga estes passos na ordem; a maioria dos problemas se resolve em um deles.

1. **Atualize.** Compare a versão mostrada na página **Sobre** com a versão mais recente publicada.
2. **Use uma ferramenta de cada vez.** Outras ferramentas de contorno e VPNs (GoodbyeDPI, zapret, SplitWire, WARP, apps de VPN) alteram as mesmas conexões ou o proxy do sistema. O Shroudly avisa em **Registros** quando detecta uma delas. Feche as outras e clique em **Iniciar proteção** de novo.
3. **Deixe a proteção ativada.** Cada vez que você para e inicia a proteção, os apps conectados são interrompidos.
4. **Deixe o Shroudly terminar.** Ele ativa sozinho o que for preciso, inclusive para o Discord, o Roblox e o Roblox Studio, e avisa em uma linha. Se o computador pedir permissão para o **Modo Avançado**, permita. Se o Shroudly pedir para você reabrir o Roblox Studio, salve seu trabalho antes.
5. **Um programa ignora qualquer configuração de proxy:** ative o **Modo Avançado** (Windows x64, Linux). Se os nomes usados pelo programa também estiverem bloqueados no DNS, configure o DNS do seu sistema para um DNS criptografado, por exemplo `1.1.1.1` com DNS sobre HTTPS ativado.
6. **Ainda não funciona:** use **Testar um site**. A resposta dele diz qual é o problema.

## O que as mensagens significam

| Mensagem | Significado |
|----|----|
| *bloqueado aqui, aberto com …* | O site está bloqueado na sua rede e o Shroudly encontrou a técnica que o abre. Não é preciso fazer nada. |
| *O Discord está bloqueado nesta rede …* / *O Roblox está bloqueado nesta rede …* | O Shroudly ativou sozinho o que esse app precisa. Não é preciso fazer nada. |
| *O Roblox não estava conseguindo se conectar …* | O Shroudly reiniciou o Roblox, que agora passa por ele. Entre no jogo de novo. |
| *O Roblox Studio foi aberto cedo demais para passar pelo Shroudly …* | Salve seu trabalho, feche o Roblox Studio e abra de novo. |
| *… precisa do modo Avançado nesta rede …* | Permita quando o computador pedir. |
| *não abriu com nenhum método* | Todas as técnicas foram recusadas. Em redes que filtram tão a fundo, o **Modo Avançado** costuma ajudar. |
| *conecta e depois a rede corta* | A rede deixa a conexão começar e depois a interrompe. O **Modo Avançado** pode ajudar. Se o próprio endereço do site estiver bloqueado, só uma VPN consegue passar. |
| *não responde, enquanto o resto do site funciona através do Shroudly* | Um endereço de um site que, fora isso, funciona (uma API, um rastreador) não responde. Não é um bloqueio; não é preciso fazer nada. |
| *o próprio servidor recusou a conexão* | Foi o site, e não a rede, que recusou a conexão. Não é um bloqueio. |
| *Também em execução: …* | Outra ferramenta de contorno ou VPN está rodando ao mesmo tempo. Feche uma das duas. |
| *Outro programa alterou o proxy do sistema* | Uma VPN ou outra ferramenta assumiu o proxy do sistema. Feche-a ou clique no botão que coloca o Shroudly de volta como proxy do sistema. |
| *O DNS criptografado está bloqueado nesta rede* | O Shroudly continua tentando outros caminhos por conta própria; até que algum funcione, alguns sites podem ficar lentos. |

## Privacidade

O Shroudly não coleta dados pessoais e não tem contas. Ele só se comunica com:

- **A contagem ao vivo**, só se **Me incluir na contagem ao vivo** estiver ativado e só enquanto a proteção estiver ativa: um número aleatório que muda toda vez que o app é aberto. Nenhum endereço nem qualquer outro dado é armazenado.
- **GitHub**, para as atualizações e para a lista de sites bloqueados.
- **Resolvedores de DNS criptografado** (como Cloudflare, Google e Quad9), para consultar nomes, enquanto o **DNS antienvenenamento** estiver ativado.
- **Os servidores de atualização do Discord**, só com **App do Discord** ativado, pedindo exatamente o que o próprio Discord pediria.
- **O próprio site**, uma única vez, quando você usa **Testar um site** ou quando a conexão com um site é cortada repetidamente: uma requisição comum à página inicial dele, para ver se é o próprio site que está recusando você.
- **Discord ou Roblox**, só enquanto a proteção estiver ativa e só se o app estiver instalado, no máximo uma vez a cada seis horas: uma consulta de nome e uma conexão ao servidor deles, as mesmas que o próprio app faz, para saber se a sua rede os bloqueia. Nada sobre você é enviado.

A técnica que abriu cada site bloqueado fica guardada só no seu computador, por um tempo limitado, e nunca é enviada para lugar nenhum. A descrição completa, com links para a política de privacidade de cada serviço, está no [README](https://github.com/umutxyp/Shroudly#privacy).

## Como relatar um problema

1. Confira se você está com a versão mais recente e se nenhuma outra ferramenta de contorno ou VPN está rodando.
2. Faça o problema acontecer; depois abra **Registros** e copie tudo desde o início da sessão até depois do problema.
3. Abra uma issue em <https://github.com/umutxyp/Shroudly/issues/new>. Informe qual site ou programa está falhando, seu sistema operacional e seu provedor de internet, e cole o registro. O registro contém os nomes dos sites que você abriu; apague os que você não quiser compartilhar.

**Problemas de segurança** (qualquer coisa que possa prejudicar os usuários) não devem ser relatados publicamente. Relate-os de forma privada em <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Segurança e fontes oficiais

O Shroudly é publicado somente na [página de Releases](https://github.com/umutxyp/Shroudly/releases) deste projeto e em <https://shroudly.codeshare.me>. Cada versão é compilada a partir do código-fonte público pelo GitHub Actions, e cada pacote é instalado e iniciado no sistema ao qual se destina antes de ser publicado. Nunca baixe o Shroudly de nenhum outro lugar. Ninguém do projeto jamais vai pedir uma senha ou um token a você, nem que você execute um arquivo enviado por ele.

## Sobre o Shroudly

O Shroudly é feito pela **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), que cria software para comunidades online e mantém o núcleo desse software gratuito. Ele é desenvolvido por **[Umut Bayraktar](https://github.com/umutxyp)**. O código-fonte está sob a licença MIT.

O motor dele, `shroudly-core`, foi escrito do zero em C. Suas técnicas, reimplementadas de forma independente, se baseiam na pesquisa pública por trás do GoodbyeDPI e do zapret, e ele reconhece as páginas de bloqueio dos censores usando os dados abertos do [OONI](https://ooni.org/). A página do projeto fica em <https://codeshare.me/projects/shroudly>.

*Shroudly — Invisível. Imparável.*
