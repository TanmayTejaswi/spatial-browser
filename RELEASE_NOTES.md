# Spatial Browser History — Release Notes v2.2.0

**Release Version:** `2.2.0`  
**Date:** 2026-12-07  
**Manifest Format:** Manifest V3 (Cross-browser for Google Chrome & Mozilla Firefox)  
**License:** Private / Academic Project  

---

## 1. Supported Browser Versions

| Browser | Minimum Version Declared | Runtime Verification Target | Status |
| :--- | :--- | :--- | :--- |
| **Google Chrome** | **109.0+** (`minimum_chrome_version: "109"`) | Chrome `158.0.8127.108` | **Verified (0 errors, 0 warnings)** |
| **Mozilla Firefox** | **115.0+** (`strict_min_version: "115.0"`) | Firefox `161.0.1` (and `115.0` ESR) | **Verified (0 errors, 0 warnings)** |

---

## 2. Release Deliverables & SHA-256 Checksums

All distribution packages are generated deterministically with zero external dependencies and verified byte-for-byte against their unpacked source directories. Checksums are written to `outputs/SHA256SUMS` on build and published alongside GitHub Release assets.

| Deliverable | Path | Size | SHA-256 Hash |
| :--- | :--- | :--- | :--- |
| **Chrome Release Archive** | `outputs/chrome/spatial-browser-history-extension.zip` | 47,439 bytes | `93fd5688d60d7557b29681847fffd1dbe994b44a956ce4818499ca432d06ddcb` |
| **Firefox Release Archive** | `outputs/firefox/spatial-browser-history-firefox.zip` | 47,400 bytes | `98df10c1c54b1034e7f3eef9a284f7917eebabe032fdb1bfadedf407473b912d` |
| **Firefox Add-on Package** | `outputs/firefox/spatial-browser-history-firefox.xpi` | 47,400 bytes | `98df10c1c54b1034e7f3eef9a284f7917eebabe032fdb1bfadedf407473b912d` |
| **Chrome Unpacked Build** | `outputs/chrome/unpacked/` | Directory | Matches zip contents byte-for-byte |
| **Firefox Unpacked Build** | `outputs/firefox/unpacked/` | Directory | Matches zip/xpi contents byte-for-byte |

---

## 3. Installation & Verification Instructions

### Google Chrome & Chromium Browsers

1. Build the distribution (optional if using prebuilt `outputs/`):
   ```bash
   node scripts/build.mjs
   ```
2. Open Chrome and navigate to `chrome://extensions`.
3. In the top-right corner, toggle **Developer mode** to **ON**.
4. Click **Load unpacked** in the top-left toolbar.
5. In the file picker, select:
   `D:\Projects\HCI Project\outputs\chrome\unpacked`
   *(Alternatively, extract `outputs/chrome/spatial-browser-history-extension.zip` into a directory and select that folder).*
6. Confirm that **Spatial Browser History** appears in the extensions list with version `2.2.0` and no errors.
7. Click the toolbar action icon to launch the history map. Click it again from another tab to verify single-tab focus behavior.

---

### Mozilla Firefox

> [!IMPORTANT]
> **Firefox Unsigned Extension Limitation:**  
> Standard Release and Beta channels of Mozilla Firefox strictly enforce extension signature verification (`xpinstall.signatures.required = true`, which cannot be disabled via `about:config` in release builds). Attempting to install an unsigned `.xpi` via `about:addons` or drag-and-drop will produce a "This add-on could not be installed because it has not been verified" error.
> 
> For evaluation, grading, and development verification, Firefox provides the **Temporary Extensions** interface, which loads unsigned extensions without signature enforcement. For permanent unbranded deployment, Mozilla Firefox Developer Edition or Nightly can disable signature checks, or the extension can be submitted to Mozilla Add-ons (AMO) for signing.

#### Temporary Installation Steps (Standard Firefox):
1. Build the distribution (optional if using prebuilt `outputs/`):
   ```bash
   node scripts/build.mjs
   ```
2. Open Firefox and navigate to `about:debugging#/runtime/this-firefox`.
3. Under the **Temporary Extensions** section, click **Load Temporary Add-on...**.
4. In the file picker, choose any of the following:
   - The manifest file: `outputs/firefox/unpacked/manifest.json`
   - The `.xpi` package: `outputs/firefox/spatial-browser-history-firefox.xpi`
   - The `.zip` archive: `outputs/firefox/spatial-browser-history-firefox.zip`
5. Verify that **Spatial Browser History** is active under Temporary Extensions with ID `spatial-browser-history@term-project.local` and 0 errors.
6. Click the extension toolbar button to open the map. Switch tabs and click again to verify existing-tab refocusing.

---

## 4. Key Capabilities & Release Highlights (v2.2.0)

- **Single-Tab Toolbar Behavior:** Clicking the browser toolbar action opens `index.html` in a new tab if absent, or immediately focuses the existing tab and its containing window if already open, eliminating duplicate map tabs.
- **Robust Navigation Capture & Rapid-Tab Clustering:**
  - Tracks top-level navigation, same-tab sequences, HTTP 302/301 redirects, and `history.pushState` SPA route updates.
  - Same-tab Back/Forward traversal branches subsequent navigations as siblings (`Wikipedia → Source A → Back → Source B`).
  - Symmetrical duplicate traversal invalidation severs cycles to clean root checkpoints.
  - Awaits in-flight opener queues (`tabQueues` / `pendingOpenerSettlements`) and preserves `recentClosedTabNodes` so rapidly spawned `target="_blank"` child tabs stay grouped in one cluster even when the opener closes early.
- **Reliable Download Attribution & SVG Visualization (v2.2.0 Enhancement):**
  - Captures completed downloads across full referrers, browser default `strict-origin-when-cross-origin` origin-only referrers (common on CDN images and PDFs), inline PDF viewer saves where `referrer` is empty but the file URL matches an active/open tab, and `blob:`/`data:` downloads.
  - Preserves privacy and zero-guess safety boundaries: omits raw CDN URLs and filesystem paths, isolates `rel="noreferrer"` / missing-source items to **Unattributed Downloads** (`"Source unavailable"`), and rejects ambiguous multi-tab referrer guesses.
  - Renders attributed downloads directly inside the Research Tree SVG (`#map-svg`) with dashed emerald pills, download arrow icons, full-title `<title>` tooltips, and the provenance drawer.
- **Clean Extension UI (Study Mode Removed for Pen-and-Paper Evaluations):**
  - Removed the built-in **Study Mode** button, banner, modal, and background study runtime modules so participants see only the core Spatial Browser History explorer.
- **Local-First Storage & Schema V2:** Stored entirely in `chrome.storage.local` / `browser.storage.local` with stable `treeId`, node types, and serialized read-modify-write storage queue. Zero remote telemetry, zero `innerHTML`.

---

## 5. Verification Evidence & Test Reports

### Automated Test Suite
Run command: `npm test`  
Result: **69 passed, 0 failed**
- Build, Manifest, CSP, Parity, and Archive Integrity: **12 tests passed**
- Navigation Tracker, Opener Clustering, Download Attribution & Storage V2: **39 tests passed**
- Research Tree Explorer UI, Reflow Layout, Contrast, and Security: **14 tests passed**
- Branching Layout & Reflow Geometry: **4 tests passed**

### Cross-Browser End-to-End Test Records
Verified via automated runtime harness in isolated profiles:
- **Google Chrome `158.0.8127.108`:**
  - Automated run log: [`docs/test-results/chrome-e2e.log`](docs/test-results/chrome-e2e.log) — **0 errors, 0 warnings**
  - Overview & Detail Screenshots: [`chrome-overview-desktop.png`](docs/test-results/chrome-overview-desktop.png), [`chrome-detail-desktop.png`](docs/test-results/chrome-detail-desktop.png), [`chrome-detail-narrow.png`](docs/test-results/chrome-detail-narrow.png)
- **Mozilla Firefox `161.0.1`:**
  - Automated run log: [`docs/test-results/firefox-e2e.log`](docs/test-results/firefox-e2e.log) — **0 errors, 0 warnings**
  - Overview & Detail Screenshots: [`firefox-overview-desktop.png`](docs/test-results/firefox-overview-desktop.png), [`firefox-detail-desktop.png`](docs/test-results/firefox-detail-desktop.png), [`firefox-detail-narrow.png`](docs/test-results/firefox-detail-narrow.png)
