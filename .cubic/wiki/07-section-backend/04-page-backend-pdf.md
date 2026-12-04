---
title: "PDF Generation and Printing"
wiki_page_id: "page-backend-pdf"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [application/Espo/Tools/Pdf/Service.php](application/Espo/Tools/Pdf/Service.php)
- [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php)
- [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php)
- [application/Espo/EntryPoints/Pdf.php](application/Espo/EntryPoints/Pdf.php)
- [application/Espo/Tools/Pdf/TemplateWrapper.php](application/Espo/Tools/Pdf/TemplateWrapper.php)
- [application/Espo/Tools/Pdf/Builder.php](application/Espo/Tools/Pdf/Builder.php)
- [application/Espo/Tools/Pdf/Template.php](application/Espo/Tools/Pdf/Template.php)
- [application/Espo/Resources/i18n/en_US/Template.json](application/Espo/Resources/i18n/en_US/Template.json)
</details>

# PDF Generation and Printing

The PDF Generation and Printing system converts CRM record data into PDF documents using configurable templates. It utilizes the Dompdf engine to render HTML markup, allowing users to generate documents like quotations, invoices, and travel documents directly from the user interface.

This system manages template configuration, data mapping via placeholders, font handling, and document styling. It supports standard paper formats like A4 and custom dimensions, providing options for headers, footers, and page numbering.

Sources: [application/Espo/Tools/Pdf/Service.php](application/Espo/Tools/Pdf/Service.php), [branding/pdf/README.md](branding/pdf/README.md)

## Architecture and Workflow

The system follows a structured pipeline where a user request triggers a service that orchestrates data loading, template wrapping, and PDF rendering.

```mermaid
flowchart TD
    A[EntryPoints/Pdf] -->|Calls| B[Tools/Pdf/Service]
    B -->|Fetches| C[Template Entity]
    B -->|Fetches| D[Target Entity]
    B -->|Initializes| E[Tools/Pdf/Builder]
    E -->|Creates| F[PrinterController]
    F -->|Renders| G[Dompdf Engine]
    G -->|Outputs| H[Result/Stream]
    H -->|Returns| A
```

The diagram shows the high-level flow from an API request to the final PDF stream.
Sources: [application/Espo/EntryPoints/Pdf.php:40-62](application/Espo/EntryPoints/Pdf.php#L40-L62), [application/Espo/Tools/Pdf/Service.php:83-125](application/Espo/Tools/Pdf/Service.php#L83-L125)

### Entry Point
The `Espo\EntryPoints\Pdf` class serves as the primary gateway for PDF generation requests. It validates the presence of `entityId`, `entityType`, and `templateId` in the query parameters. If validation passes, it invokes the `Service` to generate the PDF and configures the HTTP response with appropriate headers (e.g., `Content-Type: application/pdf` and `Content-Disposition: inline`).
Sources: [application/Espo/EntryPoints/Pdf.php:40-77](application/Espo/EntryPoints/Pdf.php#L40-L77)

### Core Service
`Espo\Tools\Pdf\Service` orchestrates the generation process. It performs the following actions:
1.  **Validation**: Ensures both the record and template exist and are active.
2.  **ACL Checks**: Verifies that the requesting user has read access to both the entity and the template.
3.  **Data Loading**: Uses `DataLoaderManager` to fetch additional fields required for the document.
4.  **Engine Selection**: Defaults to the `Dompdf` engine unless otherwise configured.
5.  **Filename Composition**: Sanitizes and prepares the output filename based on template placeholders.
Sources: [application/Espo/Tools/Pdf/Service.php:83-130](application/Espo/Tools/Pdf/Service.php#L83-L130)

## PDF Templates

Templates define the layout and appearance of the generated PDF. They are stored as entities and accessed through the `Template` interface.

### Template Configuration Fields
| Field | Description |
| :--- | :--- |
| `body` | The main HTML content of the template. |
| `pageOrientation` | Portrait or Landscape. |
| `pageFormat` | Paper size (e.g., A4 or Custom). |
| `fontFace` | The font family used for text rendering. |
| `margins` | Top, Bottom, Left, and Right spacing in mm. |
| `printHeader/Footer` | Boolean flags to toggle headers and footers. |
| `filename` | Placeholder-supported string for the output file. |

Sources: [application/Espo/Resources/i18n/en_US/Template.json:2-24](application/Espo/Resources/i18n/en_US/Template.json#L2-L24), [application/Espo/Tools/Pdf/Template.php:33-75](application/Espo/Tools/Pdf/Template.php#L33-L75)

### Placeholders and Tags
The system uses the `TemplateRenderer` to resolve variables within the HTML.
*  **Placeholders**: Common placeholders include `{{today}}`, `{{now}}`, and entity-specific fields like `{{name}}`.
*  **Special Tags**:
  *  `x-if`: Conditional rendering of elements.
  *  `iterate`: Looping through collections of data (e.g., line items).
  *  `{pageNumber}`: Used in footers to display the current page.
  *  `<br pagebreak="true">`: Triggers a manual page break.

Sources: [application/Espo/Resources/i18n/en_US/Template.json:48-63](application/Espo/Resources/i18n/en_US/Template.json#L48-L63), [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php:175-176](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php#L175-L176)

## Rendering Engine: Dompdf

The system integrates Dompdf to transform HTML and CSS into PDF documents.

### Initialization and Font Mapping
`DompdfInitializer` configures the rendering options. It sets the default font (typically "DejaVu Sans") and manages font caches in `data/cache/application/dompdf`. 

To ensure compatibility, particularly for PDF/A compliance, the system maps standard CSS fonts to open-source analogues:
*  `helvetica` / `sans-serif` -> `DejaVu Sans`
*  `courier` / `monospace` -> `DejaVu Sans Mono`
*  `times` / `serif` -> `DejaVu Serif`

Sources: [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php:41-80](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php#L41-L80), [application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php:100-112](application/Espo/Tools/Pdf/Dompdf/DompdfInitializer.php#L100-L112)

### HTML Composition
`HtmlComposer` generates the final HTML structure sent to the engine. It injects CSS for margins, font sizes, and fixed positioning for headers and footers.

```mermaid
sequenceDiagram
    participant S as Service
    participant C as HtmlComposer
    participant R as TemplateRenderer
    S->>C: composeHead(template, entity)
    C-->>S: <head> and <style> block
    S->>C: composeHeaderFooter(template, entity)
    C->>R: renderTemplate(header/footer)
    R-->>C: Rendered HTML
    C-->>S: <header> and <footer> tags
    S->>C: composeMain(template, entity)
    C->>R: renderTemplate(body)
    R-->>C: Rendered body
    C-->>S: <main> content
```

The sequence illustrates how different parts of the PDF document are assembled.
Sources: [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php:51-160](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php#L51-L160)

### Advanced Content Rendering
The `HtmlComposer` handles specialized content types:
*  **Barcodes**: Supports multiple types including CODE128, EAN13, and UPC via `BarcodeGeneratorSVG`.
*  **QR Codes**: Renders QR codes as SVG images embedded in the document.
*  **Images**: Resolves inline attachments and base64 encoded images.

Sources: [application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php:178-250](application/Espo/Tools/Pdf/Dompdf/HtmlComposer.php#L178-L250)

## Summary

The PDF Generation system provides a flexible framework for document creation within the CRM. By separating template logic (`TemplateWrapper`), document assembly (`HtmlComposer`), and rendering configuration (`DompdfInitializer`), the system allows for highly customized outputs. It enforces security through ACL checks and ensures consistent rendering across different entity types such as Quotes, Invoices, and Purchase Orders.

Sources: [application/Espo/Tools/Pdf/Service.php](application/Espo/Tools/Pdf/Service.php), [scripts/nurivoyage/bootstrap.php:218-235](scripts/nurivoyage/bootstrap.php#L218-L235)
