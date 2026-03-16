# Deployment Guide

## Prerequisites

- [Bun](https://bun.sh) installed (`curl -fsSL https://bun.sh/install | bash`)
- Node.js 18+ (required by hosting platforms)

## Local Development

```bash
bun install       # install dependencies
bun dev           # start dev server at http://localhost:5173
```

## Build for Production

```bash
bun run build
```

Output is generated in the `dist/` directory — a static site ready to be served.

## Code Quality

```bash
bun run lint          # check for lint errors
bun run lint:fix      # auto-fix lint errors
bun run format        # format all files with Prettier
bun run format:check  # check formatting without writing
```

---

## Deployment Options

### Vercel (recommended)

1. Push your project to a GitHub/GitLab/Bitbucket repository.
2. Go to [vercel.com](https://vercel.com) and import the repository.
3. Vercel auto-detects Vite. Accept the defaults:
   - **Build command:** `bun run build`
   - **Output directory:** `dist`
4. Click **Deploy**.

Every push to `main` triggers an automatic redeploy.

---

### Netlify

1. Push to a Git repository.
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import an existing project**.
3. Set build settings:
   - **Build command:** `bun run build`
   - **Publish directory:** `dist`
4. Click **Deploy site**.

For SPA routing, add a `public/_redirects` file:

```
/*  /index.html  200
```

---

### GitHub Pages

1. Install the deploy plugin:

   ```bash
   bun add -d gh-pages
   ```

2. Add to `package.json` scripts:

   ```json
   "deploy": "bun run build && gh-pages -d dist"
   ```

3. In `vite.config.ts`, set the base path to your repo name:

   ```ts
   base: '/your-repo-name/'
   ```

4. Deploy:

   ```bash
   bun run deploy
   ```

---

### Docker / Self-hosted (nginx)

1. Build the project:

   ```bash
   bun run build
   ```

2. Serve the `dist/` folder with nginx. Example `nginx.conf`:

   ```nginx
   server {
     listen 80;
     root /usr/share/nginx/html;
     index index.html;

     location / {
       try_files $uri $uri/ /index.html;
     }
   }
   ```

3. Copy `dist/` contents to `/usr/share/nginx/html` (or mount it as a Docker volume).

---

## Environment Variables

Create a `.env` file in the project root (never commit this file):

```env
VITE_API_URL=https://api.example.com
```

All variables **must** be prefixed with `VITE_` to be exposed to the client bundle. Access them in code via `import.meta.env.VITE_API_URL`.
