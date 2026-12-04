---
title: "Supplier Catalogue and Import"
wiki_page_id: "nuri-catalogue-suppliers"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [custom/Espo/Custom/Controllers/NvSupplier.php](custom/Espo/Custom/Controllers/NvSupplier.php)
- [custom/Espo/Custom/Controllers/NvHotel.php](custom/Espo/Custom/Controllers/NvHotel.php)
- [scripts/nurivoyage/import-catalogue.py](scripts/nurivoyage/import-catalogue.py)
</details>

# Supplier Catalogue and Import

The Supplier Catalogue and Import system manages reusable travel products, supplier contact information, and bulk data loading for the NuriVoyage platform. It provides the foundation for procurement workflows by storing airline, hotel, transfer, visa, package, and activity products with associated costs and selling rates.

This module allows administrators to maintain a centralized repository of travel offerings and use automated scripts to ingest large volumes of catalogue data from external CSV sources.

Sources: [README.md:214-220](README.md#L214-L220), [CHANGELOG.md:79-84](CHANGELOG.md#L79-L84)

## Product Catalogue Architecture

The catalogue utilizes reusable product entities that store supplier-specific data, pricing, and validity periods. These entities integrate with the broader NuriVoyage itinerary and booking systems.

### Catalogue Entities
The system defines several key entities to structure the catalogue:
*  **NvSupplier**: Stores supplier contact details, product codes, and active status.
*  **NvProduct**: Contains reusable product data including supplier rates, selling prices, and destinations.
*  **NvHotel / NvFlight / NvTransfer**: Specific product type representations used in bookings and itineraries.

Sources: [CHANGELOG.md:79-84](CHANGELOG.md#L79-L84), [scripts/nurivoyage/bootstrap.php:231-235](scripts/nurivoyage/bootstrap.php#L231-L235)

### Entity Relationships
The following diagram illustrates how catalogue entities relate to suppliers and the booking system.

```mermaid
erDiagram
    NV_SUPPLIER ||--o{ NV_PRODUCT : "provides"
    NV_SUPPLIER ||--o{ NV_BOOKING_ITEM : "fulfills"
    NV_PRODUCT ||--o{ NV_BOOKING_ITEM : "instantiates"
    NV_BOOKING ||--o{ NV_BOOKING_ITEM : "contains"
    
    NV_SUPPLIER {
        string name
        string emailAddress
        string status
    }
    NV_PRODUCT {
        string name
        string productType
        float supplierCost
        float sellingPrice
        date validityStart
        date validityEnd
    }
```

Sources: [scripts/nurivoyage/bootstrap.php:231-255](scripts/nurivoyage/bootstrap.php#L231-L255), [CHANGELOG.md:79-84](CHANGELOG.md#L79-L84)

## Bulk Catalogue Import

The system supports bulk loading of airline and hotel catalogue rows using a Python-based import script. This utility processes CSV files and interacts with the EspoCRM API to create or update records.

### Import Procedure
You perform bulk imports using the local CLI environment:
1.  Prepare a CSV file with the required column headers.
2.  Run the command: `scripts/local import-catalogue FILE.csv`.
3.  Optional: Use `NURIVOYAGE_DRY_RUN=1` to validate data without committing changes to the database.

Sources: [README.md:214-220](README.md#L214-L220), [CHANGELOG.md:82-84](CHANGELOG.md#L82-L84)

### Data Mapping
The import script requires specific columns to correctly map CSV data to the NuriVoyage data model.

| CSV Column | Entity Field | Description |
| :--- | :--- | :--- |
| `supplierName` | NvSupplier.name | Identifies the service provider |
| `productName` | NvProduct.name | Name of the specific travel product |
| `productType` | NvProduct.type | Category (e.g., Flight, Hotel) |
| `destination` | NvProduct.destination | Geographic location of the service |
| `supplierCost` | NvProduct.supplierCost | Internal cost paid to supplier |
| `sellingPrice` | NvProduct.sellingPrice | Price offered to the customer |
| `supplierCategory` | NvSupplier.category | Classification of the supplier |

Sources: [README.md:216-218](README.md#L216-L218), [CHANGELOG.md:82-84](CHANGELOG.md#L82-L84)

### Import Logic Flow
The import script follows a structured validation and execution sequence to ensure data integrity.

```mermaid
flowchart TD
    Start[Load CSV File] --> ValidateHeaders[Check Required Columns]
    ValidateHeaders --> RowLoop{For Each Row}
    RowLoop --> CheckSupplier[Lookup Supplier]
    CheckSupplier --> |Not Found| CreateSupplier[Create New Supplier]
    CheckSupplier --> |Found| PrepareProduct[Map Product Fields]
    CreateSupplier --> PrepareProduct
    PrepareProduct --> DryRunCheck{Dry Run?}
    DryRunCheck --> |Yes| LogInfo[Log Validation Result]
    DryRunCheck --> |No| ApiPost[POST to API]
    LogInfo --> RowLoop
    ApiPost --> RowLoop
    RowLoop --> |Done| End[Print Summary]
```

Sources: [README.md:218-220](README.md#L218-L220), [scripts/nurivoyage/import-catalogue.py](scripts/nurivoyage/import-catalogue.py)

## Implementation Details

The catalogue features are implemented through custom controllers and bootstrap logic that configures the EspoCRM environment.

### Controllers
The following controllers manage the business logic for supplier and hotel entities:
*  `custom/Espo/Custom/Controllers/NvSupplier.php`: Handles API requests for supplier management.
*  `custom/Espo/Custom/Controllers/NvHotel.php`: Manages hotel-specific catalogue data.

Sources: [custom/Espo/Custom/Controllers/NvSupplier.php](custom/Espo/Custom/Controllers/NvSupplier.php), [custom/Espo/Custom/Controllers/NvHotel.php](custom/Espo/Custom/Controllers/NvHotel.php)

### Pricing and Currency
Catalogue items support multi-currency rates. The bootstrap process seeds illustrative rates for ZAR, USD, GBP, EUR, SAR, and AED. Reusable products include validity dates to ensure pricing remains current and active status to control visibility during the booking process.

Sources: [scripts/nurivoyage/bootstrap.php:38-42](scripts/nurivoyage/bootstrap.php#L38-L42), [CHANGELOG.md:80-81](CHANGELOG.md#L80-L81)

## Summary
The Supplier Catalogue and Import module provides a structured approach to managing travel products. By utilizing reusable entities and a robust CSV import utility, the platform maintains accurate pricing and supplier data essential for subsequent quoting and procurement stages.

Sources: [README.md:214-220](README.md#L214-L220), [CHANGELOG.md:79-84](CHANGELOG.md#L79-L84)
