# NOVA X V3.1 — Future Intelligence

Independent responsive web interface with an optional Node.js AI backend. Requires Node.js 18+ for the backend.

## What is fixed in V3.1
- GitHub Pages-compatible relative paths for the manifest, API checks and service worker.
- Static hosting no longer presents a missing backend as a broken website. The interface remains usable and clearly reports that AI chat needs a Node.js backend.
- Updated PWA cache behavior and release metadata.
- Added a GitHub Actions workflow to publish the `public/` folder to GitHub Pages.

## Publish the website on GitHub Pages
1. Upload/commit the contents of this ZIP into the existing repository (keep the `.github` folder).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **GitHub Actions**.
4. Push to the `main` branch or run **Deploy NOVA X static site** from the Actions tab.
5. The static interface will be available at the repository's GitHub Pages address.

## Run the full app locally
1. Install Node.js 18 or newer.
2. In this folder run `npm start`.
3. Open `http://localhost:3000`.

## Enable real AI chat
Set these environment variables on the Node.js server: `OPENAI_API_KEY` (required), `OPENAI_BASE_URL` (optional; defaults to `https://api.openai.com/v1`), `OPENAI_MODEL` (optional; defaults to `gpt-4o-mini`), and `PORT` (optional; defaults to `3000`). Keep the API key only in the hosting provider's private environment/secrets settings. Never put it in `public/`, frontend JavaScript, GitHub commits, or screenshots.

## Important hosting limitation
GitHub Pages hosts static files only. It cannot run `server.js` or provide `/api/chat`. The website interface can be published on Pages, but live AI chat requires deploying this Node.js project to a Node-compatible host and configuring the AI secret there. The current frontend does not yet include a separate backend URL setting; use the same-origin Node deployment for the complete working app.

## API
- `GET /api/health` — version and AI configuration status; never returns the secret.
- `POST /api/chat` — accepts JSON `{"message":"Hello"}`.

Basic safeguards include request-size and message-length limits, in-memory per-IP rate limiting, and generic upstream error messages. This is not a full production security audit. Before public launch with user accounts, add authentication, persistent distributed rate limiting, abuse monitoring, privacy/retention policy, HTTPS and provider cost limits.

NOVA X is an independent project and is not affiliated with or endorsed by Elon Musk, Tesla, SpaceX, X, xAI or Neuralink.
