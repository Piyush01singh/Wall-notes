# Wall Notes

[Open the live demo](https://wall-notes.netlify.app/)

Create and edit notes, search pages from the sidebar, and switch between light and dark themes. Gemini can summarize a note and highlight action items.

Notes and profiles live in this browser's local storage. Clearing site data removes them. Use sample content and a unique demo password.

## Run locally

Install Node.js 22 and npm, then run these commands from the repository root. The Vite app lives inside the `wall-notes` folder.

```sh
cd wall-notes
npm install
npm run dev -- --host 127.0.0.1
```

Open [localhost:3000](http://localhost:3000) or use the URL Vite prints if the port is busy.

## Optional Gemini features

Create `wall-notes/.env.local` beside `package.json` and restart Vite.

```dotenv
GEMINI_API_KEY=your_local_test_key
```

Keep this file out of Git. Vite embeds the configured key in browser code. Never publish a build containing a private key. For a public deployment, move Gemini calls behind a server endpoint that keeps the key on the server.

## Check a production build

From `wall-notes/`, run the following commands without a private key configured.

```sh
npm run build
npm run preview -- --host 127.0.0.1
```

Vite writes the static files to `dist/`.
