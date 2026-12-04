---
title: "PDF Generation and Printing"
wiki_page_id: "backend-pdf-printing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Tools/Pdf/Service.php](application/Espo/Tools/Pdf/Service.php)
- [application/Espo/EntryPoints/Pdf.php](application/Espo/EntryPoints/Pdf.php)
- [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php)
- [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php)
- [application/Espo/Tools/Pdf/Template.php](application/Espo/Tools/Pdf/Template.php)
- [application/Espo/Tools/Pdf/TemplateWrapper.php](application/Espo/Tools/Pdf/TemplateWrapper.php)
- [application/Espo/Tools/Pdf/Builder.php](application/Espo/Tools/Pdf/Builder.php)
- [client/custom/branding/pdf/invoice.html](client/custom/branding/pdf/invoice.html)
</details>

# PDF Generation and Printing

The PDF Generation and Printing system converts EspoCRM entity data into portable document format (PDF) files using HTML templates. It provides a standardized framework for generating business documents such as invoices, quotations, and travel documents by merging record attributes with predefined layouts.

The system utilizes the **Dompdf** engine as the default renderer to transform styled HTML markup into PDF streams. It manages template configuration, security access controls, and dynamic placeholder replacement to ensure accurate document output based on the specific entity type and user permissions.

Sources: [application/Espo/Tools/Pdf/Service.php:44-53](application/Espo/Tools/Pdf/Service.php#L44-L53), [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php:44-55](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php#L44-L55)

## Architecture and Data Flow

The PDF generation process follows a structured pipeline starting from an EntryPoint request and concluding with a binary stream delivered to the user's browser.

### Generation Sequence
The following diagram illustrates the lifecycle of a PDF generation request:

```mermaid
sequenceDiagram
    participant U as User Interface
    participant E as EntryPoint (Pdf.php)
    participant S as Pdf\Service
    participant DL as DataLoaderManager
    participant B as Pdf\Builder
    participant P as PrinterController
    participant D as Dompdf Engine

    U->>E: GET ?entryPoint=pdf&entityId=...
    E->>S: generate(entityType, entityId, templateId)
    S->>S: Validate ACL & Template Status
    S->>DL: load(entity, params)
    DL-->>S: Data Object
    S->>B: setTemplate() & setEngine()
    B->>P: build()
    P->>D: printEntity(entity, data)
    D-->>P: PDF String
    P-->>S: Contents Object
    S-->>E: Result (Contents + Filename)
    E-->>U: HTTP Response (application/pdf)
```

Sources: [application/Espo/EntryPoints/Pdf.php:51-78](application/Espo/EntryPoints/Pdf.php#L51-L78), [application/Espo/Tools/Pdf/Service.php:68-115](application/Espo/Tools/Pdf/Service.php#L68-L115)

### Core Components
The system is divided into service-layer logic, template management, and engine-specific implementations.

| Component | Responsibility |
| :--- | :--- |
| `Pdf\Service` | Orchestrates the generation process, checks ACLs, and prepares filenames. |
| `Pdf\EntryPoint` | Handles HTTP requests, sets response headers, and streams the PDF result. |
| `Pdf\Template` | Interface defining the structure of a PDF layout (margins, format, orientation). |
| `DompdfInitializer` | Configures the Dompdf engine, including fonts, paper size, and cache directories. |
| `HtmlComposer` | Renders HTML fragments (header, footer, main body) and replaces tags. |

Sources: [application/Espo/Tools/Pdf/Service.php](application/Espo/Tools/Pdf/Service.php), [application/Espo/EntryPoints/Pdf.php](application/Espo/EntryPoints/Pdf.php), [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php)

## Template Configuration

PDF templates define the visual structure and metadata of the generated document. They are represented by the `Template` interface and implemented via `TemplateWrapper` for entity-based templates.

### Layout Properties
Templates include specific fields to control the PDF canvas:
*  **Margins:** Defined in millimeters (mm) for top, bottom, left, and right.
*  **Orientation:** Supports "Portrait" or "Landscape".
*  **Format:** Standard formats (e.g., "A4") or "Custom" with specific width and height.
*  **Fonts:** Configurable font face; defaults to "DejaVu Sans" if not specified.

Sources: [application/Espo/Tools/Pdf/Template.php:32-72](application/Espo/Tools/Pdf/Template.php#L32-L72), [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php:48-49](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php#L48-L49)

### Placeholder Replacement
The `Service` and `HtmlComposer` replace dynamic placeholders with entity data.
1.  **Filename Placeholders:** `Service` replaces `{{attribute}}` and `{{today}}` in the template's filename field.
2.  **HTML Body Placeholders:** `HtmlComposer` uses the `TemplateRenderer` to resolve complex placeholders, including conditional tags (`x-if`) and loops (`iterate`).
3.  **Special Tags:** `{pageNumber}` is converted to a `<span class="page-number">` which is then populated by a CSS counter.

Sources: [application/Espo/Tools/Pdf/Service.php:123-154](application/Espo/Tools/Pdf/Service.php#L123-L154), [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php:104-125](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php#L104-L125), [application/Espo/Resources/i18n/en_US/Template.json:44-56](application/Espo/Resources/i18n/en_US/Template.json#L44-L56)

## Security and Validation

The system enforces strict access control through the `Acl` component before generating any document.

*  **Entity Read Access:** The system verifies the user has permission to read the specific record.
*  **Template Status:** Only "Active" templates are allowed for generation.
*  **Template Scope:** The system validates that the template's target entity type matches the requested entity.
*  **Attribute Masking:** If ACL is applied, forbidden attributes are excluded from filename placeholder replacement.

Sources: [application/Espo/Tools/Pdf/Service.php:87-109](application/Espo/Tools/Pdf/Service.php#L87-L109), [application/Espo/Tools/Pdf/Service.php:135-141](application/Espo/Tools/Pdf/Service.php#L135-L141)

## Rendering Engine (Dompdf)

The Dompdf implementation handles the conversion of HTML and CSS into PDF binary data.

### Initialization and Font Mapping
`DompdfInitializer` maps standard CSS fonts to open-source analogues to ensure consistent rendering across different environments, especially when **PDF/A** is enabled.

```mermaid
classDiagram
    class DompdfInitializer {
        -defaultFontFace: string
        -standardFontMapping: array
        +initialize(Template, Params) Dompdf
        -mapFonts(Dompdf, isPdfA, dir)
    }
    class HtmlComposer {
        +composeHead(Template, Entity) string
        +composeHeaderFooter(Template, Entity, Params, Data) string
        +composeMain(Template, Entity, Params, Data) string
        -composeBarcode(array) string
    }
    DompdfInitializer ..> HtmlComposer : "Provides Configured Engine"
```

Sources: [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php:48-77](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php#L48-L77), [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php:46-51](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php#L46-L51)

### Extended HTML Support
The `HtmlComposer` provides custom handling for non-standard PDF elements:
*  **Page Breaks:** Converts `<br pagebreak="true">` to `<div style="page-break-after: always;">`.
*  **Barcodes:** Supports various types (CODE128, EAN13, etc.) and QR codes via specific tag callbacks.
*  **Images:** Resolves inline attachments and base64 encoded images.

Sources: [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php:155-240](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php#L155-L240)

## API Endpoint Reference

The PDF generation feature is exposed via a system EntryPoint.

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `entryPoint` | string | Yes | Must be set to `pdf`. |
| `entityId` | string | Yes | The unique ID of the record to print. |
| `entityType` | string | Yes | The scope name (e.g., `Account`, `NvQuote`). |
| `templateId` | string | Yes | The ID of the PDF template to use. |

Sources: [application/Espo/EntryPoints/Pdf.php:51-53](application/Espo/EntryPoints/Pdf.php#L51-L53)

The PDF Generation and Printing system provides a robust mechanism for document production. By separating layout (templates), data orchestration (Service), and rendering (Dompdf), the system allows for highly customizable document output while maintaining security and performance standards within the CRM.
