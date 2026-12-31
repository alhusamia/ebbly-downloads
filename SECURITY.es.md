[English](SECURITY.md) · [Português](SECURITY.pt-BR.md) · **Español** · [Français](SECURITY.fr.md) · [Deutsch](SECURITY.de.md) · [العربية](SECURITY.ar.md)

# Política de Seguridad

Ebbly es una app gratuita para macOS. Se ejecuta con tu cuenta de
usuario normal. Para las pocas tareas que requieren un administrador, usa un asistente con
privilegios que apruebas una sola vez. No recoge ningún dato sobre ti. Este documento explica
exactamente qué toca Ebbly en tu Mac y cómo informar de un problema.

## Informar de una vulnerabilidad

Usa el informe privado de vulnerabilidades de GitHub:
[informar de una vulnerabilidad](https://github.com/alhusamia/ebbly-downloads/security/advisories/new).
Incluye los detalles y los pasos para reproducirla. Por
favor, no abras una incidencia pública para un informe de seguridad. Recibirás un acuse de recibo
en unos días.

Qué cuenta como vulnerabilidad: cualquier fallo que permita a otro programa hacer que el
asistente haga lo que tú no pediste, que permita a Ebbly eliminar o cambiar algo que no
debería, o que permita instalar una actualización sin la firma de la versión.

## Versiones compatibles

Las correcciones de seguridad solo entran en la última versión. Actualiza siempre a la versión
más reciente desde [Releases](https://github.com/alhusamia/ebbly-downloads/releases/latest),
con **Buscar actualizaciones…**.

## Qué hace Ebbly en tu Mac

### Red

Ebbly hace conexiones de red para las actualizaciones. Cuando eliges **Buscar
actualizaciones…** (o **Comprobar ahora** en Ajustes) y, si activaste **Buscar actualizaciones
automáticamente**, aproximadamente una vez al día mientras está abierto, lee el feed de
actualizaciones alojado junto con las versiones en GitHub (`appcast.xml`). Si aceptas una
actualización, descarga la nueva versión de GitHub Releases. No se envía nada sobre ti, y el
perfil de sistema opcional de Sparkle no está activado.

El módulo Actualizaciones viene desactivado y no contacta con nada mientras lo esté. Una vez activado, contacta con la dirección de actualización de cada app instalada (un feed de Sparkle o un archivo de actualización de Electron), con `itunes.apple.com` para las apps de la App Store (solo el identificador de la app y la región de tu Mac) y, mediante `brew`, con Homebrew. Solo HTTPS, sin cookies, sin la lista de tus apps. Solo instala una actualización de Sparkle cuya firma del desarrollador, firma de código y requisito de firma se comprueban, como describe la [Política de Privacidad](PRIVACY.es.md).

No hay análisis de uso, ni telemetría, ni informes de fallos. Los detalles están en la
[Política de Privacidad](PRIVACY.es.md).

### Dónde se guardan tus datos

Todo se queda en tu Mac. Los archivos de Ebbly están en
`~/Library/Application Support/Ebbly/`, `~/Library/Logs/Ebbly/`, el archivo de
preferencias `~/Library/Preferences/com.alhusamia.ebbly.app.plist` y, para lo que escribe el asistente,
`/Library/Application Support/Ebbly/`. La [Política de Privacidad](PRIVACY.es.md) enumera cada
archivo. Nada de esto se sube a ningún sitio.

### Qué elimina Ebbly

| Qué | Dónde | Lo hace |
|---|---|---|
| Cachés de apps que están cerradas | La carpeta de caché del sistema de cada usuario (`/var/folders/…/C`), salvo las de Apple. Las carpetas `Cache`, `Code Cache`, `GPUCache`, `DawnCache`, `DawnGraphiteCache`, `DawnWebGPUCache`, `GrShaderCache`, `ShaderCache` y `CachedData` dentro de un perfil de Chromium o Electron en `~/Library/Application Support`. | La app, como tú |
| Informes de diagnóstico y de fallos con más de 7 días | `/Library/Logs/DiagnosticReports` y `~/Library/Logs/DiagnosticReports`. Se omite un archivo que no puedes eliminar. | La app, como tú |
| Recursos del sistema sin usar, modelos de Apple Intelligence liberados, archivos que las apps marcaron como purgables | El propio servicio de purga de macOS (CacheDelete). Ebbly se lo pide en un proceso hijo de corta duración, así que un fallo ahí no puede tumbar la app. | macOS |
| Copias locales de archivos de la nube | Una carpeta de la nube cada vez (`~/Library/CloudStorage/…` o iCloud Drive). Solo archivos que están subidos y no tienen conflicto. Los archivos se quedan en la nube. | La app, como tú |
| Historial de versiones de documentos | `/System/Volumes/Data/.DocumentRevisions-V100` | El asistente |
| Versiones anteriores de los documentos que eliges | Mediante el servicio de versiones de macOS, un documento cada vez, solo en tu carpeta de inicio y nunca en iCloud Drive. Se comprueba de nuevo justo antes: mismo archivo, mismas versiones. El documento se queda. No se puede deshacer. | La app, como tú |
| Archivos sobrantes de actualización de macOS | `/System/Volumes/Data/macOS Install Data`, solo si es anterior al sistema instalado. La carpeta `Locked Files` se queda. | El asistente |
| Descargas sin terminar de fondos de pantalla y salvapantallas | Archivos `CFNetworkDownload_*.tmp` directamente en `/private/var/folders/*/*/T/com.apple.idleassetsd` que no han cambiado en 3 días. Solo archivos normales: los enlaces y las subcarpetas se rechazan. | El asistente |
| Copias que macOS hizo de una app al comprobarla | `/var/folders/…/X/<app>.code_sign_clone`, solo cuando ocupa espacio propio (el de una versión anterior), con la app cerrada y nada ejecutándose desde ella. | La app, como tú |
| El registro del sistema | `/private/var/db/diagnostics` y `/private/var/db/uuidtext`, con `log erase --all` y `log erase --uuidtext` de Apple. | El asistente |
| Los símbolos para informes de fallos | Todo lo que hay en `/System/Library/Caches/com.apple.coresymbolicationd`, la carpeta se queda; después se detiene `coresymbolicationd` para que vuelva el espacio. macOS vuelve a crear la caché. | El asistente |
| La Papelera | Todo lo que hay en `~/.Trash`. Un ítem bloqueado o de otra cuenta se queda. | La app, como tú |
| Instantáneas locales de Time Machine | `tmutil deletelocalsnapshots <fecha>`, una fecha cada vez: todas menos la más reciente y la más reciente de una copia. Nunca durante una copia. | La app, como tú |
| Copias en un disco de copia de Time Machine | `tmutil delete`, las que elijas, nunca la más reciente, en un disco conectado que usa Time Machine. Nunca durante una copia. | El asistente |
| Volúmenes de Docker que ningún contenedor usa | `docker volume rm <nombre>`, los que elijas, uno cada vez, solo en un Docker que ya se ejecuta en este Mac. Se comprueban de nuevo justo antes: mismo nombre, misma fecha de creación, aún sin uso. Nunca `prune`, nunca forzado. No se puede deshacer. | Docker |

Lo que esta sección enumera se elimina de forma definitiva. Algunas páginas mueven a la Papelera lo que eliges, de donde puedes recuperarlo: Archivos grandes y antiguos, Archivos duplicados, Fotos (las imágenes de tus carpetas; las fotos y vídeos de la fototeca van a Eliminados, en Fotos), Desinstalador, Actualizaciones (la versión anterior de una app), Análisis de malware y, en Datos del sistema, los modelos de IA, el SDK de Android, las copias de seguridad de iPhone y iPad, los adjuntos de Mail, las actualizaciones de iPhone y iPad, los vídeos antiguos de fondo de pantalla y los navegadores de pruebas de Tú eliges, en Herramientas de IA. Las cachés, los recursos del sistema y los archivos purgables se vuelven a
crear o a descargar cuando hacen falta, y las copias de la nube se vuelven a descargar cuando
abres el archivo. Los informes, el historial de versiones, los restos de actualizaciones, el registro del
sistema, los ítems de la Papelera, las instantáneas y las copias de Time Machine no se recuperan. Todos estos piden confirmación antes, salvo el botón **Liberar** de las cachés de una
sola app.

### Qué cambia Ebbly (Debloat)

Cada cambio se anota primero en un diario, para poder deshacerlo con **Volver a activar todo** o
volviendo a activar la función.

| Interruptor | Qué cambia | Lo hace |
|---|---|---|
| Anuncios personalizados | `com.apple.AdLib`, clave `allowApplePersonalizedAdvertising` | La app, como tú |
| Mejorar Siri y Dictado | `com.apple.assistant.support`, clave `Siri Data Sharing Opt-In Status` | La app, como tú |
| Aviso de informe de fallos | Una anulación de launchd para `com.apple.DiagnosticsReporter` y `com.apple.ReportGPURestart` | La app, como tú |
| Compartir análisis con Apple (versiones finales de macOS) | `/Library/Application Support/CrashReporter/DiagnosticMessagesHistory.plist`, claves `AutoSubmit` y `ThirdPartyDataSubmit` | El asistente |
| Siri AI, Inteligencia visual | Anulaciones de feature flags en `/Library/Preferences/FeatureFlags/Domain/` | El asistente |
| Rastreo de bloqueos (tailspin) | `tailspin disable`, y `tailspin enable` para deshacerlo | El asistente |
| Las políticas (seis; siete en macOS 26 y en una beta de macOS) | Un perfil de configuración, `com.alhusamia.ebbly.policies` (ver abajo) | Tú lo apruebas en Ajustes del Sistema |

Estos cambios se quedan donde están si eliminas la app sin volver a activar las funciones.

### Apple Intelligence

El interruptor **Apple Intelligence** cambia la clave `Session Language` de
`com.apple.assistant.backedup`, que es el idioma de Siri. Al desactivarlo, Siri recibe un idioma
distinto al del sistema, y tu voz de Siri (`Output Voice`) se deja como está. Ebbly guarda
ambos en `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` y los
restaura cuando vuelves a activar Apple Intelligence, o si el cambio no surte efecto. Si macOS
conserva los modelos después de desactivarlo, Ebbly puede poner el idioma de Siri igual que el
del sistema y luego volver a cambiarlo, lo que tarda alrededor de un minuto, para que macOS los
libere. Con la sincronización de Siri con iCloud activada, estos cambios también llegan a tus
otros dispositivos de la misma cuenta de Apple. Ebbly no puede desactivar esa sincronización.
Te dice dónde hacerlo.

### Permisos

macOS gestiona cada solicitud, así que Ebbly nunca ve tu contraseña.

| Permiso | Dónde | Para qué lo usa Ebbly |
|---|---|---|
| Acceso total al disco | Ajustes del Sistema > Privacidad y seguridad | Medir las carpetas que macOS protege y leer el estado de Apple Intelligence, y leer los archivos que revisa el Análisis de malware, y reducir el índice de Mail, y leer el historial y las cookies de los navegadores y las bases de datos de permisos, y enumerar las copias de seguridad de iPhone y iPad y los adjuntos de Mail |
| Asistente de Ebbly | Ajustes del Sistema > General > Ítems de inicio y extensiones | Las operaciones de más abajo |
| Perfil de configuración | Ajustes del Sistema > General > Gestión de dispositivos | Solo cuando desactivas una política de Debloat |
| Notificaciones | macOS lo pide | Avisarte de que algo ha terminado |

### Análisis de malware

El Análisis de malware lee las reglas XProtect de Apple, en `/private/var/protected/xprotect/XProtect.bundle` o en `/Library/Apple/System/Library/CoreServices/XProtect.bundle`, y nunca las cambia. Con libyara (BSD de 3 cláusulas, mira el [NOTICE](NOTICE)) las compara con los archivos de los lugares que revisa, en un proceso aparte, `MacSpaceCli yara-scan`: la app le envía los archivos de reglas y una lista de archivos, y él responde con las coincidencias. Los archivos son una entrada no fiable, así que un fallo o un tiempo agotado ahí termina solo ese proceso y cuenta como un análisis fallido, nunca como "sin coincidencias". El proceso abre cada archivo sin seguir enlaces (`O_NOFOLLOW`), lee solo archivos normales, omite los de más de 100 MB y los que no están en este Mac, y nunca ejecuta, abre en una app ni cambia un archivo. Ni el proceso ni el módulo hacen conexiones de red. Durante un análisis, la app guarda una copia de los archivos de reglas en `~/Library/Caches/com.alhusamia.ebbly.malwarescan/rules/`, que borra después, para que un análisis nunca mezcle dos versiones de las reglas. Todo se ejecuta con tu cuenta de usuario, no con el asistente. **Mover a la Papelera** mueve una coincidencia a la Papelera, como tú, solo después de que confirmes y de comprobar el archivo otra vez: una app se mueve entera después de cerrarse (nunca a la fuerza), y un elemento en segundo plano (uno de tus agentes en segundo plano) se desactiva antes. Lo que solo root puede mover queda marcado y se deja en paz.

La **Protección en tiempo real** está desactivada por defecto. Con ella activada, Ebbly abierto (también en la barra de menús) y el acceso total al disco concedido, el módulo abre un `FSEventStream` (una API pública de macOS, eventos por archivo) en `~/Downloads`, `~/Desktop`, `/Applications` y `~/Applications`. Nada consulta las carpetas cada cierto tiempo, y no funciona con Ebbly cerrado. Un archivo nuevo o modificado entra en la cola solo por su nombre y se revisa cuando su tamaño y su fecha llevan 5 segundos sin cambiar (las descargas parciales esperan a que se les cambie el nombre y se descartan tras una hora sin cambios); dentro de una app solo se revisan los archivos ejecutables, y una carpeta movida allí se recorre entera, salvo las carpetas llamadas `.git`, `node_modules`, `.build`, `DerivedData`, `Pods` y `.venv`, que solo lee un análisis. La cola va al mismo proceso `MacSpaceCli yara-scan` cada 15 segundos, y solo cuando hay algo en ella, con los mismos límites, una copia de las reglas hecha de la misma forma y las mismas normas sobre enlaces y marcadores que un análisis. Una coincidencia aparece con **Mover a la Papelera** y una notificación y nunca se mueve automáticamente. Ebbly no puede impedir que se abra un archivo: eso exige una extensión de seguridad de endpoint que Ebbly no tiene, y el XProtect del propio macOS ya lo hace la primera vez que se abre un archivo descargado. Si la app y el módulo dejan de programarla durante 30 minutos (el módulo está desactivado), el observador se detiene en el siguiente evento de archivo. No hace conexiones de red.

### Actividad de red

Actividad de red ejecuta `/usr/bin/nettop`, una herramienta que incluye macOS, con tu cuenta de usuario y argumentos fijos (`-n -x -J state,bytes_in,bytes_out`, con `-L 1` para una lectura y `-L 0 -s 2` durante la grabación), y lee el texto que escribe. No necesita ningún permiso y no usa el asistente. No hace conexiones de red ni usa ninguna API de red: el propietario de una dirección sale de la lista que lleva la app (`IPOwners.bin`), nunca de una consulta. Por sí misma nunca bloquea ni cambia una conexión (el botón Bloquear de una fila se lo pide a Firewall); solo **Salir**, en Puertos abiertos, termina conexiones, al cerrar el programa que las mantiene. El historial es un conjunto de archivos en `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` (7 días, 20 MB como máximo), escritos solo por la app Ebbly. `MacSpaceCli` puede leer las conexiones del momento, pero nunca inicia una grabación ni borra el historial. Desactivar la grabación, o el módulo, detiene el proceso `nettop` y borra el historial, y salir de Ebbly termina el proceso.

**Puertos abiertos** se lee con tu cuenta de usuario mediante la interfaz de procesos de macOS (`libproc`), sin el asistente, y solo para los programas de tu cuenta. **Salir** solo actúa después de que lo confirmes. A una app se le pide salir de la forma normal, así que puede pedirte que guardes; cualquier otro programa recibe la señal `SIGTERM`, nunca `SIGKILL`. Justo antes, Ebbly comprueba que el número de proceso sigue siendo del mismo programa, por su hora de inicio y su lugar en el disco. Rechaza los programas de Apple, los procesos de otros usuarios, los del propio Ebbly y cualquier programa que no pueda identificar. Después vuelve a mirar y avisa si el programa sigue en ejecución o se ha iniciado de nuevo. `MacSpaceCli` puede mostrar los puertos, pero no cierra nada.

### Firewall

Firewall bloquea las direcciones y rangos que eliges para todas las apps, mediante el filtro de paquetes de macOS, con el asistente. El asistente ejecuta `/sbin/pfctl` con argumentos fijos, y solo en el ancla `com.apple/ebbly`: carga allí sus reglas (`block return out quick`, para que una conexión saliente se rechace al instante, y `block drop in quick` para las nuevas conexiones entrantes, UDP y ping, para que se descarten; el propio rechazo sigue llegando a la app), lee el estado del filtro y vacía su propia ancla. Las direcciones llegan de quien llama como texto que el asistente comprueba y escribe él mismo; ningún texto de regla viene de quien llama. Activa el filtro de paquetes con `pfctl -E`, que cuenta cuántos programas lo han pedido, guarda el número que esa llamada devuelve (un token) y devuelve solo su propio token con `pfctl -X`. Nunca ejecuta `pfctl -d`, que desactivaría el filtro para todos los demás programas que lo usan, y nunca toca `/etc/pf.conf` ni otra ancla. Se ejecuta como root.

Lo que el asistente rechaza: todo lo que no sea una dirección o un rango IPv4 o IPv6; un rango más ancho que /16 (IPv4) o /32 (IPv6); tu propia red (loopback, link-local, rangos privados, el rango compartido 100.64.0.0/10, multicast y las direcciones sin especificar); y más de 1.000 entradas. El módulo también rechaza las direcciones de GitHub, de donde vienen las actualizaciones de Ebbly, y avisa antes de bloquear las direcciones de propietarios que sirven a muchos sitios web (Amazon, Cloudflare, Google, Akamai, Fastly, Apple, Microsoft).

La lista es `/Library/Application Support/com.alhusamia.ebbly/firewall.json`, propiedad de root, legible solo por root (modo 0600) y escrita solo por el asistente, un cambio cada vez. La lista guarda también el token del filtro y la hora del último arranque del Mac; un token de otro arranque se ignora. Una lista que el asistente no puede leer se aparta con otro nombre y nunca se sustituye en silencio. No se envía nada a ningún sitio. macOS olvida las reglas en cada reinicio, así que el asistente arranca con el Mac (`RunAtLoad`) y vuelve a cargar la lista. La app Ebbly es la única parte que cambia el bloqueo (lo pausa cuando desactivas el módulo, la lista se queda, y lo aplica cuando lo activas); `MacSpaceCli` no. El propio asistente acepta estas operaciones de cualquier cliente que cumpla su requisito de firma, si la cuenta es de administrador; por eso cambiar la lista exige una cuenta de administrador.

Límites: el bloqueo vale para el tráfico de este Mac y no dice nada de otros dispositivos. Si se elimina Ebbly, las reglas siguen hasta el siguiente reinicio y la lista sigue en el disco; quita antes los bloqueos en Firewall (consulta el [README](README.es.md#desinstalación)). Si la app se fuerza a salir justo después de que desactives el módulo, en un momento en que el asistente no respondió, el bloqueo puede seguir activo hasta que actives y desactives el módulo de nuevo.

Las reglas por app son una segunda parte de Firewall. Mientras **Bloquear apps** está desactivado, o en una versión sin ese interruptor, solo observan: una regla de bloqueo no bloquea ninguna conexión, y Actividad de red marca como **Bloquearía** las conexiones que habría bloqueado. Cuando activas **Bloquear apps**, macOS te pide que permitas la extensión de red de Ebbly, un filtro de contenido que macOS ejecuta como root. Con cada conexión nueva, macOS le indica qué app la abre y a qué dirección y puerto, y la extensión lo compara con tus reglas y deja pasar la conexión o la rechaza. No mira lo que lleva una conexión, no cambia nada en ella y no guarda ninguna lista: sus registros solo dicen cuándo se inició y se detuvo y cuántas conexiones vio y bloqueó. Deja pasar todo cuando no puede leer las reglas y nunca bloquea lo que el propio Mac necesita para estar en línea. Si la extensión falla, macOS la vuelve a iniciar, normalmente en segundos; hasta entonces, las apps bloqueadas pueden conectarse y, por un momento, puede que otras no. Activar el bloqueo, o actualizar Ebbly mientras está activado, puede cortar las conexiones abiertas. Eliminar Ebbly quita el filtro y la extensión; macOS borra el archivo de la extensión en el siguiente reinicio. Las reglas, los perfiles y sus ajustes están en `/Library/Application Support/com.alhusamia.ebbly/rules.json`, propiedad de root, modo 0600, en una carpeta que solo root puede escribir, y solo las escribe el asistente, de forma atómica y nunca a través de un enlace; un archivo que el asistente no puede leer se renombra (`rules.json.unreadable-<fecha>`) y nunca se reemplaza en silencio. Lo atienden tres operaciones: `rules.state` (solo lectura), `rules.change` (un cambio cada vez) y `rules.import` (revisa el archivo entrada por entrada, y un archivo malo no cambia nada). Cambiar o importar reglas requiere una cuenta de administrador. La app lee las reglas para juzgar las conexiones, pero no escribe el archivo. Las apps nuevas (200 como máximo) y los recuentos diarios de conexiones que una regla habría bloqueado están en `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json`, en tu propia carpeta Caches, con un archivo de bloqueo; una app sale de la lista cuando una regla la decide. **Exportar…** escribe `Ebbly rules <fecha>.json` en Descargas. Nada sale de tu Mac.

Lo que **Bloquear apps** no puede hacer:

- **No es una protección contra el malware.** Un software con permisos de administrador puede cambiar las reglas o apagar el filtro.
- **Juzga las conexiones nuevas que salen.** Una regla añadida o cambiada se aplica en unos dos segundos. Una conexión que ya está abierta sigue hasta que termina, y las conexiones que otros dispositivos abren hacia tu Mac no se juzgan.
- **Detiene la app, no lo que otros hacen por ella.** Una descarga en segundo plano que macOS hace para una app bloqueada también se bloquea, pero una página que la app abre en tu navegador es una conexión del navegador.
- **Una app bloqueada aún puede consultar nombres.** El servicio de Apple para eso, y los pocos más que el Mac necesita para estar en línea (certificados, hora, Wi-Fi), nunca se bloquean. Quien gestiona tu servidor DNS puede ver los nombres.
- **El otro lado puede notar un intento.** Una conexión bloqueada puede abrirse unas milésimas de segundo antes de ser rechazada. En nuestra prueba en un Mac muy ocupado (30 de diciembre de 2026), un programa bloqueado lo intentó 2293 veces y no pasó ningún dato, pero un servidor aún puede ver que tu dirección se conectó.
- **Los otros firewalls también cuentan.** Con otro activado, una app solo se conecta si los dos lo permiten. Esto se probó con otro firewall activado. Aún sin probar: una VPN, cambiar de red Wi-Fi, un reposo largo y macOS 26.

### Extensiones

Extensiones lee el registro de extensiones de macOS con `pluginkit -mAv`, las carpetas de extensiones de los navegadores de la familia Chrome y las carpetas de plug-ins de `~/Library` y `/Library`, solo en lectura. No necesita ningún permiso ni usa el asistente: todo se ejecuta como tú, sin contraseña. Cambia dos cosas. Una es el ajuste de activada o desactivada, por usuario, de una extensión de app (`pluginkit -e use` o `-e ignore`, el mismo ajuste que usa Ajustes del Sistema; activarla usa siempre `use`). La otra son tus propios plug-ins de `~/Library`, que mueve a la Papelera, rechazando todo lo que no esté directamente dentro de una carpeta de plug-ins conocida o que sea un enlace. Nunca quita las extensiones de un navegador (lo hace el navegador), nunca cambia los plug-ins compartidos de `/Library` (los muestra en el Finder) y nunca toca las extensiones del kernel ni del sistema. Los paquetes de la propia Apple quedan ocultos en la página.

### Salud

Salud lee cómo está el Mac con llamadas a macOS y dos herramientas que incluye: `ps` (los programas que usan el procesador) y `system_profiler SPPowerDataType` (el estado y la capacidad máxima de la batería, como máximo una vez cada 10 minutos). Lee la memoria, el swap, la carga del procesador, la batería y el nivel de calor directamente de macOS, y no lee archivos, tráfico de red ni datos privados de ninguna app. Para los gráficos en directo también lee la carga de los gráficos, la energía que consume el Mac y los contadores de bytes del propio macOS para cada conexión de red y cada disco: totales, nunca contenido ni direcciones. macOS no tiene una llamada pública para la temperatura del chip, así que Ebbly busca por su nombre las funciones de Apple (`IOHIDEventSystemClient`); sin ellas no muestra la temperatura. No necesita ningún permiso ni usa el asistente: todo se ejecuta como tú. Mientras la página Salud o el panel de la barra de menús está abierto, lee las cifras de los gráficos en directo una vez por segundo y las apps que más usan el procesador cada 3 segundos. Mide el procesador y las apps que más lo usan una vez por minuto mientras la ventana de Ebbly está abierta (cada 10 minutos si hay otra app delante) y una vez al abrirse Ebbly. La comprobación de Inicio hace una lectura ligera: presión de memoria, batería, calor y cuándo se inició el Mac por última vez, sin muestra del procesador y sin `ps`. Mientras el icono está en la barra de menús, también hace la lectura de los gráficos cada 5 segundos con el panel cerrado, pero no mientras la pantalla está apagada; desactivar Salud en Ajustes > Módulos lo detiene. Solo lee más en segundo plano para los avisos y la cifra de la barra de menús que actives (consulta [PRIVACY.es.md](PRIVACY.es.md)). No cambia nada, no guarda nada en el disco y no envía nada a ninguna parte. No tiene botón Reiniciar; pasados 14 días, sugiere reiniciar desde el menú Apple.

### El asistente con privilegios

El asistente es un launch daemon, `com.alhusamia.ebbly.helper`, registrado en macOS desde dentro de la
app. launchd lo inicia cuando Ebbly le pide algo y cuando arranca el Mac, para que Firewall cargue su lista de nuevo. Se ejecuta como root, y solo acepta una
conexión de un programa que cumpla este requisito de firma de código, que macOS comprueba:

```
anchor apple generic and identifier "com.alhusamia.ebbly.app"
and certificate leaf[subject.OU] = "<the developer's team ID>"
```

Se niega a arrancar sin un requisito. Ejecuta solo operaciones con nombre que lleva integradas.
Quien lo llame no puede enviarle comandos. Cuando la app se sustituye por una actualización, el
asistente lo nota y se retira para que arranque el nuevo.

| Operación | Qué hace | Límites |
|---|---|---|
| `systemdata.measure` | Tamaños de carpetas | Solo lectura. Solo dentro de `/private/var`, `/private/tmp`, `/Library`, `/System/Library`, la raíz del volumen Data y `/opt`, nunca una carpeta de inicio. Tamaños, nunca contenidos. |
| `systemdata.versions.delete` | Elimina el historial de versiones de documentos | Primero detiene `revisiond`, o lo pausa si macOS se niega. Elimina el contenido del almacén, no la carpeta, y luego vuelve a iniciar `revisiond`. Si no puede detenerlo, no elimina nada. |
| `systemdata.staged-update.delete` | Elimina los archivos de actualización sobrantes | Solo si la carpeta es anterior al sistema instalado. Conserva `Locked Files`. |
| `systemdata.wallpaper-downloads.delete` | Elimina las descargas sin terminar de fondos de pantalla y salvapantallas | No recibe ninguna ruta: encuentra `/private/var/folders/*/*/T/com.apple.idleassetsd` por sí mismo, sin seguir enlaces. Elimina solo archivos normales llamados `CFNetworkDownload_*.tmp` directamente en la carpeta, sin cambios en 3 días. |
| `systemdata.unified-log.erase` | Borra el registro del sistema | No recibe argumentos. Solo ejecuta `/usr/bin/log erase --all` de Apple y después `log erase --uuidtext`. |
| `systemdata.symbolication-cache.delete` | Elimina los símbolos para informes de fallos | No recibe argumentos. Solo `/System/Library/Caches/com.apple.coresymbolicationd`, abierta sin seguir enlaces; elimina lo que contiene, nunca la carpeta, y después detiene `coresymbolicationd` (`kill -TERM`, `-KILL` a los 5 segundos). |
| `timemachine.backups.delete` | Elimina copias de un disco de copia de Time Machine | Solo en un disco que Time Machine indica como conectado, solo fechas que encuentra allí por sí mismo, nunca la copia más reciente, nunca durante una copia ni cuando no se sabe. Ejecuta `/usr/bin/tmutil delete`. |
| `debloat.status`, `.apply`, `.revert` | Lee, desactiva y activa elementos de Debloat | Solo identificadores de control, del catálogo integrado. Nada más. |
| `debloat.removeProfile` | Elimina un perfil de Ebbly | Solo los identificadores `com.alhusamia.ebbly.policies` y `com.alhusamia.ebbly.policies.…`. Cualquier otro perfil se rechaza. |
| `siri.orphan-subscriptions.plan`, `.execute` | Encuentra y elimina las suscripciones de Apple Intelligence de cuentas que ya no existen | Antes hace una copia de seguridad de la base de datos en `/Library/Application Support/Ebbly/backups/`, la modifica en una sola transacción, toca solo las filas que no corresponden a ninguna cuenta local y se niega si la lista de cuentas parece incorrecta. La página Siri y Apple Intelligence la ejecuta con el botón Liberar de una cuenta eliminada, después de que confirmes. |
| `startupitems.record` | Lee el registro de ítems en segundo plano de macOS para los Elementos de arranque | Solo lectura. Ejecuta `/usr/bin/sfltool dumpbtm` (como root no pide contraseña; como usuario la pide cada vez) y devuelve solo el bloque de la cuenta que lo pidió. |
| `firewall.state` | Lee la lista de Firewall y si el filtro de paquetes la está aplicando | Solo lectura. Ejecuta `/sbin/pfctl` con argumentos fijos para leer el estado del filtro, sus reglas en `com.apple/ebbly` y la tabla de esa ancla. |
| `firewall.block`, `.unblock`, `.reapply`, `.pause` | Añade o quita una dirección, vuelve a cargar la lista guardada o pausa el bloqueo | La app Ebbly es la única parte que cambia el bloqueo; `MacSpaceCli` no. El asistente acepta estas operaciones de cualquier cliente que cumpla su requisito de firma, si la cuenta es de administrador. Consulta la sección Firewall de arriba. |
| `rules.state` | Lee las reglas, los perfiles y sus ajustes | Solo lectura. Mira la sección de Firewall de arriba. |
| `rules.change`, `rules.import` | Cambia las reglas una a una, o las reemplaza con un archivo que exportaste | Escribe solo `rules.json`. `rules.import` revisa el archivo entrada por entrada y un archivo malo no cambia nada. El asistente acepta estas operaciones de cualquier cliente que cumpla su requisito de firma, si la cuenta es de administrador. |
| `maintenance.flushDNS` | Borra la caché DNS | No recibe argumentos (rechaza cualquiera). Ejecuta solo `/usr/bin/dscacheutil -flushcache` y después `/usr/bin/killall -HUP mDNSResponder`. El asistente solo la acepta si la cuenta es de administrador. |
| `maintenance.reindexSpotlight` | Reconstruye el índice de Spotlight | No recibe argumentos (rechaza cualquiera). Ejecuta solo `/usr/bin/mdutil -E /`. El asistente solo la acepta si la cuenta es de administrador. |
| `removal.files.delete` | Elimina los archivos de Ebbly en `/Library`, solo para **Quitar Ebbly** | No recibe ninguna ruta. Solo archivos con los nombres exactos que Ebbly les da, en sus dos carpetas, propiedad de root, nunca a través de un enlace; todo lo demás se queda. Se niega mientras siga en vigor un cambio que Debloat hizo como root, salvo que hayas elegido conservar los cambios. El asistente solo la acepta si la cuenta es de administrador. |
| `helper.ping` | Responde, para que la app sepa que el asistente está activo | Ninguno |

La herramienta de línea de comandos de la app, `MacSpaceCli`, dentro del paquete de la app, está firmada
con el mismo equipo, pero el asistente de una versión publicada no la acepta: el asistente solo habla con
la app. Así la herramienta no ejecuta nada como root, y nada se ejecuta como root sin las confirmaciones
de la app. `MacSpaceCli helper` solo lee si el asistente está registrado. Ejecutar acciones de los
módulos desde la línea de comandos, y un asistente que acepte la herramienta para ello, solo existen en
las versiones de desarrollo.

### El perfil de configuración

Las políticas de Debloat son ajustes que solo un perfil de configuración puede forzar. Ebbly
crea un único perfil, `com.alhusamia.ebbly.policies` (se muestra como **Ebbly: policies**,
organización «Ebbly»), con todas las políticas que desactivaste. Abre el perfil y tú lo
apruebas en Ajustes del Sistema > General > Gestión de dispositivos. Al aprobarlo, sustituye al
anterior. No está marcado como imposible de eliminar. Al volver a activar la última política, se
elimina a través del asistente, sin nada que aprobar. También puedes eliminarlo tú mismo en
Ajustes del Sistema.

### Firma de código y actualizaciones

A partir de la versión 1.11.0, Ebbly está firmado con el Developer ID de su desarrollador (equipo
`RVS8VP979M`), con el hardened runtime, y notarizado por Apple: Apple comprobó que la app y su imagen
de disco no contienen malware conocido. Los componentes propios de Sparkle se firman con la misma
identidad. Las versiones hasta la 1.10.0 llevan otro certificado (equipo `68DUH8F9W4`) y no están
notarizadas.

Las actualizaciones también se firman con una clave EdDSA. Su mitad pública está dentro de
Ebbly (`SUPublicEDKey`), y Sparkle comprueba cada descarga con ella antes de instalar. La
mitad privada de esa clave y la identidad de firma no están en este repositorio. Una copia de
Ebbly compilada sin la clave pública nunca busca actualizaciones.

## Comprobar una descarga

Pon `Ebbly-x.y.z.dmg` y `Ebbly-x.y.z.dmg.sha256` en una misma carpeta:

```bash
shasum -a 256 -c Ebbly-x.y.z.dmg.sha256
```

Después, cuando hayas arrastrado Ebbly a Aplicaciones:

```bash
codesign -dv --verbose=4 /Applications/Ebbly.app
codesign --verify --deep --strict --verbose=2 /Applications/Ebbly.app
```

Deberías ver `Authority=Developer ID Application: Yazan Alhusamia (RVS8VP979M)`,
`TeamIdentifier=RVS8VP979M` y la marca `runtime`. `spctl -a -vv /Applications/Ebbly.app` dice
`accepted` y `source=Notarized Developer ID`.

## Desinstalar por completo

En Ebbly, **Ajustes > General > Quitar Ebbly** restablece lo que Ebbly ha cambiado y quita su asistente, sus archivos
y la app; antes muestra lo que se queda. Para hacerlo a mano, los pasos completos están en el
[README](README.es.md#desinstalación). En resumen:

1. En **Debloat**, pulsa **Volver a activar todo**. Esto elimina las anulaciones y el perfil que creó.
2. Si el perfil **Ebbly: policies** sigue en Ajustes del Sistema > General > Gestión de
   dispositivos, elimínalo.
3. Sal de Ebbly. Desactívalo en Ajustes del Sistema > General > Ítems de inicio y extensiones,
   o ejecuta `/Applications/Ebbly.app/Contents/MacOS/MacSpaceCli helper --unregister`.
4. Elimina la app: arrastra **Ebbly** a la Papelera.
5. Elimina sus datos y preferencias:
   ```bash
   rm -rf ~/Library/Application\ Support/Ebbly ~/Library/Logs/Ebbly ~/Library/Caches/com.alhusamia.ebbly.app
   defaults delete com.alhusamia.ebbly.app
   sudo rm -rf /Library/Application\ Support/Ebbly
   ```
6. Quita Ebbly de Ajustes del Sistema > Privacidad y seguridad > Acceso total al disco.
