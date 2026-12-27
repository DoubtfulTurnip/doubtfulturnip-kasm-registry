# DoubtfulTurnip Kasm Workspaces Registry

[![Registry build](https://github.com/DoubtfulTurnip/doubtfulturnip-kasm-registry/actions/workflows/build-and-deploy.yml/badge.svg?branch=1.1)](https://github.com/DoubtfulTurnip/doubtfulturnip-kasm-registry/actions/workflows/build-and-deploy.yml) [![Kasm 1.19.x](https://img.shields.io/badge/Kasm-1.19.x-blue)](https://doubtfulturnip.github.io/doubtfulturnip-kasm-registry/)

**[Quick start](#add-this-registry-to-kasm) · [Available workspaces](#available-workspaces) · [Image hosting](#image-hosting) · [Build your own](#build-your-own) · [Security and privacy](#security-and-privacy) · [Upstream projects and licences](#upstream-projects--licences)**

A third-party [Kasm Workspaces](https://www.kasmweb.com/) registry focused on **security research, OSINT, and forensics tooling** — all packaged as browser-accessible workspaces with no local installation required.

Images are built by the companion image repository and hosted on the GitHub Container Registry (GHCR). Source Dockerfiles live in [DoubtfulTurnip/kasm-custom-images](https://github.com/DoubtfulTurnip/kasm-custom-images).

---

## Add This Registry to Kasm

Requirements: Kasm Workspaces 1.19.x, an amd64 host and administrator access.

1. In your Kasm instance go to **Admin → Workspaces → Workspaces Registry**
2. Click **Add new**
3. Paste the registry URL:
   ```
   https://doubtfulturnip.github.io/doubtfulturnip-kasm-registry/
   ```
4. Click **Add Registry**

Once added, click the filter icon next to the registry name in the Registry tab to show only workspaces from this registry.

---

## Available Workspaces

All workspaces target **Kasm 1.19.x** and **amd64** architecture. Images are hosted at `ghcr.io/doubtfulturnip/`.

### Security

| Workspace | Description | Image |
|-----------|-------------|-------|
| **BloodHound** | Graph-based Active Directory analysis by SpecterOps. Maps users, sessions, and privileges to identify attack paths and privilege escalation routes. Runs the full BloodHound CE stack via Docker-in-Docker. | `ghcr.io/doubtfulturnip/bloodhound-kasm` |
| **Epagneul** | Visualizes Windows event logs as interactive graphs to reveal logon patterns, lateral movement, and suspicious account activity. Runs via Docker-in-Docker. | `ghcr.io/doubtfulturnip/epagneul-kasm` |
| **Slasher** | Bulk IOC checker. Paste hashes, IPs, or domains — Slasher queries VirusTotal in parallel, shows live progress, and exports results as CSV. | `ghcr.io/doubtfulturnip/slasher-kasm` |

### Forensics

| Workspace | Description | Image |
|-----------|-------------|-------|
| **Takajō Forensics** | Windows EVTX analysis combining Hayabusa, Takajō and Chainsaw. Drop EVTX files onto the desktop — reports and an HTML ATT&CK timeline generate automatically. | `ghcr.io/doubtfulturnip/takajo-kasm` |

### OSINT

| Workspace | Description | Image |
|-----------|-------------|-------|
| **Sherlock** | Streamlit WebUI for Sherlock — finds usernames across hundreds of social networks for OSINT investigations. Includes Tor support. | `ghcr.io/doubtfulturnip/sherlockwebui-kasm` |
| **Social Analyzer** | Analyzes and finds a person's presence across 300+ social media and online platforms. Runs the Social Analyzer app image via Docker-in-Docker at runtime. | `ghcr.io/doubtfulturnip/socialanalyzer-kasm` |
| **Web-Check** | Deep-dive OSINT for any website running as a Firefox kiosk. Uncovers attack surfaces, DNS records, security headers, server architecture, and tech stack.  | `ghcr.io/doubtfulturnip/webcheck-kasm` |
| **TruffleHog** | Scans for secrets and leaked credentials (800+ types) in local filesystems or Git repositories. Includes Gobuster for directory scanning. Streamlit WebUI with offline wordlist support. | `ghcr.io/doubtfulturnip/trufflehog-kasm` |

---

## Image Hosting

All workspaces are built and pushed to **GitHub Container Registry (GHCR)** via GitHub Actions. Per-workspace builds run on matching source changes, schedules or manual dispatch. Upstream version checks run in the companion source repository. The registry references Kasm compatibility tag `1.19.0`; published tags are mutable, so use image digests when reproducibility is required.

To pull an image manually:
```
docker pull ghcr.io/doubtfulturnip/<image-name>:latest
```

---

## Build Your Own

Source Dockerfiles and GitHub Actions workflows are in the companion repository:

**[DoubtfulTurnip/kasm-custom-images](https://github.com/DoubtfulTurnip/kasm-custom-images)**

---

## Security and privacy

BloodHound, Epagneul, Slasher and Social Analyzer request privileged containers for Docker-in-Docker. Deploy these only on trusted, isolated hosts. External services may receive investigation data; review their terms and what is transmitted before scanning. Never expose personal data or credentials in public issues. Use the workspaces only for authorised investigations.

## Upstream Projects & Licences

This registry packages the following third-party tools as Kasm workspaces. All original software remains the property of its respective authors; only the Kasm packaging layer is provided here.

| Tool | Author / Organisation | Licence | Source |
|------|-----------------------|---------|--------|
| BloodHound CE | SpecterOps | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | [github.com/SpecterOps/BloodHound](https://github.com/SpecterOps/BloodHound) |
| Epagneul | jurelou | No licence declared; verify permission before redistribution | [github.com/jurelou/epagneul](https://github.com/jurelou/epagneul) |
| Sherlock | Sherlock Project | [MIT](https://opensource.org/licenses/MIT) | [github.com/sherlock-project/sherlock](https://github.com/sherlock-project/sherlock) |
| Slasher | Hexastrike | [MIT](https://opensource.org/licenses/MIT) | [github.com/Hexastrike/Slasher](https://github.com/Hexastrike/Slasher) |
| Social Analyzer | qeeqbox | [AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html) | [github.com/qeeqbox/social-analyzer](https://github.com/qeeqbox/social-analyzer) |
| Hayabusa | Yamato Security | [AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html) | [github.com/Yamato-Security/hayabusa](https://github.com/Yamato-Security/hayabusa) |
| Takajō | Yamato Security | [AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html) | [github.com/Yamato-Security/takajo](https://github.com/Yamato-Security/takajo) |
| Chainsaw | WithSecure Labs | [GPL v3](https://www.gnu.org/licenses/gpl-3.0.html) | [github.com/WithSecureLabs/chainsaw](https://github.com/WithSecureLabs/chainsaw) |
| TruffleHog | Truffle Security | [AGPL v3](https://www.gnu.org/licenses/agpl-3.0.html) | [github.com/trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog) |
| Web-Check | Alicia Sykes (Lissy93) | [MIT](https://opensource.org/licenses/MIT) | [github.com/Lissy93/web-check](https://github.com/Lissy93/web-check) |

### Licence notices

Upstream software retains its own licence requirements. Users and redistributors must comply with the applicable terms, including notice and corresponding-source obligations where required; source links alone may not be sufficient. No repository-wide licence is declared for this registry.

---

<!-- KASM-REGISTRY-DISCOVERY-IDENTIFIER -->
