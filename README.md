<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-logo-on-dark.svg">
    <img src="resources/clomiusam-logo.svg" alt="Clomiusam" width="420">
  </picture>
</p>

<p align="center">
  <b>The code editor by Distamus.</b><br>
  A native Windows app: fast, in your language and made your way.<br>
  <sub>Latest version: <b>0.1.15</b> · <a href="../../releases/latest">Download</a></sub>
</p>

<p align="center">
  <a href="README.es.md">Español</a> · <b>English</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Version 0.1.15" src="https://img.shields.io/badge/version-0.1.15-7857FF"></a>
  <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-7857FF">
  <img alt="Status: preview" src="https://img.shields.io/badge/status-preview-B8A2FF">
  <img alt="Free" src="https://img.shields.io/badge/price-free-4338CA">
</p>

---

## Screenshots

| Welcome | Settings and themes |
| --- | --- |
| ![Clomiusam welcome page](docs/screenshots/bienvenida.png) | ![Settings with the gallery of 15 themes](docs/screenshots/ajustes-temas.png) |

| Light theme (Clomiusam Alba) | Thalassia theme |
| --- | --- |
| ![Clomiusam with the light Alba theme](docs/screenshots/tema-claro-alba.png) | ![Settings with the Thalassia theme](docs/screenshots/tema-thalassia.png) |

| Command palette | Keyboard shortcuts |
| --- | --- |
| ![Command palette searching for a theme](docs/screenshots/paleta-de-comandos.png) | ![Keyboard shortcuts](docs/screenshots/metodos-abreviados.png) |

| About | Loading screen |
| --- | --- |
| ![About Clomiusam](docs/screenshots/acerca-de.png) | ![The Clomiusam logo filling in while loading](docs/screenshots/carga.png) |

## New in 0.1.15

- **Claude Code in its own panel.** Anthropic's coding agent, the real tool, in a panel with its own icon in the side bar (Ctrl+Esc). If you don't have it yet, Clomiusam offers to install it.
- **Usage and credits.** Tokens and cost for the session, the day and the month, the last 7 days and the models used, in a panel and summarized in the status bar. It's worked out on your computer from Claude Code's own logs; nothing is sent anywhere.
- **Git as in VS Code.** The explorer marks each file with its state (U new, M modified, A added, D deleted) in Git's colors, and folders with changes get a dot.
- **Push and pull that don't get stuck.** They use the GitHub account you connected in Clomiusam, without asking for passwords or picking up old Windows credentials.
- **Undo a commit you haven't pushed** without losing its changes, plus a clear notice of commits that aren't on GitHub yet.
- **The GitHub tab shows which repository your project is connected to**, and whether it's up to date.

## Features

- **Native desktop app.** Clomiusam opens in its own window with its own icon, no browser involved. Its core is written in Rust and is under 1 MB.
- **Your real folders.** Open, edit and save files on your disk. Deleted files go to the Windows Recycle Bin.
- **Spanish by default.** No language pack to install.
- **Themes.** 15 themes and a custom one with your own colors, corner radius and panel spacing.
- **Settings made for people.** The settings that matter are at hand, with search. The full technical list is still there if you need it.
- **Its own interface.** Floating panels, a title bar with an action search and quick buttons, and a loading screen with the logo. The Windows title bar is gone: minimize, maximize and close live in Clomiusam's own bar, as in modern editors.
- **Code in color.** Syntax highlighting for 48 languages, built in.
- **Claude Code built in.** In its own panel, which you can move to either side bar, with the session's usage always in view.
- **Usage and credits.** How much you've used today, this session and this month, in tokens and estimated cost.
- **Git and GitHub built in.** A redesigned panel to commit, switch branches, sync and browse history. The explorer and the editor gutter show what changed, in Git's colors. Connect your GitHub account to see, clone and link your repositories, private ones included.
- **File viewers.** Open Word documents (.docx) as pages, with search and zoom, and SVG files as images, with a button to edit their code side by side.
- **A real terminal.** PowerShell or CMD, with Ctrl+Ñ or the title bar button. Closing Clomiusam closes everything you started in it.
- **Extensions** from Open VSX.
- **Free, with telemetry off.**

## Download

Download the installer (`Clomiusam-<version>-x64-setup.exe`) from **[Releases](../../releases)** and run it. It installs for your user only, without administrator rights, and can be uninstalled from Windows Settings.

**Updates:** when you open Clomiusam it checks once for a new version and, if there is one, shows a notice with a download button. Clomiusam leaves nothing running in the background: no services, no scheduled tasks, no autostart. You can turn the check off in *Settings → Startup* or run it any time from *Help → Check for updates*.

Requirements:
- Windows 10 or 11 (x64).
- The Microsoft Edge WebView2 Runtime. It ships with Windows 11; on Windows 10 you can get it from Microsoft.

## Status

Clomiusam is in **preview**.

Coming next:
- **More AI panels.** Codex and Gemini CLI, like Claude Code, with their usage in the same credits area.
- A diff of every AI change before it's applied.
- Detection of changes made outside the editor.
- Tasks and debugging.
- A Windows ARM64 build.

## License

Clomiusam is **proprietary software by Distamus**, free to use. See [LICENSE.md](LICENSE.md). The source code is not public.

Clomiusam includes open source components under their own licenses. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

"Distamus" and "Clomiusam" are trademarks of Distamus. Third-party trademarks belong to their owners.
