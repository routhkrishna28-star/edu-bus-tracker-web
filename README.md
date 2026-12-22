# EDU Bus Tracker Web Demo

This is a React + Vite web demo intended for Cloudflare deployment.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Important demo limitations
- The current dashboard uses clearly labelled simulated bus data.
- Bus markers move locally every 5 seconds in Demo Mode.
- Live Mode is a placeholder and is not connected to Firebase yet.
- Admin bus add/edit/delete actions are in-memory only and reset on refresh.
- Schedule, exam and driver information are sample data and must be verified/configured.
- Do not use real student data or production Firebase credentials in this public demo.

## Deploy
Commit and push these files to the GitHub repository connected to Cloudflare. Build command: `npm run build`; output directory: `dist`.
