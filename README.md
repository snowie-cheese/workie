# Workie

Workie is a work to-do app for iPhone Safari in a single file (`index.html`), with no dependencies. It works offline, and all data stays on your phone.

- **📋 Projects:** one dashboard with a section for each project and its tasks inside. The top bar counts open, due today/overdue and urgent tasks; tap a number to show only those.
- **Quick add:** type a task in the top box. Workie picks the project from its keywords, so you rarely type a project name.
- **⚙️ Settings:** projects, tidy-up of old tasks, backup and restore, and CSV export.

## Quick-add shortcuts (all optional)
| Type | Meaning |
|---|---|
| `#acme` | put it in the Acme project (a new name creates a new project) |
| `!` | urgent |
| `today` `tmr` `fri` `next week` `+3` `15/12` | due date (dates are day/month) |

Example: `send invoice to Linh fri !`. If "Linh" is a keyword of Acme, the task goes to Acme, due Friday, marked urgent.
Tap the **→ project ▾** chip under the box to override the guess. Each section's **+** adds a task straight into that project.

## Install on iPhone
1. GitHub Pages is already on for this repo (Settings → Pages → Deploy from branch `main`, folder `/root`).
2. Open `https://snowie-cheese.github.io/workie/` in Safari.
3. Tap Share → **Add to Home Screen**.

## Data
Everything is saved in the browser storage of the home-screen app. Use **Settings → Export backup** now and then. **Restore backup** brings it back, for example on a new phone.
