<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/banner-light.svg">
  <img src="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/banner-dark.svg" alt="Rudolf Zinovev — systems and web developer" width="100%">
</picture>

<a href="https://rudolfzinovev.xyz"><img src="https://img.shields.io/badge/rudolfzinovev.xyz-0B1220?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"></a>
<a href="mailto:rudolfzinovev@protonmail.com"><img src="https://img.shields.io/badge/write%20me-0B1220?style=flat-square&logo=protonmail&logoColor=white" alt="Email"></a>
<a href="https://github.com/RUdolf1517?tab=followers"><img src="https://img.shields.io/github/followers/RUdolf1517?style=flat-square&labelColor=0B1220&color=0B1220&logo=github&logoColor=white" alt="Followers"></a>

</div>

**Rust & Python.** Small tools with sharp edges: file converters and optimizers, web
services that stay boring under load. The kind of programs that install in one line, start in
milliseconds and explain themselves when they fail.

---

## What I'm building

| Project | What it is | Built with |
| :--- | :--- | :--- |
| **[tummler](https://github.com/RUdolf1517/tummler)** | One CLI that mixes any file into any format — images, audio, video, documents, spreadsheets, archives. Format last: `tummler photo.png webp`. Native builds for macOS, Linux and Windows, plus Homebrew, apt, dnf and winget packages. | `Rust` `clap` `image` `ffmpeg` |
| **[tzim](https://github.com/RUdolf1517/tzim)** | Lossless optimizer for PNG, JPEG, TIFF, gzip, ZIP, ICO/CUR and zlib. A candidate replaces a file only if an independent decoder verifies it against a written per-format contract and it is strictly smaller — otherwise the original stays byte-for-byte, with the reason. One static binary, no C, no config, no telemetry. | `Rust` `flate2` `zopfli` `png` |
| **[tafas](https://github.com/RUdolf1517/tafas)** | Takes a page URL and writes one playable file — YouTube, TikTok, X, Vimeo, Reddit, SoundCloud and Twitch. When a site hands out picture and sound as separate streams, it joins them itself: sample tables copied, container index rebuilt, nothing re-encoded. No ffmpeg, no yt-dlp, no Python, one static binary. | `Rust` `clap` `reqwest` |
| **[KremleXYZ-Detect](https://github.com/RUdolf1517/KremleXYZ-Detect)** | A captcha that keeps Yandex Browser traffic out, asking ЕГЭ questions instead. Drop-in package for Flask, Django and FastAPI, plus a React widget. | `Python` `TypeScript` `React` |
| **[mivta](https://github.com/RUdolf1517/mivta)** | Telegram translator that rewrites your own outgoing message in place — inline mode and Secretary mode, no userbot, no `via @bot` label, no message text stored. In groups it reposts the translation under the author's name and deletes the draft. | `Python` `aiogram` `Bot API` |
| **[netsor](https://github.com/RUdolf1517/netsor)** | Self-hosted archive for Telegram Business: recovers deleted attachments, keeps incoming edits, and exports two-sided dialogs as Markdown, JSON or HTML on request. Records live as encrypted Shachofen V2 chess games and arrive in a private archive group as PGN. One install command for Docker or a systemd VPS. | `Python` `Rust` `Docker` |

<sub>Also: **[pi-clock](https://github.com/RUdolf1517/pi-clock)** — a terminal clock that shows the time as fractions of π.</sub>

## Forks I keep alive

| Project | What it is | Built with |
| :--- | :--- | :--- |
| **[shachofen](https://github.com/RUdolf1517/shachofen)** | Fork of [chessencryption](https://github.com/WintrCat/chessencryption): any file becomes a sequence of legal chess moves in a PGN and decodes back byte-for-byte. Adds an encrypted v2 draft and Rust, Python and Node SDKs. | `Rust` |
| **[beer-rs](https://github.com/RUdolf1517/beer-rs)** | Rust port of [ewasion137/beer](https://github.com/ewasion137/beer): a pint in the terminal with fluid physics, foam and bubbles — drink, refill, shake. One-line installers for Linux and Windows, Homebrew on macOS. | `Rust` |


## Stack

**Languages**&nbsp;&nbsp;
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Backend & data**&nbsp;&nbsp;
![Tokio](https://img.shields.io/badge/Tokio-000000?style=flat-square&logo=tokio&logoColor=white)
![axum](https://img.shields.io/badge/axum-000000?style=flat-square&logo=rust&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6BA81E?style=flat-square&logo=python&logoColor=white)

**Frontend & desktop**&nbsp;&nbsp;
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tauri](https://img.shields.io/badge/Tauri-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

**Tooling & ops**&nbsp;&nbsp;
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![systemd](https://img.shields.io/badge/systemd-111111?style=flat-square&logo=linux&logoColor=white)

## Stats

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/commits-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/commits-light.svg">
  <img src="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/commits-dark.svg" alt="Commits over the last 12 months" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/langs-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/langs-light.svg">
  <img src="https://raw.githubusercontent.com/RUdolf1517/RUdolf1517/main/assets/langs-dark.svg" alt="Code split by language across public repositories" width="100%">
</picture>

<sub>Everything on this page is generated in-repo and has no third-party dependency:
<a href="scripts/gen_banner.py">gen_banner.py</a> draws the banner,
<a href="scripts/gen_stats.py">gen_stats.py</a> and <a href="scripts/gen_langs.py">gen_langs.py</a>
pull numbers from the GitHub GraphQL API, and a workflow re-runs every six hours and commits the cards when something moved.
Figures are as of the last run, not a live counter.</sub>
