# Serpaix Releases

Official public downloads for **Serpaix** — a local-first personal knowledge and AI context platform for Windows.

- **Website:** https://serpaix.xyz
- **Download:** https://serpaix.xyz/download
- **Docs & local MCP quickstart:** https://serpaix.xyz/docs
- **Changelog:** https://serpaix.xyz/changelog
- **Security:** https://serpaix.xyz/security
- **Open-source status:** https://serpaix.xyz/open-source — the source is private; no publication date or license commitment is announced.
- **Contact / support:** https://serpaix.xyz/contact

## Current release: v0.2.0-beta.1 (17 December 2026)

Free public beta for **Windows 10/11 64-bit** (WebView2).

| Asset | Purpose |
| --- | --- |
| `Serpaix_0.2.0-beta.1_x64-setup.exe` | Windows NSIS installer |
| `Serpaix_0.2.0-beta.1_x64_en-US.msi` | Windows MSI installer |
| `latest.json` + `.sig` | Tauri updater manifest and signatures (not installers) |

### Facts to know before installing

- **Unsigned for Windows:** the installer is signed for the Tauri updater (minisign) but is **not** Windows Authenticode-signed, so Windows may show an unknown-publisher warning.
- **Offline for content:** the knowledge graph is a local SQLite database on your PC; the beta has no cloud sync and captured material is not uploaded. Internet access is required for beta registration and downloads; update checks and connected services (such as a public GitHub source) may use the network.
- **Local MCP server:** 27 tools over stdio for compatible MCP clients (for example Claude Desktop, Cursor and VS Code). Each application is approved in the app with a grant scoped to a project (optionally limited to collections), an optional expiry and read-only-by-default access; writes are opt-in and access works only while the desktop app is running. There is no hosted/REST API or webhook service in the beta.
- **Free beta:** no payment is required and no paid plans are purchasable today; pricing for future plans is not announced.
- **Source:** private; no publication date or license commitment is announced. This repository hosts public release artifacts and install documentation only.

Older releases in this repository are historical builds; use the latest release unless you need an older version for testing.