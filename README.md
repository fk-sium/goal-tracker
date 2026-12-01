# Goal Tracker

A personal productivity workspace built with React, TypeScript, Vite and Firebase.

## Included in this starter
- Responsive application shell and navigation
- Light/dark theme switch
- Firebase email/password sign-in (no public registration screen)
- Firebase client initialization using environment variables
- Firestore rules scoped to each authenticated user's own data
- Firebase Hosting configuration

Feature pages are staged placeholders. Journals, tasks, savings, goals, calendar, analytics, reports, reminders, backups and exports will be implemented in later development steps.

## Local setup
1. Install Node.js 20.19+ or 22.12+.
2. Copy .env.example to .env and fill in the Firebase Web App configuration.
3. Run npm install.
4. Run npm run dev.
5. Open the local URL printed by Vite.

## Firebase setup
- Enable Email/Password under Authentication.
- Create Cloud Firestore in production mode.
- Create the owner account in Firebase Console > Authentication > Users > Add user.
- Deploy firestore.rules before storing user data.
- Never commit .env or Firebase Admin service-account credentials.

This starter is not production-ready yet. Scheduled backups, browser push notifications, uploads, account deletion and complete feature workflows still require implementation and testing.
