<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-logo-on-dark.svg">
    <img src="resources/clomiusam-logo.svg" alt="Clomiusam" width="420">
  </picture>
</p>

<p align="center">
  <b>El entorno de programación de Distamus.</b><br>
  Una app nativa para Windows, rápida, en español y a tu gusto.<br>
  <sub>Última versión: <b>0.1.15</b> · <a href="../../releases/latest">Descargar</a></sub>
</p>

<p align="center">
  <b>Español</b> · <a href="README.md">English</a>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Versión 0.1.15" src="https://img.shields.io/badge/versi%C3%B3n-0.1.15-7857FF"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-7857FF">
  <img alt="Estado: vista previa" src="https://img.shields.io/badge/estado-vista%20previa-B8A2FF">
  <img alt="Gratis" src="https://img.shields.io/badge/precio-gratis-4338CA">
</p>

---

## Capturas

| Bienvenida | Ajustes y temas |
| --- | --- |
| ![Página de bienvenida de Clomiusam](docs/screenshots/bienvenida.png) | ![Ajustes con la galería de 15 temas](docs/screenshots/ajustes-temas.png) |

| Tema claro (Clomiusam Alba) | Tema Thalassia |
| --- | --- |
| ![Clomiusam con el tema claro Alba](docs/screenshots/tema-claro-alba.png) | ![Ajustes con el tema Thalassia](docs/screenshots/tema-thalassia.png) |

| Paleta de comandos | Métodos abreviados de teclado |
| --- | --- |
| ![Paleta de comandos buscando un tema](docs/screenshots/paleta-de-comandos.png) | ![Métodos abreviados de teclado](docs/screenshots/metodos-abreviados.png) |

| Acerca de | Pantalla de carga |
| --- | --- |
| ![Acerca de Clomiusam](docs/screenshots/acerca-de.png) | ![El logo de Clomiusam rellenándose mientras carga](docs/screenshots/carga.png) |

## Novedades en 0.1.15

- **Claude Code en su propio panel.** El agente de programación de Anthropic, la herramienta de verdad, en un panel con su icono en la barra lateral (Ctrl+Esc). Si no lo tienes, Clomiusam te ofrece instalarlo.
- **Uso y créditos.** Los tokens y el coste de la sesión, del día y del mes, los últimos 7 días y los modelos usados, en un panel y resumidos en la barra de estado. Se calcula en tu equipo con los registros de Claude Code; no se envía nada.
- **Git como en VS Code.** El explorador marca cada archivo con su estado (U nuevo, M modificado, A añadido, D eliminado) y los colores de Git, y las carpetas con cambios llevan un punto.
- **Push y pull que no se atascan.** Usan la cuenta de GitHub que conectaste en Clomiusam, sin pedir contraseñas ni tirar de credenciales antiguas de Windows.
- **Deshacer un commit sin subir**, sin perder sus cambios, y un aviso claro de los commits que aún no están en GitHub.
- **La pestaña GitHub dice a qué repositorio está conectado tu proyecto**, y si está al día.

## Qué tiene

- **App de escritorio nativa.** Clomiusam se abre en su propia ventana, con su icono, sin navegador de por medio. Su núcleo está escrito en Rust y ocupa menos de 1 MB.
- **Tus carpetas de verdad.** Abre, edita y guarda archivos de tu disco. Lo que borras va a la Papelera de Windows.
- **En español** desde el primer arranque, sin instalar nada.
- **Temas:** 15 temas y uno personalizado con tus colores, redondeo y separación de paneles.
- **Ajustes pensados para personas.** Lo importante a mano y con buscador. La lista técnica completa sigue ahí para quien la necesite.
- **Interfaz propia:** paneles flotantes, barra superior con buscador de acciones y accesos rápidos, y pantalla de carga con el logo. La barra de título de Windows ya no está: minimizar, maximizar y cerrar viven en la barra de Clomiusam, como en los editores modernos.
- **Código en color:** resaltado de sintaxis para 48 lenguajes, incluido de serie.
- **Claude Code integrado:** en su propio panel, que puedes mover a cualquier barra lateral, con el uso de la sesión siempre a la vista.
- **Uso y créditos:** cuánto has usado hoy, esta sesión y este mes, en tokens y en coste estimado.
- **Git y GitHub integrados:** un panel rediseñado para hacer commits, cambiar de rama, sincronizar y ver el historial. El explorador y el margen del editor muestran qué ha cambiado, con los colores de Git. Conecta tu cuenta de GitHub para ver, clonar y enlazar tus repositorios, también los privados.
- **Visores de archivos:** abre documentos de Word (.docx) como páginas, con buscador y zoom, e imágenes SVG como imagen, con un botón para editar su código al lado.
- **Terminal de verdad:** PowerShell o CMD, con Ctrl+Ñ o el botón de la barra superior. Al cerrar Clomiusam se cierra todo lo que abriste en ella.
- **Extensiones** desde Open VSX.
- **Gratis y con la telemetría apagada.**

## Descargar

Descarga el instalador (`Clomiusam-<versión>-x64-setup.exe`) desde **[Releases](../../releases)** y ábrelo. Se instala solo para tu usuario, sin pedir permisos de administrador, y se desinstala desde la Configuración de Windows.

**Actualizaciones:** al abrir Clomiusam se comprueba una sola vez si hay una versión nueva y, si la hay, te avisa con un botón para descargarla. Clomiusam no deja nada funcionando en segundo plano: ni servicios, ni tareas programadas, ni inicio automático. Puedes desactivar la comprobación en *Ajustes → Inicio* o hacerla cuando quieras desde *Ayuda → Buscar actualizaciones*.

Requisitos:
- Windows 10 u 11 (x64).
- El runtime de Microsoft Edge WebView2. Viene incluido en Windows 11; en Windows 10 se puede descargar de Microsoft.

## Estado

Clomiusam está en **vista previa**.

Próximamente:
- **Más paneles de IA:** Codex y Gemini CLI, como Claude Code, con su uso en la misma zona de créditos.
- Un diff de cada cambio de la IA antes de aplicarlo.
- Detección de cambios hechos fuera del editor.
- Tareas y depuración.
- Versión para Windows ARM64.

## Licencia

Clomiusam es **software propietario de Distamus**, de uso gratuito. Consulta [LICENSE.md](LICENSE.md). El código fuente no es público.

Clomiusam incluye componentes de código abierto con sus propias licencias. Consulta [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

"Distamus" y "Clomiusam" son marcas de Distamus. Las marcas de terceros pertenecen a sus respectivos propietarios.
