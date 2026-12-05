# DropPoint v0.3
Mobile-first unofficial Apex companion. Open index.html directly for a local demo, or serve the entire folder over HTTPS to install it as a PWA (e.g. Netlify Drop). No build command or secrets required. Settings are stored in localStorage on the device/browser; they do not sync across devices. Hosted version caches its app shell for offline use.

Data: qualitative balance ledger v0.2 dated December 4, 2026; selected updates through November 25. The roster and current fields are embedded in index.html. Composition weights and links are manually curated, not live statistical rankings; full numeric and upgrade reconciliation is incomplete. POIs are starter lists. No live map rotation, API keys, or automatic patch update pipeline is included.

## GitHub → Netlify
Create a GitHub repository and commit these files at its root. In Netlify, import that repository, select the main production branch, leave the build command blank, and use `.` as the publish directory. The included netlify.toml sets the publish directory. Pushes to the production branch will trigger new deployments once continuous deployment is linked. The app does not require environment variables yet.
