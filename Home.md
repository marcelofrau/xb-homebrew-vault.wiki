# XB Homebrew Vault — Wiki

Welcome to the **XB Homebrew Vault** wiki. This is your complete guide to using the app — from first launch to advanced features.

---

## What is XB Homebrew Vault?

XB Homebrew Vault is a free, open-source desktop app that connects to your Xbox (One or Series S|X) in **Developer Mode** over Wi-Fi. It lets you browse, install, and manage homebrew apps, emulators, and tools — all from your PC, without touching the Xbox dashboard.

```mermaid
flowchart LR
    subgraph PC["Your PC"]
        App["XB Homebrew Vault"]
    end
    subgraph Xbox["Your Xbox (Dev Mode)"]
        Portal["Device Portal"]
        Packages["Installed Apps"]
    end
    App <-->|"Wi-Fi / Network"| Portal
    Portal -->|"manages"| Packages
```

**Works on:** Windows 10/11, macOS, Linux (x64 and ARM)

---

## Wiki Pages

### Getting Started

| Page | What you'll learn |
|------|-------------------|
| [Setup & Connection](Setup-and-Connection) | Install the app, connect to your Xbox, first-time setup |
| [Installation (Mac)](Installation-(Mac)) | Step-by-step macOS installation guide with troubleshooting |
| [CLI Reference](CLI-Reference) | Command-line options and flags |

### Using the App

| Page | What you'll learn |
|------|-------------------|
| [Catalog Browser](Catalog-Browser) | Browse, search, and discover homebrew packages |
| [Installing Packages](Installing-Packages) | One-click install, custom install, dependencies |
| [Installed Apps](Installed-Apps) | Launch, suspend, terminate, uninstall packages |
| [File Explorer](File-Explorer) | Browse and manage files on your Xbox via SSH/SFTP |
| [Settings](Settings) | Configure connection, preferences, and maintenance |

### Developer Tools

| Page | What you'll learn |
|------|-------------------|
| [Dev Tools](Dev-Tools) | Screenshot, system info, processes, performance, USB, network |
| [Inspector](Inspector) | Live log streaming, Lua REPL, remote diagnostics |

### Help & Reference

| Page | What you'll learn |
|------|-------------------|
| [Troubleshooting](Troubleshooting) | Fix common problems — connection, installs, crashes |
| [FAQ](FAQ) | Frequently asked questions |
| [Privacy & Data](Privacy-and-Data) | What data is stored, what is collected, how to reset |
| [Glossary](Glossary) | Technical terms explained in plain language |

---

## Quick Links

- **Download:** [Latest Release](https://github.com/marcelofrau/xb-homebrew-vault/releases/latest)
- **Report a Bug:** [GitHub Issues](https://github.com/marcelofrau/xb-homebrew-vault/issues)
- **Community:** Discord icon in the app sidebar
