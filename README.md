# Workie

Workie is a work to-do app for iPhone Safari in a single file (`index.html`), with no dependencies. It works offline, and all data stays on your phone.

- **📋 Projects:** one dashboard with a section for each project and its tasks inside. The top bar shows open, due today/overdue, urgent and today's meetings, and you can tap a number to filter.
- **Quick add:** type a task in the top box. Workie picks the project from its keywords, so you rarely type a project name.
- **📅 Meetings:** all your Teams/Outlook calendars in one list, with a **Join** button, a project tag, a notes box and **＋ task**.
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
1. Put this folder in a GitHub repo, for example `workie`. Then go to Settings → Pages → Deploy from branch `main`, folder `/root`.
2. Open `https://<your-github-name>.github.io/workie/` in Safari.
3. Tap Share → **Add to Home Screen**.

## Meetings: one-time setup

### Step 1: Get every account into the iPhone Calendar app
For each Teams/Outlook account:
- **Try this first:** Settings → Apps → Calendar → Calendar Accounts → Add Account → **Microsoft Exchange** → Sign In. Turn on **Calendars** only.
- **If that organisation blocks it:** in Outlook on the web, go to Settings → Calendar → Shared calendars → **Publish a calendar** and copy the **ICS** link. Then on the iPhone go to Add Account → Other → **Add Subscribed Calendar** and paste it. Give it a clear name (for example "Client B"), since that name shows in Workie. Subscribed calendars refresh periodically, not instantly.
- **If neither works:** use **＋ Add** in the Meetings tab to type that meeting in by hand.

### Step 2: Make the "Workie Meetings" Shortcut (5 min, once)
In the **Shortcuts** app, tap **+** and add these actions:

1. **Date**: Current Date.
2. **Adjust Date**: *Get Start of Day* of the **Date**. Rename the result to `From`.
3. **Adjust Date**: *Add 8 days* to `From`. Rename the result to `To`.
4. **Find Calendar Events** where **Start Date is between `From` and `To`**. Sort by Start Date, Oldest First, and leave Limit off.
5. **Repeat with Each** item in **Calendar Events**. Inside the repeat, add a **Text** action with exactly these lines:
   ```
   @@EVENT
   T: [Repeat Item → Title]
   S: [Repeat Item → Start Date]
   E: [Repeat Item → End Date]
   C: [Repeat Item → Calendar]
   A: [Repeat Item → Is All Day]
   L: [Repeat Item → Location]
   U: [Repeat Item → URL]
   N: [Repeat Item → Notes]
   ```
   To insert each `[ … ]`, tap *Repeat Item* in the variable bar and choose the property. For **Start Date** and **End Date**, tap the inserted variable, set **Date Format → ISO 8601**, and turn on **Include ISO 8601 Time**.
6. After **End Repeat**, add **Combine Text**: *Repeat Results* with *New Lines*.
7. **Copy to Clipboard**.
8. Optional: **Show Notification** "Meetings copied. Go back to Workie and tap Paste".

Name the shortcut **Workie Meetings**. If you choose another name, type it in Workie → Settings → Meetings.

### Daily use
In the Meetings tab, tap **🔄 Get meetings**. The Shortcut runs, and then you switch back to Workie. Tap **📥 Tap to paste meetings**, then the iPhone's **Paste** bubble.
If the paste bubble doesn't appear, tap **📥 Paste**, long-press the box and choose Paste.

### Linking meetings to projects
A meeting goes to a project when its title or calendar name contains one of the project's keywords. For example, add `Client B` as a keyword to send every meeting from that calendar there.
Tap a meeting's project chip to set it by hand. Workie remembers that choice when meetings are refreshed.

Note: Exchange accounts usually all name their calendar just "Calendar". If so, the meetings still all appear together, but the colour won't tell the accounts apart. You can rename the calendar in Outlook on the web if that's allowed.

## Data
Everything is saved in the browser storage of the home-screen app. Use **Settings → Export backup** now and then. **Restore backup** brings it back, for example on a new phone.
