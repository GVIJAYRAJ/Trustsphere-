# TrustSphere deployment (GitHub + Render)

## Why GitHub Pages does not work
This project uses Express/Node `/api/*` routes for authentication, admin features, user workspace and Gemini. GitHub Pages only hosts static files. Use GitHub for source control and deploy the complete Node app to Render using the included `render.yaml`.

## Deploy
1. Push this repository to GitHub (branch `main`).
2. In Render choose **New > Blueprint**, connect this repository and select `render.yaml`.
3. Set `ADMIN_PASSWORD` to a strong unique secret. Set `GEMINI_API_KEY` for AI features and `VITE_GOOGLE_MAPS_API_KEY` for Maps features.
4. Deploy and open the Render service URL, not a GitHub Pages URL.

The blueprint includes a persistent disk for `.safecircle-data`. Persistent disks require a paid Render service; without persistent storage JSON backend accounts/data can disappear after restarts or redeployments. For production scale, migrate `server/store.ts` to a managed database.

## Firebase setup
1. Enable the Firebase Authentication providers used by the app (Email/Password and Google as needed).
2. Add the exact Render domain in Firebase Authentication > Settings > Authorized domains.
3. Deploy `firestore.rules` to the configured Firestore database.
4. Verify the Firebase project/database are the intended production project.
5. Configure Google OAuth consent screen and test users/publishing. Gmail and Contacts scopes require additional Google OAuth consent/configuration.

## Admin
The authorized administrator account is provisioned by the backend using `ADMIN_PASSWORD`. Set it before the first deployment. Never commit passwords, JWT secrets, or API secrets.

## Local run
```bash
npm install
cp .env.example .env
# Fill .env with your own secrets
npm run dev
```

The GitHub Actions workflow checks that the frontend production build compiles. It cannot verify external Firebase, Maps, OAuth, or Gemini configuration.
