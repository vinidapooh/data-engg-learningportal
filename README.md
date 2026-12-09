# Data Engineering Academy

A GitHub Pages-compatible static learning platform for Dimensional Modelling, DuckDB, dbt, Analytics Engineering and Data Engineering.

## Run locally

Open `index.html` in a modern browser. No build step, package installation, or server is required.

## Features

- Five learning tracks, each with Curriculum, Learning Map and Progress tabs.
- Existing lessons, concept backlinks, glossary, search, flagship project and project milestones.
- Lesson completion, notes, recent activity and progress export.
- Progress stored in browser `localStorage`.
- Responsive desktop and mobile navigation.

The DuckDB and dbt tracks are present as curriculum placeholders until their ordered module lists are supplied. Existing track content remains available.

## Publish with GitHub Pages

1. Push the repository contents to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then Save.
5. GitHub Pages publishes the root `index.html` and its static JavaScript files.

## Progress and data

Progress remains in the browser where the site is opened. It does not sync across browsers or devices and does not use user accounts or a server database. Use **Export progress** on the Progress page to back up completion and notes.

## Content model

Curriculum data is kept separately from UI code in `data/curriculum.js`; `app.js` renders the site and `index.html` provides the static shell and styles. Tracks, modules, lessons and concepts have stable IDs. Existing lesson IDs and the `dea-progress` local-storage key are retained to preserve saved completion, notes and activity.

Add supplied ordered module lists to the corresponding track entries in `data/curriculum.js`. Do not add lesson content until it is provided.
