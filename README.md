# Data Engineering Academy

A GitHub-ready static learning application for Dimensional Modelling, Analytics Engineering and Data Engineering.

## Run locally

Open `index.html` in a modern browser. No build step or package installation is required.

## Features in this MVP

- Three learning tracks with modules and starter lessons.
- Lesson pages with explanations, takeaways and practical exercises.
- Cross-lesson concept backlinks and a concept library.
- Lesson completion tracking, notes, recent activity and project milestones.
- Search across lesson titles, summaries and concepts.
- Progress stored in browser `localStorage`.
- Export progress to a JSON backup file.
- Responsive layout for desktop and mobile.

## Publish with GitHub Pages

1. Create a new GitHub repository, for example `data-engineering-academy`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. GitHub Pages will publish the site at `https://YOUR-USERNAME.github.io/data-engineering-academy/`.

## Progress and data

This version saves progress in the browser where the site is opened. It does not yet sync across browsers or devices and does not use user accounts or a server database. Use **Export progress** on the Progress page to back up completion and notes. A later version can add cloud sync/authentication if required.

## Content model

Lesson content and concept relationships are currently authored in the JavaScript data structures in `index.html`. Concept backlinks use stable lesson IDs. This makes it straightforward to move the curriculum into JSON/Markdown files or a content-management workflow as the course grows.
