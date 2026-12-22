# Wrestling Scoreboard

A wrestling match clock and scoreboard that installs on a Chromebook as an app. It covers:
- the match clock and scoring
- injury, blood, recovery and HNC time
- dual meet team scores
- a pop-out gym display
- a bout sheet and PDF report

It works with no internet once installed.

## Files

| File | What it is |
|---|---|
| `index.html` | The scoreboard itself |
| `manifest.webmanifest` | Tells Chrome the app's name and icon, so it can be installed |
| `sw.js` | Keeps a copy on the Chromebook so the app opens offline |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
| `roster.csv` *(optional, you add it)* | Built-in statewide roster, loaded automatically the first time the app opens |

## Put it on GitHub Pages (one time)

1. Sign in at **github.com** (or create a free account).
2. Click **+** (top right) → **New repository**. Name it `scoreboard`, choose **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in every file from this folder (not the folder itself) and click **Commit changes**.
4. Open **Settings** → **Pages**. Under *Branch*, choose **main** and **/ (root)**, then click **Save**.
5. After a minute or two, the page shows your app's address, for example `https://yourname.github.io/scoreboard/`.

## Install it on a Chromebook

1. Open the address in Chrome.
2. Click the **install icon** at the right end of the address bar, or open **⋮ menu → Cast, save and share → Install page as app**.
3. The **Scoreboard** icon appears in the launcher. Right-click it to pin it to the shelf.

To put it on many Chromebooks at once, district IT can force-install the address for those users from the Google Admin console.

## Built-in roster (optional)

To have every install start with the statewide roster:
1. In the Google Sheet, open the **Master Roster** tab and choose **File → Download → Comma-separated values (.csv)**.
2. Rename the downloaded file to exactly `roster.csv`.
3. Upload it to the repository next to `index.html`.

**Before you do this, note that a Public repository and its GitHub Pages site can be seen by anyone.** That includes `roster.csv` with every wrestler's name, school and grade.

If you'd rather not post that publicly, leave `roster.csv` out. Each Chromebook can still load the CSV once through **Rosters → Virginia state roster**.

The roster only loads automatically on a Chromebook that has none yet. To pick up a newer roster later, open **Rosters** and click **Reload the roster built into this app**.

## Updating the app

Upload the changed file(s) to the repository, replacing the old ones. Installed apps pick up the new version the next time they open with an internet connection. Close and reopen the app once to see it.

If an update ever doesn't show up, open `sw.js`, change `scoreboard-v1` to `scoreboard-v2`, and upload it too.

Saved rosters, settings and bouts stay on each Chromebook. They aren't stored on GitHub.
