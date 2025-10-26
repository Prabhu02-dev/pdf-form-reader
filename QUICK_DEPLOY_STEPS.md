# Quick Deploy to GitHub Pages - 5 Minutes

## 🚀 Quick Start (Copy & Paste)

### Step 1: Install gh-pages
```bash
npm install --save-dev gh-pages
```

### Step 2: Update package.json

Find the `"scripts"` section and add these lines:

```json
"homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
"scripts": {
  "dev": "vite",
  "build": "tsc -b && vite build",
  "lint": "eslint .",
  "preview": "vite preview",
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

**Replace `YOUR_USERNAME` with your GitHub username!**

### Step 3: Update vite.config.ts

Add this line to your `vite.config.ts`:

```typescript
export default defineConfig({
  plugins: [react()],
  base: '/pdf-form-reader/',  // ← ADD THIS LINE
})
```

### Step 4: Deploy

```bash
npm run deploy
```

Wait for it to complete (1-2 minutes).

### Step 5: Configure GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under "Build and deployment":
   - Source: **Deploy from a branch**
   - Branch: **gh-pages**
   - Folder: **/ (root)**
5. Click **Save**

### Step 6: Access Your App

Visit: `https://YOUR_USERNAME.github.io/pdf-form-reader/`

---

## ✅ Verification Checklist

- [ ] GitHub repository created (public)
- [ ] `gh-pages` installed
- [ ] `package.json` updated with homepage and scripts
- [ ] `vite.config.ts` has `base: '/pdf-form-reader/'`
- [ ] Ran `npm run deploy`
- [ ] GitHub Pages settings configured
- [ ] App loads at `https://username.github.io/pdf-form-reader/`

---

## 🔧 If Something Goes Wrong

### Blank page or 404 errors?
Check `vite.config.ts` has the correct base path:
```typescript
base: '/pdf-form-reader/',
```

### PDF not loading?
Update the PDF path in your code:
```typescript
const pdfUrl = '/pdf-form-reader/sample-form.pdf';
```

### Changes not showing?
1. Clear browser cache (Ctrl+Shift+Delete)
2. Hard refresh (Ctrl+Shift+R)
3. Wait 5 minutes

### Still not working?
Run deployment again:
```bash
npm run deploy
```

---

## 📝 For Future Updates

After making changes to your code:

```bash
# Deploy again
npm run deploy
```

That's it! Your changes will be live in 1-2 minutes.

---

## 🎯 Your App URL

Once deployed, your app will be at:

```
https://YOUR_USERNAME.github.io/pdf-form-reader/
```

Example:
```
https://john-doe.github.io/pdf-form-reader/
```

---

## 💡 Pro Tips

1. **Bookmark your URL** for easy access
2. **Share the URL** with others to show your work
3. **Update regularly** by running `npm run deploy`
4. **Monitor GitHub Pages** in repository settings for status

---

## 🚀 You're Done!

Your React app is now live on GitHub Pages! 🎉

Share your app URL with the world! 🌍

