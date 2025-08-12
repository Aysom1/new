# Tavitek — Advanced Next.js Site

**Repo:** https://github.com/Aysom1/Tavitek (public)

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/Aysom1/Tavitek)

# Tavitek — Advanced Next.js Site

## Quick start
```bash
npm install
npm run dev
```

## Build & start
```bash
npm run build
npm start
```

## Deploy to Vercel
1. Create a new project on https://vercel.com and import this repo.
2. Framework preset: **Next.js**
3. Build command: `next build`  |  Output: `.next`
4. Environment vars (optional for email):
   - `SENDGRID_API_KEY` (or `POSTMARK_TOKEN`)
   - `CONTACT_TO` — your destination email

## Where to edit
- Brand colors: `tailwind.config.js` (`tavitek` palette)
- Global styles: `styles/globals.css`
- Products data: `data/products.js`
- Layout/navigation: `components/Layout.jsx`

## TODO (optional)
- Swap placeholders in `/public/downloads` with real PDFs/images.
- Replace `<img>` with `next/image` for optimized images.
- Wire `/pages/api/contact.js` to SendGrid/Postmark.


---

## Continuous Deployment (Vercel)

This repo is preconfigured with a GitHub Action that deploys to Vercel on every push to `main`.

### 1) Create a Vercel project
- Create/import a project at https://vercel.com/new and link it to this repo (or let CI deploy using tokens).

### 2) Add GitHub Secrets (if using CI tokens)
Add these repository secrets (Settings → Secrets and variables → Actions → New repository secret):

- `VERCEL_TOKEN` — your Vercel personal token
- `VERCEL_ORG_ID` — Vercel Org ID (from `vercel org ls` or Org settings)
- `VERCEL_PROJECT_ID` — Project ID (from `vercel projects ls` or Project settings)

> Alternatively, if you link the repo directly in Vercel Dashboard, Vercel will auto-deploy without tokens and the CI workflow will be redundant.

### 3) Push to `main`
On push, the site will build and deploy. The Action output will include the Preview/Production URL.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new)

## Push this code to your repo

If you're not using the GitHub web UI, run:

```bash
git init
git remote add origin https://github.com/Aysom1/Tavitek.git
git branch -M main
git add .
git commit -m "Initial commit: Tavitek advanced site"
git push -u origin main
```

Once pushed, either:
- Import the repo in Vercel Dashboard (recommended), or
- Add `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` as GitHub repo secrets to let the included CI workflow deploy automatically.
