<h1 align="center">Clomiusam &amp; Clomiusam Nano</h1>

<p align="center">
  <b>Dos editores de código de Distamus para Windows.</b><br>
  Uno completo y otro mínimo. Los dos, gratis.<br>
  <sub>Web: <a href="https://clomiusam.vercel.app/">clomiusam.vercel.app</a></sub>
</p>

<p align="center">
  <b>Español</b> · <a href="README.md">English</a>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-logo-on-dark.svg"><img src="resources/clomiusam-logo.svg" alt="Clomiusam" width="192"></picture></p>
      <p><b>El completo, para el trabajo de cada día.</b></p>
      <ul>
        <li>Extensiones de Open VSX</li>
        <li>15 temas y el tuyo</li>
        <li>Git y GitHub, puntos de control y ejecutar con un botón</li>
        <li>Instalador o portable</li>
      </ul>
      <p><sub>Versión 0.1.17 · vista previa</sub></p>
      <p><a href="../../releases/tag/Clomiusam"><b>Descargar Clomiusam</b></a> · <a href="#clomiusam">Saber más</a></p>
    </td>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-nano-logo-on-dark.svg"><img src="resources/clomiusam-nano-logo.svg" alt="Clomiusam Nano" width="267"></picture></p>
      <p><b>El mínimo, para abrir, tocar y seguir.</b></p>
      <ul>
        <li>Un solo archivo de 1,2 MB, sin instalar</li>
        <li>Escrito en Rust, sin motor web</li>
        <li>Terminal, agentes de IA y Git</li>
        <li>1,4 MB de memoria recién abierto</li>
      </ul>
      <p><sub>Versión 0.1.3 · prototipo</sub></p>
      <p><a href="../../releases/tag/Nano"><b>Descargar Nano</b></a> · <a href="#clomiusam-nano">Saber más</a></p>
    </td>
  </tr>
</table>

---

## Clomiusam Nano

<picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-nano-logo-on-dark.svg"><img src="resources/clomiusam-nano-logo.svg" alt="Clomiusam Nano" width="346"></picture>

Un editor mínimo y aparte de Clomiusam, escrito en Rust, que no necesita WebView2 ni instalación. Está en la versión **0.1.3** y es un prototipo: guarda copia de lo importante.

![Clomiusam Nano con el código y una terminal abiertos](docs/screenshots/nano.webp)

| Git en Nano | Aviso de versión nueva |
| --- | --- |
| ![El panel de Git de Nano con los cambios de un archivo](docs/screenshots/nano-git.webp) | ![Nano enseña qué trae una versión nueva, con los botones Descargar y Ahora no](docs/screenshots/nano-version.webp) |

- **Poca memoria.** Recién abierto usa 1,4 MB de memoria privada en nuestras pruebas.
- **Terminal y agentes.** Claude Code, Codex, Gemini, OpenCode, Copilot, Qwen Code y Cursor, si ya los tienes instalados.
- **Git, versiones de cada archivo y vista previa** de proyectos de Astro, Vite o Next.js.
- **Visor de Markdown y de SVG**, y los temas de las extensiones que ya tengas.

**Nuevo en la 0.1.3:** el botón **Actualizar** cambia Nano por la versión nueva en su sitio, sin dejar copias y sin tocar tus accesos directos.

**En la 0.1.2:** elimina archivos y carpetas desde el explorador, con el botón derecho o Supr. Pregunta antes, y van a la Papelera de Windows.

### Descargar Nano

| Tu equipo | Archivo |
| --- | --- |
| La mayoría (Intel o AMD) | [`ClomiusamNano-0.1.3-x64.exe`](../../releases/download/Nano/ClomiusamNano-0.1.3-x64.exe) |
| Windows en ARM (Snapdragon) | [`ClomiusamNano-0.1.3-arm64.exe`](../../releases/download/Nano/ClomiusamNano-0.1.3-arm64.exe), aún sin probar en un equipo ARM |

Es un solo archivo: ponlo donde quieras y ábrelo. No lleva firma digital, así que Windows puede avisar la primera vez. Las huellas SHA-256 están en [`nano.json`](nano.json).

**Versiones nuevas:** al abrirse, Nano lee `nano.json` una vez. Si hay una versión nueva, avisa y enseña qué trae, con un botón para actualizar: la descarga, comprueba su huella y la pone en el sitio de la anterior. No lo hace por su cuenta. Desde la 0.1.2 o anteriores, cierra Nano y pon el archivo nuevo en lugar del viejo, con el mismo nombre, por última vez. Se puede apagar en *Configuración → Notificaciones*.

---

## Clomiusam

<picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-logo-on-dark.svg"><img src="resources/clomiusam-logo.svg" alt="Clomiusam" width="248"></picture>

El entorno de programación completo: una app nativa para Windows, rápida, en español y a tu gusto.

<p align="center">
  <img src="docs/screenshots/portada.webp" alt="El icono de Clomiusam, abierto en una barra de tareas" width="860">
</p>

### Capturas

**Ejecutar un archivo**

![Un programa de Python y su resultado en el panel Ejecución](docs/screenshots/ejecutar.webp)

| Extensiones de Open VSX | Ajustes y temas |
| --- | --- |
| ![La ficha de Claude Code en la sección de extensiones](docs/screenshots/extensiones.webp) | ![Ajustes con la galería de temas](docs/screenshots/ajustes.webp) |

| Tu propio tema | Atajos de teclado (tema Clomiusam Alba) |
| --- | --- |
| ![Un tema personalizado en verde y ámbar](docs/screenshots/propio.webp) | ![La lista de métodos abreviados de teclado, con un tema claro](docs/screenshots/atajos.webp) |

| Git y GitHub (tema Thalassia) | Puntos de control (tema Hanami) |
| --- | --- |
| ![El panel de Git con un cambio pendiente](docs/screenshots/git.webp) | ![Un punto de control guardado, con los botones Comparar y Restaurar](docs/screenshots/puntos.webp) |

| Terminal | Paleta de comandos |
| --- | --- |
| ![PowerShell dentro de Clomiusam](docs/screenshots/terminal.webp) | ![Paleta de comandos buscando un tema](docs/screenshots/paleta.webp) |

### Novedades en 0.1.17

- **Extensiones con su ficha.** Busca en Open VSX y mira la descripción, la versión, las descargas y la licencia antes de instalar.
- **Claude Code, con la extensión oficial de Anthropic.** Se instala desde la sección de extensiones y sustituye al panel propio que tenía Clomiusam.
- **Uso de agentes.** Qué modelos usas más, los tokens y un coste estimado, por días o en total. Lee los registros que Claude Code, Codex, Antigravity y Grok dejan en tu equipo, y guarda el historial aparte para que no se pierda si esas herramientas borran los suyos.
- **Menos memoria.** Recién abierto ocupa cerca de un 30 % menos que antes en nuestras pruebas, y suelta más al minimizar la ventana.
- **Git descansa.** Con un repositorio abierto, Clomiusam ya no consulta su estado sin parar cuando no cambia nada.
- **Visor de imágenes mejorado.** Las imágenes se ven siempre enteras y centradas, con zoom y arrastre. También puedes reducir su peso (WebP, JPEG o PNG) y moverlas a otra carpeta, y ya no sale el aviso de archivo binario.
- **Ctrl+A solo selecciona texto.** En el panel de una extensión ya no marca la ventana entera.
- **Versión para Windows en ARM**, con instalador y portable.
- **Botones y paneles renovados.**

### Qué tiene

- **App de escritorio nativa.** Clomiusam se abre en su propia ventana, con su icono, sin navegador de por medio. Su núcleo está escrito en Rust y ocupa menos de 2 MB.
- **Tus carpetas de verdad.** Abre, edita y guarda archivos de tu disco. Lo que borras va a la Papelera de Windows.
- **En español** desde el primer arranque, sin instalar nada.
- **Temas:** 15 temas y uno personalizado con tus colores, redondeo y separación de paneles.
- **Ajustes pensados para personas.** Lo importante a mano y con buscador. La lista técnica completa sigue ahí para quien la necesite.
- **Interfaz propia:** paneles flotantes, barra superior con buscador de acciones y accesos rápidos, y pantalla de carga con el logo. La barra de título de Windows ya no está: minimizar, maximizar y cerrar viven en la barra de Clomiusam, como en los editores modernos.
- **Código en color:** resaltado de sintaxis para 48 lenguajes, incluido de serie.
- **Ejecutar sin configurar:** Ctrl+Alt+N encuentra el compilador, compila si hace falta y enseña el resultado.
- **Puntos de control:** guarda cómo está el proyecto, compáralo más tarde y vuelve a ese momento si algo sale mal.
- **Uso de agentes:** los modelos de IA que más usas, sus tokens y su coste estimado. El coste sale de los precios públicos y puede no coincidir con tu factura.
- **Git y GitHub integrados:** un panel rediseñado para hacer commits, cambiar de rama, sincronizar y ver el historial. El explorador y el margen del editor muestran qué ha cambiado, con los colores de Git. Conecta tu cuenta de GitHub para ver, clonar y enlazar tus repositorios, también los privados.
- **Visores de archivos:** abre documentos de Word (.docx) como páginas, con buscador y zoom, e imágenes SVG como imagen, con un botón para editar su código al lado.
- **Terminal de verdad:** PowerShell o CMD, con Ctrl+Ñ o el botón de la barra superior. Al cerrar Clomiusam se cierra todo lo que abriste en ella.
- **Extensiones** desde Open VSX, como Claude Code, Python o Java.
- **Gratis y con la telemetría apagada.**

### Descargar

Descarga el archivo de tu equipo desde **[Releases](../../releases/tag/Clomiusam)**:

| Tu equipo | Instalador | Portable |
| --- | --- | --- |
| La mayoría (Intel o AMD) | `Clomiusam-0.1.17-x64-setup.exe` | `Clomiusam-0.1.17-x64-portable.zip` |
| Windows en ARM (Snapdragon) | `Clomiusam-0.1.17-arm64-setup.exe` | `Clomiusam-0.1.17-arm64-portable.zip` |

El instalador es solo para tu usuario, no pide permisos de administrador y se desinstala desde la Configuración de Windows. La versión portable se descomprime en una carpeta y se abre con `Clomiusam.exe`.

Si actualizas, cierra antes las ventanas de Clomiusam que tengas abiertas.

**Actualizaciones:** al abrir Clomiusam se comprueba una sola vez si hay una versión nueva y, si la hay, te avisa con un botón para descargarla. Clomiusam no deja nada funcionando en segundo plano: ni servicios, ni tareas programadas, ni inicio automático. Puedes desactivar la comprobación en *Ajustes → Inicio* o hacerla cuando quieras desde *Ayuda → Buscar actualizaciones*.

Requisitos de Clomiusam:
- Windows 10 u 11, x64 o ARM64.
- El runtime de Microsoft Edge WebView2. Viene incluido en Windows 11; en Windows 10 se puede descargar de Microsoft.

---

## Estado

Clomiusam está en **vista previa** y Clomiusam Nano es un **prototipo**.

Próximamente:
- Una imagen de fondo para la ventana.
- Errores explicados con palabras sencillas, sin usar IA.
- Un buscador mejor.

## Licencia

Clomiusam es **software propietario de Distamus**, de uso gratuito. Consulta [LICENSE.md](LICENSE.md). El código fuente no es público.

Clomiusam incluye componentes de código abierto con sus propias licencias. Consulta [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

"Distamus" y "Clomiusam" son marcas de Distamus. Las marcas de terceros pertenecen a sus respectivos propietarios.
