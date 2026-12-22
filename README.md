<div align="center">
  <img src="assets/kiroshi-icon.svg" alt="Kiroshi Logo" width="88" height="88" />
  <h1>Kiroshi — Supply Chain Vulnerability Guard</h1>
  <p>
    <strong>Continuous supply-chain security for your GitHub repositories and local folders — powered by an embedded Aqua Security Trivy engine.</strong>
  </p>
  <p>
    <a href="https://github.com/cArlitXs/kiroshi-releases/releases/latest">
      <img src="https://img.shields.io/github/v/release/cArlitXs/kiroshi-releases?label=Latest%20Release&color=0891b2&style=for-the-badge" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20Linux-1e293b?style=for-the-badge" alt="Platforms" />
    <img src="https://img.shields.io/badge/Trivy-Bundled-059669?style=for-the-badge" alt="Trivy Bundled" />
    <img src="https://img.shields.io/badge/Auto--Updates-Signed-7c3aed?style=for-the-badge" alt="Signed Auto-Updates" />
  </p>
  <p>
    <a href="https://github.com/cArlitXs/kiroshi-releases/releases/latest"><strong>⬇ Download Latest Stable Release</strong></a>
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
  <img src="assets/overview.png" alt="Kiroshi Global Overview" width="100%" />
</p>

---

## What is Kiroshi?

**Kiroshi** is a lightweight desktop security companion (built with Rust, Tauri v2, and Angular) that watches your GitHub repositories and local project directories on automatic schedules. Instead of manually running CLI scanners or discovering critical CVEs only after CI fails, Kiroshi runs silently in your system tray and notifies you the moment new vulnerabilities, exposed secrets, or infrastructure misconfigurations appear.

### Key Highlights

- **All-in-One Installer (Trivy Included):** Every installer ships with a SHA-256-verified Trivy engine bundled out of the box—zero external CLI setup required. (You can still point to a custom Trivy binary in Settings at any time.)
- **Independent Per-Target Configuration:** Monitor any mix of public/private GitHub repos (per branch) and local folders, each with its own scan frequency, scanner types (`vuln`, `secret`, `misconfig`), severity filters, and notification toggle.
- **Native GitHub Issue Wizard:** Select one or more findings and open a clean Markdown issue directly in GitHub, automatically reading your repository's **Issue Templates** and real colored **Labels**.
- **External Tracker Integration (Jira, Linear, GitLab, GitHub):** Mark findings as tracked and attach any external ticket URL—Kiroshi displays smart clickable chips (`#142`, `SEC-89`, `ENG-314`), moves tracked items out of your pending queue, and silences duplicate alerts.
- **Silent System Tray & OS Auto-Start:** Launch automatically on Windows, Linux, or macOS login silently minimized in the system tray.
- **Cryptographically Signed 1-Click Updates:** Receive release notes in-app and update automatically with zero GitHub account or token required.
- **Extensible Localization:** Ships with English (`en-US`) and Spanish (`es`), and automatically loads any custom `.json` language pack dropped into your `locales/` folder without recompiling.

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

### 1. Add a GitHub Repository or Local Folder

Click **+ Add target** in the top-right header to register a project.

- **GitHub Repository:** Pick directly from your account's repositories (public or private when a GitHub token is configured) or paste any `owner/repo` / HTTPS URL, then choose the exact **branch** you want Kiroshi to monitor.
- **Local Folder:** Point to any directory on your machine (monorepo, microservice, Docker stack, or Terraform folder).
- Set an independent **scan interval** (e.g. every hour, every 6 hours, daily, or manual) and choose which **severity levels** (`CRITICAL` to `UNKNOWN`) you want to surface.

<p align="center">
  <img src="assets/add-target.png" alt="Add Target Modal" width="88%" />
</p>

---

### 2. Filter & Prioritize Pending Findings

Click any target from the sidebar or Global Overview table to inspect its latest scan results:

- Toggle **severity pills** (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `UNKNOWN`) in one click to hide noise or focus on urgent issues.
- Switch tabs between **Packages / CVEs**, **Secrets**, and **Misconfigs**, or filter instantaneously via the search box.
- Kiroshi keeps **pending findings** at the top and separates items already **Tracked in issues** into a dedicated collapsible section below, so your alert counter only reflects unaddressed risks.
- Use **Export (`JSON` / `CSV`)** to export either pending findings only or all findings including tracked ones.

<p align="center">
  <img src="assets/findings.png" alt="Target Findings View" width="100%" />
</p>

---

### 3. Inspect Full Technical Context per CVE

Click any row in the findings table to slide open the **Finding Detail Drawer** with everything needed to remediate quickly:

- Affected package, **installed version → exact patched version**, and target manifest/lockfile (`package-lock.json`, `Cargo.lock`, `Dockerfile`, etc.).
- **CVSS score**, vulnerability description, and direct links to NVD and official vendor security advisories.

<p align="center">
  <img src="assets/finding-detail.png" alt="Finding Detail Drawer" width="100%" />
</p>

---

### 4. Open GitHub Issues Using Your Repo Templates

Select one or more pending findings using the checkboxes and click **Create GitHub Issue**:

- Kiroshi automatically inspects the repository's `.github/ISSUE_TEMPLATE/` directory (supporting both YAML **Issue Forms** and **Markdown** templates) and loads the repository's real **Labels**.
- Preview the generated GitHub-flavored Markdown report before publishing, or choose **Copy report** at any time to paste into any external tool.
- Once published, the selected findings are automatically linked to the new issue number (`#142`) and moved to **Tracked in issues**.

<p align="center">
  <img src="assets/issue-wizard.png" alt="GitHub Issue Wizard" width="92%" />
</p>

---

### 5. Link Jira, Linear, GitLab, or External Tickets

Already tracking a vulnerability in **Jira**, **Linear**, **GitLab**, or another tracker?

1. Select one or more findings and click **Mark in issue**.
2. Choose **Mark in issue only** or **Mark & attach issue link**, then paste the ticket URL (e.g. `https://jira.company.com/browse/SEC-89` or `https://linear.app/team/issue/ENG-314`).
3. Kiroshi extracts a crisp clickable badge (`SEC-89`, `ENG-314`, `#142`) and stops sending duplicate notifications for those findings. You can edit or update links in bulk or per row at any time from the **Tracked in issues** table.

<p align="center">
  <img src="assets/track-issue.png" alt="Mark and Attach External Issue Link" width="100%" />
</p>

---

### 6. Run Silently in the Background & Auto-Update

Open **Settings** (gear icon in the header) to tailor Kiroshi to your daily workflow:

- **GitHub Token (optional):** Paste a Personal Access Token or let Kiroshi auto-detect an environment variable (e.g. `KIROSHI_GITHUB_TOKEN`) to scan private repositories, list branches, and publish GitHub issues.
- **System Tray & Minimized Auto-Start:** Set the window close button (`X`) to minimize to the system tray and enable **Start minimized on system boot (Auto-start)** so Kiroshi runs silently in the background on Windows, Linux, and macOS.
- **Push Notifications (`ntfy`):** Optionally forward new finding alerts to your phone via `ntfy.sh` or a self-hosted `ntfy` server.

<p align="center">
  <img src="assets/settings-autostart.png" alt="Settings — Trivy, System Tray and Auto-Start" width="88%" />
</p>

Whenever a new stable release is published, an **Update** button appears discreetly in the header—letting you read the formatted **Release notes** in-app and install the cryptographically verified update in a single click:

<p align="center">
  <img src="assets/auto-update.png" alt="Signed One-Click Auto-Update Popover" width="100%" />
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

- **Local-First Execution:** Scans run locally on your machine via the bundled Trivy engine; repository sources and scan results stay in your local app data directory.
- **Verified Releases:** Every update package published to this repository is signed with `minisign` and verified before installation.
- **Zero Token Needed for Updates:** Public releases and `latest.json` update manifests are served directly from `cArlitXs/kiroshi-releases`.
