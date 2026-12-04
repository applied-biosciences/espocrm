---
title: "Bookings and Itineraries"
wiki_page_id: "page-nuri-bookings-itineraries"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/nurivoyage/bootstrap.php](scripts/nurivoyage/bootstrap.php)
- [custom/Espo/Custom/Controllers/NvBooking.php](custom/Espo/Custom/Controllers/NvBooking.php)
- [custom/Espo/Custom/Controllers/NvItinerarySegment.php](custom/Espo/Custom/Controllers/NvItinerarySegment.php)
- [custom/Espo/Custom/Resources/metadata/entityDefs/NvBooking.json](custom/Espo/Custom/Resources/metadata/entityDefs/NvBooking.json)
- [tests/nurivoyage/stage-3-browser.md](tests/nurivoyage/stage-3-browser.md)
</details>

# Bookings and Itineraries

The Bookings and Itineraries module forms the core operational foundation of the NuriVoyage platform. It enables travel agents to manage complex multi-city travel arrangements, including passenger manifests, city-specific stops, hotel stays, transfers, and sightseeing activities.

This system links financial records like [Quotes](#nv-quote) and [Invoices](#nv-customer-invoice) to operational entities. It manages the lifecycle of a trip from initial enquiry through confirmation and execution, providing a centralized hub for all traveller-related documentation and itinerary logistics.

Sources: [README.md:104-125](README.md#L104-L125), [CHANGELOG.md:88-109](CHANGELOG.md#L88-L109)

## Booking Architecture and Data Model

The `NvBooking` entity serves as the primary container for a travel transaction. It aggregates links to the billing Customer, the Lead Traveller, and the specific travel Package or Enquiry that initiated the sale.

### Core Relationships

A Booking functions as the parent entity for several critical child components:
- **Travellers:** A manifest of all individuals on the trip, including a designated Lead Traveller.
- **Itinerary Segments:** City-by-city breakdowns of the journey.
- **Financial Items:** Links to `NvBookingItem` for cost and price tracking, as well as `NvQuote` and `NvCustomerInvoice`.

The following ER diagram illustrates the primary relationships surrounding a Booking:

```mermaid
erDiagram
    ACCOUNT ||--o{ NV_BOOKING : "billing customer"
    NV_ENQUIRY ||--|| NV_BOOKING : "originates from"
    NV_BOOKING ||--o{ NV_TRAVELLER : "passenger manifest"
    NV_BOOKING ||--o{ NV_ITINERARY_SEGMENT : "city stops"
    NV_BOOKING ||--o{ NV_BOOKING_ITEM : "priced components"
    NV_BOOKING ||--o{ NV_QUOTE : "sales options"
    NV_BOOKING ||--o{ NV_CUSTOMER_INVOICE : "billing"
```

The ER diagram shows how the `NvBooking` entity acts as a central hub for customers, travellers, and itinerary details.
Sources: [CHANGELOG.md:100-117](CHANGELOG.md#L100-L117), [scripts/nurivoyage/bootstrap.php:143-162](scripts/nurivoyage/bootstrap.php#L143-L162)

### Key Booking Fields

| Field | Description | Type |
| :--- | :--- | :--- |
| `status` | Current lifecycle state (e.g., Booking Confirmed) | Enum |
| `supplierStatus` | Status of procurement (e.g., Supplier Selected) | Enum |
| `sellingPrice` | Total price charged to the customer | Currency |
| `leadTraveller` | The primary contact person for the group | Link (NvTraveller) |
| `groupReference` | Shared identifier for family/group bookings | Varchar |

Sources: [CHANGELOG.md:104-106](CHANGELOG.md#L104-L106), [scripts/nurivoyage/bootstrap.php:150-153](scripts/nurivoyage/bootstrap.php#L150-L153)

## Itinerary Management

Itineraries are constructed using `NvItinerarySegment` records, referred to in the UI as **City Stops**. These segments allow for a granular breakdown of a trip by geographical location and time.

### City Stop Logic

Each `NvItinerarySegment` defines a stay in a specific city. The system enforces a workflow where agents add city stops sequentially to build the route.
- **Stops:** Each stop contains arrival and departure dates.
- **Transfers:** Transfers (Car, Bus, Plane, Train) are linked to the segment as the method of arrival at that city.
- **Hotels:** Multiple hotel records can be linked to a single city stop, each with its own check-in/out dates and costs.

```mermaid
flowchart TD
    Start[Create Booking] --> Seg[Add City Stop]
    Seg --> Details{Add Details}
    Details --> Hotel[Link Hotel Stays]
    Details --> Trans[Select Transfer Type]
    Details --> Sight[Add Sightseeing]
    Details --> More[Add Another City?]
    More -- Yes --> Seg
    More -- No --> End[Complete Itinerary]
```

The flowchart describes the sequential process of building an itinerary by adding city segments and their associated services.
Sources: [CHANGELOG.md:88-95](CHANGELOG.md#L88-L95), [CHANGELOG.md:108-113](CHANGELOG.md#L108-L113)

### Itinerary Components

The itinerary summarizes various operational records into a unified view for the agent:
1. **Transfers:** Includes type (e.g., Car, Bus, Plane, Train) and associated costs.
2. **Accommodation:** Priced hotel stays linked to specific city stops.
3. **Activities:** Sightseeing activities associated with a city stop and date.

Sources: [CHANGELOG.md:92-95](CHANGELOG.md#L92-L95), [CHANGELOG.md:112-113](CHANGELOG.md#L112-L113)

## Group and Traveller Manifests

The platform supports family or group bookings where one `Account` (the Customer) is responsible for billing, but multiple `NvTraveller` records are linked to the `NvBooking`.

### Group Logic
- **Lead Traveller:** One person is designated as the primary passenger.
- **Group Reference:** All members of a manifest share a `groupReference` to maintain cohesion across records.
- **Linking:** Travellers can be created directly from the Booking page or selected by their unique Traveller Number.
- **Cleanup:** Unlinking a member from a Customer record automatically removes their booking link and lead-traveller status for that customer's booking.

Sources: [CHANGELOG.md:96-101](CHANGELOG.md#L96-L101), [README.md:115-121](README.md#L115-L121)

## Access Control and Navigation

Permissions for Bookings and Itineraries are role-based to ensure data integrity and security:
- **Sales Agents:** Can create and edit bookings but are restricted from viewing purchase costs or sensitive financial fields on booking items.
- **Operations:** Can view all itinerary details but have read-only access to Customer and Contact records.
- **Finance/Management:** Have full visibility, including cost converted amounts and the ability to manage purchase orders.

Sources: [scripts/nurivoyage/bootstrap.php:79-115](scripts/nurivoyage/bootstrap.php#L79-L115), [CHANGELOG.md:120-123](CHANGELOG.md#L120-L123)

## Summary

The Bookings and Itineraries module centralizes the complex logistics of travel management within NuriVoyage. By linking travellers, multi-city segments, and priced services to a central Booking entity, the system ensures operational clarity and accurate financial tracking throughout the trip lifecycle.

Sources: [CHANGELOG.md:104-118](CHANGELOG.md#L104-L118), [README.md:115-125](README.md#L115-L125)
