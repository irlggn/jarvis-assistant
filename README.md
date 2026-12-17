# Kaju Katli · CA Inter Planner
Single-file PWA, no dependencies. All data is stored in this browser's localStorage (key `kaju_planner_v3`).

Deploy: upload index.html, manifest.json, sw.js, icon-192.png, icon-512.png to the repo root (GitHub Pages).
Updating: bump the cache name in sw.js (kaju-shell-v4 → v5) whenever index.html changes.
Backup: History tab → Export JSON / Import JSON.
Alerts: Plan tab → Enable alerts & vibration. They fire while the app is open or recently backgrounded; iPhones have no web vibration.
