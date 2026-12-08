<div align="center">
  <h1>NASDroid</h1>
  <p><strong>Turn any Android phone into a local-first personal NAS &amp; home media hub.</strong></p>
  <p>
    <a href="https://nasdroid.com">Website</a> ·
    <a href="https://nasdroid.com/security">Security &amp; Self-Audit</a> ·
    <a href="https://nasdroid.com/self-host">Self-Host Relay</a> ·
    <a href="https://nasdroid.com/community">Community</a>
  </p>
</div>

---

### Repositories

| Repository | Description | License |
|---|---|---|
| [**`nasdroid-app/nasdroid`**](https://github.com/nasdroid-app/nasdroid) | Public releases, issue tracker, roadmap & community discussions for the NASDroid Android app | Public Hub |
| [**`nasdroid-app/nas-relay-edge`**](https://github.com/nasdroid-app/nas-relay-edge) | Open-source standalone TLS 1.3 reverse-tunnel & STUN relay server (`nas-relay-edge`, `nas-mesh`, `nas-proto`), Docker/systemd/reverse-proxy templates, Android keep-alive matrix & client playbooks | Apache-2.0 |

### Core Principles

- **Local-First & Zero Accounts:** Your files stay on your phone's storage. No mandatory sign-ups, no ads, no third-party analytics SDKs.
- **9 Standard Protocols:** SMB 2.1, WebDAV, S3, SFTP, FTP/FTPS, DLNA, OpenSubsonic, OPDS 1.2, and MCP (OAuth 2.1), plus an installable Web Console PWA.
- **Zero Lock-In Remote Access:** Connect via LAN, IPv6/WireGuard/Tailscale, direct WebRTC P2P, or host your own unlimited [`nas-relay-edge`](https://github.com/nasdroid-app/nas-relay-edge) binary on any VPS in minutes.
- **Verifiable Security:** Audit our exact network behavior and permissions in 5 minutes at **[nasdroid.com/security](https://nasdroid.com/security)**.
