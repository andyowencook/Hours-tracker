# Worklog update

Replace the existing `index.html`, `sw.js`, and `manifest.webmanifest` in the GitHub repository with the files in this package.

This update changes manual time entry to scroll-wheel pickers: start time and finish time use hour, 10-minute minute, and AM/PM wheels; lunch duration uses a 10-minute wheel. The History page now starts with the current week's hours, weekly balance, daily breakdown so far, and cumulative balance. The Today page is focused on recording today's hours.

The app stores records in browser localStorage on the device. Export a JSON backup from History before replacing files or clearing browser data. The app keeps the existing `worklog-v1` storage key and existing records.

After committing the files, open the GitHub Pages URL in Safari and refresh. The service worker cache version has been updated to load the new app shell.
