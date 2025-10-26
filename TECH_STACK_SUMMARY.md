# PDF Form Reader - Technology Stack Summary

## Quick Reference

### What This Application Does
Reads filled bank-style PDF forms, extracts field values using OCR, and displays them in an interactive form with real-time PDF field highlighting.

---

## Technology Stack at a Glance

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| **Frontend Framework** | React | 19.1.1 | UI library |
| **Language** | TypeScript | 5.9.3 | Type-safe JavaScript |
| **Build Tool** | Vite | 7.1.7 | Fast dev server & builds |
| **PDF Rendering** | pdfjs-dist | 5.4.296 | Render PDF to Canvas |
| **OCR Engine** | Tesseract.js | 6.0.1 | Extract text from images |
| **State Management** | Zustand | 5.0.8 | Form state & data |
| **Styling** | TailwindCSS | 3.4.18 | Utility-first CSS |
| **Animations** | Framer Motion | 12.23.24 | Smooth transitions |
| **Validation** | Zod | 4.1.12 | Schema validation |
| **UI Components** | Shadcn/UI | - | Pre-built components |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    React Application                     │
├─────────────────────────────────────────────────────────┤
│                                                           │
│  ┌──────────────────┐          ┌──────────────────┐    │
│  │   PDFViewer      │          │  DynamicForm     │    │
│  │  (Left Panel)    │          │  (Right Panel)   │    │
│  │                  │          │                  │    │
│  │ - Render PDF     │          │ - Form Fields    │    │
│  │ - Highlight      │          │ - Input Values   │    │
│  │ - Debug Mode     │          │ - Validation     │    │
│  └──────────────────┘          └──────────────────┘    │
│           ▲                              │               │
│           │                              │               │
│           └──────────┬───────────────────┘               │
│                      │                                   │
│              ┌───────▼────────┐                         │
│              │  Zustand Store │                         │
│              │  - formData    │                         │
│              │  - focusedId   │                         │
│              │  - errors      │                         │
│              └────────────────┘                         │
│                      ▲                                   │
│                      │                                   │
│              ┌───────┴────────┐                         │
│              │ pdfExtractor   │                         │
│              │ (OCR Pipeline) │                         │
│              └────────────────┘                         │
│                      ▲                                   │
│                      │                                   │
│         ┌────────────┼────────────┐                     │
│         │            │            │                     │
│    ┌────▼──┐  ┌─────▼──┐  ┌─────▼──┐                  │
│    │pdfjs  │  │Tesseract│  │Canvas  │                  │
│    │-dist  │  │.js      │  │API     │                  │
│    └───────┘  └────────┘  └────────┘                  │
│                                                           │
└─────────────────────────────────────────────────────────┘
```

---

## Data Flow

### 1. Application Startup
```
App Loads
  ↓
Load formSchema (field definitions)
  ↓
Render PDFViewer + DynamicForm
  ↓
DynamicForm useEffect triggers
  ↓
Call extractTextFromPDF()
```

### 2. PDF Extraction (OCR Pipeline)
```
Load PDF (pdfjs-dist)
  ↓
For each field:
  ├─ Render page to canvas (3x scale)
  ├─ Crop to field bounding box
  ├─ Enhance image (grayscale + contrast)
  ├─ Run Tesseract OCR
  ├─ Clean OCR artifacts
  └─ Type-specific processing
  ↓
Return JSON: { fieldId: extractedValue }
```

### 3. State Update
```
Extracted Data
  ↓
Update Zustand Store
  ↓
Components re-render with new values
  ↓
Display form with extracted data
```

### 4. User Interaction
```
User focuses on form field
  ↓
setFocusedField() in Zustand
  ↓
PDFViewer subscribes to change
  ↓
Highlight field in PDF (Framer Motion)
```

---

## Key Features & Technologies

### 1. PDF Rendering
- **Technology:** pdfjs-dist
- **Method:** Render to HTML5 Canvas
- **Scale:** 3x for OCR accuracy
- **Coordinate System:** Handles PDF (bottom-left) to Web (top-left) conversion

### 2. Text Extraction (OCR)
- **Technology:** Tesseract.js
- **Process:**
  1. Render PDF page to canvas
  2. Crop to field region
  3. Enhance image quality
  4. Run OCR engine
  5. Clean artifacts
  6. Post-process by field type
- **Output:** JSON with extracted values

### 3. Image Enhancement
- **Grayscale Conversion:** ITU-R BT.601 formula
- **Contrast Enhancement:** Increase difference between light/dark
- **Purpose:** Improve OCR accuracy

### 4. State Management
- **Technology:** Zustand
- **State:**
  - `formData` - Extracted field values
  - `focusedFieldId` - Currently focused field
  - `errors` - Validation errors
- **Pattern:** Subscription-based updates

### 5. Form Validation
- **Technology:** Zod + Custom validators
- **Rules:**
  - Required field validation
  - Pattern matching (regex)
  - Min/max value validation
  - Type-specific validation

### 6. UI & Animations
- **Styling:** TailwindCSS (utility-first)
- **Animations:** Framer Motion (GPU-accelerated)
- **Components:** Shadcn/UI (Radix UI based)

---

## JSON Output Format

```json
{
  "cifId": "CIF123456",
  "fullName": "John Michael Doe",
  "primaryAccountId": "ACC123456789",
  "emailId": "john.doe@example.com",
  "dateOfBirth": "1990-05-15",
  "panNumber": "ABCDE1234F",
  "mobileNumber": "+1-555-123-4567",
  "internetBankingRequired": true,
  "postOffice": "delhi gpo"
}
```

---

## Performance Characteristics

| Operation | Time | Notes |
|-----------|------|-------|
| PDF Load | ~100ms | Depends on file size |
| Page Render | ~200ms | Per page, 3x scale |
| OCR per Field | ~500-2000ms | Depends on image quality |
| Total Extraction | ~5-30s | For 8-10 fields |
| Form Render | ~50ms | After extraction |

---

## Browser Support

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome | ✅ Full | Recommended |
| Firefox | ✅ Full | Full support |
| Safari | ✅ Full | Full support |
| Edge | ✅ Full | Chromium-based |
| IE11 | ❌ None | Not supported |

---

## File Size Impact

| Library | Size | Impact |
|---------|------|--------|
| React | ~42KB | Core framework |
| pdfjs-dist | ~200KB | PDF rendering |
| Tesseract.js | ~500KB | OCR engine |
| TailwindCSS | ~50KB | Styling |
| Zustand | ~2KB | State management |
| **Total** | **~800KB** | Gzipped: ~250KB |

---

## Development Commands

```bash
# Install dependencies
npm install

# Start dev server (HMR enabled)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

---

## Key Concepts

### Bounding Box
Defines field location in PDF:
```typescript
{ x: 110, y: 190, width: 200, height: 25, page: 1 }
```

### OCR Confidence
Score (0-100) indicating extraction accuracy:
```typescript
const confidence = result.data.confidence;
```

### Field Type
Determines post-processing:
- `text` - Remove special characters
- `email` - Keep @.-_
- `number` - Extract digits only
- `date` - Extract date format
- `checkbox` - Check for ✓ or X

### Debug Mode
Calibrate field coordinates:
1. Click "Debug ON" button
2. Click on field in PDF
3. Coordinates displayed
4. Copy to formSchema.ts

---

## Integration Points

### Backend Integration
```typescript
// After extraction, send to backend
const formData = useFormStore((state) => state.formData);
await fetch('/api/forms', {
  method: 'POST',
  body: JSON.stringify(formData)
});
```

### Export Formats
```typescript
// JSON export
const json = JSON.stringify(formData);

// CSV export
const csv = Object.entries(formData)
  .map(([k, v]) => `${k},${v}`)
  .join('\n');
```

---

## Troubleshooting

### Poor OCR Accuracy
- Adjust bounding box coordinates
- Increase scale factor
- Enhance image quality settings
- Check PDF quality

### Slow Extraction
- Reduce number of fields
- Parallelize OCR processing
- Cache results
- Use lower scale factor

### Memory Issues
- Process fields sequentially
- Clear canvas references
- Limit concurrent OCR jobs

---

## Resources

- **React:** https://react.dev
- **TypeScript:** https://www.typescriptlang.org
- **Vite:** https://vitejs.dev
- **PDF.js:** https://mozilla.github.io/pdf.js
- **Tesseract.js:** https://tesseract.projectnaptha.com
- **Zustand:** https://github.com/pmndrs/zustand
- **TailwindCSS:** https://tailwindcss.com
- **Framer Motion:** https://www.framer.com/motion

