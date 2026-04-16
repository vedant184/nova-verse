# NOVA·VERSE — AI Command Universe

Control 10,000 bots from one command center.

## Deploy to Vercel (pick one)

### Option 1 — Drag & Drop (easiest, 30 seconds)
1. Open https://vercel.com/new
2. Sign in (GitHub / Google / email)
3. Click **"Deploy"** → **"Browse all templates"** and scroll to **"Other"** → or just drag this entire `nova-verse-vercel` folder onto the page
4. Click **Deploy**. Done — you get a live URL like `nova-verse-xxxx.vercel.app`

### Option 2 — Vercel CLI (one command)
```bash
npm i -g vercel
cd nova-verse-vercel
vercel
```
Answer the prompts (yes to setup, default settings). It prints your live URL.

### Option 3 — GitHub (auto-redeploy on push)
1. Create a new repo on GitHub
2. Push this folder's contents to the repo
3. Go to https://vercel.com/new → Import the repo → Deploy

## Local preview
```bash
npx serve .
```
or just open `index.html` in any browser.
