# My Roadmap

A minimal, static HTML/CSS/JavaScript personal roadmap. No packages or build step needed.

## Run
Open `index.html` in a modern browser, or serve the folder locally (e.g. `python -m http.server 8000`).

## Features
- Month-based roadmap; automatically extends when new goals are outside the initial period.
- Click each goal to expand its action plan. Expand/collapse all.
- Create, edit, delete goals; choose dates, color, icon and steps.
- Group action steps using `# Heading` in the editor. One step per line.
- Checkboxes, progress and expanded state saved in localStorage.

## GitHub Pages
Put `index.html` at the root of a repository. In the repository's Settings → Pages, select Deploy from a branch and choose the appropriate branch and root folder. No backend or build is required.

Data stays in the browser and origin where it was entered. Opening a local file, using a different browser/device, or publishing to a different domain does not automatically transfer the stored data. Browser storage can be cleared. The included goals are initial sample data based on the reference roadmap; only IELTS + C2 has detailed steps.
