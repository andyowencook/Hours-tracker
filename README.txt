WORKLOG — first prototype

Files:
- index.html: app
- manifest.webmanifest: home-screen web app metadata
- sw.js: offline shell cache

Defaults:
- 28 contracted hours/week
- Monday week start
- Manual break entry
- Clock in / clock out, with manual add/edit
- Weekly balance and cumulative balance (completed weeks only)

Important:
This prototype stores data in localStorage in the browser on this device. Export CSV regularly and download JSON backups. It does not sync to another device. Do not clear Safari website data unless you have a backup.

To install on iPhone:
1. Host these files on an HTTPS static host (for example GitHub Pages or Netlify).
2. Open the hosted address in Safari on the iPhone.
3. Tap Share > Add to Home Screen.
4. Open Worklog from the home screen.

The cumulative balance counts completed weeks only, to avoid treating a partial current week as a full contracted week. Weeks before the selected balance start date are ignored.
