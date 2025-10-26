# PDF Form Reader - JSON Schema Documentation

## Overview
This document describes the JSON schemas used throughout the application for form definitions, extracted data, and API communication.

---

## 1. FormSchema (Form Definition)

**Purpose:** Defines the structure of a form with all fields and metadata

```json
{
  "title": "Bank Account Application Form",
  "description": "Complete this form to open a new bank account",
  "fields": [
    {
      "id": "cifId",
      "name": "cifId",
      "label": "CIF ID",
      "type": "text",
      "value": "CIF123456",
      "placeholder": "Enter CIF ID",
      "required": true,
      "boundingBox": {
        "x": 110,
        "y": 190,
        "width": 200,
        "height": 25,
        "page": 1
      },
      "validation": {
        "pattern": "^[A-Z0-9]+$",
        "message": "CIF ID should only contain uppercase letters and numbers"
      }
    }
  ]
}
```

### FormSchema Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `title` | string | Yes | Form title |
| `description` | string | Yes | Form description |
| `fields` | FormField[] | Yes | Array of form fields |

---

## 2. FormField (Individual Field Definition)

**Purpose:** Defines a single form field with all metadata

```json
{
  "id": "emailId",
  "name": "emailId",
  "label": "Email ID",
  "type": "email",
  "value": "john.doe@example.com",
  "placeholder": "Enter your email ID",
  "required": true,
  "boundingBox": {
    "x": 221,
    "y": 396,
    "width": 180,
    "height": 20,
    "page": 1
  },
  "validation": {
    "pattern": "^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$",
    "message": "Please enter a valid email ID"
  }
}
```

### FormField Properties

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `id` | string | Yes | Unique field identifier |
| `name` | string | Yes | HTML name attribute |
| `label` | string | Yes | Display label |
| `type` | string | Yes | Field type (text, email, number, date, checkbox, select, textarea) |
| `value` | string \| boolean | Yes | Current/default value |
| `placeholder` | string | No | Input placeholder text |
| `required` | boolean | No | Is field required? |
| `options` | string[] | No | Options for select fields |
| `boundingBox` | FieldBoundingBox | Yes | PDF coordinates |
| `validation` | ValidationRule | No | Custom validation rules |

### Field Types

```typescript
type FieldType = 
  | 'text'      // Plain text input
  | 'email'     // Email input
  | 'number'    // Numeric input
  | 'date'      // Date input (YYYY-MM-DD)
  | 'checkbox'  // Boolean checkbox
  | 'select'    // Dropdown selection
  | 'textarea'  // Multi-line text
```

---

## 3. FieldBoundingBox (PDF Coordinates)

**Purpose:** Defines the location of a field in the PDF

```json
{
  "x": 221,
  "y": 396,
  "width": 180,
  "height": 20,
  "page": 1
}
```

### FieldBoundingBox Properties

| Property | Type | Description |
|----------|------|-------------|
| `x` | number | Left position (pixels from left edge) |
| `y` | number | Top position (pixels from top edge) |
| `width` | number | Field width (pixels) |
| `height` | number | Field height (pixels) |
| `page` | number | PDF page number (1-indexed) |

### Coordinate System
- **Origin:** Top-left corner of PDF page
- **X-axis:** Left to right (0 = left edge)
- **Y-axis:** Top to bottom (0 = top edge)
- **Units:** Pixels at 72 DPI

---

## 4. ValidationRule (Field Validation)

**Purpose:** Defines validation rules for a field

```json
{
  "min": 5,
  "max": 20,
  "pattern": "^[a-zA-Z0-9]+$",
  "message": "Field must contain 5-20 alphanumeric characters"
}
```

### ValidationRule Properties

| Property | Type | Description |
|----------|------|-------------|
| `min` | number | Minimum value (for numbers) or length (for strings) |
| `max` | number | Maximum value (for numbers) or length (for strings) |
| `pattern` | string | Regex pattern for validation |
| `message` | string | Custom error message |

### Validation Examples

```json
// Email validation
{
  "pattern": "^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$",
  "message": "Please enter a valid email"
}

// PAN number validation
{
  "pattern": "^[A-Z]{5}[0-9]{4}[A-Z]{1}$",
  "message": "Please enter a valid PAN number (e.g., ABCDE1234F)"
}

// Phone number validation
{
  "pattern": "^[+]?[0-9\\s-]+$",
  "message": "Please enter a valid phone number"
}

// Numeric range validation
{
  "min": 0,
  "max": 100,
  "message": "Value must be between 0 and 100"
}
```

---

## 5. Extracted Form Data (Output JSON)

**Purpose:** Contains extracted values from PDF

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

### Data Types

| Type | Example | Description |
|------|---------|-------------|
| string | "John Doe" | Text values |
| number | 12345 | Numeric values |
| boolean | true | Checkbox values |
| date | "1990-05-15" | ISO 8601 format |
| null | null | Missing/unextracted values |

---

## 6. OCR Result (Internal)

**Purpose:** Result from Tesseract OCR engine

```json
{
  "data": {
    "text": "extracted text",
    "confidence": 95.5,
    "lines": [
      {
        "text": "line 1",
        "confidence": 96.2
      }
    ]
  },
  "status": "success"
}
```

### OCR Result Properties

| Property | Type | Description |
|----------|------|-------------|
| `data.text` | string | Extracted text |
| `data.confidence` | number | Confidence score (0-100) |
| `data.lines` | Line[] | Individual line results |
| `status` | string | "success" or "error" |

---

## 7. Form Store State (Zustand)

**Purpose:** Application state managed by Zustand

```json
{
  "formData": {
    "cifId": "CIF123456",
    "fullName": "John Michael Doe",
    "emailId": "john.doe@example.com"
  },
  "focusedFieldId": "emailId",
  "errors": {
    "emailId": "Please enter a valid email"
  }
}
```

### Form Store Properties

| Property | Type | Description |
|----------|------|-------------|
| `formData` | Record<string, any> | Current field values |
| `focusedFieldId` | string \| null | Currently focused field |
| `errors` | Record<string, string> | Validation errors |

---

## 8. API Request/Response (Backend Integration)

### Submit Form Request

```json
{
  "formId": "bank-account-form",
  "timestamp": "2024-10-26T12:30:00Z",
  "source": "pdf-extraction",
  "data": {
    "cifId": "CIF123456",
    "fullName": "John Michael Doe",
    "primaryAccountId": "ACC123456789",
    "emailId": "john.doe@example.com",
    "dateOfBirth": "1990-05-15",
    "panNumber": "ABCDE1234F",
    "mobileNumber": "+1-555-123-4567",
    "internetBankingRequired": true,
    "postOffice": "delhi gpo"
  },
  "metadata": {
    "extractionMethod": "tesseract-ocr",
    "confidence": 92.5,
    "processingTime": 15000
  }
}
```

### Submit Form Response

```json
{
  "success": true,
  "message": "Form submitted successfully",
  "formId": "FORM-2024-001",
  "timestamp": "2024-10-26T12:30:05Z",
  "data": {
    "cifId": "CIF123456",
    "fullName": "John Michael Doe",
    "status": "pending-verification"
  }
}
```

---

## 9. Export Formats

### JSON Export

```json
{
  "form": {
    "title": "Bank Account Application Form",
    "description": "Complete this form to open a new bank account",
    "extractedAt": "2024-10-26T12:30:00Z"
  },
  "data": {
    "cifId": "CIF123456",
    "fullName": "John Michael Doe"
  }
}
```

### CSV Export

```csv
Field ID,Field Label,Extracted Value,Confidence,Type
cifId,CIF ID,CIF123456,98.5,text
fullName,Full Name,John Michael Doe,96.2,text
emailId,Email ID,john.doe@example.com,94.1,email
dateOfBirth,Date of Birth,1990-05-15,92.3,date
```

### XML Export

```xml
<?xml version="1.0" encoding="UTF-8"?>
<form>
  <title>Bank Account Application Form</title>
  <extractedAt>2024-10-26T12:30:00Z</extractedAt>
  <fields>
    <field>
      <id>cifId</id>
      <label>CIF ID</label>
      <value>CIF123456</value>
      <confidence>98.5</confidence>
      <type>text</type>
    </field>
  </fields>
</form>
```

---

## 10. Error Response

```json
{
  "success": false,
  "error": {
    "code": "EXTRACTION_FAILED",
    "message": "Failed to extract form data",
    "details": {
      "field": "emailId",
      "reason": "Low OCR confidence (45%)"
    }
  },
  "timestamp": "2024-10-26T12:30:00Z"
}
```

---

## TypeScript Type Definitions

```typescript
// Form Schema
interface FormSchema {
  title: string;
  description: string;
  fields: FormField[];
}

// Individual Field
interface FormField {
  id: string;
  name: string;
  label: string;
  type: 'text' | 'email' | 'number' | 'date' | 'checkbox' | 'select' | 'textarea';
  value: string | boolean;
  placeholder?: string;
  required?: boolean;
  options?: string[];
  boundingBox: FieldBoundingBox;
  validation?: ValidationRule;
}

// Bounding Box
interface FieldBoundingBox {
  x: number;
  y: number;
  width: number;
  height: number;
  page: number;
}

// Validation Rules
interface ValidationRule {
  min?: number;
  max?: number;
  pattern?: string;
  message?: string;
}

// Extracted Data
type ExtractedFormData = Record<string, string | boolean | null>;

// Form Store
interface FormStore {
  formData: Record<string, string | boolean>;
  focusedFieldId: string | null;
  errors: Record<string, string>;
}
```

---

## JSON Schema Validation

### Using Zod

```typescript
import { z } from 'zod';

const FormFieldSchema = z.object({
  id: z.string(),
  name: z.string(),
  label: z.string(),
  type: z.enum(['text', 'email', 'number', 'date', 'checkbox']),
  value: z.union([z.string(), z.boolean()]),
  boundingBox: z.object({
    x: z.number(),
    y: z.number(),
    width: z.number(),
    height: z.number(),
    page: z.number()
  })
});

const FormSchemaValidator = z.object({
  title: z.string(),
  description: z.string(),
  fields: z.array(FormFieldSchema)
});

// Validate
const result = FormSchemaValidator.safeParse(formData);
```

---

## Best Practices

1. **Always include field IDs** - Use consistent, unique identifiers
2. **Validate bounding boxes** - Ensure coordinates are within PDF bounds
3. **Handle null values** - Extraction may fail for some fields
4. **Include metadata** - Track extraction method and confidence
5. **Use ISO 8601 dates** - Standard format: YYYY-MM-DD
6. **Normalize phone numbers** - Store in consistent format
7. **Validate emails** - Use proper email validation regex
8. **Document custom fields** - Add comments for non-standard fields

