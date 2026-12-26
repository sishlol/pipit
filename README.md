<div align="center">
  <img src="assets/pipit.png" width="112" alt="Pipit logo">

  # Pipit

  **The web, without the weight.**

  A lightweight, open-source browser for Windows.

  [![Windows](https://img.shields.io/badge/platform-Windows-555555?style=flat-square)](https://github.com/sishlol/pipit)
  [![Rust](https://img.shields.io/badge/built%20with-Rust-orange?style=flat-square&logo=rust)](https://www.rust-lang.org/)
  [![WebView2](https://img.shields.io/badge/engine-WebView2-0078D4?style=flat-square)](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
  [![GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)
  [![Open Source](https://img.shields.io/badge/open%20source-yes-brightgreen?style=flat-square)](LICENSE)

  [Repository](https://github.com/sishlol/pipit) · [Issues](https://github.com/sishlol/pipit/issues)
</div>

---

## Overview

Pipit is an independent Windows browser built around simplicity, performance, and thoughtful design.

Powered by Rust and Microsoft Edge WebView2, Pipit aims to provide a modern browsing experience without unnecessary complexity.

A carefully designed interface, a unified command bar, and practical browsing tools keep the focus where it belongs: on the web.

## Features

### Browsing

- **Unified Command Bar** — Navigate, search, switch tabs, and execute browser commands from one place.
- **Tab Management** — Create, close, and switch between tabs.
- **Session Restoration** — Pick up where you left off.
- **Keyboard Navigation** — Access common browser actions through familiar shortcuts.

### Organisation

- **Favourites** — Keep frequently visited websites close at hand.
- **Library** — A central place for bookmarks, history, and Read Later.
- **Recent Pages** — Quickly return to recently visited websites.
- **Read Later** — Save pages to revisit.

### Experience

- **Minimal Interface** — A clean browsing environment that gives websites room to breathe.
- **Light and Dark Themes** — Choose your preferred appearance or follow the system.
- **Pipit Identity** — Original branding and a consistent visual language.
- **Windows Integration** — Native window interactions and desktop-focused behaviour.

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + T` | New tab |
| `Ctrl + W` | Close tab |
| `Ctrl + Shift + T` | Reopen closed tab |
| `Ctrl + L` | Focus command bar |
| `Ctrl + K` | Open command bar |
| `Ctrl + D` | Add to favourites |
| `Ctrl + H` | Open history |
| `Ctrl + R` | Reload |
| `Ctrl + F` | Find on page |
| `Ctrl + P` | Print page |
| `Ctrl + S` | Save page |

*Verify shortcuts against the actual implementation before release.*

## Technology

| Component | Technology |
|---|---|
| Core | Rust |
| Window management | Tao |
| Browser framework | Wry |
| Rendering engine | Microsoft Edge WebView2 |
| Interface | HTML, CSS, JavaScript |
| Platform | Windows 10 / 11 |

## Development

Pipit is developed with a focus on modularity, maintainability, and a lightweight browser foundation.

### Requirements

- Windows 10 or Windows 11
- Rust toolchain
- Microsoft Edge WebView2 Runtime
- Git

### Build

```bash
git clone https://github.com/sishlol/pipit.git
cd pipit
cargo build --release
```

Run the development version:

```bash
cargo run
```

## Roadmap

- [x] Rust and WebView2 foundation
- [ ] Redesigned browser interface
- [ ] Command Bar
- [ ] New Tab experience
- [ ] Sidebar and tab management
- [ ] Library and Favourites
- [ ] Read Later
- [ ] Redesigned Settings
- [ ] Session restoration and data migration
- [ ] Windows integration and polish
- [ ] Initial public release

## Design Philosophy

A browser should make the web feel simpler, not more complicated.

Pipit is built around three ideas:

- **Simplicity** — Every element should have a purpose.
- **Performance** — Keep the browser practical and responsive.
- **Thoughtfulness** — Small interactions make a meaningful difference.

## Licence

Pipit is licensed under the **GNU General Public License v3.0**.

See the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Pipit**

*The web, without the weight.*

[GitHub](https://github.com/sishlol/pipit)

</div>
