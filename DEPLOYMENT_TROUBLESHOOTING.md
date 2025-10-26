# GitHub Pages Deployment - Troubleshooting Guide

## Common Issues & Solutions

---

## ❌ Issue 1: Blank Page or 404 Errors

### Symptoms:
- App loads but shows blank page
- Console shows 404 errors for assets
- CSS and JavaScript files not loading

### Root Cause:
Incorrect `base` path in `vite.config.ts`

### Solution:

**Check vite.config.ts:**
```typescript
export default defineConfig({
  plugins: [react()],
  base: '/pdf-form-reader/',  // Must match repository name
})
```

**Verify:**
- Repository name on GitHub: `pdf-form-reader`
- Base path: `/pdf-form-reader/`
- They must match!

**If different repository name:**
```typescript
// If repo is named "my-app"
base: '/my-app/',
```

---

## ❌ Issue 2: PDF File Not Loading

### Symptoms:
- PDF viewer shows error
- Console shows 404 for PDF file
- "Failed to load PDF" message

### Root Cause:
PDF path doesn't include the base path

### Solution:

**In src/App.tsx:**

**WRONG:**
```typescript
const pdfUrl = '/sample-form.pdf';
```

**CORRECT:**
```typescript
const pdfUrl = '/pdf-form-repo-name/sample-form.pdf';
```

**Or use dynamic path:**
```typescript
const pdfUrl = `${import.meta.env.BASE_URL}sample-form.pdf`;
```

---

## ❌ Issue 3: Changes Not Showing After Deploy

### Symptoms:
- Deployed new version but old version still showing
- Changes don't appear after `npm run deploy`

### Root Cause:
Browser cache or GitHub Pages cache

### Solution:

**Option 1: Hard Refresh**
- Windows/Linux: `Ctrl + Shift + R`
- Mac: `Cmd + Shift + R`

**Option 2: Clear Browser Cache**
1. Open DevTools (F12)
2. Right-click refresh button
3. Select "Empty cache and hard refresh"

**Option 3: Incognito/Private Window**
- Open app in private/incognito window
- This bypasses browser cache

**Option 4: Wait for GitHub**
- GitHub Pages can take 5 minutes to update
- Wait and try again

---

## ❌ Issue 4: "gh-pages" Command Not Found

### Symptoms:
```
npm ERR! code ENOENT
npm ERR! syscall spawn
npm ERR! path gh-pages
```

### Root Cause:
`gh-pages` package not installed

### Solution:

```bash
# Install gh-pages
npm install --save-dev gh-pages

# Verify installation
npm list gh-pages

# Try deploying again
npm run deploy
```

---

## ❌ Issue 5: "homepage" Not Set in package.json

### Symptoms:
```
Error: homepage not set in package.json
```

### Root Cause:
Missing `homepage` field in `package.json`

### Solution:

**Add to package.json:**
```json
{
  "name": "pdf-form-reader",
  "homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
  ...
}
```

**Replace YOUR_USERNAME with your GitHub username!**

---

## ❌ Issue 6: GitHub Pages Not Enabled

### Symptoms:
- Deployment succeeds but app not accessible
- 404 when visiting the URL
- "There isn't a GitHub Pages site here"

### Root Cause:
GitHub Pages not configured in repository settings

### Solution:

1. Go to repository on GitHub
2. Click **Settings** (top right)
3. Click **Pages** (left sidebar)
4. Under "Build and deployment":
   - Source: Select **Deploy from a branch**
   - Branch: Select **gh-pages**
   - Folder: Select **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes
7. Visit your URL

---

## ❌ Issue 7: "gh-pages" Branch Not Created

### Symptoms:
```
fatal: 'origin' does not appear to be a git repository
```

### Root Cause:
Git not initialized or remote not set

### Solution:

```bash
# Initialize git
git init

# Add remote
git remote add origin https://github.com/YOUR_USERNAME/pdf-form-reader.git

# Verify
git remote -v

# Try deploying again
npm run deploy
```

---

## ❌ Issue 8: Private Repository

### Symptoms:
- Deployment succeeds but app not accessible
- GitHub Pages not available in settings

### Root Cause:
Repository is private (GitHub Pages requires public repo for free tier)

### Solution:

**Option 1: Make Repository Public**
1. Go to repository **Settings**
2. Scroll to "Danger Zone"
3. Click "Change repository visibility"
4. Select "Public"
5. Confirm

**Option 2: Use GitHub Pro**
- GitHub Pro allows private repos with GitHub Pages
- Requires paid subscription

---

## ❌ Issue 9: Routing Issues (If Using React Router)

### Symptoms:
- App works on home page
- Navigating to other routes shows 404
- Refresh breaks the page

### Root Cause:
GitHub Pages doesn't support history-based routing

### Solution:

**Use HashRouter instead of BrowserRouter:**

**In src/main.tsx:**

**WRONG:**
```typescript
import { BrowserRouter } from 'react-router-dom'

<BrowserRouter>
  <App />
</BrowserRouter>
```

**CORRECT:**
```typescript
import { HashRouter } from 'react-router-dom'

<HashRouter>
  <App />
</HashRouter>
```

This uses hash-based URLs: `/#/page` instead of `/page`

---

## ❌ Issue 10: Build Fails

### Symptoms:
```
npm ERR! code ELIFECYCLE
npm ERR! npm run build failed
```

### Root Cause:
TypeScript or build errors

### Solution:

```bash
# Check for errors
npm run build

# Fix TypeScript errors
npm run lint

# Clear node_modules and reinstall
rm -rf node_modules
npm install

# Try building again
npm run build
```

---

## ✅ Verification Checklist

After deployment, verify:

- [ ] App loads at `https://username.github.io/pdf-form-reader/`
- [ ] No 404 errors in console
- [ ] PDF loads correctly
- [ ] All buttons and features work
- [ ] Styling looks correct
- [ ] No console errors

---

## 🔍 Debugging Steps

### Step 1: Check Browser Console
1. Open app in browser
2. Press F12 (DevTools)
3. Go to **Console** tab
4. Look for red error messages
5. Note the errors

### Step 2: Check Network Tab
1. Open DevTools
2. Go to **Network** tab
3. Refresh page
4. Look for red 404 errors
5. Check which files are missing

### Step 3: Check GitHub Pages Status
1. Go to repository on GitHub
2. Click **Settings** → **Pages**
3. Look for deployment status
4. Check if there are any errors

### Step 4: Check Deployment History
1. Go to repository on GitHub
2. Click **Deployments** (right sidebar)
3. Look for recent deployments
4. Check if latest deployment succeeded

---

## 🆘 Still Not Working?

### Try These Steps:

1. **Clear everything and start fresh:**
   ```bash
   rm -rf node_modules dist
   npm install
   npm run deploy
   ```

2. **Check all file changes:**
   - Verify `package.json` has homepage and scripts
   - Verify `vite.config.ts` has base path
   - Verify PDF path in code

3. **Wait and retry:**
   - GitHub Pages can take 5 minutes
   - Wait 5 minutes and try again

4. **Check GitHub Pages settings:**
   - Go to Settings → Pages
   - Verify source is set to "gh-pages" branch
   - Verify folder is set to "/ (root)"

5. **Hard refresh browser:**
   - Ctrl+Shift+R (Windows/Linux)
   - Cmd+Shift+R (Mac)

---

## 📞 Getting Help

If still stuck:

1. **Check the logs:**
   ```bash
   npm run deploy
   ```
   Look for error messages

2. **Check GitHub Pages docs:**
   https://pages.github.com/

3. **Check Vite docs:**
   https://vitejs.dev/guide/static-deploy.html

4. **Check gh-pages docs:**
   https://www.npmjs.com/package/gh-pages

---

## 🎯 Quick Fixes Summary

| Issue | Quick Fix |
|-------|-----------|
| Blank page | Check `base` in vite.config.ts |
| PDF not loading | Update PDF path with base URL |
| Changes not showing | Hard refresh (Ctrl+Shift+R) |
| gh-pages not found | `npm install --save-dev gh-pages` |
| No homepage field | Add `"homepage"` to package.json |
| Pages not enabled | Configure in Settings → Pages |
| Routing broken | Use HashRouter instead of BrowserRouter |
| Build fails | Run `npm run build` to see errors |

---

## ✨ Success Indicators

Your deployment is successful when:

✅ App loads without errors  
✅ No 404 errors in console  
✅ PDF displays correctly  
✅ All features work  
✅ Styling is applied  
✅ URL is `https://username.github.io/pdf-form-reader/`

---

**Need more help? Check GITHUB_PAGES_DEPLOYMENT.md for detailed guide!**

