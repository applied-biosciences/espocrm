---
title: "Supplier Catalogue & Import"
wiki_page_id: "page-nuri-catalogue"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [custom/Espo/Custom/Controllers/NvSupplier.php](custom/Espo/Custom/Controllers/NvSupplier.php)
- [scripts/nurivoyage/import-catalogue.py](scripts/nurivoyage/import-catalogue.py)
- [custom/Espo/Custom/Resources/metadata/entityDefs/NvSupplier.json](custom/Espo/Custom/Resources/metadata/entityDefs/NvSupplier.json)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
</details>

# Supplier Catalogue & Import

The Supplier Catalogue & Import system manages reusable airline, hotel, transfer, visa, package, and activity products within the NuriVoyage platform. This module allows for the manual management of supplier contacts and the bulk loading of airline and hotel catalogue data from external CSV files. It ensures that products include essential metadata such as supplier cost, selling rates, destination, and validity dates.

Sources: [README.md:167-172](README.md#L167-L172), [CHANGELOG.md:88-92](CHANGELOG.md#L88-L92)

## Data Model: NvSupplier

The `NvSupplier` entity represents the organizations providing travel services. This entity is defined in the project's custom metadata and is integrated into the NuriVoyage operations and finance workflows.

### Entity Relationships

The `NvSupplier` entity maintains several critical links to other NuriVoyage modules to facilitate booking and procurement.

```mermaid
erDiagram
    NvSupplier ||--o{ NvBookingItem : "provides"
    NvSupplier ||--o{ NvPurchaseOrder : "receives"
    NvSupplier ||--o{ NvSupplierBill : "issues"
    NvSupplier ||--o{ NvProduct : "catalogue"
    NvSupplier {
        string name
        string emailAddress
        string supplierCategory
        string status
    }
```

The diagram above illustrates the central role of the Supplier entity in linking booking items to financial documents like Purchase Orders and Bills.
Sources: [scripts/nurivoyage/bootstrap.php:111-113](scripts/nurivoyage/bootstrap.php#L111-L113), [custom/Espo/Custom/Resources/metadata/entityDefs/NvSupplier.json](custom/Espo/Custom/Resources/metadata/entityDefs/NvSupplier.json)

### Key Fields and Attributes

| Field Name | Type | Description |
| :--- | :--- | :--- |
| `name` | varchar | The primary identifier for the supplier. |
| `emailAddress` | email | Primary contact email for bookings and portal access. |
| `supplierCategory` | enum | Categories such as Airline, Hotel, or Transfer. |
| `status` | enum | Active or Inactive status of the supplier. |

Sources: [scripts/nurivoyage/bootstrap.php:218-221](scripts/nurivoyage/bootstrap.php#L218-L221), [custom/Espo/Custom/Resources/metadata/entityDefs/NvSupplier.json](custom/Espo/Custom/Resources/metadata/entityDefs/NvSupplier.json)

## Catalogue Import Process

NuriVoyage provides a dedicated Python script for bulk loading products into the system. This script processes CSV files containing airline and hotel data, validating requirements before record creation.

### Import Workflow

The import process follows a strict validation-first logic to maintain data integrity.

```mermaid
flowchart TD
    Start[Load CSV File] --> ValidateCols{Check Columns}
    ValidateCols -- Missing --> Error[Abort Import]
    ValidateCols -- OK --> DryRun{Dry Run?}
    DryRun -- Yes --> Log[Log Proposed Changes]
    DryRun -- No --> FindSupplier[Find/Create Supplier]
    FindSupplier --> CreateProduct[Create NvProduct Record]
    CreateProduct --> Success[Finish]
```

This flowchart details the logic used by the import utility to ensure all required product data is present.
Sources: [scripts/nurivoyage/import-catalogue.py](scripts/nurivoyage/import-catalogue.py), [README.md:170-172](README.md#L170-L172)

### Import Requirements

The bulk importer requires a CSV file with specific columns. Optional columns for currency and validity periods are also supported.

*  **Required Columns:** `supplierName`, `supplierCategory`, `productName`, `productType`, `destination`, `supplierCost`, `sellingPrice`.
*  **Execution Command:** `scripts/local import-catalogue FILE.csv`.
*  **Dry Run Mode:** Enabled via `NURIVOYAGE_DRY_RUN=1` to validate the file without writing to the database.

Sources: [README.md:170-172](README.md#L170-L172), [CHANGELOG.md:91-92](CHANGELOG.md#L91-L92)

## Implementation Details

### Controller and Logic
The `NvSupplier` controller extends the base EspoCRM template for custom entities. This allows it to inherit standard CRUD behaviors while maintaining the specific `NvSupplier` namespace for NuriVoyage.

```php
namespace Espo\Custom\Controllers;

class NvSupplier extends \Espo\Core\Templates\Controllers\Base
{}
```

Sources: [custom/Espo/Custom/Controllers/NvSupplier.php:1-5](custom/Espo/Custom/Controllers/NvSupplier.php#L1-L5)

### Seed Data and Initialization
During the system bootstrap, synthetic suppliers are created to initialize the catalogue for development and testing (UAT).

```php
$supplierIds=[];
foreach (['Demo Airways','Demo Makkah Hotel','Demo Madinah Hotel','Demo Transfers','Demo Visa Services'] as $name) {
    $supplierIds[]=upsert('NvSupplier','name',$name,['emailAddress'=>'supplier@nuri.local'])->getId();
}
```

Sources: [scripts/nurivoyage/bootstrap.php:218-222](scripts/nurivoyage/bootstrap.php#L218-L222)

## Role-Based Access Control (RBAC)

Access to the Supplier Catalogue is restricted based on defined user roles. Finance and Management roles have full administrative capabilities, while Operations roles have read access to facilitate booking fulfillment.

| Role | Access Level | Scopes |
| :--- | :--- | :--- |
| **Operations** | Full | NvSupplier, NvPackage, NvProduct |
| **Finance** | Full | NvSupplier, NvPurchaseOrder, NvSupplierBill |
| **Management** | Full | All Supplier and Product scopes |

Sources: [scripts/nurivoyage/bootstrap.php:107-115](scripts/nurivoyage/bootstrap.php#L107-L115)

The Supplier Catalogue & Import module centralizes procurement data, allowing agents to select from pre-validated airline and hotel products. By utilizing the bulk import utility and strict role-based access, the system maintains a consistent pricing and supplier database across all travel bookings.
