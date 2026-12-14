<p align="center"><a href="https://mxl-ed.github.io/medad-studio/?v=3461f14"><img src="assets/medad-banner.svg" alt="Medad Studio — Make room for learning" width="100%"></a></p>

<h1 align="center">Medad Studio</h1>
<p align="center"><strong>Make room for learning.</strong><br>A calm, focused workspace for university assignments, deadlines, and submissions.</p>
<p align="center"><a href="https://mxl-ed.github.io/medad-studio/?v=3461f14"><img alt="Open Medad Studio" src="https://img.shields.io/badge/✦_OPEN_MEDAD_STUDIO-7667ED?style=for-the-badge&labelColor=111321"></a></p>

## Overview
Medad Studio is an English-language assignment organizer. Manage coursework, track deadlines, and keep submission files together in a simple, responsive workspace.

## Features
- Assignment dashboard with total, pending, and submitted counts.
- Add assignments and organize them by subject and due date.
- Search assignments, filter by subject or status, and sort by deadline or name.
- Submit files with a student name and optional notes.
- Review submission details, download original files, or delete submissions.
- Responsive interface with a polished visual design.
- No account, API key, build step, or backend required.

## Run locally
```bash
git clone https://github.com/mxl-ed/medad-studio.git
cd medad-studio
```
Open `index.html` in a modern browser, or serve the directory with any static HTTP server.

## Technology
| Layer | Implementation |
|---|---|
| Interface | HTML5 and custom CSS |
| Application logic | Vanilla JavaScript |
| Assignment metadata | Browser LocalStorage |
| Submitted files | IndexedDB |
| Deployment | GitHub Pages and GitHub Actions |

## Privacy and limitations
- Assignment metadata is stored in LocalStorage; submitted files are stored in IndexedDB in the current browser profile.
- Files are not sent to instructors or uploaded to a server.
- Data does not synchronize between devices.
- Clearing browser site data may permanently remove saved assignments and submissions. Keep independent backups.
- Medad Studio is a personal organizer, not an institutional submission portal.

## Live application
**[Open Medad Studio](https://mxl-ed.github.io/medad-studio/?v=3461f14)**

---
<p align="center"><sub>Medad Studio · Make room for learning.</sub></p>
