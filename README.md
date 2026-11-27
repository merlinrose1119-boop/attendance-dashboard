# Attendance Dashboard
Clock in / clock out, task reports + notes to HR, and Excel exports (Login/Logout, KPI).

## Setup (one time)
1. https://console.firebase.google.com > Add project (free).
2. Build > Authentication > Get started > enable **Email/Password**.
3. Build > Firestore Database > Create database (production mode). Open the **Rules** tab, paste `firestore.rules` (change the HR email), Publish.
4. Project settings > Your apps > Web (</>) > copy the config into `firebase-config.js` and set `HR_EMAILS`.
5. Authentication > Settings > Authorized domains > add `<your-github-username>.github.io` (and your custom domain).

## Publish on GitHub Pages
New repo (public) > upload all files in this folder > Settings > Pages > Deploy from branch `main` / root.
URL: https://<username>.github.io/<repo-name>/

HR signs up with the email listed in HR_EMAILS to see the HR tab.
