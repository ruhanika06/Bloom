# Bloom 1.0 — Grow a little every day

Cumulative release candidate based on v0.4 Firebase. Node.js 18+; no npm dependencies. Run `npm run dev`, then open http://localhost:3000. If port 3000 is busy, PowerShell: `$env:PORT=3001; npm run dev`.

## Upgrade
Export a JSON backup from Settings in v0.4 first. At the same browser origin (same hostname and port), existing progress and Firebase web configuration are retained. Otherwise import the backup and re-enter the web configuration. Do not use service account credentials.

## Firebase
Use your existing project. Enable Email/Password and optionally Google sign-in; authorize localhost and your hosted domain. Create the default Firestore database and publish firestore.rules. In Bloom Settings paste the web SDK configuration JSON, sign in, then upload your local workspace on the first device or download the existing cloud workspace on a new device. Back up before replacing either copy. Sync checks periodically and after edits; conflicts require manual resolution. Local storage is not encrypted; signing out does not clear local data. Use separate browser profiles. Offline edits use localStorage, not native Firestore IndexedDB persistence. Workspace payload limit: 850 KB. Live Firebase testing is still required.

## Optional AI (local server only)
Core features need no AI key. For optional Bloom Mentor, obtain your own OpenAI API key (API billing is separate from ChatGPT). In PowerShell set `$env:OPENAI_API_KEY='YOUR_KEY'` and optionally `$env:BLOOM_AI_MODEL='gpt-4.1-mini'`, then run `npm run dev` in the same terminal. Never put the key in frontend code or Firebase configuration. The local server binds to loopback; do not expose this AI endpoint publicly without authentication and rate limiting. Requests send the entered prompt and selected attachment (PDF/image, max 5 MB), or the weekly summary when selected, to the provider. Review generated content before importing. AI syllabus imports append topics; natural-language tasks require confirmation through the editor. Live AI calls have not been tested. Static Firebase Hosting does not run the AI server; the other features remain available there.

## Hosting
Install Firebase CLI, run `firebase login`, `npm run prepare:hosting`, then `firebase deploy --project YOUR_PROJECT_ID --only hosting,firestore:rules`. Replace the project ID with your actual ID. Only public assets are deployed. No deployment has been performed here.

## Included
Eight subjects (two awaiting syllabus), topic checklists, career roadmaps, DSA logs, calendar, planner, revision dates, focus timer, grades, capstone and placement records, habits, wellness, journal, resources, analytics, dashboard reordering, dark mode, backups, Firebase adapter, weekly reset, optional AI mentor. Capstone milestones are suggestions. No user progress is prefilled.

## Checks and scope
`npm test` validates JavaScript syntax. `npm run prepare:hosting` copies deployable assets. Browser smoke tests were attempted but Chromium navigation was blocked by the environment. Live Firebase and AI tests and production deployment are outstanding. This is a release candidate, not a verified production release. Some original advanced requirements remain simplified: no native Firestore persistence, no automatic conflict merge, no full Kanban board, no automatic file extraction without AI, no full semester archive or skill dependency graph. Vanilla JavaScript/Node is retained rather than Next.js.
