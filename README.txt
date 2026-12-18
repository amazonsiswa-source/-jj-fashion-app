JJ FASHION PWA PACKAGE

Files:
- index.html: Classic black & gold app with Supabase login, cloud sync and reminders
- manifest.webmanifest: installable app metadata
- sw.js: app-shell service worker for HTTPS hosting
- icons/: app icons

FREE HOSTING USING GITHUB PAGES (Android Chrome):
1. Sign in to github.com and create a new PUBLIC repository named jj-fashion-app.
2. Upload all files and folders from this package into the repository root. Ensure index.html is at the root, not inside another folder.
3. Open repository Settings > Pages.
4. Under Build and deployment choose Deploy from a branch; branch main, folder /(root); Save.
5. Wait for GitHub Pages to publish the https://<your-github-username>.github.io/jj-fashion-app/ address.
6. Open that HTTPS address in Chrome, sign in, then Chrome menu (⋮) > Install app or Add to Home screen.

IMPORTANT:
- Keep the Supabase secret/service_role key private. This app uses only the publishable key.
- Verify Supabase RLS policies protect the shared table and only intended authenticated users can read/write it.
- Browser-based reminder alarms/voice currently require the app page to be open/active; the service worker here does not provide scheduled background alarms or push notifications.
- Keep a backup of your current records before switching versions.
