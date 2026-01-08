# 🚀 GitHub Pages Deployment Guide

This guide will help you deploy the Culinary Nations Manager game to GitHub Pages so you can play it on any device, including mobile.

## 📋 Prerequisites

- A GitHub account (free) - [Sign up here](https://github.com/join)
- 5 minutes of your time

---

## 🎯 Step-by-Step Deployment

### Step 1: Create a New Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **"+"** icon in the top right
3. Select **"New repository"**
4. Fill in the details:
   - **Repository name:** `culinary-nations-manager` (or any name you like)
   - **Description:** "Story-driven culinary team management game"
   - **Public** (required for free GitHub Pages)
   - ✅ Check **"Add a README file"** 
5. Click **"Create repository"**

### Step 2: Upload the Game Files

1. In your new repository, click **"Add file"** → **"Upload files"**
2. Drag and drop these files:
   - `index.html` (the game file)
   - `README.md`
   - `.gitignore`
3. Add a commit message: `Initial commit - Culinary Nations Manager v2.0`
4. Click **"Commit changes"**

### Step 3: Enable GitHub Pages

1. In your repository, click **"Settings"** (top menu)
2. Scroll down to **"Pages"** in the left sidebar
3. Under **"Source"**, select:
   - Branch: **main** (or **master**)
   - Folder: **/ (root)**
4. Click **"Save"**
5. Wait 1-2 minutes for deployment

### Step 4: Get Your Game URL

After a minute or two, refresh the Settings → Pages section. You'll see:

```
Your site is published at: https://YOUR-USERNAME.github.io/culinary-nations-manager/
```

🎉 **That's your game URL!** Open it on any device.

---

## 📱 Playing on Mobile

### iPhone/iPad
1. Open **Safari**
2. Go to your game URL
3. Tap the **Share** button
4. Select **"Add to Home Screen"**
5. Now you have a game icon on your home screen!

### Android
1. Open **Chrome**
2. Go to your game URL
3. Tap the **⋮** menu
4. Select **"Add to Home screen"**
5. Game icon appears on your home screen!

---

## 🔄 Updating the Game

When you want to update the game:

1. Go to your repository on GitHub
2. Click on `index.html`
3. Click the **pencil icon** (edit)
4. Paste the new code
5. Scroll down and click **"Commit changes"**
6. Wait 1-2 minutes, then refresh your game URL

---

## 🛠️ Alternative Methods

### Method 1: GitHub Desktop (Easier for Non-Coders)

1. Download [GitHub Desktop](https://desktop.github.com/)
2. Clone your repository
3. Copy the game files into the folder
4. Commit and push changes
5. GitHub Pages updates automatically

### Method 2: Git Command Line (For Developers)

```bash
# Clone your repository
git clone https://github.com/YOUR-USERNAME/culinary-nations-manager.git
cd culinary-nations-manager

# Copy game files here
cp /path/to/index.html .
cp /path/to/README.md .

# Commit and push
git add .
git commit -m "Deploy Culinary Nations Manager"
git push origin main
```

---

## 🐛 Troubleshooting

### "404 - Page not found"
- Wait 2-3 minutes after enabling GitHub Pages
- Make sure the file is named `index.html` (lowercase)
- Check that GitHub Pages is enabled in Settings

### "Repository not found"
- Make sure the repository is **Public**, not Private
- Free GitHub accounts only get Pages on public repos

### "Game shows code instead of running"
- Make sure the file is named `index.html` with `.html` extension
- Try opening in a different browser
- Clear your browser cache

### "Changes not showing"
- Wait 1-2 minutes after committing
- Hard refresh your browser (Ctrl+Shift+R or Cmd+Shift+R)
- Check GitHub Actions tab to see if deployment is still running

---

## 📊 Check Deployment Status

1. Go to your repository
2. Click **"Actions"** tab
3. You'll see "pages build and deployment"
4. Green checkmark = deployed successfully
5. Yellow circle = still deploying
6. Red X = deployment failed (check error logs)

---

## 🌐 Custom Domain (Optional)

Want a custom domain like `culinary-game.com`?

1. Buy a domain from any registrar
2. In GitHub Settings → Pages, add your custom domain
3. Update your DNS settings (GitHub will show instructions)
4. Wait for DNS propagation (up to 48 hours)

---

## 📱 Share Your Game

Once deployed, share your game URL:
- Text it to friends
- Post on social media
- Email to family
- Add to your portfolio

Your game is now **live on the internet** and accessible from any device! 🎮

---

## 🔐 Privacy & Security

- GitHub Pages sites are **public** by default
- Don't include sensitive data in the game code
- The game runs entirely in the browser (client-side)
- No data is sent to servers (except loading Tailwind CSS from CDN)

---

## 💡 Pro Tips

1. **Test locally first:** Open `index.html` in your browser before deploying
2. **Use meaningful commit messages:** Helps track changes
3. **Version your releases:** Tag important versions (v1.0, v2.0, etc.)
4. **Monitor traffic:** Enable GitHub Insights to see visitor stats
5. **Keep README updated:** Document new features as you add them

---

## ✅ Quick Checklist

- [ ] GitHub account created
- [ ] Repository created (public)
- [ ] `index.html` uploaded
- [ ] GitHub Pages enabled
- [ ] Game URL working
- [ ] Tested on mobile
- [ ] Added to home screen (optional)
- [ ] Shared with friends (optional)

---

## 🎉 You're Done!

Your game is now:
- ✅ Hosted on GitHub Pages
- ✅ Accessible from any device
- ✅ Free forever
- ✅ Easy to update
- ✅ Shareable with anyone

Enjoy managing your culinary empire! 🍽️🏆

---

**Need help?** 
- GitHub Pages Docs: https://pages.github.com/
- GitHub Support: https://support.github.com/

**Questions about the game?**
- Check the main README.md
- Review the game documentation
