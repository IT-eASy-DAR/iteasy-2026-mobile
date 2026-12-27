IT-eASy 2026 — WINDOWS + ANDROID PWA (GITHUB PAGES)

PACKAGE CONTENTS
- index.html: dashboard with 73-row validation, cached data and Apps Script JSONP sync
- manifest.webmanifest: installable app metadata, using relative paths for GitHub project pages
- sw.js: offline app-shell service worker
- icons/: 192px and 512px app icons
- .nojekyll: prevents GitHub Pages Jekyll processing
- Code.gs_REQUIRED_PATCH.txt: backend patch required for anonymous JSONP sync

DEPLOY TO YOUR EXISTING GITHUB PAGES SITE
1. Extract this ZIP on your computer.
2. Open the GitHub repository that currently hosts your IT-eASy site.
3. Check Settings > Pages. Note the publishing source: branch and either /(root) or /docs.
4. Upload the CONTENTS of this package (not the enclosing folder) into that exact publishing folder. Replace the old PWA files there, especially index.html, manifest.webmanifest and sw.js. Keep unrelated repository files unless you know they are obsolete.
5. Commit the changes. Wait for GitHub Pages to finish publishing.
6. Open the existing GitHub Pages URL online. Confirm the dashboard loads and that the status reports a successful source sync with 73 records.
7. On Windows, use Edge or Chrome > Install this site as an app. On Android Chrome, use Install app / Add to Home screen.

IMPORTANT: If the existing Pages site publishes from a subfolder such as /docs, put these package contents inside /docs. The paths in this package are relative so the app can run from a project URL such as https://ACCOUNT.github.io/REPOSITORY/.

REQUIRED APPS SCRIPT BACKEND PATCH
Before sync can work, apply Code.gs_REQUIRED_PATCH.txt to the Apps Script project and deploy a new version. The patch adds action=dashboardData JSONP while leaving the existing action=publicSummary aggregate-only endpoint unchanged. Test the endpoint using the exact URL format in the patch instructions.

PUBLIC DATA WARNING
The owner selected access for anyone with the link. The JSONP endpoint makes all 73 dashboard rows retrievable by anyone who can access the deployed Apps Script URL. These rows include ARBO names, municipality/barangay, PILE personnel, schedule/start/submission dates and remarks. Treat the endpoint as public. Do not place confidential or sensitive information in those source columns.

OFFLINE EXPECTATIONS
- First visit, installation and first successful sync require internet.
- After the PWA shell is installed/cached and at least one valid 73-row sync succeeds, the app can reopen offline and show that device's last verified snapshot.
- Offline data is not live. It refreshes when connectivity returns.
- Each Windows/Android device maintains its own cache.
- Browser storage can be cleared by the user or browser; this is not a substitute for source backups.

TEST CHECKLIST
[ ] GitHub Pages URL loads over HTTPS
[ ] Apps Script endpoint returns ITeasyTest({"success":true,...}) when tested as described in the patch
[ ] Dashboard shows 73 verified records and a successful sync
[ ] Install on Windows and Android while online
[ ] Open the installed app once online, then close it
[ ] Turn off internet and relaunch; confirm cached dashboard appears
[ ] Restore internet; confirm it synchronizes again

STATUS
This package is prepared for your existing GitHub Pages deployment. It has not been pushed to your GitHub repository, deployed, or live-tested against the Apps Script endpoint. You must publish it to your existing repository and complete the test checklist.
