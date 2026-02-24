# Deploy Track Expense to Vercel — Step by Step

## Prerequisites
- A **GitHub** account (free) → [github.com](https://github.com)
- A **Vercel** account (free) → [vercel.com](https://vercel.com) (sign up with GitHub)

---

## Step 1: Create a GitHub Repository

1. Go to [github.com/new](https://github.com/new)
2. Repository name: `track-expense`
3. Set to **Public** (free hosting) or Private
4. Click **Create repository**

---

## Step 2: Upload Your Files

You need these 3 files from the download:

```
index.html
manifest.json
sw.js
```

### Option A: Upload via GitHub Website (Easiest)
1. In your new repo, click **"uploading an existing file"** link
2. Drag & drop all 3 files (`index.html`, `manifest.json`, `sw.js`)
3. Click **Commit changes**

### Option B: Upload via Git Command Line
```bash
git clone https://github.com/YOUR_USERNAME/track-expense.git
cd track-expense

# Copy your 3 files into this folder, then:
git add .
git commit -m "Initial commit - Track Expense v2"
git push origin main
```

---

## Step 3: Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **"Import Git Repository"**
3. Select your **track-expense** repository
4. Vercel auto-detects it as a static site — **no configuration needed**
5. Click **Deploy**
6. Wait 30-60 seconds ⏳

---

## Step 4: Your App is Live! 🎉

Vercel will give you a URL like:
```
https://track-expense-yourusername.vercel.app
```

### To access on your phone:
1. Open the URL in Chrome/Safari
2. Tap the browser menu (⋮ or share icon)
3. Tap **"Add to Home Screen"**
4. Now it works like a native app — with offline support!

---

## Updating the App Later

Whenever you want to update:

1. Go to your GitHub repo
2. Click on `index.html` → click the pencil ✏️ icon → replace content → Commit
3. Vercel **automatically redeploys** within 30 seconds

---

## Custom Domain (Optional)

1. In Vercel dashboard → your project → **Settings** → **Domains**
2. Add your custom domain (e.g., `expenses.yourdomain.com`)
3. Follow the DNS instructions Vercel provides

---

## Quick Reference

| Item | URL |
|------|-----|
| GitHub Repo | `github.com/YOUR_USERNAME/track-expense` |
| Vercel Dashboard | `vercel.com/dashboard` |
| Your Live App | `track-expense-xxx.vercel.app` |

---

## Troubleshooting

**App not loading?**
→ Make sure `index.html` is in the root of the repo (not inside a folder)

**PWA not installable?**
→ `manifest.json` and `sw.js` must be in the same folder as `index.html`

**Old version showing?**
→ Clear browser cache or open in incognito

**CSV download not working?**
→ On Vercel it will work normally (file download). The clipboard method was only for the Claude.ai preview sandbox.
