# PDF Form Reader - Implementation Details

## Project Structure

```
pdf-form-reader/
├── src/
│   ├── components/
│   │   ├── PDFViewer.tsx          # PDF rendering & highlighting
│   │   ├── DynamicForm.tsx        # Form UI & extraction trigger
│   │   └── ui/                    # Shadcn UI components
│   ├── data/
│   │   └── formSchema.ts          # Field definitions & bounding boxes
│   ├── store/
│   │   └── formStore.ts           # Zustand state management
│   ├── types/
│   │   └── form.ts                # TypeScript interfaces
│   ├── utils/
│   │   └── pdfExtractor.ts        # OCR extraction pipeline
│   ├── App.tsx                    # Main app component
│   ├── main.tsx                   # React entry point
│   └── index.css                  # Global styles
├── public/
│   └── sample-form.pdf            # Test PDF document
├── package.json                   # Dependencies
├── vite.config.ts                 # Vite configuration
├── tsconfig.json                  # TypeScript configuration
└── tailwind.config.js             # Tailwind CSS configuration
```

---

## Component Architecture

### App.tsx - Main Container
**Responsibility:** Layout and component orchestration

```typescript
- Renders header with title
- Creates two-panel layout (PDF | Form)
- Passes props to child components
- Manages PDF URL
```

### PDFViewer.tsx - PDF Display
**Responsibility:** Render PDF and highlight fields

**Key Features:**
- Renders PDF pages using react-pdf
- Displays field highlighting overlays
- Implements debug mode for coordinate calibration
- Subscribes to Zustand store for focused field
- Animates highlighting with Framer Motion

**State:**
- `debugMode` - Toggle coordinate display
- `debugCoords` - Current mouse coordinates
- `selectedField` - Field being debugged

**Methods:**
- `handleCanvasClick()` - Capture field coordinates
- `renderHighlight()` - Draw field overlay
- `toggleDebugMode()` - Enable/disable debug

### DynamicForm.tsx - Form UI
**Responsibility:** Render form fields and trigger extraction

**Key Features:**
- Renders form fields dynamically from schema
- Calls OCR extraction on component mount
- Displays loading indicator during extraction
- Updates Zustand store with extracted values
- Handles field focus events
- Displays validation errors

**State:**
- `isExtracting` - Loading state during OCR
- Zustand store: `formData`, `focusedFieldId`, `errors`

**Lifecycle:**
1. Component mounts
2. `useEffect` triggers `extractTextFromPDF()`
3. OCR processes each field
4. Results stored in Zustand
5. Form renders with extracted values

---

## Data Flow Implementation

### 1. PDF Extraction Flow

**File:** `src/utils/pdfExtractor.ts`

```typescript
extractTextFromPDF(pdfUrl, fields)
  ├─ Load PDF with pdfjs-dist
  ├─ For each field:
  │   ├─ Get PDF page
  │   ├─ Render to canvas (3x scale)
  │   ├─ Crop to bounding box
  │   ├─ Enhance image quality
  │   ├─ Run Tesseract OCR
  │   ├─ Clean OCR artifacts
  │   └─ Type-specific processing
  └─ Return Record<fieldId, value>
```

**Image Enhancement Pipeline:**
```typescript
enhanceImageQuality(canvas)
  ├─ Get canvas context
  ├─ Extract image data
  ├─ For each pixel:
  │   ├─ Convert RGB to grayscale
  │   ├─ Apply contrast enhancement
  │   └─ Update pixel data
  └─ Return enhanced canvas
```

**OCR Artifact Cleanup:**
```typescript
cleanOCRText(text, fieldType)
  ├─ Replace | and ! with l
  ├─ Normalize O and 0
  ├─ Normalize 1 and l
  ├─ Normalize whitespace
  ├─ Remove invalid characters per type
  └─ Return cleaned text
```

### 2. State Management Flow

**File:** `src/store/formStore.ts`

```typescript
useFormStore
  ├─ formData: Record<fieldId, value>
  ├─ focusedFieldId: string | null
  ├─ errors: Record<fieldId, error>
  │
  ├─ setFieldValue(fieldId, value)
  ├─ setFocusedField(fieldId)
  ├─ setError(fieldId, error)
  ├─ clearError(fieldId)
  ├─ initializeForm(fields)
  └─ validateField(field, value)
```

**Subscription Pattern:**
```typescript
// In components
const { formData, setFieldValue } = useFormStore();

// Zustand automatically re-renders when state changes
// No manual subscription needed
```

### 3. Form Validation Flow

**File:** `src/store/formStore.ts`

```typescript
validateField(field, value)
  ├─ Check required
  ├─ Check min/max (for numbers)
  ├─ Check pattern (regex)
  └─ Return error message or null
```

---

## Bounding Box System

### Coordinate Mapping

**PDF Coordinate System:**
- Origin: Bottom-left
- X: Left to right
- Y: Bottom to top

**Web Coordinate System:**
- Origin: Top-left
- X: Left to right
- Y: Top to bottom

**Conversion:**
```typescript
// PDF to Web
itemY = pageHeight - item.y1

// Used in extraction
const isWithinBox = 
  item.x0 >= field.boundingBox.x - tolerance &&
  item.x1 <= field.boundingBox.x + field.boundingBox.width + tolerance &&
  itemY >= field.boundingBox.y - tolerance &&
  itemY <= field.boundingBox.y + field.boundingBox.height + tolerance;
```

### Debug Mode

**Purpose:** Calibrate field coordinates

**Usage:**
1. Click "Debug ON" button in PDF viewer
2. Click on field in PDF
3. Coordinates displayed in white box
4. Copy coordinates to formSchema.ts

**Implementation:**
```typescript
// In PDFViewer.tsx
const handleCanvasClick = (e: React.MouseEvent) => {
  const rect = canvas.getBoundingClientRect();
  const x = e.clientX - rect.left;
  const y = e.clientY - rect.top;
  
  // Display coordinates
  setDebugCoords({ x, y });
};
```

---

## OCR Configuration

### Tesseract Settings

```typescript
const result = await Tesseract.recognize(canvas, 'eng', {
  logger: (m) => {
    if (m.status === 'recognizing') {
      console.log(`Progress: ${(m.progress * 100).toFixed(0)}%`);
    }
  },
  config: {
    tessedit_pageseg_mode: Tesseract.PSM.SINGLE_LINE,
  },
});
```

**Page Segmentation Modes:**
- `PSM.SINGLE_LINE` - Single line of text (used for form fields)
- `PSM.BLOCK` - Block of text
- `PSM.AUTO` - Automatic detection

### Confidence Scoring

```typescript
const confidence = result.data.confidence; // 0-100

// Use confidence for validation
if (confidence < 50) {
  console.warn('Low confidence extraction');
}
```

---

## Type System

### FormField Interface

```typescript
interface FormField {
  id: string;                    // Unique identifier
  name: string;                  // HTML name attribute
  label: string;                 // Display label
  type: 'text' | 'email' | ...;  // Field type
  value: string | boolean;       // Current value
  placeholder?: string;          // Input placeholder
  required?: boolean;            // Required validation
  boundingBox: FieldBoundingBox; // PDF coordinates
  validation?: {                 // Custom validation
    min?: number;
    max?: number;
    pattern?: string;
    message?: string;
  };
}
```

### FieldBoundingBox Interface

```typescript
interface FieldBoundingBox {
  x: number;      // Left position
  y: number;      // Top position
  width: number;  // Field width
  height: number; // Field height
  page: number;   // PDF page number
}
```

---

## Performance Optimizations

### 1. Canvas Rendering
- Use 3x scale for OCR accuracy
- Render only required pages
- Reuse canvas elements

### 2. OCR Processing
- Sequential extraction (can be parallelized)
- Cache OCR results
- Use SINGLE_LINE mode for form fields

### 3. State Management
- Zustand batches updates
- Minimal re-renders
- Subscription-based updates

### 4. Image Enhancement
- Efficient pixel manipulation
- Grayscale conversion (ITU-R BT.601)
- Contrast enhancement in single pass

---

## Error Handling

### PDF Loading Errors
```typescript
try {
  const pdf = await pdfjsLib.getDocument(pdfUrl).promise;
} catch (error) {
  console.error('Failed to load PDF:', error);
  // Fallback to default values
}
```

### OCR Errors
```typescript
try {
  const result = await Tesseract.recognize(canvas, 'eng', {...});
} catch (error) {
  console.error('OCR failed:', error);
  // Use field default value
  extractedData[field.id] = field.value;
}
```

### Validation Errors
```typescript
const error = validateField(field, value);
if (error) {
  setError(field.id, error);
}
```

---

## Testing Strategy

### Unit Tests
- Validate field extraction
- Test OCR artifact cleanup
- Test coordinate conversion

### Integration Tests
- PDF loading and rendering
- Form extraction workflow
- State management updates

### E2E Tests
- Full user workflow
- Field highlighting
- Form submission

---

## Deployment Considerations

### Build Optimization
```bash
npm run build
# Outputs optimized bundle to dist/
```

### Environment Variables
- PDF URL configuration
- API endpoints (if backend integration)
- Feature flags

### Browser Support
- Chrome/Edge: ✅
- Firefox: ✅
- Safari: ✅
- IE11: ❌

### Performance Metrics
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)
- Time to Interactive (TTI)

---

## Future Enhancements

1. **Parallel OCR** - Extract multiple fields simultaneously
2. **ML Field Detection** - Auto-detect fields without coordinates
3. **Multi-language Support** - Hindi, regional languages
4. **Handwriting Recognition** - Support handwritten forms
5. **Batch Processing** - Extract multiple PDFs
6. **Export Formats** - JSON, CSV, XML
7. **Field Confidence UI** - Display OCR confidence per field
8. **Custom Validation** - User-defined validation rules

