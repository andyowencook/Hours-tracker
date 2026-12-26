# Worklog

Replace the existing `index.html`, `sw.js`, and `manifest.webmanifest` in the GitHub repository with the files in this package.

The app stores records in browser localStorage on the device. Export a JSON backup from History before replacing files or clearing browser data. The new app keeps the existing `worklog-v1` storage key and migrates the original manual time entries.

After committing the files, open the GitHub Pages URL in Safari and refresh. If an older version remains visible, close the installed web app and reopen it after the service worker updates.
