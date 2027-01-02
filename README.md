<div align="center">
  <img src="assets/kiroshi-icon.svg" alt="Kiroshi Logo" width="88" height="88" />
  <h1>Kiroshi — Supply Chain Vulnerability Guard</h1>
  <p>
    <strong>Continuous multi-provider supply-chain security for GitHub, GitLab, Bitbucket, Azure DevOps, Gitea / Forgejo, and local folders — powered by an embedded Aqua Security Trivy engine and local SQLite analytics.</strong>
  </p>
  <p>
    <a href="https://github.com/cArlitXs/kiroshi-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/cArlitXs/kiroshi-releases?label=Latest%20Release&color=0891b2&style=for-the-badge" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-1e293b?style=for-the-badge" alt="Platforms" />
    <img src="https://img.shields.io/badge/Trivy-Bundled-059669?style=for-the-badge" alt="Trivy Bundled" />
    <img src="https://img.shields.io/badge/Storage-Embedded%20SQLite-2563eb?style=for-the-badge" alt="Embedded SQLite" />
    <img src="https://img.shields.io/badge/Auto--Updates-Signed-7c3aed?style=for-the-badge" alt="Signed Auto-Updates" />
  </p>
  <p>
    <a href="https://github.com/cArlitXs/kiroshi-releases/releases/latest"><strong>⬇ Download Latest Stable Release (v3.3.1)</strong></a>
    &nbsp;·&nbsp;
    <a href="#quick-start-walkthrough">Quick Start Walkthrough</a>
    &nbsp;·&nbsp;
    <a href="#download--installation">Installers</a>
    &nbsp;·&nbsp;
    <a href="#custom-languages-drop-in-json">Custom Languages</a>
  </p>
</div>

<br />

<p align="center">
  <img src="assets/overview.png" alt="Kiroshi v3.3 Global Overview — Multi-Provider Git, Sidebar Groups & Telemetry Strip" width="100%" />
</p>

---

## What is Kiroshi?

**Kiroshi** is a lightweight, local-first desktop security workbench (built with **Rust**, **Tauri v2**, **SQLite**, and **Angular 22**) that continuously watches your Git repositories and local project directories on independent schedules. Instead of manually running CLI scanners or discovering critical CVEs only after CI breaks, Kiroshi runs silently in your system tray, tracks every vulnerability's remediation lifecycle from detection to PR merge, and notifies you the moment new vulnerabilities, exposed secrets, or infrastructure misconfigurations appear.

### Key Highlights (v3.3)

- **Multi-Provider Git Support:** Connect **GitHub**, **GitLab** (cloud & self-hosted), **Bitbucket**, **Azure DevOps**, and **Gitea / Forgejo** simultaneously—with live token verification, per-provider environment variable auto-detection (including live Windows Registry detection without restarting), private repo scanning, and repo import.
- **Enterprise Caching Engine (Commit SHA + Local HTTP Mirror):** Resolves remote commit SHAs (`git ls-remote`) and clean local Git HEADs to skip redundant scans when neither the commit nor `trivy-db` changed, paired with an embedded local HTTP registry mirror (`registry-cache`) to eliminate `HTTP 429` storms on large Maven/npm/PyPI fleets.
- **Unified Embedded SQLite Database (`kiroshi.db`):** All settings, targets, scan history, finding lifecycles, and synced issue/PR metadata live in a single WAL-mode SQLite database (with automatic zero-data-loss migration from legacy `kiroshi-state.json`).
- **Remediation Metrics & Live Issue / PR Sync:** Measure real **Mean Time to Triage (MTTT)**, **Mean Time to Remediate (MTTR)**, **`completed` issue closure rates**, and **merged Pull / Merge Requests** targeting your exact monitored branch—globally, per group, and per repository (automatically excluding accepted/ignored findings).
- **Target Groups, Pinning & Breadcrumbs:** Organize dozens of repos and branches into collapsed-by-default sidebar groups with hover previews, dedicated **Group Overview** dashboards, pinned targets, floating **Scan All**, spinning Kiroshi iris reticle while scanning, and clickable **Angular Router** breadcrumbs across every view.
- **Complete 4-Stage Finding Workflow:** Manage **Active** findings, **Tracked in issues** (with native GitHub/GitLab/Gitea issue creation or external Jira/Linear links), **Ignored** (accepted risk with reason), and **Completed** (resolved & verified clean by Trivy, with linked issue + merged PR target-branch badge).
- **All-in-One Installer (Trivy v0.77.0 Bundled) & Signed 1-Click Updates:** Ships with a SHA-256-verified Trivy engine bundled out of the box, silent system tray & OS auto-start, daily rotating logs (30d), and cryptographically signed in-app updates with zero token required.
- **Optional Self-Hosted Web / PWA + Admin Console (`/admin`):** Also available as a hardened Docker / AWS multi-user server with **AWS Cognito (OAuth2 PKCE + mandatory MFA TOTP)**, **AES-256-GCM** encrypted tokens, real-time WebSockets with offline resync, Web Push VAPID 24/7, and an **Admin Console** for org-wide metrics, user invitations, role management, and instant token revocation.

---

## Download & Installation

Download the latest stable build from the **[Releases page](https://github.com/cArlitXs/kiroshi-releases/releases/latest)**:

| Platform | Package Format | In-App Auto-Update | Notes |
| :--- | :--- | :---: | :--- |
| **Windows (x64)** | `.exe` (NSIS) / `.msi` (WiX) | ✅ Full 1-click update | Recommended for most Windows users. Bundles Trivy automatically. |
| **Linux (x64)** | `.AppImage` | ✅ Full 1-click update | Make executable (`chmod +x Kiroshi_*.AppImage`) and run. |
| **Linux (x64)** | `.deb` / `.rpm` | 🔔 In-app alert + download link | Native packages for Debian/Ubuntu and Fedora/RHEL. |

> **No external dependencies:** Trivy is bundled inside every installer. Just install, open Kiroshi, and start scanning.

---

## Quick Start Walkthrough

### 1. Remediation Metrics & Live Issue / PR Tracking

Open **Metrics** from the sidebar to see real SQLite-powered remediation analytics across all your repositories:

- **MTTT & MTTR:** Track how quickly vulnerabilities move from Trivy detection → opened issue → merged PR/MR → verified clean.
- **Live Provider Sync:** Click **Sync issues / PRs** to query GitHub, GitLab, and Gitea/Forgejo for `open`/`closed` state, `completed` vs. `not_planned` reasons, and linked PR/MR target branches—automatically flagging false closures if Trivy still detects a CVE on the branch.
- **Time-Series & Breakdown:** Compare caught vs. resolved findings across `30d`, `90d`, or `All`, inspect the 4-stage lifecycle funnel, and click any repository row to drill down.

<p align="center">
  <img src="assets/metrics.png" alt="Kiroshi v3.3 Remediation Metrics Dashboard" width="100%" />
</p>

---

### 2. Organize Repositories into Group Workspaces

Group related repositories, branches, and local folders (e.g. `Production`, `GitLab Core`, or client workspaces) in the sidebar:

- Click the **chevron** to expand or collapse a group in place, or click the **group name** to open its dedicated **Group Overview** with scoped severity telemetry, **Group Metrics (30d)**, and one-click **Scan group**.
- Pin high-priority targets to the top of any group and navigate back instantly via the top **breadcrumb bar**.

<p align="center">
  <img src="assets/group-overview.png" alt="Kiroshi Group Overview Dashboard" width="100%" />
</p>

---

### 3. Add Any Git Repository or Local Folder

Click **+ Add target** in the top-right header to register a project:

- **Multi-Provider Import:** Switch between connected providers (**GitHub**, **GitLab**, **Bitbucket**, **Gitea / Forgejo**) to import repositories directly, or paste any Git URL + branch.
- **Local Folder:** Point to any local directory—Kiroshi automatically excludes heavy build/dependency folders (`node_modules`, `target`, `.git`, `dist`, `.venv`, etc.) for fast, timeout-free scans.
- **Assign a Group:** Pick an existing group or create a new one right from the selectable **Group** dropdown, set an independent scan interval, and choose active severities and scanners.

<p align="center">
  <img src="assets/add-target.png" alt="Add Target Modal with Multi-Provider Import and Group Selector" width="88%" />
</p>

---

### 4. Triage Findings, Track Issues, Ignore Noise & Verify Completed Fixes

Click any target to open its full security workbench:

- Toggle **severity pills** (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `UNKNOWN`) or filter by **Packages / CVEs**, **Secrets**, and **Misconfigs**.
- View per-repository **Target Metrics (30d)** right in the header, and manage findings across four clear sections: **Active**, **Tracked in issues**, **Ignored** (excluded from metrics), and **Completed** (verified clean by Trivy with linked issue, merged PR target-branch badge, and real MTTR).
- Export pending-only or complete reports in **JSON** or **CSV**.

<p align="center">
  <img src="assets/findings.png" alt="Target Findings View with Per-Repo Metrics, Tracked, Ignored and Completed Sections" width="100%" />
</p>

---

### 5. Inspect Full Technical Context per CVE

Click any row to slide open the **Finding Detail Drawer** with affected package, **installed → fixed version**, manifest path (`Cargo.lock`, `package-lock.json`, `Dockerfile`, etc.), **CVSS score**, description, and direct NVD / vendor advisory links.

<p align="center">
  <img src="assets/finding-detail.png" alt="Finding Detail Drawer" width="100%" />
</p>

---

### 6. Open Native Issues or Link External Tickets

Select one or more pending findings to either:

- **Create issue** directly in **GitHub**, **GitLab**, or **Gitea / Forgejo** (automatically reading `.github/ISSUE_TEMPLATE/` forms, Markdown templates, and repository labels).
- **Mark in issue** to link any external ticket (**Jira**, **Linear**, **GitLab**, **GitHub**) with smart clickable badges (`SEC-89`, `ENG-314`, `#142`) that silence duplicate alerts.

<p align="center">
  <img src="assets/issue-wizard.png" alt="Issue Creation Wizard" width="92%" />
</p>

<p align="center">
  <img src="assets/track-issue.png" alt="Mark and Attach External Issue Link" width="100%" />
</p>

---

### 7. Multi-Provider Settings, System Tray & Signed Auto-Updates

Open **Settings** from the unified account/settings menu in the top-right header to configure:

- **Git Providers:** Select **GitHub**, **GitLab** (cloud or self-hosted URL), **Bitbucket**, **Azure DevOps**, or **Gitea / Forgejo** from the dropdown, test manual tokens, or let Kiroshi auto-detect system environment variables (`KIROSHI_GITHUB_TOKEN`, `KIROSHI_GITLAB_TOKEN`, etc.).
- **System Tray & OS Auto-Start:** Minimize to tray on close, watch the animated rotating tray icon while scans are active, and start minimized automatically on Windows, Linux, or macOS login.
- **Push Notifications (`ntfy`):** Forward alerts to your phone via `ntfy.sh` or a self-hosted `ntfy` server.

<p align="center">
  <img src="assets/settings-autostart.png" alt="Settings — Multi-Provider Git, Trivy, System Tray and Auto-Start" width="88%" />
</p>

Whenever a new stable release is published, an **Update** button appears in the header so you can read the release notes in-app and install the cryptographically signed update in one click:

<p align="center">
  <img src="assets/auto-update.png" alt="Signed One-Click Auto-Update Popover" width="100%" />
</p>

---

### 8. Self-Hosted Admin Console (`/admin`) — Web / PWA Mode

When deployed in multi-user **Web / PWA** mode (Docker / AWS), administrators get a dedicated **`/admin`** console for org-wide visibility:

- **Global & Project-Group Metrics:** Track organization-wide exposure, MTTT, MTTR, and closure rates—or scope to custom admin project groups.
- **User Invitations, Roles & Token Revocation:** Invite users directly via AWS Cognito (with mandatory MFA TOTP), manage Admin / Super-Admin roles, and revoke encrypted tokens in one click.

<p align="center">
  <img src="assets/admin-console.png" alt="Kiroshi v3.3 Admin Console (/admin)" width="100%" />
</p>

---

## Custom Languages (Drop-In JSON)

Kiroshi ships with **English (`en-US`)** and **Spanish (`es`)**, automatically detects your OS language on first run, and supports adding any new language without rebuilding the app.

Drop a `<locale-code>.json` file (for example `fr.json`, `de.json`, `pt-BR.json`, or `zh-CN.json`) into Kiroshi's `locales` directory:

- **Windows:** `%APPDATA%\dev.kiroshi.scanner\locales\`
- **Linux:** `~/.local/share/dev.kiroshi.scanner/locales/`
- **macOS:** `~/Library/Application Support/dev.kiroshi.scanner/locales/`

*(You can also override this path using the `KIROSHI_LOCALES_DIR` environment variable.)*

```json
{
  "meta": {
    "code": "fr",
    "name": "Français"
  },
  "messages": {
    "sidebar.overview": "Vue globale",
    "top.scanAll": "Tout analyser",
    "top.addTarget": "Ajouter une cible"
  }
}
```

Any missing key automatically falls back to `en-US`, and the new language immediately appears in the **Settings → Language** dropdown.

---

## Security & Trust

- **Local-First Execution & Storage:** Scans run locally via the bundled Trivy engine; targets, results, and metrics are stored in your local SQLite database (`kiroshi.db`). All tokens are automatically masked in application logs.
- **Hardened Network & Security Posture:** Unified SSRF + DNS validation (blocking private/loopback/metadata IPs and HTTP redirects), strict Git branch validation, DOMPurify Markdown sanitization, and zero unauthenticated data exposure in server mode.
- **Verified Releases:** Every update package published to this repository is signed with `minisign` and verified before installation.
- **Zero Token Needed for Updates:** Public releases and `latest.json` update manifests are served directly from `cArlitXs/kiroshi-releases`.

---

## License

This software is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE) (`PolyForm-Noncommercial-1.0.0`).
Commercial use requires a separate written agreement with the copyright holder.

Required Notice: Copyright (c) 2026 Carlos Moisés Alvarez Linares (https://github.com/cArlitXs/kiroshi-releases)

