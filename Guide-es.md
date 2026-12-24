# Shroudly: guía de uso

**Shroudly** es una aplicación gratuita y de código abierto para Windows, macOS, Linux y Android que abre los sitios web y las aplicaciones bloqueados por la censura en internet. No es un servicio de VPN: nada pasa por un servidor de por medio, no hay cuenta ni nada que configurar. Cuando cierras Shroudly, tu equipo o tu teléfono queda exactamente como estaba.

![Shroudly](images/app-es.webp)

## Qué hace Shroudly

La mayoría de los filtros de internet deciden qué bloquear leyendo el primer paquete de cada conexión. Ese paquete lleva el nombre del sitio que estás abriendo (el «SNI» de TLS o el «Host» de HTTP). Shroudly ejecuta un pequeño proxy en tu propio equipo y envía ese primer paquete de una forma que el filtro no puede leer, mientras que el sitio real lo recibe sin cambios. Además, muchos filtros responden a las consultas de nombres (DNS) con direcciones falsas; Shroudly resuelve los nombres mediante DNS cifrado, así que esas respuestas falsas ya no te llegan.

- **Tu tráfico sigue yendo directamente al sitio real.** Nada pasa por servidores ajenos, así que la velocidad no cambia.
- **Shroudly encuentra por sí solo lo que funciona.** Para cada sitio bloqueado, prueba sus técnicas una tras otra, usa la que funciona y la recuerda.
- **Shroudly arregla por sí solo lo que puede.** Cuando Shroudly ve qué está estorbando (Discord o Roblox bloqueados en tu red, un programa que se abrió sin pasar por él y se quedó atascado, un sitio que necesita el modo Avanzado), activa lo necesario y te lo dice en una línea. No tienes que buscar nada en los ajustes.
- **Las conexiones que no están bloqueadas pasan intactas.**
- **No cambia nada de forma permanente.** Mientras la protección está activa, Shroudly se configura como proxy del sistema; cuando la detienes, sales de Shroudly, cierras sesión o incluso si se cierra por un fallo, se restablece la configuración anterior.
- **En Android, todas las apps pasan por él.** En el teléfono, Shroudly usa la función de VPN de Android, pero solo dentro del propio teléfono: los navegadores, Discord (también las llamadas de voz), Roblox y otros juegos pasan por el mismo motor, sin modos que activar y sin ningún servidor de por medio.

## Qué abre

Shroudly no está hecho para un solo sitio: supera el filtro mismo, así que todo lo que tu red bloquea por su nombre vuelve a abrirse, en el navegador y en las apps: YouTube, Instagram, X (Twitter), Facebook, TikTok, Reddit, Telegram, WhatsApp, Discord, Twitch, Wikipedia, Medium, Wattpad, BBC, Deutsche Welle, VOA, Roblox, League of Legends, VALORANT, GitHub y muchos más. Se usa en redes como las de Turquía, Irán, Rusia, Pakistán, Egipto, Indonesia, Vietnam, Bielorrusia, Asia Central y Oriente Medio, y en escuelas, oficinas y wifi públicas. Un servicio que rechaza tu país por sí mismo (no el filtro de tu red) lo sigue rechazando, y Shroudly te lo dice.

## Qué no puede hacer

- **No oculta tu dirección.** Shroudly no es una VPN. Un servicio que rechaza por su cuenta a los usuarios de tu país (por sus propias normas o por sanciones) te seguirá rechazando. Shroudly te avisa cuando un sitio te rechaza por sí mismo, para que no sigas intentándolo.
- **No puede llegar a una dirección bloqueada por completo.** Si la red bloquea la propia dirección IP del sitio, y no su nombre, solo una VPN o un túnel similar consigue pasar. Cuando una red bloquea las propias direcciones de los servidores de una aplicación, y no solo reconoce su tráfico, Shroudly te lo dice en una línea: entonces la salida es el ajuste de proxy de la propia aplicación o una VPN, porque Shroudly no es una VPN.
- **No puede devolver una conexión cortada.** Cuando solo funciona la red del propio país, Shroudly lo dice; [Apagones de internet: qué sigue funcionando](Shutdowns-es) explica qué puede seguir ayudando.

## Descarga e instalación

Estos enlaces siempre descargan la versión más reciente:

| Sistema | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 o posterior** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **Windows 10 / 11 (32-bit)** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-ia32) | |
| **Windows 7 / 8 / 8.1** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows7) (32/64-bit) | |
| **macOS 12 o posterior** | [Mac con Intel (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Cualquier Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Linux ARM 32-bit (armhf, Raspberry Pi OS 32-bit)** | | [AppImage](https://shroudly.codeshare.me/dl/linux-armv7l) · [.deb](https://shroudly.codeshare.me/dl/linux-armhf-deb) |
| **Android 8 o posterior** | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) | [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly) · [APK](https://shroudly.codeshare.me/dl/android) |
| **App Store** (iPhone, iPad: iOS 16+ · Mac: macOS 13+) | [App Store](https://apps.apple.com/app/id6830329471) | [App Store](https://apps.apple.com/app/id6830329471) |

- **Windows:** ejecuta el instalador. La primera vez, si Windows muestra *«Windows protegió su PC»*, elige **Más información → Ejecutar de todas formas**.
- **macOS:** abre el `.dmg` y arrastra Shroudly a la carpeta Aplicaciones. La primera vez, si macOS no lo abre, inténtalo una vez y luego ve a **Ajustes del Sistema → Privacidad y seguridad** y elige **Abrir igualmente**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage` y después ejecútalo.
- **Android:** consulta la sección Android más abajo.

Estos pasos de la primera instalación en Windows y macOS solo hacen falta una vez. Cómo se firman las versiones se explica en la [política de firma de código](https://github.com/umutxyp/Shroudly#code-signing-policy).

Linux necesita glibc 2.28 o posterior (Debian 10, Ubuntu 18.04, Fedora 29 o versiones posteriores). No hacen falta permisos de administrador, salvo para el modo Avanzado.

**Las actualizaciones se instalan solas.** Shroudly busca una nueva versión al iniciarse y cada media hora, la descarga en segundo plano y la instala la próxima vez que se reinicia. Si hay un juego o una llamada de Discord pasando por Shroudly, espera a que terminen.

### Android

Shroudly para Android necesita Android 8 o posterior y no requiere root. Un único APK de alrededor de 1 MB sirve para cualquier teléfono o tableta (ARM de 64 bits, ARM de 32 bits y x86_64). También está en [Google Play](https://play.google.com/store/apps/details?id=me.codeshare.shroudly), que la mantiene actualizada; [este enlace](https://shroudly.codeshare.me/dl/android) siempre da el APK más reciente.

1. Abre el enlace en tu teléfono y abre el archivo descargado `Shroudly-…-Android.apk`.
2. La primera vez, Android te pide que permitas instalar desde esta fuente (tu navegador). Permítelo una vez, vuelve atrás y toca **Instalar**.
3. Abre Shroudly y toca el botón grande **Iniciar**.
4. Android pregunta si Shroudly puede configurar una conexión VPN. Acéptalo: es la única forma en que Android deja que una app lleve las conexiones de otras apps. La VPN se queda en el teléfono; nada pasa por un servidor.

- **Todas las apps pasan por Shroudly:** navegadores, Discord (también las llamadas de voz), Roblox y otros juegos. No hay modos aparte; se usan las mismas técnicas automáticas y el mismo DNS cifrado que en el ordenador, y las consultas DNS sin cifrar que hacen las propias apps también se cifran.
- **Icono de Ajustes rápidos:** añade el icono de Shroudly al panel que despliegas desde la parte superior de la pantalla para activar y desactivar la protección sin abrir la app. Mantén pulsado el icono para abrir Shroudly. **Ajustes → Icono de Ajustes rápidos** lo añade por ti (con un toque en Android 13 y posteriores).
- **VPN siempre activada:** en los ajustes de VPN de Android, abre Shroudly y activa la VPN siempre activada; así la protección vuelve sola después de reiniciar el teléfono.
- **Ajustes** (el último icono del menú): **Idioma** (el del teléfono o cualquiera de los 31 de Shroudly), **Color de acento**, **Apps que no pasan por Shroudly** (o al revés: solo las apps que elijas pasan por Shroudly), **Icono de Ajustes rápidos**, **Iniciar al encender el teléfono**, **Contarme en el total en vivo** y **Bloquear anuncios y rastreadores**. El modo, la técnica (automática por defecto), el servidor DNS, QUIC e IPv6 y las apps de automatización están en **Avanzado**, que se abre solo cuando hay algo configurado ahí.
- **Solo proxy** (Ajustes → Avanzado → Modo): en lugar de la VPN, Shroudly funciona como proxy en `127.0.0.1:10808` (SOCKS5 y HTTP), así otra app de VPN puede seguir conectada. Solo pasan por Shroudly las apps configuradas para usarlo: pon el proxy de la red Wi-Fi en manual con el servidor `127.0.0.1` y el puerto `10808`, o usa el ajuste de proxy propio de una app. No se pide permiso de VPN.
- **Permitir apps de automatización** (Ajustes → Avanzado, desactivado por defecto): Tasker, MacroDroid y apps similares pueden activar y desactivar la protección, por ejemplo al abrir y cerrar un juego. Envían un broadcast al paquete `me.codeshare.shroudly` con la acción `me.codeshare.shroudly.action.START`, `STOP` o `TOGGLE`. Si Android no deja que la protección se inicie en segundo plano, una notificación la activa con un toque; con el uso de batería de Shroudly sin restricciones, se inicia sin tocar nada.
- **Te avisa cuando la protección se detiene:** si otra app de VPN o Android la desactiva, o un error la detiene, una notificación te lo dice, para que sepas que tus apps se están conectando directamente.
- **Actualizaciones:** el APK de GitHub te avisa una vez cuando sale una versión nueva. Toca **Descargar e instalar**: Shroudly la descarga, comprueba que está firmada con la clave del proyecto y Android te pide confirmar; la primera vez, Android te pide que permitas a Shroudly instalar apps. El SHA-256 del certificado es `23:AC:01:4B:72:26:34:3B:74:C7:C9:C0:A4:FD:6F:1D:ED:97:51:8A:3B:FD:35:BC:DE:65:B6:C1:EC:A8:BD:76`. Una copia de Google Play la actualiza Play.
- **Lo que no puede hacer en Android:** el modo Avanzado no está disponible (necesitaría root). Android solo permite una VPN a la vez, así que Shroudly y otra app de VPN no pueden estar activas al mismo tiempo. Con **Solo proxy** (ver arriba), Shroudly deja la VPN a la otra app.
- **Desde 2.6.52:** un widget para la pantalla de inicio y **Ayudar desde este dispositivo** en Ajustes: Shroudly ayuda a personas en países censurados mientras la protección está activa y el teléfono se carga con Wi-Fi.

### Android TV y Google TV

El mismo APK funciona en Android TV y Google TV (Android 8 o posterior, desde Shroudly 2.6.50) y cubre todas las apps del televisor: YouTube, navegadores, apps de streaming. Pasa el APK al televisor con una app de archivos o con «Send files to TV», ábrelo y permite la instalación; Shroudly aparece entonces en la fila de apps del televisor. Se usa con el mando: las flechas llevan un marco a **Iniciar** y OK activa la protección. Android pide una vez permiso para la VPN: pulsa abajo y luego ve a **OK**.

### iPhone, iPad, Mac y Apple TV

Shroudly funciona en iPhone y iPad (iOS 16 o posterior), en el Mac (macOS 13 o posterior) y en Apple TV (tvOS 17 o posterior). En iPhone, iPad y Mac, consíguelo en la **[App Store](https://apps.apple.com/app/id6830329471)**, que lo mantiene actualizado (Apple TV aún no está en la App Store). Sin la App Store, cada [versión](https://github.com/umutxyp/Shroudly/releases/latest) incluye `Shroudly-…-iOS.ipa` para iPhone y iPad: instálalo con **TrollStore** o fírmalo con una cuenta de desarrollador de Apple **de pago** (un Apple ID gratuito le quita el permiso de VPN).

1. Abre Shroudly y toca el botón grande (en Apple TV, púlsalo con el mando).
2. Permite la configuración de VPN que pide el sistema: la VPN se queda en el dispositivo y nada pasa por un servidor nuestro.

- **Todas las apps pasan por Shroudly**, con estadísticas en vivo en la pantalla principal.
- **Ajustes:** la técnica, el color de acento, QUIC e IPv6 desactivados, **Mantener la protección activa**, **Contarme en el total en vivo**, **Bloquear anuncios y rastreadores**, tu propio **servidor DNS** y **Tu propio servidor**.
- **Widgets** en la pantalla de inicio, la pantalla bloqueada y el escritorio del Mac, un interruptor en el **Centro de control** (iOS 18) y **Atajos** para iniciar y detener.
- **Acerca de → Ayudar desde este dispositivo:** mientras la app está abierta (en un Mac, mientras se ejecuta), Shroudly ayuda a personas en países censurados mediante Snowflake de Tor.
- **No es posible en dispositivos Apple:** el modo avanzado y enviar solo algunas apps por Shroudly.

## Primer inicio

1. Abre Shroudly y pulsa **Iniciar**.
2. Abre el sitio que estaba bloqueado. La primera vez, Shroudly puede tardar un momento en encontrar la técnica que necesita tu red; después, el sitio se abre al instante.
3. Si Shroudly muestra una línea corta sobre algo que activó o reinició, esa era la solución: no tienes que hacer nada más.
4. Para detener la protección, pulsa **Detener**. Todo vuelve a quedar como estaba.

Shroudly sigue funcionando en segundo plano cuando cierras su ventana, con un icono en el área de notificación (la barra de menús en macOS). Recuerda si dejaste la protección activada, así que vuelve en el mismo estado tras un reinicio. **Abrir al iniciar sesión** hace que se inicie junto con tu equipo.

## Los ajustes

Los ajustes tienen cuatro pestañas: **General**, **Conexión**, **Servidor y compartir** y **Programa**.

- **Idioma:** la aplicación usa el idioma de tu sistema, y aquí puedes cambiarlo.
- **Estrategia de evasión** (Conexión → Evasión de DPI): **Automática (recomendada)** encuentra por sí sola una técnica que funcione para cada sitio bloqueado; déjala así. Elegir una técnica fija la desactiva. La última, **Desactivado (solo DNS cifrado)**, deja cada conexión como la envió la app y solo cifra el DNS.
- **DNS antienvenenamiento:** resuelve los nombres mediante DNS cifrado, para que las respuestas falsas de tu red no te lleguen. Déjalo activado.
- **Servidor DNS:** **Automático** usa el DNS cifrado de Shroudly. Para usar un servidor propio, elige su tipo (DNS sobre HTTPS, DNS sobre TLS, DNS sobre TCP o DNS simple), escribe su dirección y pulsa **Usar**: Shroudly lo consulta una vez y muestra la respuesta. DNS sobre TCP ayuda donde una red bloquea o falsifica el puerto UDP 53. Si tu servidor deja de responder, responde el DNS cifrado de Shroudly hasta que vuelva. En Android está en Ajustes → Avanzado. Con **Solo este servidor** marcado, nunca se pregunta a otro: si tu servidor no responde, las consultas fallan hasta que responda (para probar un servidor, o cuando nadie más debe ver tus consultas).
- **Enrutamiento:** **Todos los sitios (recomendado)** hace pasar todos los sitios por Shroudly, de modo que un sitio bloqueado funciona sin que tengas que indicarlo antes; los sitios que no están bloqueados pasan intactos. **Solo los sitios de la lista** hace pasar por Shroudly únicamente los sitios de una lista; la lista se mantiene actualizada automáticamente y puedes escribir la tuya.
- **App de Discord** (Windows, macOS): la aplicación de Discord busca actualizaciones antes de abrirse, y esa comprobación ignora el proxy del sistema, así que en una red filtrada Discord puede quedarse atascado buscando actualizaciones («Checking for updates»). Este ajuste hace pasar Discord por Shroudly añadiendo una línea a su archivo de configuración; al desactivarlo, la línea se elimina. Shroudly lo activa por sí solo cuando Discord está bloqueado en tu red, y reinicia un Discord que se haya quedado atascado; si Discord ya funciona, no lo toca.
- **Juegos y apps (Roblox)** (Windows, macOS): algunos programas ignoran el proxy del sistema pero respetan la configuración `HTTPS_PROXY`, entre ellos Roblox, Roblox Studio y sus instaladores. Este ajuste los hace pasar por Shroudly. Shroudly lo activa por sí solo cuando Roblox está bloqueado en tu red, y vuelve a abrir a través de sí mismo Roblox Player o su instalador si alguno se abrió sin pasar por él. Shroudly nunca cierra Roblox Studio, porque puede tener trabajo sin guardar: si Shroudly te lo pide, guarda tu trabajo, cierra Studio y vuelve a abrirlo.
- Mientras **Juegos y apps (Roblox)** está activado, los enlaces de Roblox (los botones del sitio web que inician un juego o Roblox Studio, también a través de lanzadores como Bloxstrap) abren su programa a través de Shroudly, así que Roblox Studio abierto desde el sitio web también pasa por él; en Windows se dejan como estaban cuando se desactiva el modo o Shroudly se cierra o se desinstala. Los programas que nunca leen el proxy del sistema, como bots y herramientas de línea de comandos (también los de Node.js), pasan por Shroudly en este modo: reinicia los que ya estaban abiertos. En una red que falsifica las respuestas DNS, Shroudly activa este modo por sí solo.
- En Windows, la configuración que el modo Juegos y apps crea para los programas dura solo la sesión de Windows actual: desaparece al cerrar sesión o reiniciar, así que no queda nada en un equipo compartido (un cibercafé, un aula) ni en una imagen de disco.
- **Modo Avanzado** (Windows x64, Linux): para redes que vigilan las conexiones completas, no solo su inicio. Trabaja directamente sobre los paquetes, así que también llega a los programas que ignoran cualquier configuración de proxy. Shroudly lo activa por sí solo cuando un sitio lo necesita y antes te explica por qué; permítelo cuando tu equipo pida permisos de administrador. Lo deshace todo cuando se desactiva o cuando sales de Shroudly.
- El modo Avanzado no toca tu red local (el router, las impresoras, otros equipos cercanos). Shroudly no lo activa por sí solo mientras se está ejecutando el antitrampas de un juego (Vanguard, Easy Anti-Cheat, BattlEye, FACEIT y similares); aun así, puedes activarlo tú. Un anticheat solo cuenta mientras se juega a su juego: su servicio que sigue funcionando en segundo plano sin ningún juego abierto (el de Riot Vanguard, por ejemplo) no impide que Shroudly lo active.
- Un ajuste que desactivas tú mismo se queda desactivado durante dos semanas; después, Shroudly puede volver a activarlo si vuelve el mismo problema.
- **Probar un sitio:** escribe la dirección de un sitio; Shroudly prueba con él todas las técnicas y te dice qué lo bloquea, qué técnica funciona o si es el propio sitio el que te rechaza.
- **Instalar actualizaciones automáticamente**, **Mostrar notificaciones**, **Contarme en el total en vivo** (un recuento anónimo de las copias en ejecución; consulta Privacidad), **Minimizar a la bandeja** y **Mostrar icono en el área de notificación**: si el icono está oculto, vuelve a abrir Shroudly para que aparezca su ventana.
- **Bloquear anuncios y rastreadores** (desactivado por defecto): los nombres de una lista pública de anuncios y rastreadores ([StevenBlack/hosts](https://github.com/StevenBlack/hosts)) no reciben respuesta, en todas las apps que pasan por Shroudly. La lista se descarga a través de Shroudly y se actualiza cada semana. Si un sitio deja de funcionar, añádelo a **Sitios que nunca se bloquean**. El número de consultas bloqueadas aparece con las estadísticas; nada sobre ellas se registra ni se envía.
- **Tu propio servidor** (Servidor y compartir; en Android, Ajustes → Avanzado): todos los sitios pasan por un servidor que indicas, como enlace `socks5://`, `http://` o Shadowsocks `ss://`. Shroudly abre antes un sitio a través de él y dice por qué si no funciona; la ventana principal lo dice si deja de funcionar. En un apagón, un servidor dentro del país que todavía llega al mundo es una salida. El servidor ve qué sitios abres: usa solo uno de confianza. Las consultas DNS también pasan por él, así que tu proveedor no ve ninguna, y la ventana principal muestra la dirección que ven los sitios.
- **Compartir mi conexión** (Servidor y compartir, ordenador; desactivado hasta que lo actives): las personas a las que des el enlace usan tu internet a través de Shroudly, con **Tu propio servidor** o cualquier app de Shadowsocks, enseguida en la misma red y por internet donde tu router abra una entrada. Solo llegan a sitios, nunca a tu ordenador ni a tu red doméstica; lo que abren sale por tu conexión, así que da el enlace solo a personas de confianza. **Nuevo enlace** termina el enlace anterior al instante.
- **Compartir Shroudly** (Android, Acerca de; el APK de GitHub): envía la propia app a otro teléfono por Bluetooth, una app para compartir cerca o una mensajería, para cuando no se puede llegar a su página de descarga.
- **Ayudar a personas en países con censura** (Servidor y compartir): Mientras esto está activado, las personas de países que censuran internet usan un poco de la conexión de este ordenador para saltarse los bloqueos. Es seguro para ti: no pueden llegar a este ordenador ni a tu red, lo que abren sigue cifrado y los sitios que abren nunca ven tu dirección. No se registra nada, y tu conexión solo se usa mientras se ayuda a alguien. Cómo funciona: llegan a través de Snowflake, de la red Tor, así que lo que abren sale por los servidores de Tor, no por los tuyos.
- **Ayudar a personas en países con censura** (Android, iPhone, iPad: Acerca de): Las personas de países que censuran internet pueden usar un poco de la conexión de este teléfono para saltarse los bloqueos. En un teléfono lo hace una app gratuita creada para ello, y allí lo activas y desactivas: Conduit de Psiphon o el Kindness Mode de Orbot. Es seguro para ti: no pueden llegar a tu teléfono ni a tu red, y los sitios que abren nunca ven tu dirección.
- **Salir de Shroudly:** detiene la protección y restablece todos los ajustes.
- **En Android**, en **Ajustes**: **Contarme en el total en vivo** (ver Privacidad) y **Bloquear anuncios y rastreadores** (no en la copia de Google Play); el resto se explica en la sección de Android de arriba. La app sigue el idioma del teléfono (desde Android 13 también puedes elegir un idioma solo para Shroudly en los ajustes del sistema).

## Cuando algo no se abre

Sigue estos pasos en orden; la mayoría de los problemas se resuelven en alguno de ellos.

1. **Actualiza.** Compara la versión que aparece en la página **Acerca de** con la última versión publicada.
2. **Usa una sola herramienta a la vez.** Otras herramientas de evasión y las VPN (GoodbyeDPI, zapret, SplitWire, WARP, aplicaciones de VPN) modifican las mismas conexiones o el proxy del sistema. Cuando Shroudly detecta una, lo indica en **Registros**. Cierra las demás y vuelve a pulsar **Iniciar protección**.
3. **Deja la protección activada.** Cada vez que la detienes y la vuelves a iniciar, se interrumpen las aplicaciones conectadas.
4. **Deja que Shroudly termine.** Activa por sí solo lo necesario, también para Discord, Roblox y Roblox Studio, y te lo dice en una línea. Si tu equipo pide permiso para el **Modo Avanzado**, permítelo. Si Shroudly te pide que vuelvas a abrir Roblox Studio, guarda antes tu trabajo.
5. **Un programa ignora cualquier configuración de proxy:** activa el **Modo Avanzado** (Windows x64, Linux). Con **DNS antienvenenamiento** activado, el modo avanzado también responde con DNS cifrado a las consultas DNS de ese programa, así que también abren los nombres bloqueados en DNS. Desde la 2.6.16, Shroudly nota por sí mismo cuando tu red bloquea un programa así (por ejemplo, un bot de Discord) y activa el modo Avanzado para él, nombrando el programa en una línea.
6. **El sitio se abre en un navegador y en otro no:** ese navegador está rodeando a Shroudly, normalmente por un ajuste de proxy o VPN propio o por una extensión. Shroudly te dice en una línea qué navegador es; desactiva ese ajuste o esa extensión, o usa otro navegador. Si Firefox está configurado para no usar el proxy del sistema, Shroudly lo restablece en cuanto cierras Firefox.
7. **Sigue sin funcionar:** usa **Probar un sitio**. Su respuesta te dice cuál es el problema.

**En Android:**

- Comprueba que no haya otra app de VPN activada. Android permite una sola VPN a la vez, y al activar otra se detiene Shroudly. Para mantener otra app de VPN activada, elige **Solo proxy** en Ajustes → Modo.
- Si la protección se detuvo, una notificación te dice por qué. Abre Shroudly y toca **Iniciar protección**. Con la VPN siempre activada, vuelve sola después de un reinicio. Si el teléfono cerró Shroudly (por ejemplo, con la pantalla bloqueada), vuelve solo en cuanto hay red; solo se queda apagado si lo apagaste tú.
- Algunos teléfonos cierran las apps en segundo plano para ahorrar batería. Si la protección se detiene una y otra vez, deja que Shroudly funcione en segundo plano sin restricciones de batería (el nombre del ajuste cambia según el teléfono).
- Puede que tengas que cerrar y volver a abrir una app que ya estaba conectada antes de iniciar la protección.

## Qué significan los mensajes

| Mensaje | Significado |
|----|----|
| *bloqueado aquí, abierto con …* | El sitio está bloqueado en tu red y Shroudly encontró la técnica que lo abre. No tienes que hacer nada. |
| *… the browser refused the certificate the server sent after …* | Algunos servicios de protección delante de los sitios (DDoS-Guard, por ejemplo) leen mal una técnica y responden con un certificado que no es del sitio, y el navegador muestra un error de certificado. Shroudly ya ha pasado ese sitio a otra técnica: recarga la página una vez. |
| *Discord está bloqueado en esta red …* / *Roblox está bloqueado en esta red …* | Shroudly activó por sí solo lo que esa app necesita. No tienes que hacer nada. |
| *Roblox no lograba pasar …* | Shroudly reinició Roblox a través de sí mismo. Vuelve a unirte a tu partida. |
| *Roblox Studio se abrió antes de poder pasar por Shroudly …* | Guarda tu trabajo, cierra Roblox Studio y vuelve a abrirlo. |
| *… necesita el modo Avanzado en esta red …* | Permítelo cuando tu equipo te lo pida. |
| *no se abrió con ningún método* | Todas las técnicas fueron rechazadas. En redes que filtran tan a fondo, el **Modo Avanzado** suele ayudar. |
| *conecta y luego la red corta la conexión* | La red deja que la conexión empiece y luego la corta. El **Modo Avanzado** puede ayudar. Si está bloqueada la propia dirección del sitio, solo una VPN consigue pasar. |
| *Los servidores de … no responden en absoluto en esta red* | La red bloquea los servidores de ese servicio por su dirección (en algunas redes, los de Roblox). Ninguna técnica en tu equipo puede sortear eso; solo una VPN. |
| *no responde, mientras el resto del sitio funciona a través de Shroudly* | Una dirección de un sitio que por lo demás funciona (una API, un rastreador) no responde. No es un bloqueo; no tienes que hacer nada. |
| *el propio servidor rechazó la conexión* | Fue el sitio, y no la red, el que rechazó la conexión. No es un bloqueo. |
| *También en ejecución: …* | Otra herramienta de evasión o una VPN se está ejecutando al mismo tiempo. Cierra una de las dos. |
| *Otro programa cambió el proxy del sistema* | Una VPN u otra herramienta tomó el control del proxy del sistema. Ciérrala o pulsa el botón que vuelve a poner Shroudly como proxy del sistema. |
| *El DNS cifrado está bloqueado en esta red* | Shroudly sigue probando otras rutas por su cuenta; hasta que una funcione, algunos sitios pueden ir lentos. |
| *Tu servidor DNS … no responde …* | El servidor DNS que elegiste en Ajustes no responde; mientras tanto responde el DNS cifrado de Shroudly. Revisa su dirección o vuelve a poner **Servidor DNS** en **Automático**. |
| *… donde no hay nada en marcha* | Una herramienta de proxy que ya no está en marcha (ByeDPI, una VPN antigua) dejó un ajuste que apunta a ella. Shroudly arregla lo que puede por sí solo (aparta los archivos de Discord Drover y reinicia Discord); para otro programa, quita el proxy de sus ajustes o vuelve a iniciar esa herramienta. Si Shroudly ofrece quitar el proxy WinHTTP de Windows, acéptalo. |
| *… no pasa por Shroudly: un ajuste de proxy o VPN propio, o una extensión, se interpone …* | Ese navegador está rodeando a Shroudly. Desactiva su propio ajuste de proxy o VPN, o la extensión, o usa otro navegador. |
| *Firefox está configurado para no usar el proxy del sistema, así que no pasa por Shroudly …* | Cierra Firefox; Shroudly vuelve a configurarlo para usar el proxy del sistema. Un proxy que hayas escrito tú nunca se cambia. |
| *Android desactivó la protección, normalmente porque se activó otra app de VPN* (Android) | Desactiva la otra app de VPN, luego abre Shroudly y toca **Iniciar protección**. |
| *La protección se detuvo por un error, así que tus apps se conectan ahora directamente …* (Android) | Abre Shroudly y vuelve a tocar **Iniciar protección**. Mientras tanto, tus apps se conectan directamente. |
| *Proxy abandonado en los ajustes de Wi-Fi* (Android) | El proxy de tu red Wi-Fi apunta a una app que ya no está en marcha. En los ajustes de Wi-Fi, abre la red y pon el proxy en Ninguno. |

## Privacidad

Shroudly no recopila datos personales y no usa cuentas. Solo se comunica con:

- **El total en vivo**, solo si **Contarme en el total en vivo** está activado y solo mientras la protección está activa: un número aleatorio que cambia cada vez que se inicia la protección (en Ajustes, en el ordenador y en Android). No se guarda ninguna dirección ni ningún otro dato. El mapa de la app sale de este recuento: cuántas apps están abiertas ahora mismo en cada país y ciudad. El país y la ciudad aproximada solo están en la memoria de nuestro servidor mientras se cuenta la app, sin dirección, y una ciudad muestra un número solo a partir de tres apps abiertas.
- **GitHub**, para las actualizaciones y para la lista de sitios bloqueados. Con **Bloquear anuncios y rastreadores** activado, también la lista de anuncios y rastreadores, una vez por semana.
- **Resolutores de DNS cifrado** (como Cloudflare, Google y Quad9), para resolver nombres, mientras **DNS antienvenenamiento** está activado. O el servidor que elegiste en **Servidor DNS**. Al DNS propio de tu sistema solo se le pregunta por un nombre que estos no conocen (por ejemplo, uno de una intranet). También se le pregunta por un sitio cuyas direcciones del DNS cifrado no llegan a ninguna parte, porque su caché dentro de tu país puede funcionar; nunca con **Solo este servidor**.
- **Los servidores de actualización de Discord**, solo con **App de Discord** activado, para preguntar exactamente lo mismo que preguntaría el propio Discord.
- **El propio sitio**, una sola vez, cuando usas **Probar un sitio** o cuando la conexión con un sitio se corta una y otra vez: una petición normal a su página principal, para ver si es el propio sitio el que te rechaza.
- **Discord o Roblox**, solo mientras la protección está activa y solo si esa app está instalada, como mucho una vez cada seis horas: una consulta de nombre y una conexión a su servidor, las mismas que hace la propia app, para saber si tu red los bloquea. No se envía nada sobre ti.
- **Tu propio servidor**, si configuraste uno: todos los sitios pasan por ese servidor, así que ve qué sitios abres (lo que lees en ellos sigue cifrado).
- **Tu router**, solo mientras **Compartir mi conexión** está activado: se le pide (UPnP) que reenvíe un puerto a tu ordenador, y que deje de hacerlo al terminar. Shroudly no guarda registro de las personas que se conectan ni de lo que abren, solo cuántas están conectadas ahora.

Qué técnica abrió cada sitio bloqueado se recuerda solo en tu equipo, durante un tiempo limitado, y nunca se envía a ninguna parte. La descripción completa, con enlaces a la política de privacidad de cada servicio, está en el [README](https://github.com/umutxyp/Shroudly#privacy).

**La app de Android** tampoco recopila nada. Se cuenta en el mismo total en vivo exactamente de la misma manera (solo mientras la protección está activa, a través de la conexión protegida; se desactiva en Ajustes → **Contarme en el total en vivo**), y aparte de eso solo se comunica con los sitios y las apps que usas, con los resolutores de DNS cifrado y, como mucho una vez cada seis horas, con GitHub, para ver si hay una versión nueva (en la versión instalada desde el APK; nunca descarga ni instala nada por sí sola). No se hace copia de seguridad de ninguno de sus datos ni pasan a otro dispositivo, porque sus datos incluyen qué sitios bloqueados se abrieron. Con **Bloquear anuncios y rastreadores** activado, también descarga de GitHub la lista de anuncios y rastreadores una vez por semana.

**La app del App Store** (iPhone, iPad, Mac, Apple TV) tampoco recopila nada. Se cuenta igual cuando **Contarme en el total en vivo** está activado, descarga la lista de anuncios una vez por semana solo con **Bloquear anuncios y rastreadores** activado y se conecta a Snowflake de Tor solo con **Ayudar desde este dispositivo** activado. La política completa: [codeshare.me/projects/shroudly/privacy](https://codeshare.me/projects/shroudly/privacy).

## Informar de un problema

1. Asegúrate de tener la versión más reciente y de que no se esté ejecutando ninguna otra herramienta de evasión ni VPN.
2. Haz que el problema ocurra, luego abre **Registros** y pulsa **Copiar registros** (también está en el menú del icono del área de notificaciones): tu versión, tu sistema y la parte más reciente del registro van al portapapeles, lo bastante cortos para un solo mensaje. **Guardar registros** guarda el registro completo como archivo de texto en tu carpeta Descargas, para adjuntarlo a un issue. En Android, abre **Acerca de** y toca **Compartir registros**. Nada se envía a ningún sitio por sí solo.
3. Abre una incidencia (issue) en <https://github.com/umutxyp/Shroudly/issues/new>. Indica qué sitio o programa falla, tu sistema operativo y tu proveedor de internet, y pega el registro. El registro contiene los nombres de los sitios que abriste; borra los que no quieras compartir.

**Los problemas de seguridad** (cualquier cosa que pueda perjudicar a los usuarios) no deben comunicarse en público. Comunícalos de forma privada en <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Seguridad y fuentes oficiales

Shroudly solo se publica en la [página de Releases](https://github.com/umutxyp/Shroudly/releases) de este proyecto y en <https://codeshare.me/projects/shroudly>. Cada versión se compila a partir del código fuente público mediante GitHub Actions, y cada paquete se instala y se inicia en el sistema al que está destinado antes de publicarse. Nunca descargues Shroudly de ningún otro lugar. Nadie del proyecto te pedirá nunca una contraseña ni un token, ni que ejecutes un archivo que te haya enviado.

El APK de Android siempre se firma con la misma clave del proyecto; su huella está más arriba, en la sección Android, y la [política de firma de código](https://github.com/umutxyp/Shroudly#code-signing-policy) explica cómo se firman las versiones.

## Acerca de Shroudly

Shroudly es obra de **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), que crea software para comunidades en línea y mantiene gratuito su núcleo. Lo desarrolla **[Umut Bayraktar](https://github.com/umutxyp)**. El código fuente está bajo la licencia MIT.

Su motor, `shroudly-core`, está escrito desde cero en C. Sus técnicas, reimplementadas de forma independiente, se basan en la investigación pública que hay detrás de GoodbyeDPI y zapret, y reconoce las páginas de bloqueo de los censores gracias a los datos abiertos de [OONI](https://ooni.org/). La página del proyecto está en <https://codeshare.me/projects/shroudly>.

*Shroudly — Invisible. Imparable.*

## Sigue a Shroudly

Noticias sobre bloqueos, nuevas versiones y formas de pasar, antes que nadie. Seguir y compartir es como Shroudly llega a quien lo necesita, y no cuesta nada.

- **Umut Bayraktar, el desarrollador de Shroudly:** [Instagram](https://instagram.com/umutxyp) · [YouTube](https://youtube.com/@umutxyp) · [TikTok](https://tiktok.com/@umutxyp) · [X](https://x.com/devbayraktar) · [Telegram](https://t.me/umutxyp) · [GitHub](https://github.com/umutxyp) · [LinkedIn](https://linkedin.com/in/umutxyp) · [Facebook](https://facebook.com/umutxyp)
- **Codeshare, quienes hacen Shroudly:** [Instagram](https://instagram.com/codeshareme) · [X](https://x.com/codeshareme) · [Discord](https://discord.gg/BhdgVfsFVC) · [LinkedIn](https://www.linkedin.com/company/codeshareme) · [Facebook](https://www.facebook.com/codeshareme) · [GitHub](https://github.com/codeshareme) · [codeshare.me](https://codeshare.me)
