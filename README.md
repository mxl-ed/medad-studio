<p align="center">
  <a href="https://mxl-ed.github.io/cleanlytics-data-studio/">
    <img src="assets/medad-banner.svg" alt="Medad — Your academic work, in order" width="100%">
  </a>
</p>

<h1 align="center">مِداد | Medad</h1>
<p align="center"><strong>Your academic work, in order.</strong><br>A focused workspace for organizing university assignments and managing submissions.</p>

<p align="center">
  <a href="https://mxl-ed.github.io/cleanlytics-data-studio/"><img alt="Open the live application" src="https://img.shields.io/badge/🚀_OPEN_THE_LIVE_APPLICATION-7667ED?style=for-the-badge&labelColor=171B38"></a>
  <a href="https://github.com/mxl-ed/cleanlytics-data-studio"><img alt="View source on GitHub" src="https://img.shields.io/badge/VIEW_SOURCE-GitHub-242938?style=for-the-badge&logo=github"></a>
</p>

<p align="center">
  <a href="#features">Features</a> · <a href="#getting-started">Getting started</a> · <a href="#technology">Technology</a> · <a href="#privacy--limitations">Privacy</a>
</p>

---

## Overview

Medad (مِداد) is a lightweight, Arabic-first university assignment organizer. It brings assignment tracking and file submissions into one browser-based workspace, helping students keep coursework and deadlines organized.

## Features

- **Assignment dashboard** — view assignment and submission status at a glance.
- **Assignment management** — add, review, search, filter, and sort assignments.
- **Deadline tracking** — see due dates and identify upcoming or overdue work.
- **File submissions** — attach completed work to an assignment.
- **Submission management** — review saved submissions, download files, and remove submissions.
- **Browser-based experience** — use the application without installing a backend or configuring API keys.

## Getting started

### Use the live application

**[🚀 Open Medad](https://mxl-ed.github.io/cleanlytics-data-studio/)**

### Run locally

No build step or package installation is required.

```bash
git clone https://github.com/mxl-ed/cleanlytics-data-studio.git
cd cleanlytics-data-studio
```

Open `index.html` in a modern browser, or serve the repository folder with a static local web server.

## Technology

| Area | Technology |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 |
| Application logic | Vanilla JavaScript |
| Assignment data | Browser LocalStorage |
| Uploaded files | IndexedDB |
| Hosting | GitHub Pages |

## Privacy & limitations

- Assignment information and submitted files are stored locally in the browser (LocalStorage and IndexedDB).
- This static application does not send uploaded files to a university, instructor, or cloud server.
- Data is not automatically synchronized across browsers or devices and is not shared with instructors.
- Clearing browser site data may remove locally stored assignments and submissions. Keep separate backups of important work.
- Medad is a student-side organizer; it does not currently provide accounts, a shared database, instructor access, or integration with an institutional submission system.

## Deployment

The project is a static website hosted on GitHub Pages.

**[🌐 Launch the live Medad application →](https://mxl-ed.github.io/cleanlytics-data-studio/)**

---

<p align="center">Made to make academic work feel more organized.</p>
