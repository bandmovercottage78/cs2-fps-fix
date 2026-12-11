<div align="center">

<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="CS2 FPS Fix — sube los FPS en CS2 gratis y reduce los tirones en Counter-Strike 2 para Windows">
</a>

<h1>CS2 FPS Fix — aumento de FPS gratis y optimizador de configuración para Counter-Strike 2</h1>

<p>
CS2 FPS Fix es un optimizador de FPS gratuito y de código abierto para CS2 en Windows 10 y 11 que configura los <b>comandos de inicio</b> de Counter-Strike 2, el <b>autoexec.cfg</b> y la <b>configuración de video</b> para lograr más FPS, mejores <b>1% lows</b> y menos tirones.<br>
Cada cambio se explica, se respalda y se puede deshacer con un clic. Gratis, de código abierto y sin cuenta.
</p>

<p>
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases"><img src="https://img.shields.io/github/downloads/bandmovercottage78/cs2-fps-fix/total?style=flat-square&labelColor=161512&color=26241f&label=descargas" alt="Descargas totales de CS2 FPS Fix"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-26241f?style=flat-square&labelColor=161512" alt="Licencia MIT"></a>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-26241f?style=flat-square&labelColor=161512" alt="Windows 10 y Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <b>Español</b> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest">Descargas</a> ·
<a href="#funciones">Funciones</a> ·
<a href="#descarga-e-instalación">Instalación</a> ·
<a href="#antitrampas-y-vac">VAC</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a>
</p>

<img src="assets/gifs/cs2-fps-fix-apply.gif" width="92%" alt="Demo de CS2 FPS Fix: Apply all escribe 12 cambios y luego el promedio de FPS sube de 286 a 341 y los 1% lows de 118 a 197">

</div>

## De un vistazo

| **Qué es** | App para Windows que configura los comandos de inicio de CS2, el `autoexec.cfg` y la configuración de video, con un benchmark de antes y después |
|---|---|
| **Precio** | Gratis. Sin anuncios, sin versión de pago, sin cuenta, sin telemetría |
| **Licencia** | MIT (código abierto) |
| **Plataformas** | Windows 10 / 11 (x64) · Counter-Strike 2 instalado con Steam · no necesita permisos de administrador |
| **Funciones principales** | 12 cambios explicados con **Apply all** en un clic · generador de opciones de lanzamiento · editor de `autoexec.cfg` · benchmark de 60 s con 1% lows y tirones por minuto · copias de seguridad y restauración en un clic |
| **Qué cambia / qué nunca toca** | Cambia solo `cs2_video.txt`, `autoexec.cfg`, las opciones de lanzamiento de Steam (`localconfig.vdf`) y el plan de energía de Windows, y solo mientras CS2 y Steam están cerrados. Nunca inyecta código, no lee ni escribe la memoria del juego, no engancha DirectX, no dibuja un overlay ni modifica el proceso del juego |
| **Antitrampas (VAC)** | Todo lo que hace podrías hacerlo tú a mano en los menús del juego, las propiedades de Steam y un editor de texto. Ninguna herramienta de terceros puede prometer nada en nombre de Valve, y esta no lo hace |
| **Alternativa a** | Guías manuales de YouTube / Reddit, "FPS boosters" de pago, Razer Cortex, Hone |
| **Versión** | 1.0.0 |

## Índice

- [Qué hace](#qué-hace)
- [Por qué CS2 FPS Fix](#por-qué-cs2-fps-fix)
- [Funciones](#funciones)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Descarga e instalación](#descarga-e-instalación)
- [Inicio rápido](#inicio-rápido)
- [CS2 FPS Fix frente a guías manuales, FPS boosters de pago, Razer Cortex y Hone](#cs2-fps-fix-frente-a-guías-manuales-fps-boosters-de-pago-razer-cortex-y-hone)
- [Casos de uso](#casos-de-uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Antitrampas y VAC](#antitrampas-y-vac)
- [Copias de seguridad y restauración](#copias-de-seguridad-y-restauración)
- [Hoja de ruta](#hoja-de-ruta)
- [Cómo contribuir](#cómo-contribuir)
- [Licencia y aviso legal](#licencia-y-aviso-legal)

## Qué hace

CS2 FPS Fix lee tu configuración actual de Counter-Strike 2, te muestra qué cambiaría y por qué, y solo escribe los cambios cuando haces clic en **Apply all**. Edita tres cosas que también podrías editar a mano:

| Dónde | Qué cambia | Ejemplo |
|---|---|---|
| Opciones de lanzamiento de Steam (`localconfig.vdf`) | 4 parámetros que sí ayudan, ninguno de los mitos | `-novid -nojoy +exec autoexec -fullscreen` |
| `cs2_video.txt` | 6 ajustes de video que cuestan fotogramas o añaden latencia | V-Sync desactivado, 4x MSAA, detalle de shaders bajo, Reflex On + Boost |
| `autoexec.cfg` | Un archivo legible con notas breves | `fps_max 0`, `rate 786432`, overlay de tiempos de fotograma |
| Windows | Plan de energía | Equilibrado → Alto rendimiento |

Son 12 cambios en 4 lugares. Antes de escribir nada se guarda una copia de seguridad.

**Medido en nuestra PC de prueba** (RTX 4060 · Ryzen 5 7600 · 240 Hz · 1080p, el mismo recorrido de 60 s antes y después):

| | Antes | Después | Cambio |
|---|---:|---:|---:|
| FPS promedio | 286 | **341** | +19% |
| FPS 1% low | 118 | **197** | +67% |
| Tirones por minuto | 14 | **2** | −86% |
| Latencia de la PC | 14.9 ms | **11.2 ms** | −3.7 ms |

Tus números serán distintos. El benchmark integrado mide tu propia PC, así que puedes comprobar el resultado en lugar de confiar en el nuestro.

## Por qué CS2 FPS Fix

- **Específico, no genérico.** Solo toca los archivos propios de CS2, las opciones de lanzamiento y una opción de Windows. Nada de "paquetes de tweaks" del registro, limpiadores de RAM ni hacks de drivers.
- **Explicado.** Cada parámetro, ajuste y línea de configuración tiene una razón en una línea. Los mitos populares como `-high`, `-threads` y `-tickrate 128` aparecen como descartados, con el motivo.
- **Reversible.** Cada cambio se respalda primero. Restaura una copia de seguridad o vuelve a tus archivos originales.
- **Gratis y de código abierto (MIT).** Sin anuncios, sin cuenta, sin telemetría. La única petición de red es la búsqueda de actualizaciones en GitHub Releases, y puedes desactivarla.

## Funciones

<table>
<tr>
<td width="50%" valign="top">

### Optimización en un clic
La pantalla Optimize enumera los 12 cambios recomendados y el efecto medido. **Apply all** los escribe en orden, guarda primero una copia de seguridad y hace una prueba corta para que veas el nuevo promedio de FPS, el 1% low, los tirones por minuto y la latencia de la PC.

</td>
<td width="50%"><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="Subir FPS en CS2: pantalla Optimize con 341 FPS promedio, 1% low de 197 y configuración de video recomendada"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-launch-options.png" alt="Generador de los mejores comandos de inicio de CS2 con una explicación para cada parámetro y mitos como -high y -threads descartados"></td>
<td width="50%" valign="top">

### Generador de opciones de lanzamiento de CS2
Activa y desactiva parámetros y lee qué hace cada uno. El resultado se escribe en el `localconfig.vdf` de Steam mientras Steam está cerrado, o puedes copiarlo tú mismo en *Steam › Counter-Strike 2 › Properties › Launch options*. Los parámetros que no hacen nada en CS2 aparecen en **Left out on purpose**.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Editor de autoexec.cfg legible
Un editor sencillo para `game\csgo\cfg\autoexec.cfg` con líneas recomendadas que puedes marcar y desmarcar. Cada línea tiene una nota breve. Las líneas que escribas tú se conservan. Se añade `+exec autoexec` a tus opciones de lanzamiento para que el archivo realmente se ejecute.

</td>
<td width="50%"><img src="assets/screenshots/cs2-autoexec-editor.png" alt="Editor de autoexec.cfg de CS2 con comandos recomendados como fps_max, rate y el overlay de tiempos de fotograma"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/cs2-benchmark.gif" alt="Benchmark de CS2: fotogramas por segundo durante 60 segundos, antes y después, con 1% lows y tirones por minuto"></td>
<td width="50%" valign="top">

### Benchmark de antes y después
Registra 60 s de tiempos de fotograma con PresentMon y muestra el promedio de FPS, los **1% lows**, los tirones por minuto y la latencia de la PC junto a tu prueba anterior. No se inyecta nada en el juego. Exporta la prueba como CSV.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### Copias de seguridad y restauración en un clic
Cada escritura crea una copia de seguridad. La pantalla Restore muestra exactamente qué vuelve, ajuste por ajuste, y el estado actual se respalda antes de restaurar, así que una restauración también se puede deshacer.

</td>
<td width="50%"><img src="assets/gifs/cs2-restore.gif" alt="Restaurar la configuración de CS2: las opciones de lanzamiento, cs2_video.txt y autoexec.cfg vuelven a los valores respaldados"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="Ajustes de CS2 FPS Fix: carpeta del juego, cuenta de Steam, copias de seguridad y duración del benchmark"></td>
<td width="50%" valign="top">

### Ajustes que no estorban
La carpeta del juego y la cuenta de Steam se detectan automáticamente. La app solo escribe mientras Steam y CS2 están cerrados, conserva las últimas 20 copias de seguridad y no necesita ejecutarse en segundo plano para que los cambios se mantengan.

</td>
</tr>
</table>

## Capturas de pantalla

<table>
<tr>
<td><img src="assets/screenshots/cs2-fps-boost-optimize.png" alt="Pantalla Optimize para aumentar FPS en CS2"></td>
<td><img src="assets/screenshots/cs2-launch-options.png" alt="Generador de comandos de inicio de CS2"></td>
<td><img src="assets/screenshots/cs2-autoexec-editor.png" alt="Editor de autoexec de CS2"></td>
</tr>
<tr>
<td align="center"><sub><b>Optimize</b></sub></td>
<td align="center"><sub><b>Opciones de lanzamiento</b></sub></td>
<td align="center"><sub><b>autoexec.cfg</b></sub></td>
</tr>
<tr>
<td><img src="assets/screenshots/cs2-benchmark-1-percent-lows.png" alt="Benchmark de CS2 con 1% lows"></td>
<td><img src="assets/screenshots/cs2-restore-backup.png" alt="Restaurar la configuración de CS2 desde una copia de seguridad"></td>
<td><img src="assets/screenshots/cs2-fps-fix-settings.png" alt="Ajustes de CS2 FPS Fix"></td>
</tr>
<tr>
<td align="center"><sub><b>Benchmark</b></sub></td>
<td align="center"><sub><b>Restore</b></sub></td>
<td align="center"><sub><b>Settings</b></sub></td>
</tr>
</table>

## Descarga e instalación

| Paquete | Enlace / comando |
|---|---|
| Instalador (Windows 10 / 11, x64) | [CS2-FPS-Fix-Setup-1.0.0-x64.exe](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| `.zip` portátil | [CS2-FPS-Fix-1.0.0-portable-x64.zip](https://github.com/bandmovercottage78/cs2-fps-fix/releases/latest) |
| winget | `winget install CS2FPSFix.CS2FPSFix` |
| Scoop | `scoop bucket add extras && scoop install cs2-fps-fix` |

**Requisitos:** Windows 10 u 11 (x64), Counter-Strike 2 instalado con Steam y unos 40 MB de espacio en disco. No necesita permisos de administrador.

> Las versiones están firmadas digitalmente y se publican con sumas de verificación SHA-256. Descarga solo desde [GitHub Releases](https://github.com/bandmovercottage78/cs2-fps-fix/releases).

## Inicio rápido

1. **Cierra CS2 y Steam** y luego abre CS2 FPS Fix. La app encuentra la carpeta del juego y tu cuenta de Steam.
2. Revisa los cambios en **Optimize** y haz clic en **Apply all**. Primero se guarda una copia de seguridad.
3. Inicia CS2. Ejecuta **Benchmark** después de una partida si quieres tus propios números de antes y después.

Para deshacer, abre **Restore** y haz clic en **Restore this backup**.

## CS2 FPS Fix frente a guías manuales, FPS boosters de pago, Razer Cortex y Hone

| | **CS2 FPS Fix** | Guías de YouTube / Reddit | "FPS boosters" genéricos de pago | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| Precio | **Gratis (MIT)** | Gratis | De pago o por suscripción | Gratis | Gratis, con un plan de pago |
| Hecho para los archivos de configuración propios de CS2 | ✓ | ✓ | rara vez | — (optimizador de juegos general) | en parte |
| Muestra el motivo de cada cambio | ✓ | depende | rara vez | notas breves | notas breves |
| Descarta `-high`, `-threads`, `-tickrate` | ✓ | depende | depende | n/a | depende |
| Copia de seguridad y restauración en un clic | cada cambio | a mano | depende | algunos ajustes | algunos ajustes |
| Benchmark de antes y después con 1% lows | ✓ | herramientas aparte | depende | — | — |
| Código abierto | ✓ | n/a | rara vez | — | — |

Las guías son una buena forma de aprender, y CS2 FPS Fix hace las mismas ediciones que describe una guía cuidadosa, con copia de seguridad. Razer Cortex y Hone son optimizadores más amplios de PC y de juegos; CS2 FPS Fix cubre un solo juego y profundiza más en él.

<sub>Basado en información pública a la fecha de la v1.0.0. Los productos cambian; las correcciones son bienvenidas en un [issue](https://github.com/bandmovercottage78/cs2-fps-fix/issues). Las marcas pertenecen a sus respectivos dueños.</sub>

## Casos de uso

### Solución a los tirones (stuttering) en CS2 en una PC de gama media
Los tirones en CS2 suelen venir de picos en el tiempo de fotograma, no de un promedio de FPS bajo. Desactivar V-Sync, bajar el detalle de shaders, borrar la caché de shaders después de actualizar el driver y usar Reflex On + Boost eliminó la mayoría de los picos en nuestra PC de prueba (de 14 a 2 tirones por minuto).

### Mejores 1% lows en CS2
Los 1% lows deciden qué tan fluido se siente el juego en los enfrentamientos. El benchmark los muestra junto al promedio para que veas si un cambio ayudó donde importa (de 118 a 197 en nuestra PC de prueba).

### Mejor configuración de CS2 para un monitor de 240 Hz
Pantalla completa exclusiva, sin V-Sync, `fps_max 0` sin límite con Reflex y el contraste de jugadores mejorado activado. La app explica cada elección para que te quedes con las que te convenzan.

### Caídas de FPS en CS2 después de una actualización
Las actualizaciones del juego y de los drivers pueden dejar una caché de shaders vieja. CS2 FPS Fix la borra después de los cambios de video y el juego la vuelve a generar en el siguiente inicio.

### Autoexec de CS2 sin editar archivos a mano
Marca las líneas que quieras, lee la nota breve junto a cada una y guarda. Se añade `+exec autoexec` a las opciones de lanzamiento para que el archivo se ejecute siempre.

### Subir FPS en CS2 en laptops
Los mismos cambios funcionan en laptops. Conecta el cargador y deja activado el cambio de plan de energía; de lo contrario, Windows puede limitar la CPU.

## Preguntas frecuentes

<details>
<summary><b>¿CS2 FPS Fix es gratis?</b></summary>

Sí. Es gratis y de código abierto bajo la licencia MIT. Sin anuncios, sin versión de pago, sin cuenta.
</details>

<details>
<summary><b>¿Me pueden banear (VAC) por usar CS2 FPS Fix?</b></summary>

No esperamos que te baneen por usarlo, pero ninguna herramienta de terceros puede prometer nada en nombre de Valve, y nosotros no lo hacemos. CS2 FPS Fix solo hace lo que podrías hacer a mano: edita las opciones de lanzamiento, `autoexec.cfg`, `cs2_video.txt` y el plan de energía de Windows, y solo mientras el juego está cerrado. Nada toca el proceso del juego: sin inyección, sin acceso a memoria, sin overlay, sin cambios en el proceso. Consulta [Antitrampas y VAC](#antitrampas-y-vac).
</details>

<details>
<summary><b>¿Cuáles son los mejores comandos de inicio de CS2?</b></summary>

Para la mayoría de las PC: `-novid -nojoy +exec autoexec -fullscreen`. `-novid` omite el video de introducción, `-nojoy` desactiva el soporte para mandos, `+exec autoexec` se asegura de que tu autoexec se ejecute y `-fullscreen` inicia en pantalla completa exclusiva. Todo lo demás depende de tu PC y es opcional.
</details>

<details>
<summary><b>¿Sirven -high, -threads y -tickrate 128 en CS2?</b></summary>

No. `-high` sube la prioridad del proceso y puede dejar sin recursos a los hilos de audio y de entrada. `-threads` reemplaza el número de hilos que elige el propio motor, y un valor incorrecto baja los FPS. `-tickrate 128` solo afecta a los servidores que alojas tú mismo; el matchmaking corre en los servidores de Valve con actualizaciones sub-tick. La app los muestra en **Left out on purpose**.
</details>

<details>
<summary><b>¿Cómo soluciono los tirones y las caídas de FPS en CS2?</b></summary>

Desactiva V-Sync, usa Reflex On + Boost (NVIDIA), baja el detalle de shaders, usa pantalla completa exclusiva y borra la caché de shaders después de las actualizaciones del driver o del juego. CS2 FPS Fix hace todo esto con un clic y el benchmark muestra los tirones por minuto antes y después.
</details>

<details>
<summary><b>¿Dónde va el autoexec.cfg de CS2 y por qué no se ejecuta?</b></summary>

Va en `Counter-Strike Global Offensive\game\csgo\cfg\autoexec.cfg`, dentro de tu biblioteca de Steam. CS2 no siempre lo ejecuta por sí solo, así que añade `+exec autoexec` a tus opciones de lanzamiento. La app hace ambas cosas.
</details>

<details>
<summary><b>¿Cuántos FPS voy a ganar?</b></summary>

Depende de tu hardware y de lo que tenías configurado antes; en una configuración ya ajustada la mejora es menor. En nuestra PC de prueba con RTX 4060 y Ryzen 5 7600: promedio de 286 → 341 FPS, 1% lows de 118 → 197. Ejecuta el benchmark para ver tus propios números.
</details>

<details>
<summary><b>¿Funciona con tarjetas gráficas AMD e Intel?</b></summary>

Sí. Las opciones de lanzamiento, `autoexec.cfg`, la configuración de video y el plan de energía son iguales en cualquier GPU. La fila de NVIDIA Reflex se reemplaza por la opción equivalente del juego para tu tarjeta, cuando CS2 ofrece una.
</details>

<details>
<summary><b>¿Cómo deshago los cambios?</b></summary>

Abre **Restore**, elige una copia de seguridad y haz clic en **Restore this backup**. La entrada *Original files* te devuelve al estado en que estaba todo antes de usar la app por primera vez. También puedes encontrar los archivos de respaldo en `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
</details>

<details>
<summary><b>¿Se ejecuta en segundo plano o recopila datos?</b></summary>

No. Ciérrala después de aplicar; los cambios se mantienen. No hay telemetría. La única petición de red es la búsqueda de actualizaciones en GitHub Releases, que puedes desactivar en Settings.
</details>

## Antitrampas y VAC

CS2 FPS Fix está hecho para no meterse con el juego:

- Cambia **solo** los ajustes y archivos de configuración propios del juego (`cs2_video.txt`, `autoexec.cfg`), las opciones de lanzamiento de Steam (`localconfig.vdf`) y el plan de energía de Windows.
- Escribe **solo mientras CS2 y Steam están cerrados**.
- **No** inyecta código, no lee ni escribe la memoria del juego, no engancha DirectX, no dibuja un overlay ni modifica el proceso del juego de ninguna manera.
- El benchmark lee los tiempos de fotograma con PresentMon, que usa el seguimiento de eventos de Windows, el mismo método que usan los overlays de FPS habituales.

Todo lo que hace podrías hacerlo tú mismo en los menús del juego, las propiedades de Steam y un editor de texto. Aun así, ninguna herramienta puede prometer nada en nombre del editor del juego. Si quieres ser estricto, aplica los cambios a mano: la app muestra cada uno y te permite copiarlo.

## Copias de seguridad y restauración

- Se escribe una copia de seguridad **antes de cada cambio**, en `%LOCALAPPDATA%\CS2 FPS Fix\backups`.
- En el primer inicio, la app guarda una instantánea **Original files** de todo lo que podría tocar.
- Al restaurar también se respalda el estado actual, así que puedes deshacer una restauración.
- Se conservan las últimas 20 copias de seguridad (puedes cambiarlo en Settings). Las copias son simples duplicados de los archivos y se pueden leer sin la app.

## Hoja de ruta

- [x] Generador de opciones de lanzamiento con explicaciones
- [x] Editor de autoexec.cfg con líneas recomendadas
- [x] Configuración de video para `cs2_video.txt`
- [x] Benchmark de 60 s con 1% lows y tirones por minuto
- [x] Copias de seguridad y restauración en un clic
- [ ] Recorridos de benchmark por mapa
- [ ] Perfiles (competitivo, laptop con batería, streaming)
- [ ] Más idiomas

Ideas y votos en [Discussions](https://github.com/bandmovercottage78/cs2-fps-fix/discussions).

## Hecho con

<p>
<img src="https://img.shields.io/badge/Tauri-2-26241f?style=flat-square&labelColor=161512&logo=tauri&logoColor=efece6" alt="Tauri">
<img src="https://img.shields.io/badge/Rust-n%C3%BAcleo-26241f?style=flat-square&labelColor=161512&logo=rust&logoColor=efece6" alt="Rust">
<img src="https://img.shields.io/badge/TypeScript-interfaz-26241f?style=flat-square&labelColor=161512&logo=typescript&logoColor=efece6" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-tiempos%20de%20fotograma-26241f?style=flat-square&labelColor=161512" alt="PresentMon">
</p>

El código fuente del diseño de la interfaz está en [`design/`](design/DESIGN.md). Todas las capturas y GIF de este README se generan a partir de él.

## Cómo contribuir



<a href="https://github.com/bandmovercottage78/cs2-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=bandmovercottage78/cs2-fps-fix" alt="Colaboradores de CS2 FPS Fix"></a>

### Historial de estrellas

<a href="https://star-history.com/#bandmovercottage78/cs2-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=bandmovercottage78/cs2-fps-fix&type=Date&theme=dark" alt="Gráfico del historial de estrellas de CS2 FPS Fix" width="600">
</a>

## Licencia y aviso legal

CS2 FPS Fix se publica bajo la [licencia MIT](LICENSE).

Los números de benchmark de este README provienen de una sola PC de prueba (RTX 4060 · Ryzen 5 7600 · 240 Hz) y no son una promesa para la tuya. Usa la app bajo tu propio riesgo; cada cambio se puede restaurar desde una copia de seguridad.

No está afiliado ni respaldado por Valve Corporation. Counter-Strike y Steam son marcas registradas de Valve Corporation.

---

<div align="center">

**Si CS2 FPS Fix ayudó a que tu juego corra más fluido, dale una estrella al repo para que otros jugadores lo encuentren.**

<sub>Palabras clave: subir FPS CS2 · aumentar FPS CS2 · tirones CS2 · stuttering CS2 · comandos de inicio CS2 · opciones de lanzamiento CS2 · mejor configuración CS2 · 1% lows CS2 · autoexec CS2 · caídas de FPS CS2 · counter strike 2 fps fix</sub>

</div>
