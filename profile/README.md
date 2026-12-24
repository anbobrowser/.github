<div align="center">

# AnBoBrowser

**Isolated multi-profile browser, environment consistency diagnostics, and browser automation utilities.**

<p>
  <a href="https://www.anbobrowser.com/"><img src="https://img.shields.io/badge/website-anbobrowser.com-0958D9?style=flat-square&labelColor=0F172A" alt="AnBoBrowser Website" /></a>
  <a href="https://github.com/anbobrowser/browser-env-check"><img src="https://img.shields.io/badge/open%20source-browser--env--check-0958D9?style=flat-square&labelColor=0F172A" alt="browser-env-check" /></a>
  <a href="https://github.com/anbobrowser/browser-env-check/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-0958D9?style=flat-square&labelColor=0F172A" alt="MIT License" /></a>
</p>

<p>
  <a href="https://www.anbobrowser.com/">Official Website</a> ·
  <a href="https://github.com/anbobrowser/browser-env-check">CLI &amp; MCP Diagnostics</a> ·
  <a href="https://x.com/AnBoHQ">X (@AnBoHQ)</a>
</p>

</div>

---

## Open-Source Projects

| Project | Description | Quick Start |
| :--- | :--- | :--- |
| **[browser-env-check](https://github.com/anbobrowser/browser-env-check)** | Zero-dependency Node.js CLI, local probe server &amp; stdio MCP server (`v0.2.0`) for 6-dimension environment audits: egress vs. timezone/locale/`Date` offset, real HTTP headers vs. JS Client Hints, Web Worker parity, `lieCount` API tampering, CDP `Runtime.enable` leaks, and WebRTC exposure. | `npx browser-env-check serve --open` |

## How `browser-env-check` Compares

<p align="center">
  <img src="https://raw.githubusercontent.com/anbobrowser/browser-env-check/main/assets/vs-mainstream.png?v=1" alt="browser-env-check vs CreepJS, BrowserScan, Pixelscan, and Rebrowser" width="860" />
</p>

| Capability | CreepJS | BrowserScan | Pixelscan | Rebrowser Detector | **`browser-env-check`** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Egress vs. Timezone / Locale / `Date` Offset | Partial | Yes | Yes | No | **Yes** |
| Real HTTP Headers vs. JS + High-Entropy Client Hints | No | Yes | Partial | No | **Yes** (`serve` mode) |
| Window vs. Dedicated Web Worker Parity | Yes | Partial | No | No | **Yes** |
| `lieCount` (Descriptor / `toString` / Canvas Noise) | Yes | Partial | No | No | **Yes** |
| CDP `Runtime.enable` &amp; Automation Globals | Partial | Partial | No | Yes | **Yes** |
| WebRTC `host` / `srflx` Leak Check | Partial | Yes | Yes | No | **Yes** |
| **CLI + CI Gate (`--min-score`, Exit Code `2`)** | No | No | No | No | **Yes** |
| **Offline Flat HTML Report (`--html`)** | No | No | No | No | **Yes** |
| **Zero-Dependency Local MCP Server (6 Tools)** | No | No | No | No | **Yes** |

## Focus Areas

- **Browser Profile Isolation** — Separate cookies, local storage, extensions, and sessions into clean, dedicated desktop profiles.
- **Environment Consistency Diagnostics** — Catch mismatches between egress region, system timezone, browser language headers, and runtime metadata before running automated tests or daily workflows.
- **Developer &amp; Agent Tooling** — Zero-dependency CLIs and MCP servers that plug straight into Claude Code, Cursor, Windsurf, and Playwright pipelines.

---

<div align="center">
  <a href="https://www.anbobrowser.com/">anbobrowser.com</a>
</div>
