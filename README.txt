IOU — Personal Lending Tracker (PWA)

Files:
- index.html: tracker application
- manifest.webmanifest: installable-app metadata
- sw.js: offline app-shell cache
- icons/icon.svg: app icon

Privacy and operation:
- The tracker has no analytics, advertising, login, bank connection, or remote database.
- Loan records are stored locally in the browser's site storage on this device.
- The service worker caches the app shell so it can open offline after the first successful load.
- Use the app's Export backup feature regularly. Browser/site data clearing or device loss can remove local records.

Installation requirement:
- A PWA service worker requires a secure HTTPS origin (or localhost for development).
- Therefore, publish these files to a free HTTPS static host, then open that HTTPS address once in Chrome on Android and choose Install app / Add to Home screen.
- Hosting can be free, but the host serves the app files. Your loan records are not uploaded by this app.
- Keep the repository/site source free of personal loan data. Never put your exported JSON/CSV backups on a public website.
