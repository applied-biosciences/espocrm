---
title: "Bookings and Itineraries"
wiki_page_id: "nuri-bookings-itineraries"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](v10.0.11.00/README.md)
- [CHANGELOG.md](v10.0.11.00/CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](v10.0.11.00/scripts/nurivoyage/bootstrap.php)
- [branding/README.md](v10.0.11.00/branding/README.md)
- [tests/nurivoyage/stage-3-browser.md](v10.0.11.00/tests/nurivoyage/stage-3-browser.md)
- [custom/Espo/Custom/Controllers/NvBooking.php](custom/Espo/Custom/Controllers/NvBooking.php)
- [custom/Espo/Custom/Controllers/NvItinerarySegment.php](custom/Espo/Custom/Controllers/NvFlight.php)
- [custom/Espo/Custom/Controllers/NvFlight.php](custom/Espo/Custom/Controllers/NvFlight.php)
</details>

# Bookings and Itineraries

The Bookings and Itineraries module serves as the operational foundation for the NuriVoyage travel management platform. It manages the lifecycle of travel reservations, passenger manifests, and detailed multi-city travel plans. This system integrates customers, leads, and quotes into a unified operational structure to facilitate the execution of travel services.

The module allows agents to organize group or family bookings under a single billing account while maintaining individual records for every traveller. It supports complex itinerary structures including multi-city stops, inter-city transfers (air, road, or rail), and hotel accommodations mapped to specific stops.

Sources: [README.md:144-150](README.md#L144-L150), [CHANGELOG.md:120-125](CHANGELOG.md#L120-L125)

## Booking Architecture and Data Model

The booking system utilizes a hierarchical relationship model. A `Booking` record acts as the central hub, linking to a `Customer` (the billing account) and an `Enquiry`. Each booking can contain multiple `Travellers`, with one designated as the `Lead Traveller`.

### Key Entities
The following table outlines the primary entities involved in the booking process:

| Entity | Description |
| :--- | :--- |
| `NvBooking` | The primary record for a travel reservation, holding status and total price. |
| `NvTraveller` | Passenger record linked to a booking; includes passport and identity metadata. |
| `NvBookingItem` | Individual line items within a booking representing specific services. |
| `NvQuote` | The financial proposal accepted by the customer that precedes the booking. |

Sources: [README.md:152-156](README.md#L152-L156), [scripts/nurivoyage/bootstrap.php:143-155](scripts/nurivoyage/bootstrap.php#L143-L155)

### Relationship Flow
The diagram below illustrates the relationship between a customer, their booking, and the passengers involved.

```mermaid
erDiagram
    ACCOUNT ||--o{ NV_BOOKING : "billed to"
    ACCOUNT ||--o{ NV_TRAVELLER : "member of group"
    NV_BOOKING ||--o{ NV_TRAVELLER : "passenger manifest"
    NV_BOOKING ||--o{ NV_BOOKING_ITEM : "contains"
    NV_BOOKING ||--|| NV_ENQUIRY : "originates from"
    NV_BOOKING ||--|| NV_QUOTE : "finalized by"
    NV_TRAVELLER ||--o{ NV_TRAVEL_DOCUMENT : "owns"
```

The diagram shows that while the `Account` (Customer) is the billing entity, the `NvBooking` manages the specific manifest of `NvTraveller` records. Sources: [README.md:152-157](README.md#L152-L157), [CHANGELOG.md:120-130](CHANGELOG.md#L120-L130)

## Itinerary Management

Itineraries provide a granular view of the travel journey. They are structured as a series of `City Stops` (Itinerary Segments) that organize transfers and stays chronologically.

### Itinerary Components
*  **City Stops:** Expandable segments representing a stay in a specific city.
*  **Transfers:** Inter-city segments including type (Car, Bus, Plane, Train), arrival/departure dates, and costs.
*  **Hotel Stays:** Accommodations linked to individual city stops, allowing multiple hotels per city with specific check-in/out dates.
*  **Sightseeing:** Activity records linked to the itinerary with specific dates and costs.

Sources: [README.md:144-149](README.md#L144-L149), [CHANGELOG.md:103-108](CHANGELOG.md#L103-L108)

### Itinerary Data Structure
The itinerary is built top-down starting from the `NvBooking` record, which exposes relationship panels for the various segments.

```mermaid
flowchart TD
    B[NvBooking] --> S[City Stops]
    S --> H1[Hotel 1]
    S --> H2[Hotel 2]
    B --> T[Transfers]
    T --> TT{Type}
    TT --> |Air| F[NvFlight]
    TT --> |Land| TR[NvTransfer]
    B --> SS[Sightseeing]
```

The flow shows how hotels are nested within city stops, while transfers and sightseeing are managed as parallel segments of the overall booking itinerary. Sources: [README.md:147-148](README.md#L147-L148), [CHANGELOG.md:105-106](CHANGELOG.md#L105-L106)

## Group and Family Bookings

The system supports group travel by linking multiple `NvTraveller` records to a single `NvBooking` and a shared `Group Reference`.

1.  **Creation:** You create travellers directly from the **Sales → Travellers** menu or via the **Group Travellers** panel on a Customer record.
2.  **Linking:** You link a traveller to a booking by searching for their unique `Traveller Number`.
3.  **Lead Designation:** One traveller must be designated as the Lead Traveller for communication and billing reference.
4.  **Unlinking:** When you unlink a group member from a Customer, the system automatically clears their booking link and lead-traveller status for that customer's booking.

Sources: [README.md:144-146](README.md#L144-L146), [CHANGELOG.md:98-102](CHANGELOG.md#L98-L102)

## Document and Identity Verification

Every `NvTraveller` record supports the attachment of private identity documents, specifically passport photos and verification metadata.

*  **Passport Photos:** Private attachments stored in S3-compatible storage (MinIO for local development).
*  **Verification:** Metadata fields track the verification status of documents and the user who performed the verification.
*  **Access Control:** Traveller records and passport photos are restricted but readable by all named application roles, including Sales Agents and Operations.

Sources: [README.md:144](README.md#L144), [CHANGELOG.md:110-115](CHANGELOG.md#L110-L115), [scripts/nurivoyage/bootstrap.php:62-67](scripts/nurivoyage/bootstrap.php#L62-L67)

## Financial Integration

Bookings track both the `Selling Price` (customer-facing) and `Purchase Cost` (supplier-facing) via booking items.

| Field | Source | Description |
| :--- | :--- | :--- |
| `sellingPrice` | `NvBooking` | The total amount charged to the customer. |
| `purchaseCost` | `NvBookingItem` | The internal cost paid to the supplier for a specific item. |
| `supplierStatus` | `NvBooking` | Tracks the lifecycle of supplier selection and confirmation. |

Cites: [scripts/nurivoyage/bootstrap.php:154-162](scripts/nurivoyage/bootstrap.php#L154-L162), [CHANGELOG.md:85-88](CHANGELOG.md#L85-L88)

## Summary

The Bookings and Itineraries system centralizes the complex data required for travel management. By separating the billing Account from the individual Travellers and structuring journeys through City Stops and Transfers, NuriVoyage ensures that agents can manage detailed manifests and priced itineraries within a single interface. The system further secures the process by integrating private document storage for passport and identity verification.

Sources: [README.md:144-150](README.md#L144-L150), [CHANGELOG.md:135-140](CHANGELOG.md#L135-L140)
