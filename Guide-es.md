# Shroudly: guía de uso

**Shroudly** es una aplicación de escritorio gratuita y de código abierto para Windows, macOS y Linux que abre los sitios web y las aplicaciones bloqueados por la censura en internet. No es una VPN: no hay ningún servidor de por medio, ni cuenta, ni nada que configurar. Cuando cierras Shroudly, tu equipo queda exactamente como estaba.

## Qué hace Shroudly

La mayoría de los filtros de internet deciden qué bloquear leyendo el primer paquete de cada conexión. Ese paquete lleva el nombre del sitio que estás abriendo (el «SNI» de TLS o el «Host» de HTTP). Shroudly ejecuta un pequeño proxy en tu propio equipo y envía ese primer paquete de una forma que el filtro no puede leer, mientras que el sitio real lo recibe sin cambios. Además, muchos filtros responden a las consultas de nombres (DNS) con direcciones falsas; Shroudly resuelve los nombres mediante DNS cifrado, así que esas respuestas falsas ya no te llegan.

- **Tu tráfico sigue yendo directamente al sitio real.** Nada pasa por servidores ajenos, así que la velocidad no cambia.
- **Shroudly encuentra por sí solo lo que funciona.** Para cada sitio bloqueado, prueba sus técnicas una tras otra, usa la que funciona y la recuerda.
- **Shroudly arregla por sí solo lo que puede.** Cuando Shroudly ve qué está estorbando (Discord o Roblox bloqueados en tu red, un programa que se abrió sin pasar por él y se quedó atascado, un sitio que necesita el modo Avanzado), activa lo necesario y te lo dice en una línea. No tienes que buscar nada en los ajustes.
- **Las conexiones que no están bloqueadas pasan intactas.**
- **No cambia nada de forma permanente.** Mientras la protección está activa, Shroudly se configura como proxy del sistema; cuando la detienes, sales de Shroudly, cierras sesión o incluso si se cierra por un fallo, se restablece la configuración anterior.

## Qué no puede hacer

- **No oculta tu dirección.** Shroudly no es una VPN. Un servicio que rechaza por su cuenta a los usuarios de tu país (por sus propias normas o por sanciones) te seguirá rechazando. Shroudly te avisa cuando un sitio te rechaza por sí mismo, para que no sigas intentándolo.
- **No puede llegar a una dirección bloqueada por completo.** Si la red bloquea la propia dirección IP del sitio, y no su nombre, solo una VPN o un túnel similar consigue pasar.

## Descarga e instalación

Estos enlaces siempre descargan la versión más reciente:

| Sistema | Intel / AMD (x64) | ARM |
|----|----|----|
| **Windows 10 o posterior** | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-x64) | [Instalador (.exe)](https://shroudly.codeshare.me/dl/windows-arm64) |
| **macOS 12 o posterior** | [Mac con Intel (.dmg)](https://shroudly.codeshare.me/dl/macos-x64) | [Apple Silicon (.dmg)](https://shroudly.codeshare.me/dl/macos-arm64) |
| **Debian / Ubuntu / Mint** | [.deb](https://shroudly.codeshare.me/dl/linux-deb) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Arch / Manjaro** | [.pacman](https://shroudly.codeshare.me/dl/linux-pacman) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Fedora / openSUSE / RHEL** | [.rpm](https://shroudly.codeshare.me/dl/linux-rpm) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |
| **Cualquier Linux** | [AppImage](https://shroudly.codeshare.me/dl/linux-x64) | [AppImage](https://shroudly.codeshare.me/dl/linux-arm64) |

- **Windows:** ejecuta el instalador. Si Windows avisa de que la aplicación es de un editor desconocido, elige **Más información → Ejecutar de todas formas**.
- **macOS:** abre el `.dmg` y arrastra Shroudly a la carpeta Aplicaciones. Si macOS no lo abre, inténtalo una vez y luego ve a **Ajustes del Sistema → Privacidad y seguridad** y elige **Abrir igualmente**.
- **Debian / Ubuntu:** `sudo apt install ./Shroudly-*-Linux-amd64.deb`
- **Arch:** `sudo pacman -U Shroudly-*-Linux-x64.pacman`
- **Fedora / RHEL:** `sudo dnf install ./Shroudly-*-Linux-x86_64.rpm`
- **openSUSE:** `sudo zypper install ./Shroudly-*-Linux-x86_64.rpm`
- **AppImage:** `chmod +x Shroudly-*.AppImage` y después ejecútalo.

Linux necesita glibc 2.28 o posterior (Debian 10, Ubuntu 18.04, Fedora 29 o versiones posteriores). No hacen falta permisos de administrador, salvo para el modo Avanzado.

**Las actualizaciones se instalan solas.** Shroudly busca una nueva versión al iniciarse y cada media hora, la descarga en segundo plano y la instala la próxima vez que se reinicia. Si hay un juego o una llamada de Discord pasando por Shroudly, espera a que terminen.

## Primer inicio

1. Abre Shroudly y pulsa **Iniciar protección**.
2. Abre el sitio que estaba bloqueado. La primera vez, Shroudly puede tardar un momento en encontrar la técnica que necesita tu red; después, el sitio se abre al instante.
3. Si Shroudly muestra una línea corta sobre algo que activó o reinició, esa era la solución: no tienes que hacer nada más.
4. Para detener la protección, pulsa **Detener protección**. Todo vuelve a quedar como estaba.

Shroudly sigue funcionando en segundo plano cuando cierras su ventana, con un icono en el área de notificación (la barra de menús en macOS). Recuerda si dejaste la protección activada, así que vuelve en el mismo estado tras un reinicio. **Abrir al iniciar sesión** hace que se inicie junto con tu equipo.

## Los ajustes

- **Idioma:** la aplicación usa el idioma de tu sistema, y aquí puedes cambiarlo.
- **Modo automático:** encuentra por sí solo una técnica que funcione para cada sitio bloqueado. Déjalo activado. **Estrategia de evasión** es la técnica con la que empieza; rara vez necesitarás cambiarla.
- **DNS antienvenenamiento:** resuelve los nombres mediante DNS cifrado, para que las respuestas falsas de tu red no te lleguen. Déjalo activado.
- **Enrutamiento:** **Todos los sitios (recomendado)** hace pasar todos los sitios por Shroudly, de modo que un sitio bloqueado funciona sin que tengas que indicarlo antes; los sitios que no están bloqueados pasan intactos. **Solo los sitios de la lista** hace pasar por Shroudly únicamente los sitios de una lista; la lista se mantiene actualizada automáticamente y puedes escribir la tuya.
- **App de Discord** (Windows, macOS): la aplicación de Discord busca actualizaciones antes de abrirse, y esa comprobación ignora el proxy del sistema, así que en una red filtrada Discord puede quedarse atascado buscando actualizaciones («Checking for updates»). Este ajuste hace pasar Discord por Shroudly añadiendo una línea a su archivo de configuración; al desactivarlo, la línea se elimina. Shroudly lo activa por sí solo cuando Discord está bloqueado en tu red, y reinicia un Discord que se haya quedado atascado; si Discord ya funciona, no lo toca.
- **Juegos y apps (Roblox)** (Windows, macOS): algunos programas ignoran el proxy del sistema pero respetan la configuración `HTTPS_PROXY`, entre ellos Roblox, Roblox Studio y sus instaladores. Este ajuste los hace pasar por Shroudly. Shroudly lo activa por sí solo cuando Roblox está bloqueado en tu red, y vuelve a abrir a través de sí mismo Roblox Player o su instalador si alguno se abrió sin pasar por él. Shroudly nunca cierra Roblox Studio, porque puede tener trabajo sin guardar: si Shroudly te lo pide, guarda tu trabajo, cierra Studio y vuelve a abrirlo.
- **Modo Avanzado** (Windows x64, Linux): para redes que vigilan las conexiones completas, no solo su inicio. Trabaja directamente sobre los paquetes, así que también llega a los programas que ignoran cualquier configuración de proxy. Shroudly lo activa por sí solo cuando un sitio lo necesita y antes te explica por qué; permítelo cuando tu equipo pida permisos de administrador. Lo deshace todo cuando se desactiva o cuando sales de Shroudly.
- Un ajuste que desactivas tú mismo se queda desactivado durante dos semanas; después, Shroudly puede volver a activarlo si vuelve el mismo problema.
- **Probar un sitio:** escribe la dirección de un sitio; Shroudly prueba con él todas las técnicas y te dice qué lo bloquea, qué técnica funciona o si es el propio sitio el que te rechaza.
- **Instalar actualizaciones automáticamente**, **Mostrar notificaciones**, **Contarme en el total en vivo** (un recuento anónimo de las copias en ejecución; consulta Privacidad), **Minimizar a la bandeja** y **Mostrar icono en el área de notificación**: si el icono está oculto, vuelve a abrir Shroudly para que aparezca su ventana.
- **Salir de Shroudly:** detiene la protección y restablece todos los ajustes.

## Cuando algo no se abre

Sigue estos pasos en orden; la mayoría de los problemas se resuelven en alguno de ellos.

1. **Actualiza.** Compara la versión que aparece en la página **Acerca de** con la última versión publicada.
2. **Usa una sola herramienta a la vez.** Otras herramientas de evasión y las VPN (GoodbyeDPI, zapret, SplitWire, WARP, aplicaciones de VPN) modifican las mismas conexiones o el proxy del sistema. Cuando Shroudly detecta una, lo indica en **Registros**. Cierra las demás y vuelve a pulsar **Iniciar protección**.
3. **Deja la protección activada.** Cada vez que la detienes y la vuelves a iniciar, se interrumpen las aplicaciones conectadas.
4. **Deja que Shroudly termine.** Activa por sí solo lo necesario, también para Discord, Roblox y Roblox Studio, y te lo dice en una línea. Si tu equipo pide permiso para el **Modo Avanzado**, permítelo. Si Shroudly te pide que vuelvas a abrir Roblox Studio, guarda antes tu trabajo.
5. **Un programa ignora cualquier configuración de proxy:** activa el **Modo Avanzado** (Windows x64, Linux). Si los nombres que usa el programa también están bloqueados en el DNS, configura en tu sistema un DNS cifrado, por ejemplo `1.1.1.1` con DNS sobre HTTPS activado.
6. **Sigue sin funcionar:** usa **Probar un sitio**. Su respuesta te dice cuál es el problema.

## Qué significan los mensajes

| Mensaje | Significado |
|----|----|
| *bloqueado aquí, abierto con …* | El sitio está bloqueado en tu red y Shroudly encontró la técnica que lo abre. No tienes que hacer nada. |
| *Discord está bloqueado en esta red …* / *Roblox está bloqueado en esta red …* | Shroudly activó por sí solo lo que esa app necesita. No tienes que hacer nada. |
| *Roblox no lograba pasar …* | Shroudly reinició Roblox a través de sí mismo. Vuelve a unirte a tu partida. |
| *Roblox Studio se abrió antes de poder pasar por Shroudly …* | Guarda tu trabajo, cierra Roblox Studio y vuelve a abrirlo. |
| *… necesita el modo Avanzado en esta red …* | Permítelo cuando tu equipo te lo pida. |
| *no se abrió con ningún método* | Todas las técnicas fueron rechazadas. En redes que filtran tan a fondo, el **Modo Avanzado** suele ayudar. |
| *conecta y luego la red corta la conexión* | La red deja que la conexión empiece y luego la corta. El **Modo Avanzado** puede ayudar. Si está bloqueada la propia dirección del sitio, solo una VPN consigue pasar. |
| *no responde, mientras el resto del sitio funciona a través de Shroudly* | Una dirección de un sitio que por lo demás funciona (una API, un rastreador) no responde. No es un bloqueo; no tienes que hacer nada. |
| *el propio servidor rechazó la conexión* | Fue el sitio, y no la red, el que rechazó la conexión. No es un bloqueo. |
| *También en ejecución: …* | Otra herramienta de evasión o una VPN se está ejecutando al mismo tiempo. Cierra una de las dos. |
| *Otro programa cambió el proxy del sistema* | Una VPN u otra herramienta tomó el control del proxy del sistema. Ciérrala o pulsa el botón que vuelve a poner Shroudly como proxy del sistema. |
| *El DNS cifrado está bloqueado en esta red* | Shroudly sigue probando otras rutas por su cuenta; hasta que una funcione, algunos sitios pueden ir lentos. |

## Privacidad

Shroudly no recopila datos personales y no usa cuentas. Solo se comunica con:

- **El total en vivo**, solo si **Contarme en el total en vivo** está activado y solo mientras la protección está activa: un número aleatorio que cambia cada vez que se inicia la aplicación. No se guarda ninguna dirección ni ningún otro dato.
- **GitHub**, para las actualizaciones y para la lista de sitios bloqueados.
- **Resolutores de DNS cifrado** (como Cloudflare, Google y Quad9), para resolver nombres, mientras **DNS antienvenenamiento** está activado.
- **Los servidores de actualización de Discord**, solo con **App de Discord** activado, para preguntar exactamente lo mismo que preguntaría el propio Discord.
- **El propio sitio**, una sola vez, cuando usas **Probar un sitio** o cuando la conexión con un sitio se corta una y otra vez: una petición normal a su página principal, para ver si es el propio sitio el que te rechaza.
- **Discord o Roblox**, solo mientras la protección está activa y solo si esa app está instalada, como mucho una vez cada seis horas: una consulta de nombre y una conexión a su servidor, las mismas que hace la propia app, para saber si tu red los bloquea. No se envía nada sobre ti.

Qué técnica abrió cada sitio bloqueado se recuerda solo en tu equipo, durante un tiempo limitado, y nunca se envía a ninguna parte. La descripción completa, con enlaces a la política de privacidad de cada servicio, está en el [README](https://github.com/umutxyp/Shroudly#privacy).

## Informar de un problema

1. Asegúrate de tener la versión más reciente y de que no se esté ejecutando ninguna otra herramienta de evasión ni VPN.
2. Haz que ocurra el problema; luego abre **Registros** y copia todo desde el inicio de la sesión hasta después del problema.
3. Abre una incidencia (issue) en <https://github.com/umutxyp/Shroudly/issues/new>. Indica qué sitio o programa falla, tu sistema operativo y tu proveedor de internet, y pega el registro. El registro contiene los nombres de los sitios que abriste; borra los que no quieras compartir.

**Los problemas de seguridad** (cualquier cosa que pueda perjudicar a los usuarios) no deben comunicarse en público. Comunícalos de forma privada en <https://github.com/umutxyp/Shroudly/security/advisories/new>.

## Seguridad y fuentes oficiales

Shroudly solo se publica en la [página de Releases](https://github.com/umutxyp/Shroudly/releases) de este proyecto y en <https://shroudly.codeshare.me>. Cada versión se compila a partir del código fuente público mediante GitHub Actions, y cada paquete se instala y se inicia en el sistema al que está destinado antes de publicarse. Nunca descargues Shroudly de ningún otro lugar. Nadie del proyecto te pedirá nunca una contraseña ni un token, ni que ejecutes un archivo que te haya enviado.

## Acerca de Shroudly

Shroudly es obra de **[Codeshare](https://codeshare.me)** (Codeshare Technology Ltd), que crea software para comunidades en línea y mantiene gratuito su núcleo. Lo desarrolla **[Umut Bayraktar](https://github.com/umutxyp)**. El código fuente está bajo la licencia MIT.

Su motor, `shroudly-core`, está escrito desde cero en C. Sus técnicas, reimplementadas de forma independiente, se basan en la investigación pública que hay detrás de GoodbyeDPI y zapret, y reconoce las páginas de bloqueo de los censores gracias a los datos abiertos de [OONI](https://ooni.org/). La página del proyecto está en <https://codeshare.me/projects/shroudly>.

*Shroudly — Invisible. Imparable.*
