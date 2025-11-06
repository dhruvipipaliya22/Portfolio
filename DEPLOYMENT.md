# Portfolio Deployment Guide

## 🚀 Option 1: Netlify Drag & Drop (Easiest - 2 Minutes)

1. **Go to Netlify**: https://app.netlify.com/drop
2. **Drag the entire `portfolio` folder** onto the page
3. **Done!** You'll get a live URL instantly like: `https://random-name-123.netlify.app`

**To customize your domain:**
- Click on "Site settings"
- Go to "Domain management"
- Click "Change site name" to get a custom subdomain like `your-name.netlify.app`

---

## 🔥 Option 2: Vercel (Quick - 3 Minutes)

1. **Install Vercel CLI:**
   ```bash
   npm install -g vercel
   ```

2. **Deploy:**
   ```bash
   cd d:/work/Backend/portfolio
   vercel
   ```

3. **Follow prompts:**
   - Login with GitHub/Email
   - Confirm deployment
   - Get instant live URL!

---

## 🌐 Option 3: GitHub Pages (Free Forever)

### Step 1: Create GitHub Repository
1. Go to https://github.com/new
2. Repository name: `portfolio`
3. Make it **Public**
4. Click "Create repository"

### Step 2: Push Your Code
```bash
cd d:/work/Backend/portfolio
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git branch -M main
git push -u origin main
```
*(Replace `YOUR_USERNAME` with your actual GitHub username)*

### Step 3: Enable GitHub Pages
1. Go to your repo: `https://github.com/YOUR_USERNAME/portfolio`
2. Click **Settings** tab
3. Scroll to **Pages** section (left sidebar)
4. Under "Source", select **main** branch
5. Click **Save**
6. Wait 2-3 minutes
7. Your site will be live at: `https://YOUR_USERNAME.github.io/portfolio`

---

## 📦 Option 4: Other Free Hosting Options

### Render
- Go to https://render.com
- Connect GitHub repo
- Deploy as "Static Site"

### Surge.sh
```bash
npm install -g surge
cd d:/work/Backend/portfolio
surge
```

### Firebase Hosting
```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

---

## ✅ Recommended: Netlify Drag & Drop

**Easiest and fastest option!**

Just visit: https://app.netlify.com/drop

Drag your `portfolio` folder and you're done in 30 seconds! 🎉

---

## 🔗 After Deployment

Update your contact info and customize:
1. Edit `index.html` - Change name and tagline
2. Edit `about.html` - Update your information
3. Edit `projects.html` - Add your real projects
4. Edit `contact.html` - Update email, phone, social links

Re-upload/push changes to see them live!
