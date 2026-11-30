# JARVIS · Kaju Katli — setup

## 1. Google Cloud OAuth Client ID
1. Open https://console.cloud.google.com and create/select a project.
2. **APIs & Services → Library** → enable **Google Drive API**.
3. **OAuth consent screen** → External → add yourself under **Test users**. Add scope `.../auth/drive.appdata`.
4. **Credentials → Create credentials → OAuth client ID → Web application**.
5. Under **Authorized JavaScript origins** add the exact URL origin where you host the app (e.g. `https://yourname.github.io`, or `http://localhost:8080` for testing). No path, no trailing slash.
6. Copy the Client ID (`xxxx.apps.googleusercontent.com`).

## 2. Host the files (HTTPS required for PWA install)
Put `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` in one folder and serve it
(GitHub Pages, Netlify, or `python3 -m http.server 8080` for local testing).

## 3. Connect
Open the app → ⚙ → paste Client ID → **Connect Google Drive**. Data is stored in your hidden Drive `appDataFolder`
as `jarvis_kaju_data.json` and auto-saves 3 seconds after each edit.
To avoid pasting the ID every launch, set `const CLIENT_ID='...'` near the top of the script in `index.html`
(nothing is written to localStorage/IndexedDB by design).

## 4. Install
Android Chrome: menu → *Install app*. iOS Safari: Share → *Add to Home Screen*.

## Chat commands for Kaju
`Spent 120 on coffee` · `Completed 25 pushups` · `Add homework: Revise AS-15` · `Add task: Call CA classes`
· `Revised AS 15` (advances that chapter) · `How am I doing today?`

## Notes
- The access token lives only in RAM and expires ~1 hour; reconnect when the HUD shows OFFLINE BUFFER (unsynced edits stay in RAM until then — don't close the app).
- Workout XP (+60) is awarded for the first log each day.

## Personalization
⚙ Settings → **Personalize**: rename the app, your pet and yourself; set a logo (emoji/text or an uploaded image); change Kaju's shape, accessory, eye/body/glow colours, or let it evolve with level. Saved to Drive with your data.
The home-screen icon and install name come from `manifest.json` + `icon-*.png` — edit/replace those files to change them (browsers can't change them at runtime).
