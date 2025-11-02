# QINiSO — Real Video Only (Alpha)

This is a single-file prototype. No React. No npm. Just open `index.html` after you paste in your Firebase config (already included).

## What it does
- Google sign-in
- Record a face video (browser camera, microphone)
- Upload to Firebase Storage
- Save post to Firestore
- Show a simple feed of the latest 10 posts

## Before running
In Firebase Console:
1) Build → Authentication → Get started → Sign-in method → Enable Google
2) Build → Firestore Database → Create database → Start in Test Mode
3) Build → Storage → Get started

> Test mode is fine for a prototype. For production, tighten security rules.

## How to run locally
- Double-click `index.html` to open it in Chrome. Some browsers restrict camera on local files; if camera doesn't appear, run a local server:
  - Python: `python3 -m http.server 8080` then visit http://localhost:8080
  - Or install the "Live Server" extension in VS Code and click "Go Live".

## Deploy on Vercel (easiest)
1) Go to https://vercel.com → New Project → "Deploy a static site"
2) Drag & drop this folder (or connect your GitHub repo with this file)
3) Click Deploy — your app will be live at a vercel.app URL

## Deploy via GitHub
1) Create a new GitHub repo, add `index.html`, push
2) In Vercel, "Add New Project" → Import from GitHub → pick your repo → Deploy

## Notes
- This uses the `FaceDetector` API when available to encourage face-on-camera posts. If not available, uploads still work but rely on reports/moderation.
- Videos are stored as `.webm` using `MediaRecorder`. iOS Safari may use different codecs.
- For smoother streaming at scale, consider using Mux or Cloudflare Stream in place of Firebase Storage.
