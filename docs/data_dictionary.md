# Freight forwarding data dictionary

This dictionary defines the operational data model for the Freight Forwarding Operations Intelligence System. It follows the nine-stage shipment path in [operations.md](operations.md) and the project purpose in [README.md](../README.md).

The model is a relational description for a later PostgreSQL database, Python processing, and Power BI reporting. It names entities, keys, fields, and relationships. It does not define tables, load scripts, measures, or dashboards.

Shipment is the central operational entity. It is the forwarder’s house file: one customer move, by ocean or air, located in one stage of the lifecycle. Quotes precede it. Bookings, containers, documents, milestones, customs filings, invoices, and exceptions attach to it. Milestone and exception records are events, so later analysis can compare cycle time, on-time performance, and exception frequency across customers, lanes, modes, and carriers.

## How to read this dictionary

Each entity section states:

- **Purpose** — why the entity exists in the operation.
- **Primary key** — the surrogate identifier a database and a Power BI relationship will use.
- **Important fields** — the business key, descriptive attributes, measures, dates, and links.
- **Field meaning** — what each field records.
- **Relationships** — how the entity connects to the others.

Field roles:

| Role | Meaning |
| --- | --- |
| Identifier | Surrogate primary key or business key used by people and documents |
| Description | A classification, name, place, or status |
| Measure | A quantity or money amount |
| Date | An operational timestamp or calendar date the operation records |
| Link | A reference to another entity |

## Shared conventions

**Keys.** Every entity has a surrogate primary key. Business keys (customer code, quote number, shipment number, booking number, container number, invoice number) are unique and are what operators see. Surrogate keys are the stable join columns. A business key can change its display form without breaking relationships.

**Stages.** `stage_code` uses the nine stages from the operational workflow.

| Code | Stage |
| --- | --- |
| 1 | Inquiry and quotation |
| 2 | Booking |
| 3 | Origin pickup and cargo receipt |
| 4 | Export documentation and origin customs |
| 5 | Main carriage |
| 6 | Arrival and destination handling |
| 7 | Import customs clearance |
| 8 | Final delivery |
| 9 | Invoicing and settlement |

**Mode.** `ocean` or `air`. Both modes use the same nine stages.

**Service type.** `fcl` (full container), `lcl` (less than container, including co-load), or `air`.

**Money.** An amount is stored with an ISO 4217 currency code. Buy amount and sell amount stay separate. This dictionary stores the recorded amounts. It does not store calculated margin or other KPIs.

**Time.** Date fields are the timestamps the operation records. Planned and actual times stay in separate fields. Estimated-arrival revisions stay as separate milestone events, each with a revision number.

**Status values.** Status fields use the controlled values named on each entity. They describe the current state of that record. History of what happened is carried by milestones and exceptions.

**Parties and places.** The billing customer is the Customer entity. Shipper, consignee, carrier, broker, importer, and vendor are names on the entity that captures them. Locations are text attributes on the quote, booking, or shipment: origin, destination, place of receipt, port or airport of loading, port or airport of discharge, and place of delivery.

**Stage 1 events.** Inquiry and quotation happen before a shipment file exists. Stage 1 dates are stored on the quote. When the customer accepts and the shipment is created, those same events are also recorded as milestones on the shipment so the house file has a complete timeline. A stage 1 exception references the quote. It also references the shipment once the file exists.

## Controlled lists

### Document types

| Value | What it records |
| --- | --- |
| `commercial_invoice` | Seller’s commercial invoice for the goods |
| `packing_list` | Piece, weight, and package detail |
| `certificate` | A required certificate (origin, inspection, or similar) |
| `house_bill` | House bill of lading or house air waybill |
| `master_bill` | Master bill of lading or master air waybill |
| `cargo_receipt` | Forwarder’s or terminal receipt for cargo actually received |
| `shipping_instructions` | Instructions submitted to the carrier |
| `verified_gross_mass` | Ocean verified-gross-mass declaration |
| `arrival_notice` | Destination arrival notice |
| `proof_of_delivery` | Proof that the consignee received the cargo |

Customer invoices and vendor cost invoices are Invoice records, not documents in this list.

### Milestone types

| Stage | Values |
| --- | --- |
| 1 | `inquiry_received`, `quotation_issued`, `quote_expiry`, `customer_decision` |
| 2 | `booking_requested`, `booking_confirmed`, `planned_cargo_ready`, `documentation_cutoff`, `cargo_cutoff`, `vgm_cutoff` |
| 3 | `pickup_scheduled`, `actual_pickup`, `cargo_received`, `cargo_receipt_issued` |
| 4 | `documents_requested`, `commercial_documents_complete`, `shipping_instructions_submitted`, `export_filing_lodged`, `export_released`, `document_cutoff` |
| 5 | `estimated_departure`, `actual_departure`, `estimated_arrival`, `actual_arrival`, `transshipment_arrival`, `transshipment_departure` |
| 6 | `arrival_notice_received`, `consignee_notified`, `cargo_available`, `last_free_day`, `destination_warehouse_receipt` |
| 7 | `entry_filed`, `duties_paid`, `exam_or_hold_started`, `exam_or_hold_cleared`, `customs_released` |
| 8 | `delivery_requested`, `delivery_appointment`, `actual_delivery`, `proof_of_delivery_received`, `empty_container_returned` |
| 9 | `cost_invoice_received`, `customer_invoice_issued`, `invoice_due`, `dispute_opened`, `dispute_resolved`, `shipment_financially_closed` |

`estimated_arrival` repeats once per revision. `transshipment_arrival` and `transshipment_departure` repeat once per transshipment point. `vgm_cutoff` and `empty_container_returned` apply to ocean shipments. `duties_paid` applies when duty or tax payment is required. `destination_warehouse_receipt` applies when cargo is deconsolidated.

### Exception types

| Stage | Values |
| --- | --- |
| 1 | `incomplete_cargo_details`, `no_serviceable_carrier`, `quote_expired_without_decision`, `accepted_after_rate_invalid` |
| 2 | `booking_rejected`, `booking_rolled`, `booking_amended_after_confirmation`, `confirmed_too_late_for_cutoff` |
| 3 | `shipper_not_ready`, `pickup_failed`, `cargo_after_cutoff`, `cargo_discrepancy`, `cargo_damaged_or_short` |
| 4 | `missing_commercial_document`, `shipping_instructions_late`, `vgm_late`, `declared_weight_mismatch`, `origin_customs_hold` |
| 5 | `rolled_missed_departure`, `missed_transshipment`, `arrival_estimate_revised`, `discharge_port_omitted`, `cargo_not_loaded` |
| 6 | `late_arrival_notice`, `cargo_not_available`, `consignee_no_response`, `unpaid_charges_block_release`, `lcl_awaiting_deconsolidation`, `free_time_exceeded` |
| 7 | `incomplete_entry_data`, `customs_exam`, `additional_documents_requested`, `permit_or_oga_block`, `duties_unpaid` |
| 8 | `consignee_closed_or_refused`, `no_appointment_slot`, `trucker_missed_appointment`, `failed_delivery_attempt`, `damage_or_shortage_at_delivery`, `late_empty_return` |
| 9 | `delivered_unbilled`, `missing_cost_invoice`, `charge_disputed`, `invoice_late_after_delivery`, `credit_required` |

## 1. Customer

### Purpose

The commercial account that requests a move and is billed for it. One customer can request many quotes and own many shipments over time.

### Primary key

`customer_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `customer_id` | Identifier | Surrogate primary key |
| `customer_code` | Identifier | Business key shown on quotes, shipment files, and invoices |
| `legal_name` | Description | Legal name of the account |
| `country_code` | Description | ISO country of the account |
| `account_status` | Description | `active` or `inactive` |
| `primary_contact_name` | Description | Main operational contact |
| `primary_contact_email` | Description | Email for that contact |

### Relationships

- One customer has many quotes.
- One customer has many shipments, as the billing customer on each shipment.
- One customer has many customer (sell) invoices.
- Shipper and consignee names on a shipment may match this customer or may be other parties. They are attributes of the shipment.

## 2. Quote

### Purpose

The priced offer returned to a customer before a shipment exists. The quote records the inquiry, the lane and cargo that were priced, the sell amount, and whether the customer accepted, declined, or let the offer expire.

### Primary key

`quote_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `quote_id` | Identifier | Surrogate primary key |
| `quote_number` | Identifier | Business key of the issued quotation |
| `customer_id` | Link | Customer that sent the inquiry |
| `inquiry_reference` | Identifier | Reference assigned when the inquiry arrived |
| `origin_location` | Description | Requested origin of the move |
| `destination_location` | Description | Requested destination of the move |
| `incoterm` | Description | Incoterm requested for the move |
| `mode` | Description | `ocean` or `air` |
| `cargo_description` | Description | What the customer asked to move |
| `pieces` | Measure | Piece count used to price the offer |
| `weight` | Measure | Weight used to price the offer |
| `weight_uom` | Description | Unit for `weight` |
| `volume` | Measure | Volume used to price the offer |
| `volume_uom` | Description | Unit for `volume` |
| `sell_amount` | Measure | Quoted sell amount |
| `currency_code` | Description | ISO currency of `sell_amount` |
| `outcome` | Description | `pending`, `accepted`, `declined`, or `expired` |
| `inquiry_received_at` | Date | When the inquiry was received |
| `quotation_issued_at` | Date | When the quotation was issued |
| `quote_expiry_at` | Date | When the quoted rate stops being valid |
| `customer_decision_at` | Date | When the customer accepted or declined. Empty while `outcome` is `pending` or `expired` without a response |

### Relationships

- Many quotes belong to one customer.
- An accepted quote creates one shipment. The shipment references the quote.
- A declined or expired quote has no shipment.
- Stage 1 exceptions reference the quote. After acceptance they also reference the new shipment.

## 3. Booking

### Purpose

The carrier space secured for a shipment. Booking turns an accepted quote into a confirmed movement: carrier, service, routing, equipment or air service, cargo-ready date, and the origin cutoffs the shipment must meet.

A booking is the carrier (or co-loader) space record. A direct full-container or direct air move has one shipment on the booking. An LCL consolidation or co-load can place several house shipments on the same booking.

### Primary key

`booking_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `booking_id` | Identifier | Surrogate primary key |
| `booking_number` | Identifier | Forwarder’s booking reference |
| `carrier_name` | Description | Carrier or co-loader that holds the space |
| `carrier_booking_number` | Identifier | Carrier’s own booking or confirmation reference |
| `service_name` | Description | Carrier service or routing product |
| `mode` | Description | `ocean` or `air` |
| `place_of_receipt` | Description | Where the carrier accepts the cargo |
| `load_port_or_airport` | Description | Port or airport of loading |
| `discharge_port_or_airport` | Description | Port or airport of discharge |
| `place_of_delivery` | Description | Where the carrier delivers |
| `planned_equipment_or_service` | Description | Planned container size and type, or the air service |
| `pieces` | Measure | Pieces booked with the carrier |
| `weight` | Measure | Weight booked with the carrier |
| `weight_uom` | Description | Unit for `weight` |
| `volume` | Measure | Volume booked with the carrier |
| `volume_uom` | Description | Unit for `volume` |
| `booking_status` | Description | `requested`, `confirmed`, `rejected`, `rolled`, or `amended` |
| `amendment_count` | Measure | How many times pieces, weight, or the ready date changed after confirmation |
| `booking_requested_at` | Date | When space was requested |
| `booking_confirmed_at` | Date | When the carrier confirmed space. Empty when `booking_status` is `requested` or `rejected` |
| `cargo_ready_at` | Date | Planned cargo-ready date |
| `documentation_cutoff_at` | Date | Documentation cutoff, when the carrier publishes one |
| `cargo_cutoff_at` | Date | Cargo cutoff, when the carrier publishes one |
| `vgm_cutoff_at` | Date | Verified-gross-mass cutoff for ocean bookings |

### Relationships

- One booking covers one or many shipments. Each shipment references at most one current booking.
- Containers used on an ocean booking reference that booking.
- Booking milestones (requested, confirmed, ready date, cutoffs) are milestone events on each shipment that uses the booking.
- A rejection, roll, post-confirmation amendment, or late confirmation is an exception on the affected shipment, optionally pointing at this booking.

## 4. Shipment

### Purpose

The central operational entity. A shipment is one house file: the accepted customer move, from booking through financial close. It answers where the work sits in the nine stages, who it is for, what cargo was booked and received, and whether billing is complete.

Ocean and air shipments share this entity. Mode and service type distinguish them. Current stage is the operational position. Milestones are the dated events that moved the shipment into and through that stage. Exceptions are the open or resolved problems on the file.

### Primary key

`shipment_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `shipment_id` | Identifier | Surrogate primary key and the hub key for every operational relationship |
| `shipment_number` | Identifier | Business key of the house file |
| `customer_id` | Link | Billing customer |
| `quote_id` | Link | Accepted quote that created this shipment |
| `booking_id` | Link | Current carrier booking. Empty only while space has not yet been requested |
| `mode` | Description | `ocean` or `air` |
| `service_type` | Description | `fcl`, `lcl`, or `air` |
| `incoterm` | Description | Incoterm on the live file |
| `current_stage` | Description | Stage code 1–9. The latest operational position of the file |
| `shipment_status` | Description | `in_progress`, `delivered`, or `financially_closed` |
| `shipper_name` | Description | Party handing over the cargo at origin |
| `consignee_name` | Description | Party receiving the cargo at destination |
| `origin_location` | Description | Commercial origin of the move |
| `destination_location` | Description | Commercial destination of the move |
| `cargo_description` | Description | Cargo as carried on the file |
| `booked_pieces` | Measure | Pieces confirmed on the booking |
| `booked_weight` | Measure | Weight confirmed on the booking |
| `booked_volume` | Measure | Volume confirmed on the booking |
| `received_pieces` | Measure | Pieces actually received |
| `received_weight` | Measure | Weight actually received |
| `received_volume` | Measure | Volume actually received |
| `weight_uom` | Description | Unit for the weight fields |
| `volume_uom` | Description | Unit for the volume fields |
| `cargo_condition` | Description | Visible condition at receipt, such as sound, damaged, or short |
| `planned_delivery_at` | Date | Delivery commitment used later for on-time delivery |
| `financial_close_status` | Description | `open`, `blocked`, or `closed`. `blocked` means expected charges are still missing or a dispute is unresolved |

### Relationships

Shipment is the parent of the operational record.

- Many shipments belong to one customer.
- One shipment comes from one accepted quote.
- Many shipments can share one booking. A direct shipment is the only house file on its booking.
- A shipment links to zero, one, or many containers through the shipment–container relationship. Air shipments have none.
- One shipment has many documents.
- One shipment has many milestones.
- One shipment has zero, one, or two customs filings in the usual case (export and import), and more if a filing is replaced.
- One shipment has many invoices (vendor cost invoices and the customer invoice).
- One shipment has many exceptions.
- Stage 1 milestones on the shipment repeat the dates already stored on the quote.

Booked cargo and received cargo both sit on the shipment so a discrepancy is visible on the file. The difference itself is not stored as a calculated field.

## 5. Container

### Purpose

An ocean container (or other equipment unit) used to carry cargo. It records the equipment number, seal, verified gross mass, last free day, and empty return. Air shipments do not use this entity.

A full-container shipment uses one or more containers that belong to that shipment. An LCL shipment shares a container with other house shipments on the same booking.

### Primary key

`container_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `container_id` | Identifier | Surrogate primary key |
| `container_number` | Identifier | Equipment number |
| `booking_id` | Link | Ocean booking that moves this equipment |
| `equipment_size_type` | Description | Size and type, such as a 40-foot high cube |
| `seal_number` | Description | Seal recorded when a full container is received |
| `verified_gross_mass` | Measure | Verified gross mass submitted for the container |
| `weight_uom` | Description | Unit for `verified_gross_mass` |
| `last_free_day` | Date | Last day before destination storage or detention exposure starts |
| `empty_return_location` | Description | Where the empty must be returned |
| `empty_returned_at` | Date | When the empty was returned |

### Shipment–container relationship

Container and shipment are many-to-many. The link is part of this entity’s relationships, not a separate core entity. Each link has:

| Field | Role | Meaning |
| --- | --- | --- |
| `shipment_id` | Link | House shipment loaded in the container |
| `container_id` | Link | Container |
| `link_role` | Description | `primary` when the container is dedicated to the shipment (FCL). `shared` when the shipment is one of several LCL houses in the container |

### Relationships

- One container belongs to one booking.
- One container links to one shipment when `link_role` is `primary`, and to many shipments when `link_role` is `shared`.
- Empty-return and last-free-day milestones on a shipment point at the container when the event is about that equipment.
- A late empty return or free-time breach is an exception on the shipment, optionally pointing at the container.

## 6. Document

### Purpose

A required or issued document on the shipment file, and the status of that document. The set covers commercial papers, the house and master transport documents, shipping instructions, verified gross mass, the cargo receipt, the arrival notice, and proof of delivery.

The document record answers whether a paper is requested, received, complete, missing, submitted, or issued, and why it is missing when it is blocking the file.

### Primary key

`document_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `document_id` | Identifier | Surrogate primary key |
| `shipment_id` | Link | Shipment the document belongs to |
| `document_type` | Description | One value from the document-type list |
| `document_number` | Identifier | Number printed on the document, including house and master transport-document numbers |
| `document_status` | Description | `requested`, `received`, `complete`, `missing`, `submitted`, or `issued` |
| `stage_code` | Description | Stage that requires the document |
| `requested_at` | Date | When the document was requested |
| `received_at` | Date | When a complete copy was received. Empty while the document is `requested` or `missing` |
| `missing_reason` | Description | Why the document is missing or incomplete. Empty when the document is complete |

House and master transport documents are two document rows (`house_bill` and `master_bill`), each with its own number and status.

### Relationships

- Many documents belong to one shipment.
- A missing-document exception references the document.
- Customs filings use the commercial documents, and the link is through the shared shipment.
- The customer billing invoice is an Invoice, not a document row.

## 7. Milestone

### Purpose

One recorded operational event on the shipment timeline. Milestones are how the file moves through the nine stages: inquiry dates, booking confirmation, cargo receipt, export release, departure and arrival, destination availability, customs release, delivery, and financial close.

Keeping each date as an event supports later cycle time and on-time measures. Planned time and actual time stay on the same event. A revised estimated arrival is a new `estimated_arrival` milestone with the next revision number, so the count and size of revisions can be read from the events.

### Primary key

`milestone_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `milestone_id` | Identifier | Surrogate primary key |
| `shipment_id` | Link | Shipment whose timeline contains the event. Required for stages 2–9. For stage 1, set when the accepted quote has a shipment |
| `quote_id` | Link | Quote for a stage 1 milestone. Empty for stages 2–9 |
| `stage_code` | Description | Stage the event belongs to |
| `milestone_type` | Description | One value from the milestone-type list for that stage |
| `planned_at` | Date | Planned or estimated time for the event |
| `actual_at` | Date | Time the event actually happened. Empty while the event is still planned |
| `recorded_at` | Date | When the operation wrote the milestone |
| `revision_number` | Measure | Revision sequence. `1` for the original estimate. Higher for each later `estimated_arrival` |
| `location_name` | Description | Place of the event when it is not the shipment’s origin or destination, including a transshipment point |
| `movement_reference` | Description | Vessel and voyage, or flight, for a main-carriage event |
| `booking_id` | Link | Booking, when the event is a booking or cutoff milestone |
| `container_id` | Link | Container, when the event is about that equipment |
| `document_id` | Link | Document, when the event is about that document |
| `customs_id` | Link | Customs filing, when the event is an export or import customs milestone |
| `invoice_id` | Link | Invoice, when the event is a billing milestone |

### Relationships

- Many milestones belong to one shipment.
- A stage 1 milestone also belongs to one quote.
- Optional links point at the booking, container, document, customs filing, or invoice the event is about.
- An exception may point at the milestone that revealed it, such as an arrival revision or a missed cutoff.
- `current_stage` on the shipment is the stage of the latest milestone that has an `actual_at`. The dictionary stores both the event and the current position so a report can filter the file without reconstructing the timeline.

## 8. Customs

### Purpose

One customs filing for a shipment. Export and import are separate records, distinguished by direction. The record holds the filing reference, who filed, duty and tax status, any exam or hold, and whether customs has released the cargo.

### Primary key

`customs_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `customs_id` | Identifier | Surrogate primary key |
| `shipment_id` | Link | Shipment being filed |
| `direction` | Description | `export` or `import` |
| `filing_reference` | Identifier | Export filing reference, or the import entry or declaration number |
| `importer_name` | Description | Importer of record on an import filing. Empty for export |
| `broker_name` | Description | Broker or office that lodged the filing |
| `release_status` | Description | `not_filed`, `lodged`, `held`, `exam`, or `released` |
| `duty_tax_status` | Description | `not_applicable`, `unpaid`, or `paid` |
| `hold_type` | Description | Exam, document query, or other-government-agency hold. Empty when there is no hold |
| `hold_reason` | Description | Why customs or another agency is holding the shipment |
| `filed_at` | Date | When the export filing or import entry was lodged |
| `duties_paid_at` | Date | When duties and taxes were paid. Empty when `duty_tax_status` is `not_applicable` |
| `hold_started_at` | Date | When an exam or hold started |
| `hold_cleared_at` | Date | When that exam or hold was cleared |
| `released_at` | Date | When customs released the shipment |

### Relationships

- Many customs filings belong to one shipment. The usual file has one `export` row and one `import` row.
- Filing, hold, and release dates are also milestones on the shipment and point back to this customs record.
- An origin hold, exam, missing entry data, permit block, or unpaid-duty block is an exception on the shipment and points at this customs record.
- Commercial documents used to prepare the filing remain Document records on the same shipment.

## 9. Invoice

### Purpose

A billing document on the shipment. A vendor cost invoice records buy charges from a carrier or other vendor. A customer invoice records the sell charges billed to the customer. Together they support the billing close: expected charges present, invoice issued, dispute or credit recorded, and the job financially closed.

Charge lines belong to the invoice. They are documented here so buy amount, sell amount, charge type, and currency have a clear grain. They are not a separate core entity.

### Primary key

`invoice_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `invoice_id` | Identifier | Surrogate primary key |
| `invoice_number` | Identifier | Business key printed on the invoice |
| `shipment_id` | Link | Shipment being billed or costed |
| `customer_id` | Link | Billing customer. Required when `invoice_role` is `customer_sell`. Empty on a vendor cost invoice |
| `invoice_role` | Description | `vendor_cost` or `customer_sell` |
| `vendor_name` | Description | Carrier or vendor that issued a cost invoice. Empty on a customer invoice |
| `invoice_status` | Description | `expected`, `received`, `issued`, `disputed`, `credited`, or `settled` |
| `currency_code` | Description | ISO currency of `invoice_amount` |
| `invoice_amount` | Measure | Total amount of the invoice in `currency_code` |
| `credit_amount` | Measure | Credit issued against this invoice. Zero when no credit is required |
| `dispute_reason` | Description | Why the customer challenged a charge. Empty when the invoice is not disputed |
| `received_at` | Date | When a vendor cost invoice was received |
| `issued_at` | Date | When the customer invoice was issued |
| `due_at` | Date | When payment is due |
| `dispute_opened_at` | Date | When a dispute was opened |
| `dispute_resolved_at` | Date | When the dispute was resolved |

`received_at` is used for vendor cost invoices. `issued_at` is used for customer invoices.

### Charge lines

Each line is one charge on one invoice.

| Field | Role | Meaning |
| --- | --- | --- |
| `charge_line_id` | Identifier | Surrogate key of the line |
| `invoice_id` | Link | Invoice that owns the line |
| `charge_type` | Description | Kind of charge, such as ocean freight, air freight, origin handling, destination handling, or duty |
| `buy_amount` | Measure | Buy amount for this charge type. Populated on a `vendor_cost` invoice |
| `sell_amount` | Measure | Sell amount for this charge type. Populated on a `customer_sell` invoice |
| `currency_code` | Description | ISO currency of the amounts on the line |

A cost line carries the buy amount. The matching customer line carries the sell amount for the same `charge_type`. Margin is a later calculation across those lines on the shipment. It is not stored here.

### Relationships

- Many invoices belong to one shipment.
- A customer invoice belongs to one customer, the same billing customer as the shipment.
- Billing milestones (cost invoice received, customer invoice issued, due, dispute opened, dispute resolved) point at the invoice.
- A missing cost invoice, a dispute, a late invoice, or a required credit is an exception on the shipment and points at the invoice.
- When every expected cost invoice is in and disputes are resolved, the shipment’s `financial_close_status` becomes `closed`. The close itself is the `shipment_financially_closed` milestone.

## 10. Exception

### Purpose

A first-class operational problem on a shipment. Exceptions are events, not notes. They cover the failures named in the workflow: incomplete quote data, booking rejection or roll, cargo discrepancy, missing documents, origin and import holds, missed departure, free-time breach, failed delivery, unbilled work, and invoice disputes.

An exception stays open until the operation resolves it. Open exceptions are how a later dashboard shows which shipments need attention.

### Primary key

`exception_id`

### Important fields

| Field | Role | Meaning |
| --- | --- | --- |
| `exception_id` | Identifier | Surrogate primary key |
| `shipment_id` | Link | Shipment the exception affects. Required for stages 2–9. For stage 1, set once the quote has been accepted and the shipment exists |
| `quote_id` | Link | Quote for a stage 1 exception. Empty for stages 2–9 |
| `stage_code` | Description | Stage in which the exception opened |
| `exception_type` | Description | One value from the exception-type list for that stage |
| `exception_status` | Description | `open` or `resolved` |
| `opened_at` | Date | When the exception was recorded |
| `resolved_at` | Date | When it was cleared. Empty while `exception_status` is `open` |
| `reason` | Description | Free-text detail: the missing paper, the hold reason, the failed-delivery cause, or the dispute |
| `booking_id` | Link | Booking involved, when the exception is about space, a roll, or a cutoff |
| `container_id` | Link | Container involved, when the exception is about equipment, free time, or empty return |
| `document_id` | Link | Document involved, when the exception is a missing or late document |
| `customs_id` | Link | Customs filing involved, when the exception is a hold, exam, or unpaid duty |
| `invoice_id` | Link | Invoice involved, when the exception is a billing dispute, credit, or missing cost |
| `milestone_id` | Link | Milestone that surfaced the exception, such as a missed cutoff or a revised arrival |

### Relationships

- Many exceptions belong to one shipment.
- A stage 1 exception belongs to one quote and, after acceptance, to the shipment created from that quote.
- Optional links point at the booking, container, document, customs filing, invoice, or milestone the problem is about.
- Resolving an exception does not delete it. `exception_status` becomes `resolved` and `resolved_at` is set, so frequency and duration remain available for later analysis.

## Relationship summary

```text
Customer 1 ──── * Quote
Customer 1 ──── * Shipment
Quote    1 ──── 0..1 Shipment          (only an accepted quote)
Booking  1 ──── * Shipment             (direct move or consolidation)
Shipment * ──── * Container            (through the shipment–container link)
Shipment 1 ──── * Document
Shipment 1 ──── * Milestone
Shipment 1 ──── * Customs
Shipment 1 ──── * Invoice 1 ──── * Charge line
Shipment 1 ──── * Exception
```

Supporting links, all optional except where a section above says otherwise:

- Milestone and Exception point at Quote for stage 1.
- Milestone and Exception may point at Booking, Container, Document, Customs, or Invoice.
- Exception may point at the Milestone that surfaced it.
- Container points at Booking.
- Customer Invoice points at Customer.

Shipment is the grain of the operational file. Milestone and Exception are the event grains. Quote is the pre-shipment grain. Invoice and its charge lines are the billing grain. Those grains are what a later PostgreSQL schema, Python process, and Power BI model can implement without changing this dictionary.
