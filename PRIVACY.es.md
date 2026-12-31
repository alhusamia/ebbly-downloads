[English](PRIVACY.md) · [Português](PRIVACY.pt-BR.md) · **Español** · [Français](PRIVACY.fr.md) · [Deutsch](PRIVACY.de.md) · [العربية](PRIVACY.ar.md)

# Política de Privacidad — Ebbly

**Última actualización: 6 de octubre de 2026 · Se aplica a Ebbly 1.0.0 y posteriores**

Ebbly no recoge, almacena ni transmite ningún dato de uso. No hay análisis de uso, ni
telemetría, ni informes de fallos, ni publicidad. Ebbly no tiene sistema de cuentas, así que
nunca creas un perfil ni inicias sesión.

Este documento describe exactamente qué lee Ebbly, dónde lo guarda y cuándo
usa la red.

---

## Qué se queda en tu Mac

Ebbly mide tu disco, lee algunos ajustes del sistema y escribe unos pocos archivos pequeños en
tu propio equipo. Nada de eso sale de tu Mac. La única excepción es la página Actualizaciones, que está desactivada hasta que la actives: consulta
[Actualizaciones de tus otras apps](#actualizaciones-de-tus-otras-apps).

| Dato | Dónde se guarda |
|---|---|
| Tus ajustes: tema, opciones de la ventana, qué módulos están activados, opciones de los módulos, limpieza automática, opciones de notificaciones, el último mosaico que mostró cada módulo, el paso del primer arranque | Preferencias de macOS (`UserDefaults`) de Ebbly, `~/Library/Preferences/com.alhusamia.ebbly.app.plist` |
| Ajustes propios de Sparkle: si busca actualizaciones automáticamente y cuándo buscó por última vez | El mismo archivo de preferencias |
| Historial de limpiezas: cuándo, qué módulo, cuánto liberó, cómo se inició, un resumen de una línea | `~/Library/Application Support/Ebbly/cleanup-history.json` |
| Espacio que macOS conservó aunque Ebbly le pidió que lo liberara | `~/Library/Application Support/Ebbly/purge-holdouts.json` |
| Diario de Debloat: cada ajuste que Ebbly cambió, su valor antes y después, la compilación de macOS y cuándo | `~/Library/Application Support/Ebbly/debloat-journal.json` y, para los cambios que hace el asistente, `/Library/Application Support/Ebbly/debloat-journal.json` |
| Vigilancia de Debloat: qué funciones volvió a activar macOS y cuándo (los últimos 20 eventos) | `~/Library/Application Support/Ebbly/debloat-watch.json` |
| El perfil de Debloat, tal como se prepara para tu aprobación | `~/Library/Application Support/Ebbly/Profiles/Ebbly.mobileconfig` |
| Tu idioma y tu voz de Siri, guardados mientras Apple Intelligence está desactivado para que Ebbly pueda restaurarlos | `~/Library/Application Support/Ebbly/ai-guard-saved-siri-settings.json` |
| Vigilancia de Apple Intelligence (solo si la activas): el último estado que vio y un registro de cambios | `~/Library/Application Support/Ebbly/ai-watch-state.json` y `~/Library/Logs/Ebbly/ai-watch.jsonl` |
| Una copia de seguridad de la base de datos de suscripciones de macOS, solo si eliminas suscripciones sobrantes de Apple Intelligence de cuentas eliminadas | `/Library/Application Support/Ebbly/backups/` |
| Descargas de actualizaciones | La carpeta de caché de Sparkle, `~/Library/Caches/com.alhusamia.ebbly.app/` |
| Los últimos resultados de la página Actualizaciones y las descargas de una actualización mientras se instala (ambos se borran al desactivar Actualizaciones) | `~/Library/Caches/com.alhusamia.ebbly.updates/` |
| El último resultado del Análisis de malware: los archivos que coincidieron con las reglas de Apple y cuántos archivos revisó, y una copia temporal de las reglas de Apple mientras se ejecuta un análisis | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/` |
| Los hallazgos de la Protección en tiempo real, la cuenta del día de archivos nuevos revisados y de cuáles hallazgos ya avisó | `~/Library/Caches/com.alhusamia.ebbly.malwarescan/live.json` |
| El historial de Actividad de red, solo si activas **Grabar la actividad de red**: de los últimos 7 días, las apps que se conectaron, las direcciones y puertos a los que se conectaron y los datos que enviaron y recibieron (20 MB como máximo; se borra al desactivar la grabación o el módulo) | `~/Library/Caches/com.alhusamia.ebbly.networkactivity/` |
| La lista de Firewall: las direcciones y rangos que elegiste bloquear, de quién es cada una, la app desde la que la bloqueaste (si fue desde Actividad de red), cuándo, y el número que el filtro de paquetes dio a Ebbly al activarse, con la hora del último arranque del Mac | `/Library/Application Support/com.alhusamia.ebbly/firewall.json` (legible solo por root (la cuenta del sistema), escrita solo por el asistente) |
| Las reglas, perfiles y ajustes de Firewall: para cada app o programa, si está permitido o bloqueado, con las direcciones, puertos y carpetas que elegiste | `/Library/Application Support/com.alhusamia.ebbly/rules.json` (legible solo por root (la cuenta del sistema), escrito solo por el asistente) |
| Las apps nuevas que esperan tu decisión (200 como máximo) y, por día, cuántas conexiones habría bloqueado una regla | `~/Library/Caches/com.alhusamia.ebbly.firewall/watch.json` (tu propia carpeta Caches) |

Puedes eliminar todo esto en cualquier momento. [README.es.md](README.es.md#desinstalación) enumera
los comandos. Al eliminar estos archivos, Ebbly olvida su historial y sus ajustes. Si
eliminas los diarios de Debloat mientras haya funciones desactivadas con Debloat, Ebbly ya no
puede restaurar los valores originales que guardó y usa los de macOS por defecto. Pulsa antes
**Volver a activar todo**.

### Qué lee Ebbly

Ebbly lee estas cosas en tu Mac para hacer su trabajo. No envía ninguna a ningún sitio.

- **Nombres y tamaños de archivos y carpetas**, en todo el disco una vez que le das acceso total
  al disco. No lee lo que hay en tus documentos, fotos, correos o mensajes. Mide cuánto espacio
  ocupan. El Análisis de malware, Reducir el índice de Mail y Privacidad, más abajo, son las excepciones.
- **Las fechas de los archivos de las cachés de las apps** (`~/Library/Caches` y, con acceso total
  al disco, la carpeta de cachés del contenedor de cada app,
  `~/Library/Containers/<app>/Data/Library/Caches`): cuándo se creó, cambió o leyó por primera vez
  cada uno, y **cuándo se abrió cada app por última vez**, tal como lo registra Spotlight, para
  saber qué cachés no usa nada. No abre los archivos.
- **La estimación del propio Homebrew**, si Homebrew está instalado: Ebbly ejecuta
  `brew cleanup -n`, que no cambia nada, con la actualización automática y las estadísticas de
  Homebrew desactivadas, y solo cuando Homebrew ya tiene su lista de paquetes, para que no se
  conecte a internet.
- **Las listas del propio Docker**, si Docker ya se está ejecutando en este Mac: los nombres, tamaños,
  fechas y etiquetas de proyecto de sus volúmenes, y si algún contenedor los usa. Ebbly lo pregunta
  con la herramienta `docker`, solo por un socket de este Mac, nunca a un Docker en otro ordenador.
  Nunca inicia Docker y no abre los volúmenes.
- **Algunos archivos del sistema:** el archivo de aptitud de Apple Intelligence, la base de datos
  de suscripciones a recursos de macOS, la lista de perfiles de configuración instalados y la base
  de datos de la cuenta de Apple (solo lectura, para saber si la sincronización de Siri con iCloud
  está activada).
- **Los nombres de las cuentas de usuario de este Mac**, para decir qué cuenta mantiene activado
  Apple Intelligence.
- **El estado de macOS:** su versión y compilación, si la Protección de integridad del sistema
  está activada, si el Mac está inscrito en la gestión de dispositivos, los nombres de los
  procesos en ejecución (para comprobar que un interruptor de Debloat surtió efecto) y unas
  líneas del registro del sistema que anotan las propias decisiones de macOS sobre los análisis
  (para comprobar que el interruptor de análisis funcionó).
- **Tu fototeca, solo en la página Fotos y solo después de que pulses Permitir.** Ebbly lee la fecha y el
  tamaño de cada elemento, si es favorito o está editado, y una vista previa pequeña, y compara las vistas
  previas en tu Mac (con Vision, de Apple) para encontrar fotos parecidas. Las vistas previas y las huellas
  hechas con ellas se quedan en la carpeta de Ebbly de tu Biblioteca, en este Mac. No se envía nada a
  ningún sitio y no se descarga nada de iCloud.
- **Los archivos de imagen de las carpetas en las que busca la página Fotos, solo si permites el acceso total al disco.**
  Ebbly lee estos archivos en tu Mac para encontrar copias y fotos parecidas. Las miniaturas y las huellas
  hechas con ellos se quedan en la carpeta de Ebbly de tu Biblioteca, en este Mac. No se envía nada a
  ningún sitio.
- **Las reglas de malware de Apple y tus archivos, solo para el Análisis de malware.** Lee las reglas que el XProtect de Apple guarda en tu Mac (`XProtect.yara` y `XPScripts.yr`, en el paquete XProtect de `/private/var/protected` o de `/Library/Apple`) y, cuando pulsas **Analizar** o **Analizar todo**, o cuando el Resumen analiza, el contenido de los archivos de los lugares que revisa: tus apps, Descargas, elementos en segundo plano, `~/Library/Application Support` y, con **Analizar todo**, tu carpeta personal y `/Users/Shared`. Los lee y nunca los ejecuta. La comparación se hace en un proceso aparte de Ebbly, en este Mac. Guarda el último resultado (de cada coincidencia: la ruta, la familia de malware y la regla, dónde se encontró, el tamaño y la fecha; y cuántos archivos revisó, la versión de las reglas de Apple y cuándo se ejecutó el análisis) en su propia carpeta, `~/Library/Caches/com.alhusamia.ebbly.malwarescan/`, con una copia temporal de las reglas mientras se ejecuta un análisis. No usa la red y no envía nada a ninguna parte.
- **Archivos nuevos, solo para la Protección en tiempo real.** Está desactivada hasta que la actives. Con ella activada y Ebbly abierto (también en la barra de menús), macOS avisa a Ebbly cuando se crea o cambia un archivo en `~/Downloads`, `~/Desktop`, `/Applications` y `~/Applications`. Ebbly guarda los nombres solo en memoria, espera a que el archivo deje de cambiar, y entonces lo lee y lo compara con las reglas de Apple, como el Análisis de malware. Lee los archivos y nunca los ejecuta, y no hace nada cuando no llega nada nuevo o cuando Ebbly está cerrado. Una coincidencia se guarda en `live.json`, en la carpeta del Análisis de malware (ruta, familia, regla, tamaño y fecha), junto con la cuenta del día de archivos revisados. No usa la red y no envía nada a ninguna parte.
- **El índice de Mail, solo cuando ejecutas Reducir el índice de Mail en la página Mantenimiento.** Reescribe el índice de Mail en este Mac (`Envelope Index`, en `~/Library/Mail`) para que ocupe menos, no lee nada de él, no envía nada y guarda una copia al lado hasta terminar.
- **Tus copias de seguridad de iPhone y iPad, los adjuntos descargados por Mail y las actualizaciones de dispositivos, solo para Datos del sistema.** Enumera las carpetas de copia en `~/Library/Application Support/MobileSync/Backup` y lee del `Info.plist` de cada una el nombre del dispositivo, el modelo y la fecha de la última copia, para mostrarlos en la fila, y el identificador del dispositivo, solo en memoria para distinguir dos dispositivos, y nada más. Enumera los archivos de la carpeta `Mail Downloads` de Mail y los archivos `.ipsw` de `~/Library/iTunes`, solo por nombre y tamaño. No se abre ni se envía nada; una copia, un adjunto o una actualización solo va a la Papelera cuando pulsas **Liberar**.
- **Qué fondo de pantalla usas, solo para Datos del sistema.** Lee los ajustes de fondo de pantalla de macOS en `~/Library/Application Support/com.apple.wallpaper` y cuáles de los vídeos guardados allí están abiertos, para conservar los que están en uso. Enumera los vídeos por nombre, imagen, tamaño y fecha, y toma los nombres y las imágenes de archivos que macOS ya guarda en esa carpeta. No se descarga ni se envía nada; los que eliges solo van a la Papelera cuando pulsas **Liberar**.
- **Lo que dejan las herramientas de IA, solo para Datos del sistema.** Mide las carpetas exactas que guardan herramientas como Claude Code, OpenCode, Windsurf y Open Design, solo por tamaño y fecha, y lee adónde llevan los enlaces de `~/.local/bin`, para conservar la versión en uso. Nunca abre una conversación, un inicio de sesión, un ajuste ni una base de datos. No se envía nada.
- **El tamaño de tu Papelera, solo después de Liberar.** Cuando la pantalla Listo, tras un Liberar, muestra lo que queda por hacer, y cuando Requiere atención indica lo que una página movió a la Papelera, Ebbly lee el tamaño de `~/.Trash` (los registros de la propia carpeta, no el contenido de tus archivos) y el espacio libre del disco. Necesita Acceso total al disco; sin él, la Papelera no aparece. No se guarda ni se envía nada, y Ebbly solo vacía la Papelera cuando pulsas **Liberar** en su fila y confirmas.
- **El historial y las cookies de tus navegadores, las bases de datos de permisos y los nombres de las redes Wi-Fi guardadas, solo para Privacidad.** Cuenta las páginas, los sitios y las descargas en las bases de datos de historial y de cookies de Safari, Chrome, Edge, Brave, Arc, Vivaldi y Opera, y lee el tamaño del archivo de cookies de Safari, solo en este Mac, abriéndolos en modo de solo lectura y sin guardar nada. Lee qué apps pueden usar la cámara, el micrófono, la grabación de pantalla, el acceso total al disco y permisos parecidos en las bases de datos de permisos de macOS (`TCC.db`, en tu Biblioteca y en `/Library`), y los nombres de las redes Wi-Fi que recuerda tu Mac, con `networksetup`. Las dos listas son de solo lectura: Ebbly nunca cambia un permiso ni olvida una red. No se envía nada a ninguna parte. **Borrar** mueve los archivos propios del navegador a la Papelera solo cuando lo pulsas y confirmas, y solo mientras ese navegador está cerrado. Las contraseñas, los marcadores, las extensiones y los ajustes nunca se tocan.
- **Lo que las apps y los navegadores añaden a tu Mac, solo para Extensiones.** Pregunta al registro de extensiones de macOS (`pluginkit -mAv`) qué extensiones de apps están instaladas y conserva solo las de terceros (no las de Apple, no las que están en `/System`, no las del propio Ebbly). Lee las carpetas de extensiones de Chrome, Edge, Brave, Arc, Vivaldi y Opera (el nombre de cada extensión en su `manifest.json` y `_locales`, los nombres de los perfiles en `Local State` y el tamaño de las carpetas) y las carpetas de plug-ins de `~/Library` y `/Library` (QuickLook, Spotlight, PreferencePanes, Internet Plug-Ins, Screen Savers, Input Methods y plug-ins de audio), con el nombre de cada paquete y el de quien firmó su código. Los paquetes de la propia Apple quedan ocultos. Todo se queda en este Mac y no se envía nada a ninguna parte. Ebbly cambia dos cosas, y solo cuando pulsas un botón: el ajuste de activada o desactivada de una extensión de app (`pluginkit -e use` o `-e ignore`, el mismo ajuste que usa Ajustes del Sistema > General > Ítems de inicio y extensiones) y mueve tus propios plug-ins de `~/Library` a la Papelera. Nunca quita las extensiones de un navegador (lo hace el navegador), nunca cambia los plug-ins compartidos de `/Library` (los muestra en el Finder) y nunca toca las extensiones del kernel ni del sistema.
- **Cómo está tu Mac, solo para Salud.** Lee, solo en este Mac: la carga de cada núcleo del procesador (`host_processor_info`), los programas que usan el procesador (`ps -Aeo pcpu=,comm=`, agrupados bajo la app, la extensión o el servicio al que pertenecen y con el nombre que esa app se da a sí misma), el uso y la presión de la memoria (`host_statistics64`, `kern.memorystatus_vm_pressure_level`), el swap (`vm.swapusage`), la carga, el número de ciclos y la temperatura de la batería (las fuentes de energía de macOS y la entrada de la batería en el registro del sistema), el estado y la capacidad máxima de la batería tal como los indica macOS (`system_profiler SPPowerDataType`, como máximo una vez cada 10 minutos), el nivel de calor que indica macOS (`ProcessInfo.thermalState`) y cuándo se inició el Mac por última vez (`kern.boottime`). Mientras la página Salud o el panel de la barra de menús está abierto, lee las apps que más usan el procesador cada 3 segundos y, una vez por segundo para los gráficos en directo, el procesador, la memoria, la carga de los gráficos, la temperatura del chip y de la batería, cuántos bytes han movido la red y los discos (solo los totales, nunca qué eran ni adónde fueron) y la energía que consume el Mac. Mide el procesador y las apps que más lo usan una vez por minuto mientras la ventana de Ebbly está abierta (cada 10 minutos si hay otra app delante) y una vez al abrirse Ebbly. La comprobación de Inicio hace una lectura ligera: presión de memoria, batería, calor y cuándo se inició el Mac por última vez, sin muestra del procesador y sin `ps`. Mientras el icono está en la barra de menús, también hace la lectura de los gráficos cada 5 segundos con el panel cerrado, para que ya tengan una línea cuando lo abras: sin `ps` ni `system_profiler`, y no mientras la pantalla está apagada. El último minuto de los gráficos se guarda solo en la memoria. Para detenerlo, desactiva **Salud** en Ajustes > Módulos. Solo lee más en segundo plano si activas **Cuando tu Mac requiera atención** en Ajustes > Notificaciones. En ese caso, mientras Ebbly está abierto, también en la barra de menús, lee la carga del procesador, la presión de memoria, la carga de la batería, si el Mac está conectado a la corriente y el calor una vez por minuto, y de nuevo cuando macOS informa de un cambio, sin `ps` ni `system_profiler`. La otra excepción también la eliges tú: con **Procesador** o **Memoria** junto al icono de la barra de menús (Ajustes > General), lee solo esa cifra, la carga del procesador cada 3 segundos o el uso de la memoria cada 10 segundos, sin `ps` ni `system_profiler`, y no mientras las pantallas o el Mac están en reposo. **Espacio libre** lee ahí el espacio libre del disco una vez por minuto. No cambia nada y no envía nada a ninguna parte. En el disco guarda solo cuándo apareció por última vez cada uno de estos avisos, junto con los ajustes de Ebbly.
- **Las conexiones de tus apps, solo para Actividad de red.** Ejecuta `nettop`, una herramienta que incluye macOS y que lista las conexiones abiertas de cada app. Ebbly lee el nombre de cada app, la dirección y el puerto a los que está conectada, si usa TCP o UDP y cuántos datos ha enviado y recibido, y averigua de quién es cada dirección con una lista incluida en la app (de iptoasn.com, Public Domain Dedication and License v1.0, del 28 de octubre de 2026). Ebbly nunca descarga esa lista y no busca ninguna dirección en línea. **Ahora** lee una vez cada vez que se dibuja la página y no escribe nada en el disco. Si activas **Grabar la actividad de red** (desactivado de forma predeterminada), Ebbly guarda un historial de los últimos 7 días, 20 MB como máximo, en `~/Library/Caches/com.alhusamia.ebbly.networkactivity/`. Desactivar la grabación, o desactivar el módulo, lo borra. Solo la app Ebbly graba, y solo mientras está abierta. No bloquea ninguna conexión por sí misma (de eso se encarga Firewall, con un botón en una fila), no lee lo que envían las apps y no envía nada a ningún sitio. Una conexión de menos de unos dos segundos puede pasar sin verse.
- **Los puertos abiertos de tus programas, solo para Actividad de red.** Cuando Ebbly se inicia, cuando se abre la página, al actualizar y después de un Salir, Ebbly pregunta a macOS qué programas de tu cuenta de usuario esperan conexiones: el nombre de cada uno y su lugar en el disco, su número de proceso y su hora de inicio, sus números de puerto y direcciones, y la carpeta en la que trabaja, cuyo nombre ayuda a distinguir dos copias de un programa. En el archivo de cada programa lee quién lo firmó. No lee nada de lo que envían o reciben, guarda la lista solo en la memoria y no envía nada a ningún sitio. Los programas de otros usuarios no se leen.
- **Las direcciones que bloqueas, solo para Firewall.** Guarda la lista que armas con **Añadir dirección…** y con **Bloquear** en las filas de Actividad de red (consulta la tabla de arriba) y le pregunta al filtro de paquetes de macOS, con `pfctl`, qué está haciendo ahora. No lee tráfico ni nombres de sitios web. La lista se queda en este Mac, legible solo por root (la cuenta del sistema), y no se envía nada a ningún sitio. Quitar una entrada, o borrar el archivo, la saca de la lista. Las reglas de bloqueo viven en la memoria de macOS y desaparecen en el siguiente reinicio.
- **Tus reglas, solo para Firewall.** Una regla dice, para una app o programa, si sus conexiones se permiten o se bloquean, si quieres para una dirección, un puerto o una carpeta, y las reglas se agrupan en perfiles. Se guardan en este Mac, en el archivo de la tabla de arriba, que solo escribe el asistente. Actividad de red, que ya ve las conexiones, las compara con las reglas y guarda en tu carpeta Caches las apps nuevas que ninguna regla decide aún y el recuento diario de conexiones que una regla habría bloqueado; una app sale de esa lista cuando la decides. **Exportar…** escribe `Ebbly rules <fecha>.json` en Descargas, e **Importar…** lee un archivo así. Nada sale de tu Mac. Mientras **Bloquear apps** está desactivado, o en una versión sin ese interruptor, una regla de bloqueo no bloquea nada: Actividad de red la muestra como **Bloquearía**. Mientras está activado, macOS indica a la extensión de red de Ebbly, con cada conexión nueva, qué app la abre y a qué dirección y puerto, para que pueda rechazar lo que bloquean tus reglas. La extensión no mira lo que lleva una conexión y solo anota cuándo se inició y se detuvo y cuántas conexiones vio y bloqueó, en el registro de este Mac.

---

## Cuándo usa Ebbly la red

Ebbly usa la red con dos fines: **las actualizaciones del propio Ebbly** y, solo si lo activas,
**buscar versiones más recientes de tus otras apps**. No tiene análisis de uso, ni inicio de sesión, ni ninguna otra conexión.

### Cuándo busca actualizaciones

Ebbly usa [Sparkle](https://sparkle-project.org) para encontrar e instalar actualizaciones. Se
conecta a la red en estos casos:

- cuando eliges **Buscar actualizaciones…** en el menú Ebbly, o **Comprobar ahora** en Ajustes;
- aproximadamente una vez al día mientras Ebbly está abierto, si las búsquedas automáticas
  están activadas.

Las búsquedas automáticas están desactivadas hasta que activas **Buscar actualizaciones
automáticamente** en Ajustes, o respondes que sí a la pregunta que Sparkle hace una vez, a partir
del segundo arranque. Hasta entonces, Ebbly no busca por su cuenta. Una compilación que haces
tú desde el código fuente no tiene clave de actualización y nunca busca.

Una búsqueda solicita un archivo a GitHub:

```
https://github.com/alhusamia/ebbly-downloads/releases/latest/download/appcast.xml
```

Como en cualquier petición web, GitHub puede ver tu dirección IP. La petición también lleva el
nombre y la versión de Ebbly y la versión de Sparkle, en la cabecera `User-Agent` habitual.
Ebbly no envía ningún perfil del sistema, ni información del hardware, ni identificador de
ningún tipo. El perfil de sistema opcional de Sparkle no está activado. El tratamiento que GitHub
da a esa petición se rige por la
[Declaración de Privacidad de GitHub](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
(en inglés).

Si aceptas una actualización, Sparkle la descarga de GitHub Releases. Cada actualización está
firmada. Sparkle comprueba la firma con la clave pública que lleva Ebbly antes de instalar
nada.

### Actualizaciones de tus otras apps

La página **Actualizaciones** busca versiones más recientes de las apps de tu Mac. Está **desactivada por omisión**. Mientras **Buscar
actualizaciones** esté desactivado, Ebbly no contacta con ninguna de las direcciones siguientes y no envía nada. Desactivarlo
también borra los resultados y las descargas guardados.

Cuando está activada, una comprobación pregunta a cada app solo en la fuente que esa app usa:

- **Apps que se actualizan con Sparkle:** la dirección del feed de la propia app y, solo si pulsas **Instalar**, la dirección de
  descarga de la propia app.
- **Apps de la App Store:** `https://itunes.apple.com/lookup`. La petición lleva solo el identificador de la app (bundle identifier)
  y la región de tu Mac (su código de país).
- **Apps hechas con Electron:** la dirección de actualización de la propia app, leída de la app (a menudo una página en `github.com`).
- **Homebrew:** Ebbly ejecuta `brew` en tu Mac, con la actualización automática y los análisis de Homebrew desactivados. `brew`
  lee el índice de Homebrew con su propia conexión; Ebbly no envía nada por sí mismo.

Una comprobación se hace cuando pulsas **Actualizar** o **Activar**, y cuando el Resumen analiza y la última
comprobación tiene más de diez minutos. Toda petición usa solo HTTPS (sigue redirecciones a otros servidores HTTPS, por ejemplo los servidores de archivos de GitHub y redes de distribución de contenido; se rechaza una redirección a otra cosa), no lleva cookies, se abandona tras 15 segundos sin respuesta y como máximo cuatro van a la vez. La cabecera `User-Agent` dice `Ebbly/` y la versión. Como en cualquier
petición web, cada uno de esos servidores puede ver tu dirección IP. Ebbly no envía la lista de tus apps, ni un perfil del
sistema, ni identificador alguno: a cada servidor solo se le pregunta por su propia app.

Ebbly solo instala una actualización cuya firma del desarrollador se comprueba, y guarda la versión anterior en la Papelera.

### Lo que no es Ebbly

Si vuelves a activar Apple Intelligence, macOS (no Ebbly) puede descargar sus modelos. Cuando
abres una app descargada, macOS puede comprobarla con Apple. Esas son conexiones propias de
macOS.

---

## Lo que Ebbly nunca hace

- Nunca envía a ningún sitio tu lista de archivos, las cifras de tu disco, tus ajustes, tu
  historial de limpiezas ni los nombres de tus cuentas.
- Nunca lee el contenido de tus documentos, fotos, correos o mensajes. La página Fotos es una excepción, y solo si la permites: mira arriba. El Análisis de malware es otra: lee los archivos de los lugares que revisa, para compararlos con las reglas de Apple, y no guarda nada de su contenido. Reducir el índice de Mail es la tercera: reescribe el índice de Mail en este Mac para que ocupe menos, no lee nada de él, no envía nada y guarda una copia hasta terminar. Privacidad es la cuarta: cuenta lo que guardan tus navegadores, como se describe arriba, y no envía nada.
- Nunca te pide crear una cuenta ni iniciar sesión.
- Nunca informa de fallos ni de uso, ni al desarrollador ni a nadie más.

### Sobre los permisos y el asistente

Ebbly pide algunas aprobaciones, cada una en el propio diálogo de macOS o en Ajustes del
Sistema, así que nunca ve tu contraseña:

- **Acceso total al disco**, para medir todo lo que hay en el disco y para leer el estado de
  Apple Intelligence.
- **Un asistente con privilegios**, un launch daemon (`com.alhusamia.ebbly.helper`) que realiza las
  pocas tareas que requieren un administrador. Solo acepta clientes firmados por el mismo equipo
  de desarrollo que Ebbly y ejecuta únicamente las operaciones que lleva integradas.
- **Un perfil de configuración**, solo si desactivas una política de Debloat.
- **Fotos**, solo si pulsas Permitir en la página Fotos, para encontrar fotos parecidas y vídeos grandes y mover los que elijas a Eliminados.
- **Notificaciones**, para avisarte cuando algo ha terminado o te necesita.

Lo que pueden hacer el asistente y el perfil está en [SECURITY.es.md](SECURITY.es.md).

---

## Menores

Ebbly es una utilidad para macOS y no está dirigida a menores. No recoge información personal
de nadie, sea cual sea su edad.

## Cambios en esta política

Si cambia el comportamiento de Ebbly, este documento cambia con él, y también cambia la fecha
de arriba. El historial de este archivo es público en este repositorio, así que puedes ver
exactamente qué cambió y cuándo.

## Contacto

Preguntas sobre la privacidad o sobre cualquier cosa de este documento:

[GitHub Issues](https://github.com/alhusamia/ebbly-downloads/issues)
