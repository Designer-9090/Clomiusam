<h1 align="center">Clomiusam &amp; Clomiusam Nano</h1>

<p align="center">
  <b>Two code editors by Distamus for Windows.</b><br>
  A complete one and a minimal one. Both free.<br>
  <sub>Website: <a href="https://clomiusam.vercel.app/">clomiusam.vercel.app</a></sub>
</p>

<p align="center">
  <a href="README.es.md">Español</a> · <b>English</b>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-logo-on-dark.svg"><img src="resources/clomiusam-logo.svg" alt="Clomiusam" width="192"></picture></p>
      <p><b>The complete one, for everyday work.</b></p>
      <ul>
        <li>Extensions from Open VSX</li>
        <li>15 themes plus your own</li>
        <li>Git and GitHub, checkpoints and one-button run</li>
        <li>Installer or portable</li>
      </ul>
      <p><sub>Version 0.1.17 · preview</sub></p>
      <p><a href="../../releases/tag/Clomiusam"><b>Download Clomiusam</b></a> · <a href="#clomiusam">Learn more</a></p>
    </td>
    <td width="50%" valign="top">
      <p><picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-nano-logo-on-dark.svg"><img src="resources/clomiusam-nano-logo.svg" alt="Clomiusam Nano" width="267"></picture></p>
      <p><b>The minimal one, to open, edit and move on.</b></p>
      <ul>
        <li>A single 1.2 MB file, nothing to install</li>
        <li>Written in Rust, no web engine</li>
        <li>Terminal, AI agents and Git</li>
        <li>1.4 MB of memory just after opening</li>
      </ul>
      <p><sub>Version 0.1.3 · prototype, in Spanish</sub></p>
      <p><a href="../../releases/tag/Nano"><b>Download Nano</b></a> · <a href="#clomiusam-nano">Learn more</a></p>
    </td>
  </tr>
</table>

---

## Clomiusam Nano

<picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-nano-logo-on-dark.svg"><img src="resources/clomiusam-nano-logo.svg" alt="Clomiusam Nano" width="346"></picture>

A minimal editor, separate from Clomiusam and written in Rust, that needs no WebView2 and no installation. It is at version **0.1.3** and it is a prototype: keep a copy of anything important. Its interface is in Spanish only.

![Clomiusam Nano with code and a terminal open](docs/screenshots/nano.webp)

| Git in Nano | New version notice |
| --- | --- |
| ![Nano's Git panel with the changes in a file](docs/screenshots/nano-git.webp) | ![Nano shows what a new version brings, with Download and Not now buttons](docs/screenshots/nano-version.webp) |

- **Little memory.** Just after opening, it uses 1.4 MB of private memory in our tests.
- **Terminal and agents.** Claude Code, Codex, Gemini, OpenCode, Copilot, Qwen Code and Cursor, if you already have them installed.
- **Git, versions of each file and a preview** of Astro, Vite or Next.js projects.
- **Markdown and SVG viewers**, plus the themes from extensions you already have.

**New in 0.1.3:** the **Update** button (*Actualizar*) replaces Nano with the new version in place, with no extra copies and the same shortcuts.

**In 0.1.2:** delete files and folders from the explorer, with a right click or the Delete key. It asks first, and they go to the Windows Recycle Bin.

### Download Nano

| Your computer | File |
| --- | --- |
| Most computers (Intel or AMD) | [`ClomiusamNano-0.1.3-x64.exe`](../../releases/download/Nano/ClomiusamNano-0.1.3-x64.exe) |
| Windows on ARM (Snapdragon) | [`ClomiusamNano-0.1.3-arm64.exe`](../../releases/download/Nano/ClomiusamNano-0.1.3-arm64.exe), not yet tested on an ARM computer |

It is a single file: put it wherever you like and open it. It isn't digitally signed, so Windows may warn you the first time. The SHA-256 hashes are in [`nano.json`](nano.json).

**New versions:** when it opens, Nano reads `nano.json` once. If there is a new version, it tells you and shows what's in it, with an update button: it downloads it, checks its hash and puts it in place of the old one. It never does so by itself. From 0.1.2 or earlier, close Nano and put the new file in place of the old one, with the same name, one last time. You can turn this off in *Configuración → Notificaciones*.

---

## Clomiusam

<picture><source media="(prefers-color-scheme: dark)" srcset="resources/clomiusam-logo-on-dark.svg"><img src="resources/clomiusam-logo.svg" alt="Clomiusam" width="248"></picture>

The complete programming environment: a native Windows app, fast, in your language and made your way.

<p align="center">
  <img src="docs/screenshots/portada.webp" alt="The Clomiusam icon, open in a taskbar" width="860">
</p>

### Screenshots

**Run a file**

![A Python program and its output in the run panel](docs/screenshots/ejecutar.webp)

| Extensions from Open VSX | Settings and themes |
| --- | --- |
| ![The Claude Code page in the extensions section](docs/screenshots/extensiones.webp) | ![Settings with the theme gallery](docs/screenshots/ajustes.webp) |

| Your own theme | Keyboard shortcuts (Clomiusam Alba theme) |
| --- | --- |
| ![A custom theme in green and amber](docs/screenshots/propio.webp) | ![The list of keyboard shortcuts, in a light theme](docs/screenshots/atajos.webp) |

| Git and GitHub (Thalassia theme) | Checkpoints (Hanami theme) |
| --- | --- |
| ![The Git panel with a pending change](docs/screenshots/git.webp) | ![A saved checkpoint with its Compare and Restore buttons](docs/screenshots/puntos.webp) |

| Terminal | Command palette |
| --- | --- |
| ![PowerShell inside Clomiusam](docs/screenshots/terminal.webp) | ![Command palette searching for a theme](docs/screenshots/paleta.webp) |

### New in 0.1.17

- **Extensions with their own page.** Search Open VSX and check the description, version, downloads and license before you install.
- **Claude Code, through Anthropic's official extension.** Install it from the extensions section. It replaces the panel Clomiusam used to have.
- **Agent usage.** The models you use most, their tokens and an estimated cost, by day or in total. It reads the logs that Claude Code, Codex, Antigravity and Grok leave on your computer, and keeps its own history so nothing is lost if those tools delete theirs.
- **Less memory.** Just after opening, it takes about 30% less than before in our tests, and it gives back more when you minimize the window.
- **Git rests.** With a repository open, Clomiusam no longer keeps checking its status when nothing has changed.
- **A better image viewer.** Pictures are always shown whole and centered, with zoom and drag. You can also reduce their size (WebP, JPEG or PNG) and move them to another folder, and the binary file warning is gone.
- **Ctrl+A only selects text.** In an extension's panel it no longer highlights the whole window.
- **A build for Windows on ARM**, as an installer and a portable version.
- **Refreshed buttons and panels.**

### Features

- **Native desktop app.** Clomiusam opens in its own window with its own icon, no browser involved. Its core is written in Rust and is under 2 MB.
- **Your real folders.** Open, edit and save files on your disk. Deleted files go to the Windows Recycle Bin.
- **Spanish by default.** No language pack to install.
- **Themes.** 15 themes and a custom one with your own colors, corner radius and panel spacing.
- **Settings made for people.** The settings that matter are at hand, with search. The full technical list is still there if you need it.
- **Its own interface.** Floating panels, a title bar with an action search and quick buttons, and a loading screen with the logo. The Windows title bar is gone: minimize, maximize and close live in Clomiusam's own bar, as in modern editors.
- **Code in color.** Syntax highlighting for 48 languages, built in.
- **Run without setup.** Ctrl+Alt+N finds the compiler, builds if needed and shows the result.
- **Checkpoints.** Save the state of your project, compare it later and go back to it if something goes wrong.
- **Agent usage.** The AI models you use most, their tokens and estimated cost. The cost comes from public prices and may not match your bill.
- **Git and GitHub built in.** A redesigned panel to commit, switch branches, sync and browse history. The explorer and the editor gutter show what changed, in Git's colors. Connect your GitHub account to see, clone and link your repositories, private ones included.
- **File viewers.** Open Word documents (.docx) as pages, with search and zoom, and SVG files as images, with a button to edit their code side by side.
- **A real terminal.** PowerShell or CMD, with Ctrl+Ñ or the title bar button. Closing Clomiusam closes everything you started in it.
- **Extensions** from Open VSX, such as Claude Code, Python or Java.
- **Free, with telemetry off.**

### Download

Download the file for your computer from **[Releases](../../releases/tag/Clomiusam)**:

| Your computer | Installer | Portable |
| --- | --- | --- |
| Most computers (Intel or AMD) | `Clomiusam-0.1.17-x64-setup.exe` | `Clomiusam-0.1.17-x64-portable.zip` |
| Windows on ARM (Snapdragon) | `Clomiusam-0.1.17-arm64-setup.exe` | `Clomiusam-0.1.17-arm64-portable.zip` |

The installer is for your user only, needs no administrator rights and can be removed from Windows Settings. To use the portable version, extract it to a folder and open `Clomiusam.exe`.

If you're updating, close any open Clomiusam windows first.

**Updates:** when you open Clomiusam it checks once for a new version and, if there is one, shows a notice with a download button. Clomiusam leaves nothing running in the background: no services, no scheduled tasks, no autostart. You can turn the check off in *Settings → Startup* or run it any time from *Help → Check for updates*.

Clomiusam requirements:
- Windows 10 or 11, x64 or ARM64.
- The Microsoft Edge WebView2 Runtime. It ships with Windows 11; on Windows 10 you can get it from Microsoft.

---

## Status

Clomiusam is in **preview** and Clomiusam Nano is a **prototype**.

Coming next:
- A background image for the window.
- Errors explained in plain words, without using AI.
- Better search.

## License

Clomiusam is **proprietary software by Distamus**, free to use. See [LICENSE.md](LICENSE.md). The source code is not public.

Clomiusam includes open source components under their own licenses. See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

"Distamus" and "Clomiusam" are trademarks of Distamus. Third-party trademarks belong to their owners.
