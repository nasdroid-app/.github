<div align="center">
  <h1>NASDroid</h1>
  <p><strong>Turn any old or spare Android phone into a silent, fanless private NAS server — with a built-in UPS.</strong></p>
  <p>把闲置旧安卓手机免 Root 变成零账号静音私有 NAS（自带电池 UPS · 9 大标准协议 · 本地 AI MCP · WebRTC P2P）</p>
  <p>
    <a href="https://nasdroid.com"><strong>Website</strong></a> ·
    <a href="https://nasdroid.com/releases"><strong>Releases &amp; SHA-256 (v1.1.0)</strong></a> ·
    <a href="https://nasdroid.com/security"><strong>Security &amp; Privacy</strong></a> ·
    <a href="https://nasdroid.com/self-host"><strong>Self-Host Relay</strong></a> ·
    <a href="https://github.com/nasdroid-app/nasdroid/blob/main/README.zh-CN.md"><strong>简体中文</strong></a>
  </p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://nasdroid.com/assets/screenshots/web-files-dark.webp" />
    <img alt="NASDroid Web Console running from an unrooted Android phone NAS" src="https://nasdroid.com/assets/screenshots/web-files-light.webp" width="840" />
  </picture>
</p>

---

### Repositories

| Repository | What's Inside | License / Model |
|---|---|---|
| [**`nasdroid-app/nasdroid`**](https://github.com/nasdroid-app/nasdroid) | Main hub: `v1.1.0` releases & SHA-256 checksums, 7 practical playbooks (spicy-pillow battery safety, Claude/Cursor MCP, Obsidian WebDAV, Windows `:4450` SMB bridge, OpenSubsonic/OPDS, Restic/camera FTP), issue tracker & discussions | Docs: **CC-BY-4.0** · APK: **Proprietary (Free Local Core, 0 Ads)** |
| [**`nasdroid-app/nas-relay-edge`**](https://github.com/nasdroid-app/nas-relay-edge) | Standalone single-binary Rust TLS 1.3 reverse-tunnel & UDP STUN relay (`nas-relay-edge`), wire protocol (`nas-proto`), mesh transport (`nas-mesh`), pure-Rust WebRTC DataChannel proxy (`nas-p2p`), Docker/systemd/Caddy/Nginx templates & Android 24/7 keep-alive matrix | **Apache-2.0 (Open Source)** |

### What Makes It Different

- **The phone *is* the NAS server** (not a remote client for TrueNAS/Synology). We compiled 9 standard server protocols (SMB 2.1, WebDAV, S3, SFTP, FTPS, DLNA, OpenSubsonic, OPDS 1.2, and an OAuth 2.1 **Model Context Protocol (MCP)** Server) + local full-text search, offline CJK OCR, and offline speech-to-text into one unrooted Android APK (`Android 8.0+ arm64-v8a`).
- **Offline-First & Firewall-Friendly:** Zero accounts, zero ads, zero analytics SDKs, `android:allowBackup="false"`, and 13 minimal manifest permissions. Block its WAN access permanently in RethinkDNS / NetGuard or run on an air-gapped LAN—all local protocols, OCR, and offline speech keep working ([nasdroid.com/security](https://nasdroid.com/security)).
- **Zero Lock-In Remote Access:** Use LAN, IPv6/WireGuard/Tailscale, direct browser **WebRTC P2P** (`nas-p2p`), or host our Apache-2.0 [`nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge) binary (`<10 MB` RAM, zero database) on any $4 VPS in 3 minutes. Optional Pro only funds managed Official Cloud Relay bandwidth.

### Start Here (Most Read Playbooks)

- [How Not to Build a "Spicy Pillow": 24/7 Battery Safety, USB-C PD Hubs & External SSDs](https://github.com/nasdroid-app/nasdroid/blob/main/docs/guides/spare-phone-nas-hardware-battery.md)
- [Connect Claude Desktop, Cursor & Windsurf to Local Phone Files via MCP](https://github.com/nasdroid-app/nasdroid/blob/main/docs/guides/mcp-claude-cursor-local-files.md)
- [Android SMB Without Root on Windows 10/11 (`:4450` Bridge), macOS Finder, Infuse & Travel NAS](https://github.com/nasdroid-app/nasdroid/blob/main/docs/guides/home-cinema-smb-webdav-dlna-pwa.md)
- [闲置旧安卓手机免 Root 改造 24/7 私有 NAS 实战指南（简体中文）](https://github.com/nasdroid-app/nasdroid/blob/main/docs/guides/old-phone-nas-zh.md)
