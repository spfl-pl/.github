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
| **[SPFL-app](https://github.com/spfl-pl/SPFL-app)** | Web application for members to upload, watermark, edit, AI-tag, and publish aviation photography. | Node.js, Express, Sharp, Drive API | Active |
| **[spfl-gdrive-report](https://github.com/spfl-pl/spfl-gdrive-report)** | Automated Drive auditor and reporting engine syncing photo status, naming compliance, and volume stats to Google Sheets. | Google Apps Script, Drive API v3, Clasp | Active |

---

## 🚀 Onboarding Guide for New Contributors

### 1. Account & Organization Setup
- Ensure **Two-Factor Authentication (2FA)** is enabled on your GitHub account.
- Request access to the `spfl-pl` organization and the shared Google Drive / Google Cloud projects from the administrators.

### 2. Local Environment Setup
- **Node.js**: Install Node.js (v18+ recommended) for working on `SPFL-app`.
- **Clasp**: Install `@google/clasp` globally (`npm install -g @google/clasp`) if modifying Apps Script code in `spfl-gdrive-report`.
- **Git & SSH**: Configure your SSH keys with GitHub for git commit signatures and pushes.

### 3. Contribution Workflow
1. Clone the repository you want to work on:
   ```bash
   git clone git@github.com:spfl-pl/<repo-name>.git
