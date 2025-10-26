# PDF Form Reader - Application Architecture

## Overview
A modern React-based web application that reads filled bank-style PDF forms, extracts field values using OCR, and provides an interactive UI with real-time field highlighting and validation.

---

## Technology Stack

### Core Framework
- **React 19.1.1** - UI library with hooks and functional components
- **TypeScript 5.9.3** - Type-safe JavaScript
- **Vite 7.1.7** - Fast build tool and dev server with HMR

### PDF Processing
- **pdfjs-dist 5.4.296** - PDF rendering and page manipulation
  - Renders PDF pages to HTML5 Canvas
  - Provides viewport scaling and coordinate system management
  - Worker-based architecture for non-blocking operations
- **react-pdf 10.2.0** - React wrapper for PDF.js
- **Tesseract.js 6.0.1** - OCR (Optical Character Recognition)
  - Extracts text from rendered PDF images
  - Supports multiple languages (currently English)
  - Provides confidence scores for extracted text

### State Management
- **Zustand 5.0.8** - Lightweight state management
  - Form data storage
  - Field focus tracking
  - Error management
  - Form validation

### UI & Styling
- **TailwindCSS 3.4.18** - Utility-first CSS framework
- **Framer Motion 12.23.24** - Animation library
  - Smooth field highlighting transitions
  - Interactive visual feedback
- **Shadcn/UI Components** - Pre-built accessible UI components
  - Form inputs, labels, buttons
  - Built on Radix UI primitives
- **Lucide React 0.548.0** - Icon library

### Validation & Schema
- **Zod 4.1.12** - TypeScript-first schema validation
  - Form field validation patterns
  - Type-safe validation rules

---

## Architecture Layers

### 1. **Presentation Layer** (`/src/components`)

#### PDFViewer.tsx
- Renders PDF document in left panel
- Displays field highlighting overlays
- Implements debug mode for coordinate calibration
- Features:
  - PDF page rendering with zoom support
  - Interactive field highlighting with animations
  - Debug mode to capture field coordinates
  - Real-time coordinate display

#### DynamicForm.tsx
- Renders form fields in right panel
- Manages form input and validation
- Triggers PDF extraction on mount
- Features:
  - Dynamic field rendering based on schema
  - Real-time field value updates
  - Loading indicator during extraction
  - Form validation with error display
  - Field focus synchronization with PDF viewer

### 2. **State Management Layer** (`/src/store`)

#### formStore.ts (Zustand)
```typescript
interface FormStore {
  formData: Record<string, string | boolean>
  focusedFieldId: string | null
  errors: Record<string, string>
  
  setFieldValue(fieldId, value)
  setFocusedField(fieldId)
  setError(fieldId, error)
  clearError(fieldId)
  initializeForm(fields)
  validateField(field, value)
}
```

### 3. **Data Processing Layer** (`/src/utils`)

#### pdfExtractor.ts - OCR-Based Extraction Pipeline

**Process Flow:**
1. Load PDF using pdfjs-dist
2. For each field:
   - Render PDF page to canvas at 3x scale
   - Crop canvas to field bounding box
   - Enhance image quality (grayscale + contrast)
   - Run Tesseract OCR on cropped image
   - Clean OCR artifacts
   - Type-specific post-processing
3. Return extracted data as JSON

**Key Functions:**

- `extractTextFromPDF(pdfUrl, fields)` - Main extraction function
  - Iterates through all fields
  - Renders and crops PDF regions
  - Applies OCR and post-processing
  - Returns Record<fieldId, extractedValue>

- `enhanceImageQuality(canvas)` - Image preprocessing
  - Converts to grayscale
  - Applies contrast enhancement
  - Improves OCR accuracy

- `cleanOCRText(text, fieldType)` - Post-processing
  - Removes OCR artifacts (|, !, 0/O confusion)
  - Normalizes whitespace
  - Type-specific character filtering

### 4. **Data Layer** (`/src/data`)

#### formSchema.ts
Defines form structure with field metadata:
```typescript
interface FormField {
  id: string
  name: string
  label: string
  type: 'text' | 'number' | 'email' | 'date' | 'checkbox' | 'select' | 'textarea'
  value: string | boolean
  placeholder?: string
  required?: boolean
  boundingBox: { x, y, width, height, page }
  validation?: { min, max, pattern, message }
}
```

### 5. **Type System** (`/src/types`)

#### form.ts
- `FieldBoundingBox` - PDF coordinate mapping
- `FormField` - Individual field definition
- `FormSchema` - Complete form structure

---

## Data Flow

### 1. Application Initialization
```
App.tsx
  ├─ Load formSchema
  ├─ Render PDFViewer (left panel)
  └─ Render DynamicForm (right panel)
```

### 2. PDF Extraction Flow
```
DynamicForm.tsx (useEffect on mount)
  ├─ Call extractTextFromPDF()
  │   ├─ Load PDF with pdfjs-dist
  │   ├─ For each field:
  │   │   ├─ Render page to canvas (scale: 3x)
  │   │   ├─ Crop to field bounding box
  │   │   ├─ Enhance image quality
  │   │   ├─ Run Tesseract OCR
  │   │   ├─ Clean OCR artifacts
  │   │   └─ Type-specific processing
  │   └─ Return extracted data
  ├─ Initialize form with extracted values
  ├─ Update Zustand store
  └─ Render form with populated fields
```

### 3. User Interaction Flow
```
User focuses on form field
  ├─ DynamicForm triggers setFocusedField()
  ├─ Zustand store updates focusedFieldId
  ├─ PDFViewer subscribes to store changes
  ├─ PDFViewer highlights corresponding PDF region
  └─ Animation plays (Framer Motion)
```

### 4. Form Submission Flow
```
User submits form
  ├─ Validate all fields (Zod + custom validators)
  ├─ If valid:
  │   ├─ Collect formData from Zustand
  │   ├─ Convert to JSON
  │   └─ Send to backend/export
  └─ If invalid:
      ├─ Display field errors
      └─ Highlight invalid fields
```

---

## PDF Coordinate System

**PDF.js Coordinate System:**
- Origin: Bottom-left corner
- X-axis: Left to right
- Y-axis: Bottom to top

**Web Coordinate System:**
- Origin: Top-left corner
- X-axis: Left to right
- Y-axis: Top to bottom

**Conversion:**
```typescript
itemY = pageHeight - item.y1
```

---

## OCR Processing Pipeline

### Image Enhancement
1. Convert RGB to grayscale (ITU-R BT.601)
2. Apply contrast enhancement:
   - Dark pixels (< 128): Decrease by 30
   - Light pixels (≥ 128): Increase by 30

### Tesseract Configuration
- Language: English
- Page Segmentation Mode: SINGLE_LINE
- Confidence threshold: Varies by field type

### Post-Processing
- Replace OCR artifacts: `|` → `l`, `0` → `O`
- Normalize whitespace
- Remove invalid characters per field type
- Type-specific formatting (dates, numbers, emails)

---

## Key Features

### 1. Interactive Field Highlighting
- Real-time PDF region highlighting
- Smooth animations with Framer Motion
- Debug mode for coordinate calibration

### 2. Accurate OCR Extraction
- 3x scale rendering for better accuracy
- Image quality enhancement
- OCR artifact cleanup
- Type-specific post-processing

### 3. Form Validation
- Required field validation
- Pattern-based validation (regex)
- Min/max value validation
- Custom error messages

### 4. State Synchronization
- Zustand for centralized state
- Real-time form-PDF synchronization
- Error tracking and display

---

## File Structure
```
pdf-form-reader/
├── src/
│   ├── components/
│   │   ├── PDFViewer.tsx
│   │   ├── DynamicForm.tsx
│   │   └── ui/
│   ├── data/
│   │   └── formSchema.ts
│   ├── store/
│   │   └── formStore.ts
│   ├── types/
│   │   └── form.ts
│   ├── utils/
│   │   └── pdfExtractor.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── public/
│   └── sample-form.pdf
├── package.json
├── vite.config.ts
├── tsconfig.json
└── tailwind.config.js
```

---

## Performance Considerations

1. **PDF Rendering**: 3x scale for OCR accuracy (trade-off: slower rendering)
2. **OCR Processing**: Sequential field extraction (can be parallelized)
3. **Canvas Operations**: Efficient cropping and image manipulation
4. **State Updates**: Zustand batches updates efficiently
5. **Animations**: GPU-accelerated with Framer Motion

---

## Future Enhancements

1. **Multi-language OCR** - Support for Hindi, regional languages
2. **Parallel OCR Processing** - Extract multiple fields simultaneously
3. **ML-based Field Detection** - Auto-detect fields without manual coordinates
4. **Handwriting Recognition** - Support for handwritten forms
5. **Batch Processing** - Extract multiple PDFs
6. **Export Formats** - JSON, CSV, XML export options
7. **Field Confidence Scoring** - Display OCR confidence per field
8. **Custom Validation Rules** - User-defined validation logic

