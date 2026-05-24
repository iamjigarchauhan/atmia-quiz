# Deploy to Vercel — Step-by-Step Guide

Get your ATMIA Scholarship Quiz live on the internet at a free URL like `atmia-quiz.vercel.app` in **about 5 minutes**.

---

## What you'll need

- ✅ A GitHub account (free) — [sign up here](https://github.com/signup) if you don't have one
- ✅ A Vercel account (free) — [sign up here](https://vercel.com/signup)  *(easiest: click "Continue with GitHub")*
- ✅ This project folder (the one containing this file)

---

## METHOD 1: Drag-and-drop deploy (no Git needed) ⚡ FASTEST

This is the **fastest path** if you just want to get it live quickly.

### Step 1 — Sign in to Vercel
1. Go to [vercel.com](https://vercel.com) → sign in (use GitHub login)

### Step 2 — Create new project
1. From your Vercel dashboard, click **"Add New..."** → **"Project"**
2. Scroll down — you'll see a section **"Deploy a Template"** above the import area
3. Look just below that for a small option: **"Want to deploy a new project from a template? Or upload a directory?"** — click the upload option
4. **Alternative:** Use the [Vercel CLI](https://vercel.com/docs/cli) and run `npx vercel` in this folder

**The cleanest drag-drop alternative:** use [vercel.com/new](https://vercel.com/new) and import from Git (Method 2 below).

### Step 3 — Wait ~30 seconds
Vercel detects this is a Vite project automatically. Click **Deploy**.

### Step 4 — Get your URL 🎉
You'll get a URL like `https://atmia-scholarship-quiz-xxxxx.vercel.app`. Done!

---

## METHOD 2: Deploy via GitHub (recommended — gives you auto-updates) ⭐

This way, every time you edit the code and push to GitHub, your live site updates automatically.

### Step 1 — Create a GitHub repository
1. Go to [github.com/new](https://github.com/new)
2. **Repository name:** `atmia-scholarship-quiz`
3. Visibility: **Public** (or **Private** — both work with Vercel free tier)
4. Don't check any of the "Initialize" boxes
5. Click **"Create repository"**
6. **Leave that page open** — you'll need the commands shown there in a moment

### Step 2 — Push this project to GitHub
Open a terminal/command prompt in this project folder and run:

```bash
git init
git add .
git commit -m "Initial ATMIA quiz deployment"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/atmia-scholarship-quiz.git
git push -u origin main
```

*(Replace `YOUR_USERNAME` with your actual GitHub username — GitHub shows you the exact commands on the empty repo page.)*

### Step 3 — Connect to Vercel
1. Go to [vercel.com/new](https://vercel.com/new)
2. Find your `atmia-scholarship-quiz` repo in the list → click **"Import"**
3. Vercel auto-detects:
   - **Framework Preset:** Vite ✅
   - **Build Command:** `npm run build` ✅
   - **Output Directory:** `dist` ✅
4. Click **"Deploy"**

### Step 4 — Wait ~60 seconds for the build
You'll see a celebratory confetti animation when it's done 🎉

### Step 5 — Get your live URL
Click **"Continue to Dashboard"** → you'll see your live URL at the top, like:
`https://atmia-scholarship-quiz.vercel.app`

---

## After deployment — recommended tasks

### 1. Add a custom domain (optional, ~5 min)
If you own a domain like `atmia.com`, you can use `quiz.atmia.com`:
- In Vercel dashboard → your project → **Settings** → **Domains**
- Add `quiz.atmia.com` → Vercel shows you DNS records to add at your domain registrar
- DNS propagates in 5–30 minutes

### 2. Test the Google Sheets connection
1. Open your live URL on a tablet or laptop
2. Play through the quiz, score 4+ correct, fill the form, submit
3. Open your linked Google Sheet — the new lead should appear in the "Leads" tab within ~5 seconds

If it doesn't appear:
- Confirm your Apps Script is deployed with **"Who has access: Anyone"**
- Re-check the URL in `src/AtmiaQuiz.jsx` line 144 — it must end in `/exec`

### 3. Generate a QR code to share at the event
- Go to [qr-code-generator.com](https://www.qr-code-generator.com)
- Paste your Vercel URL
- Download the QR code, print it on a poster at your booth — students scan and play on their own phones

---

## Updating the quiz later

### If you used Method 1 (drag-drop)
- Edit files locally → drag the folder back into Vercel → redeploy

### If you used Method 2 (GitHub)
- Edit any file in the project
- Run: `git add . && git commit -m "Update" && git push`
- Vercel auto-rebuilds and updates your live URL within ~60 seconds 🚀

---

## During the event

- **Open `https://your-url.vercel.app` on each event tablet** — no install needed
- **Share the URL or QR code** so students can play on their own phones too
- **Watch your Google Sheet** for real-time scholarship qualifications
- **Press `Ctrl+Shift+L`** on any tablet at any time to download a CSV backup of that device's submissions

---

## Troubleshooting

**"npm run build failed on Vercel"**
- Check that you committed `package.json` to your repo
- In Vercel dashboard → your project → Settings → General → confirm Framework Preset is "Vite"

**"My Google Sheet isn't receiving submissions"**
- Open your live URL → press F12 → Console tab → submit a test
- If you see CORS errors, that's normal (no-cors mode is intentional) — check the sheet anyway
- If the sheet is empty, re-check the Apps Script deployment: **Who has access** must be **Anyone**

**"My logo doesn't show on the live site"**
- The logo is embedded as base64 in `src/AtmiaQuiz.jsx` — it should always render. If not, it means the build didn't complete properly. Try redeploying.

**"I want to change the scholarship range later"**
- Edit `src/AtmiaQuiz.jsx`, find `SCHOLARSHIP_MIN` and `SCHOLARSHIP_MAX` near the top
- Save → commit → push → Vercel auto-updates

---

## Free tier limits (more than enough for an event)

Vercel's free Hobby plan includes:
- ✅ 100 GB bandwidth/month (the quiz uses ~1 MB per load → 100,000 plays/month)
- ✅ Unlimited deployments
- ✅ HTTPS automatically
- ✅ Custom domains
- ✅ Auto SSL certificates

**You will not hit any limits at a normal event.**

---

You're all set! 🚀 If anything goes sideways, just paste the error here and I'll help you debug.
