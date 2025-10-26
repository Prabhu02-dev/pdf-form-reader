# Hosting React App on GitHub Pages - Complete Guide

## Overview
This guide explains how to deploy your Vite + React production build to GitHub Pages.

---

## Prerequisites

- GitHub account
- Git installed locally
- Your React project (pdf-form-reader)
- GitHub repository created

---

## Step 1: Create GitHub Repository

### Option A: Create New Repository on GitHub

1. Go to https://github.com/new
2. Repository name: `pdf-form-reader` (or your preferred name)
3. Description: "PDF Form Reader - Interactive PDF Form Extraction with OCR"
4. Choose Public (required for free GitHub Pages)
5. Click "Create repository"

### Option B: If Repository Already Exists
Skip to Step 2

---

## Step 2: Install gh-pages Package

This package helps deploy to GitHub Pages automatically.

```bash
npm install --save-dev gh-pages
```

---

## Step 3: Update package.json

Add these fields to your `package.json`:

```json
{
  "name": "pdf-form-reader",
  "homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  },
  ...
}
```

### Important Notes:
- Replace `YOUR_USERNAME` with your actual GitHub username
- If your repo name is different, update the URL accordingly
- The `predeploy` script runs `build` before deploying
- The `deploy` script uploads the `dist` folder to GitHub Pages

---

## Step 4: Update Vite Configuration

Update `vite.config.ts` to set the correct base path:

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/pdf-form-reader/',  // Add this line
})
```

### Why This Matters:
- GitHub Pages serves your app from `username.github.io/repository-name/`
- Without this, assets won't load correctly
- If deploying to `username.github.io` (user site), use `base: '/'`

---

## Step 5: Initialize Git Repository (If Not Done)

```bash
# Navigate to your project
cd pdf-form-reader

# Initialize git
git init

# Add remote
git remote add origin https://github.com/YOUR_USERNAME/pdf-form-reader.git

# Verify remote
git remote -v
```

---

## Step 6: Deploy to GitHub Pages

### First Time Deployment:

```bash
# Build and deploy
npm run deploy
```

This command will:
1. Run `npm run build` (creates optimized build in `dist/`)
2. Create a `gh-pages` branch
3. Push the `dist` folder to the `gh-pages` branch
4. GitHub Pages automatically serves from this branch

### Subsequent Deployments:

```bash
# Just run deploy again
npm run deploy
```

---

## Step 7: Configure GitHub Pages Settings

1. Go to your repository on GitHub
2. Click **Settings** (top right)
3. Scroll to **Pages** section (left sidebar)
4. Under "Build and deployment":
   - Source: Select **Deploy from a branch**
   - Branch: Select **gh-pages**
   - Folder: Select **/ (root)**
5. Click **Save**

---

## Step 8: Verify Deployment

1. Wait 1-2 minutes for GitHub to process
2. Go to `https://YOUR_USERNAME.github.io/pdf-form-reader/`
3. Your app should be live!

---

## Complete Workflow

### First Time Setup:
```bash
# 1. Install gh-pages
npm install --save-dev gh-pages

# 2. Update package.json (add homepage, predeploy, deploy scripts)

# 3. Update vite.config.ts (add base path)

# 4. Initialize git
git init
git remote add origin https://github.com/YOUR_USERNAME/pdf-form-reader.git

# 5. Deploy
npm run deploy

# 6. Configure GitHub Pages in repository settings
```

### For Future Updates:
```bash
# Make changes to your code

# Commit to git
git add .
git commit -m "Update: description of changes"
git push origin main

# Deploy
npm run deploy
```

---

## Troubleshooting

### Issue: Assets not loading (404 errors)

**Solution:** Check `vite.config.ts` has correct `base` path
```typescript
base: '/pdf-form-reader/',  // Must match repository name
```

### Issue: Blank page or routing issues

**Solution:** Add `HashRouter` instead of `BrowserRouter` in `main.tsx`

```typescript
import { HashRouter } from 'react-router-dom'

// Use HashRouter instead of BrowserRouter
<HashRouter>
  <App />
</HashRouter>
```

This uses hash-based routing (`/#/page`) instead of history-based routing.

### Issue: "gh-pages branch not found"

**Solution:** Run deployment again
```bash
npm run deploy
```

### Issue: Changes not reflecting

**Solution:** 
1. Clear browser cache (Ctrl+Shift+Delete)
2. Hard refresh (Ctrl+Shift+R)
3. Wait 5 minutes for GitHub to update

### Issue: PDF file not loading

**Solution:** Ensure PDF is in `public/` folder
```
public/
  └── sample-form.pdf
```

Update your code to reference it correctly:
```typescript
const pdfUrl = '/pdf-form-reader/sample-form.pdf';  // Add repo name
```

---

## Advanced: Custom Domain

If you want to use a custom domain:

1. Go to repository **Settings** → **Pages**
2. Under "Custom domain", enter your domain (e.g., `myapp.com`)
3. Click **Save**
4. Update your domain's DNS settings to point to GitHub Pages

---

## Environment Variables

If you use environment variables:

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: import.meta.env.BASE_URL || '/pdf-form-reader/',
})
```

---

## Automated Deployment with GitHub Actions

For automatic deployment on every push:

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
      
      - name: Install dependencies
        run: npm install
      
      - name: Build
        run: npm run build
      
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

---

## Deployment Checklist

- ✅ GitHub repository created (public)
- ✅ `gh-pages` package installed
- ✅ `package.json` updated with homepage and scripts
- ✅ `vite.config.ts` updated with base path
- ✅ Git initialized and remote added
- ✅ First deployment run (`npm run deploy`)
- ✅ GitHub Pages settings configured
- ✅ App accessible at `https://username.github.io/pdf-form-reader/`
- ✅ PDF file loads correctly
- ✅ All features working

---

## Quick Reference Commands

```bash
# Install gh-pages
npm install --save-dev gh-pages

# Build and deploy
npm run deploy

# Build only (without deploying)
npm run build

# Preview production build locally
npm run preview

# Check git status
git status

# Commit changes
git add .
git commit -m "Your message"

# Push to main branch
git push origin main

# View deployment history
git log --oneline
```

---

## File Structure After Deployment

```
pdf-form-reader/
├── src/
├── public/
│   └── sample-form.pdf
├── dist/                    ← Built files (created by npm run build)
├── node_modules/
├── package.json
├── vite.config.ts
├── tsconfig.json
└── .git/                    ← Git repository
```

---

## Useful Links

- GitHub Pages Docs: https://pages.github.com/
- gh-pages Package: https://www.npmjs.com/package/gh-pages
- Vite Deployment: https://vitejs.dev/guide/static-deploy.html
- React Router with GitHub Pages: https://create-react-app.dev/docs/deployment/#github-pages

---

## Summary

1. **Install:** `npm install --save-dev gh-pages`
2. **Configure:** Update `package.json` and `vite.config.ts`
3. **Deploy:** `npm run deploy`
4. **Access:** `https://username.github.io/pdf-form-reader/`

Your React app is now live on GitHub Pages! 🚀

---

## Next Steps

- Share your app URL with others
- Monitor GitHub Pages deployment status
- Update and redeploy as needed
- Consider setting up GitHub Actions for automatic deployment

