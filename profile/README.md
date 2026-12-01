# Stowarzyszenie Polskich Fotografów Lotniczych "Air-Action" (SPFL) ✈️📸

Official GitHub organization for **SPFL** (Stowarzyszenie Polskich Fotografów Lotniczych "Air-Action").

This organization hosts the software tools and automation pipelines that power our photo submission, archival, validation, and publication workflows.

---

## 🏗️ Architecture & Ecosystem

SPFL photography assets move through a structured 3-stage workflow on Google Drive:
1. **1. Dorobki** – Raw photographer submissions.
2. **2. Wybrane** – Curated selections chosen by the editorial team.
3. **3. Otagowane** – Watermarked, standardized, and tagged photos ready for public release.

Our repositories support this lifecycle:

| Repository | Purpose | Tech Stack | Status |
| :--- | :--- | :--- | :--- |
| **[SPFL-tool](https://github.com/spfl-pl/SPFL-tool)** | Cross-platform desktop app (Windows, macOS, Linux) that prepares photos for publication: batch filename standardization to the SPFL naming convention, automatic author recognition, copyright signature and logo watermarking, and multi-resolution export (Facebook, Instagram, WWW, WWW cover) at 100% JPEG quality with ICC profiles preserved. **This is the main tool operators use today.** | Flutter / Dart | ✅ Active – in production use (pre-built packages on [Releases](https://github.com/spfl-pl/SPFL-tool/releases)) |
| **[SPFL-gdrive-report](https://github.com/spfl-pl/SPFL-gdrive-report)** | Automated Drive auditor and reporting engine syncing photo status, naming compliance, ownership audit, and volume stats to Google Sheets. | Google Apps Script, Drive API v3, Clasp | ✅ Active |
| **[SPFL-app](https://github.com/spfl-pl/SPFL-app)** | Web application concept for members to upload, watermark, edit, AI-tag, and publish aviation photography. | Node.js, Express, Sharp, Drive API | 🧪 Experimental – **not ready for use yet** |

> [!NOTE]
> The repositories listed above are private; access is granted by the organization administrators (see below).

---

## 🚀 Onboarding Guide for New Contributors

### 1. Account & Organization Setup
- Ensure **Two-Factor Authentication (2FA)** is enabled on your GitHub account.
- Request access to the `spfl-pl` organization and the shared Google Drive / Google Cloud projects from the administrators.

### 2. Local Environment Setup
- **Flutter**: Install the [Flutter SDK](https://docs.flutter.dev/get-started/install) (Dart `^3.6.2`) plus the desktop build tools for your OS for working on `SPFL-tool`.
- **Clasp**: Install `@google/clasp` globally (`npm install -g @google/clasp`) if modifying Apps Script code in `SPFL-gdrive-report`.
- **Node.js**: Install Node.js (v18+ recommended) only if you experiment with the `SPFL-app` prototype.
- **Git & SSH**: Configure your SSH keys with GitHub for git commit signatures and pushes.

### 3. Contribution Workflow
1. Clone the repository you want to work on:
   ```bash
   git clone git@github.com:spfl-pl/<repo-name>.git
   ```
2. Follow the setup and usage instructions in that repository's own `README.md`.
