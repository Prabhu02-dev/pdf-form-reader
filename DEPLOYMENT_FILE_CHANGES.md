# File Changes Required for GitHub Pages Deployment

## 📝 Files to Modify

### 1. package.json

**Location:** `pdf-form-reader/package.json`

**Add these lines at the top level (after "name"):**

```json
{
  "name": "pdf-form-reader",
  "homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  },
  "dependencies": {
    ...
  }
}
```

**Key Changes:**
- Add `"homepage"` field (replace YOUR_USERNAME)
- Add `"predeploy"` script
- Add `"deploy"` script

---

### 2. vite.config.ts

**Location:** `pdf-form-reader/vite.config.ts`

**Current:**
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

**Updated:**
```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/pdf-form-reader/',
})
```

**Key Change:**
- Add `base: '/pdf-form-reader/',` line

---

### 3. src/App.tsx (Optional - If PDF Path Needs Update)

**Location:** `pdf-form-reader/src/App.tsx`

**Current:**
```typescript
const pdfUrl = '/sample-form.pdf';
```

**Updated:**
```typescript
const pdfUrl = '/pdf-form-reader/sample-form.pdf';
```

**Why:** The base path changes where assets are served from.

---

## 🔍 Complete package.json Example

```json
{
  "name": "pdf-form-reader",
  "homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  },
  "dependencies": {
    "@radix-ui/react-label": "^2.1.7",
    "@radix-ui/react-slot": "^1.2.3",
    "class-variance-authority": "^0.7.1",
    "clsx": "^2.1.1",
    "framer-motion": "^12.23.24",
    "lucide-react": "^0.548.0",
    "pdfjs-dist": "^5.4.296",
    "react": "^19.1.1",
    "react-dom": "^19.1.1",
    "react-pdf": "^10.2.0",
    "tailwind-merge": "^3.3.1",
    "tesseract.js": "^6.0.1",
    "zod": "^4.1.12",
    "zustand": "^5.0.8"
  },
  "devDependencies": {
    "@eslint/js": "^9.36.0",
    "@types/node": "^24.6.0",
    "@types/react": "^19.1.16",
    "@types/react-dom": "^19.1.9",
    "@vitejs/plugin-react": "^5.0.4",
    "autoprefixer": "^10.4.21",
    "eslint": "^9.36.0",
    "eslint-plugin-react-hooks": "^5.2.0",
    "eslint-plugin-react-refresh": "^0.4.22",
    "gh-pages": "^6.1.1",
    "globals": "^16.4.0",
    "postcss": "^8.5.6",
    "tailwindcss": "^3.4.18",
    "typescript": "~5.9.3",
    "typescript-eslint": "^8.45.0",
    "vite": "^7.1.7"
  }
}
```

---

## 🔍 Complete vite.config.ts Example

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  base: '/pdf-form-reader/',
})
```

---

## 📋 Step-by-Step File Editing

### Edit package.json:

1. Open `pdf-form-reader/package.json`
2. After `"name": "pdf-form-reader",` add:
   ```json
   "homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
   ```
3. In the `"scripts"` section, add:
   ```json
   "predeploy": "npm run build",
   "deploy": "gh-pages -d dist"
   ```
4. Save the file

### Edit vite.config.ts:

1. Open `pdf-form-reader/vite.config.ts`
2. Add `base: '/pdf-form-reader/',` inside the `defineConfig()` object
3. Save the file

### Edit src/App.tsx (if needed):

1. Open `pdf-form-reader/src/App.tsx`
2. Find the line: `const pdfUrl = '/sample-form.pdf';`
3. Change to: `const pdfUrl = '/pdf-form-reader/sample-form.pdf';`
4. Save the file

---

## ✅ Verification

After making changes, verify:

```bash
# Check package.json has homepage and deploy scripts
cat package.json | grep -A 2 "homepage"
cat package.json | grep -A 2 "deploy"

# Check vite.config.ts has base path
cat vite.config.ts | grep "base"
```

---

## 🚀 After File Changes

```bash
# Install gh-pages if not already installed
npm install --save-dev gh-pages

# Deploy
npm run deploy

# Wait 1-2 minutes, then visit:
# https://YOUR_USERNAME.github.io/pdf-form-reader/
```

---

## 📝 Important Notes

1. **Replace YOUR_USERNAME** with your actual GitHub username
2. **Repository name** must match the one on GitHub
3. **base path** must match the repository name
4. **PDF path** must include the base path

---

## 🔗 File Locations

```
pdf-form-reader/
├── package.json              ← Edit this
├── vite.config.ts            ← Edit this
├── src/
│   └── App.tsx               ← Edit this (optional)
└── public/
    └── sample-form.pdf       ← Keep as is
```

---

## 💾 Before & After Comparison

### package.json

**BEFORE:**
```json
{
  "name": "pdf-form-reader",
  "private": true,
  "version": "0.0.0",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  }
}
```

**AFTER:**
```json
{
  "name": "pdf-form-reader",
  "homepage": "https://YOUR_USERNAME.github.io/pdf-form-reader",
  "private": true,
  "version": "0.0.0",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview",
    "predeploy": "npm run build",
    "deploy": "gh-pages -d dist"
  }
}
```

### vite.config.ts

**BEFORE:**
```typescript
export default defineConfig({
  plugins: [react()],
})
```

**AFTER:**
```typescript
export default defineConfig({
  plugins: [react()],
  base: '/pdf-form-reader/',
})
```

---

## 🎯 Summary

1. Edit `package.json` - Add homepage and deploy scripts
2. Edit `vite.config.ts` - Add base path
3. Edit `src/App.tsx` - Update PDF path (optional)
4. Run `npm run deploy`
5. Configure GitHub Pages settings
6. Access your app at the homepage URL

Done! 🚀

