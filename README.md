<p align="center"><a href="https://mxl-ed.github.io/medad-studio/"><img src="assets/medad-banner.svg" alt="Medad Studio — Make room for learning" width="100%"></a></p>

<h1 align="center">Medad Studio | مِداد</h1>
<p align="center"><strong>Make room for learning.</strong><br>A calmer, more considered workspace for university assignments and submissions.</p>
<p align="center"><a href="https://mxl-ed.github.io/medad-studio/"><img alt="Open Medad Studio" src="https://img.shields.io/badge/✦_OPEN_MEDAD_STUDIO-7667ED?style=for-the-badge&labelColor=111321"></a> <a href="https://github.com/mxl-ed/medad-studio"><img alt="Source code" src="https://img.shields.io/badge/SOURCE_CODE-GitHub-242938?style=for-the-badge&logo=github"></a></p>
<p align="center"><a href="#overview">Overview</a> · <a href="#capabilities">Capabilities</a> · <a href="#run-locally">Run locally</a> · <a href="#privacy--scope">Privacy</a></p>

---

## Overview

**Medad Studio (مِداد)** is an Arabic-first academic workspace that helps students bring assignments, deadlines, and submitted files into one thoughtfully organized place. It is designed to feel quiet and focused: clear hierarchy, low-friction actions, and a responsive right-to-left interface.

## Capabilities

- **A clear overview** — see total assignments, pending work, and completed submissions.
- **Assignment organization** — add assignments, search titles and subjects, filter by subject, and sort by deadline or name.
- **Deadline awareness** — understand what is due soon, overdue, or already submitted.
- **File submissions** — attach completed work and include a student name and optional note.
- **Submission details** — revisit file details, download the original file, or remove a submission.
- **Arabic-first UI** — RTL layout retained across navigation, forms, assignment cards, and modals.
- **No setup overhead** — static HTML, CSS, and JavaScript; no API keys or backend required.

## Run locally

```bash
git clone https://github.com/mxl-ed/medad-studio.git
cd medad-studio
```

Open `index.html` in a modern browser, or serve the folder with any static HTTP server. There is no build step or package installation.

## Technology

| Layer | Implementation |
|---|---|
| Interface | HTML5 + custom CSS |
| Application logic | Vanilla JavaScript |
| Assignment metadata | Browser LocalStorage |
| Submitted files | IndexedDB |
| Deployment | GitHub Pages + GitHub Actions |

## Privacy & scope

- Assignment metadata and attached submissions remain in the current browser profile, using LocalStorage and IndexedDB.
- This static app does not transmit files to instructors, a university server, or a cloud database.
- Data is not synchronized across devices or shared with instructors.
- Clearing browser site data can remove saved assignments and submissions. Keep independent backups of important work.
- Medad Studio is a personal organizer, not an institutional submission portal. It currently has no accounts, shared database, instructor dashboard, or university integration.

## Deployment

The application is deployed as a static GitHub Pages site.

**[✦ Open Medad Studio](https://mxl-ed.github.io/medad-studio/)**

---

<p align="center"><sub>Medad Studio · مِداد — Make room for learning.</sub></p>
