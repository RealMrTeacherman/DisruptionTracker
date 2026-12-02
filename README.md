# Calm Days Tracker

A quick, tap-to-mark disruption tracker for a 13-school-day stretch. Tap a student if they were disruptive; the app builds the list of students who weren’t and counts the days each one earned.

**Live app:** https://realmrteacherman.github.io/DisruptionTracker/

## Privacy

- Sign-in is limited to `@creswell.k12.or.us` Google accounts.
- Each teacher creates a **class key**. Student names are encrypted on the teacher’s device (AES-256-GCM, key derived with PBKDF2) before anything is saved.
- Firebase only stores student numbers, dates, and the encrypted name block. Nobody without the class key — including the project owner — can read the names.
- Each teacher can only read and write their own document (`calmDays/{uid}`), enforced by `firestore.rules`.

## One-time Firebase setup (project: `disruptiontracker`)

1. **Authentication → Sign-in method:** enable **Google**.
2. **Authentication → Settings → Authorized domains:** add `realmrteacherman.github.io`.
3. **Firestore Database:** create the database (production mode), then paste `firestore.rules` into the **Rules** tab and **Publish**.

## GitHub Pages

Settings → Pages → Source: **Deploy from a branch**, Branch: `main` / `(root)`.

## For other teachers

Open the live link, sign in with your district Google account, create a class key, and add your class list in Setup. Your data is private to you. Type your class key once on each device you use; signing out removes it from that device.
