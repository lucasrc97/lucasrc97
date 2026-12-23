# Lucas Rodrigues

**Software Developer · Rust · .NET · TypeScript**

I build desktop apps, Windows tools and web APIs. I enjoy work that sits close to the system: networking and VPN tunnels, Bluetooth protocols, Win32 and audio APIs, and the apps people use on top of them.

🇧🇷 Portuguese (native) · 🇺🇸 English

## Tech stack

**Languages**
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![AutoHotkey](https://img.shields.io/badge/AutoHotkey-334455?style=flat-square&logo=autohotkey&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=flat-square&logo=css&logoColor=white)

**Backend**
![.NET 8](https://img.shields.io/badge/.NET_8-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Entity Framework Core](https://img.shields.io/badge/EF_Core-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

**Frontend**
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Svelte](https://img.shields.io/badge/Svelte_5-FF3E00?style=flat-square&logo=svelte&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat-square&logo=axios&logoColor=white)

**Desktop & systems**
![Tauri](https://img.shields.io/badge/Tauri_2-24C8D8?style=flat-square&logo=tauri&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![GPUI](https://img.shields.io/badge/GPUI-000000?style=flat-square&logo=rust&logoColor=white)
![egui](https://img.shields.io/badge/egui-000000?style=flat-square&logo=rust&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white)
![Win32 API](https://img.shields.io/badge/Win32_API-0078D4?style=flat-square)
![Bluetooth](https://img.shields.io/badge/Bluetooth_RFCOMM-0082FC?style=flat-square&logo=bluetooth&logoColor=white)
![Windows Core Audio](https://img.shields.io/badge/Windows_Core_Audio-0078D4?style=flat-square)

**Testing & DevOps**
![xUnit](https://img.shields.io/badge/xUnit-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Azure Pipelines](https://img.shields.io/badge/Azure_Pipelines-0078D7?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![WSL](https://img.shields.io/badge/WSL-0078D4?style=flat-square&logo=linux&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=vscodium&logoColor=white)

## Featured projects

### [livelane](https://github.com/lucasrc97/livelane) · Rust

Windows app that sends only Discord through a WireGuard VPN, so Go Live screen sharing works where it is blocked by region, while the rest of the computer keeps its normal connection.

- WireGuardNT tunnel with Discord-only routes, from a signed (Ed25519) list of Discord's address ranges plus the servers it learns from Discord's own logs and ETW network events
- Sign-in with a free Proton VPN account (SRP) that picks the servers and creates the WireGuard files, with automatic switch when a server stops answering
- GPUI interface in Portuguese and English with light and dark themes, tray icon and optional start with Windows
- Installs itself with a single administrator prompt; CI on Windows and a daily check of Discord's addresses in GitHub Actions

### [tweakr](https://github.com/lucasrc97/tweakr) · Rust · Svelte

Windows tweaks in one small app, built with Tauri 2 and Svelte 5 on the Windows APIs directly.

- Per-app volume and mute, microphone mute on the device and a tray icon that shows its state
- Keyboard and mouse macros with an editor, replayed by global hotkeys, mouse side buttons included
- Text snippets that expand as you type, with date, clipboard and cursor variables, on any keyboard layout

### [spendwise](https://github.com/lucasrc97/spendwise) · TypeScript

Desktop money tracker built with Electron, React and Recharts.

- Wallets, custom periods, categories, installments and monthly charges
- Bank statement import (OFX) with a preview that skips movements already saved
- Charts per period and side by side across periods, in English and Portuguese, light and dark

### [ugreenapp-windows](https://github.com/lucasrc97/ugreenapp-windows) · Rust

Desktop app and command line to control UGREEN HiTune Max5c earbuds from a PC instead of the phone app: noise cancelling, equalizer, voice prompts and more. My fork brings an existing Linux CLI to Windows and adds the GUI.

- Windows Bluetooth RFCOMM transport with paired-device discovery and an SDP fallback, using `windows-sys`
- Desktop GUI in egui with light and dark themes, saved settings and a debug console
- Cargo workspace split into core, CLI and GUI crates, with 80 unit and golden tests, including tests replayed from real device captures
- Tested on real hardware, shipped as portable Windows executables on the Releases page

### [devtask-manager](https://github.com/lucasrc97/devtask-manager) · C# · JavaScript

Full-stack task manager with authentication.

- REST API in ASP.NET Core 8 with JWT authentication and Swagger docs
- Entity Framework Core with SQLite and migrations
- React 18 + Vite frontend with protected routes and an Axios client that attaches the token and handles expired sessions
- Integration tests with xUnit and `WebApplicationFactory`
- Azure DevOps pipeline that builds, tests and publishes artifacts on every push and pull request

### [autohotkey-scripts](https://github.com/lucasrc97/autohotkey-scripts) · AutoHotkey v2

Windows productivity tools.

- **Audio**: a volume mixer with per-app volume and mute, microphone mute and global hotkeys, built directly on the Windows Core Audio COM API, with light and dark themes

### [wsl-setup](https://github.com/lucasrc97/wsl-setup) · Bash

Idempotent script that sets up WSL Ubuntu on a clean install: fish, asdf, starship, Git and SSH for GitHub. Every step checks the current state, so it can run again safely.
