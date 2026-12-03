# Freight forwarding operational workflow

This document defines the operating path for a shipment in the Freight Forwarding Operations Intelligence System. A shipment may move by ocean or air. Both modes follow the same nine stages. Later data, measures, and dashboards should use this workflow so every shipment can be located, timed, and checked for exceptions from one consistent view.

The sections below are an operational definition, not a system design. Dates are milestones the operation records. KPIs are candidates for later analysis. None of them are calculated in this step.

## 1. Inquiry and quotation

### Purpose

Capture the customer's request to move cargo and return a priced offer before a shipment exists.

### Main operational activities

- Receive the inquiry and confirm the customer, lane, and requested service.
- Clarify cargo details, incoterm, and whether the move is ocean or air.
- Select a serviceable routing and price the offer.
- Issue the quotation and record whether the customer accepts, declines, or lets it expire.

### Key data captured

- Customer and inquiry reference
- Origin, destination, incoterm, and mode
- Cargo description, pieces, weight, and volume
- Quoted sell amount, currency, and quote validity
- Outcome: accepted, declined, or expired

### Important dates/milestones

- Inquiry received
- Quotation issued
- Quote expiry
- Customer decision

### Potential operational exceptions

- Cargo details are incomplete, so the quote cannot be priced.
- No serviceable carrier option exists for the lane or ready date.
- The quote expires before the customer responds.
- The customer accepts after the quoted rate is no longer valid.

### KPIs that could later be analyzed

- Inquiry-to-quote cycle time
- Quote win rate
- Share of inquiries missing required cargo data
- Share of quotes that expire without a decision

## 2. Booking

### Purpose

Turn an accepted quote into a shipment and secure space with the carrier.

### Main operational activities

- Confirm the customer's acceptance and create the shipment file.
- Book space with the carrier or co-loader.
- Record the booking confirmation and the carrier references.
- Set the planned cargo-ready date and the origin cutoffs that the shipment must meet.

### Key data captured

- Shipment and customer references
- Carrier, service, and booking number
- Place of receipt, port or airport of loading, port or airport of discharge, and place of delivery
- Planned equipment or air service, pieces, weight, and volume
- Cargo-ready date and the applicable cutoff dates

### Important dates/milestones

- Booking requested
- Booking confirmed
- Planned cargo-ready date
- Documentation, cargo, and verified-gross-mass cutoffs, where they apply

### Potential operational exceptions

- The carrier rejects the booking or offers no space.
- The booking is rolled to a later sailing or flight before cargo is received.
- The customer changes pieces, weight, or ready date after confirmation.
- The confirmed booking leaves insufficient time to meet the origin cutoff.

### KPIs that could later be analyzed

- Booking-request-to-confirmation cycle time
- Booking rejection rate
- Share of bookings amended after confirmation
- Share of bookings confirmed too late for the planned departure

## 3. Origin pickup and cargo receipt

### Purpose

Place the cargo in the forwarder's or carrier's origin custody and record what was actually received.

### Main operational activities

- Arrange pickup or confirm that the shipper will deliver the cargo.
- Receive the cargo at the warehouse, container freight station, or terminal.
- Check piece count, weight, volume, and visible condition against the booking.
- Issue the cargo receipt.

### Key data captured

- Pickup and receipt locations
- Actual pieces, weight, volume, and condition
- Equipment number and seal, when a full container is received
- Cargo-receipt reference
- Difference between booked cargo and received cargo

### Important dates/milestones

- Pickup scheduled
- Actual pickup
- Cargo received
- Cargo receipt issued

### Potential operational exceptions

- The shipper is not ready or the pickup fails.
- Cargo arrives after the cargo cutoff.
- Piece count, weight, or volume does not match the booking.
- Cargo is received damaged or short.

### KPIs that could later be analyzed

- Pickup on-time rate
- Failed-pickup rate
- Time from cargo received to receipt issued
- Cargo-discrepancy rate
- Origin dwell from receipt to handover

## 4. Export documentation and origin customs

### Purpose

Make the shipment ready to leave the origin country, both on documents and with the required export filing.

### Main operational activities

- Collect the commercial invoice, packing list, and any required certificates.
- Prepare the house transport document and align it with the master bill.
- Submit shipping instructions and, for ocean freight, the verified gross mass.
- Lodge the export filing and resolve any origin-customs response before cutoff.

### Key data captured

- Document set and the status of each required document
- House and master transport-document numbers
- Shipping-instruction and verified-gross-mass status
- Export filing reference and release status
- Reason for any missing document or origin hold

### Important dates/milestones

- Documents requested from the shipper
- Commercial documents received complete
- Shipping instructions submitted
- Export filing lodged
- Export released
- Document cutoff

### Potential operational exceptions

- The commercial invoice, packing list, or a required certificate is missing.
- Shipping instructions or the verified gross mass arrive after cutoff.
- Declared weight does not match the cargo receipt.
- Origin customs holds the shipment or requests a correction.

### KPIs that could later be analyzed

- Document-completeness rate before cutoff
- Shipping-instruction on-time rate
- Time from complete documents to export release
- Share of shipments with an origin-document or export-customs exception

## 5. Main carriage

### Purpose

Move the cargo from the origin port or airport to the destination port or airport on the confirmed carrier movement.

### Main operational activities

- Confirm that the cargo departed on the planned vessel, voyage, or flight.
- Track transshipment connections when the routing includes them.
- Record changes to the estimated time of arrival.
- Confirm arrival at the destination gateway.

### Key data captured

- Mode, carrier, and movement reference (vessel and voyage, or flight)
- Load port or airport, discharge port or airport, and any transshipment point
- Planned and actual departure and arrival
- Count and size of estimated-arrival revisions
- Loaded or not-loaded status

### Important dates/milestones

- Estimated time of departure
- Actual time of departure
- Estimated time of arrival, including each revision
- Actual time of arrival
- Transshipment arrival and departure, when used

### Potential operational exceptions

- The shipment is rolled and misses the planned departure.
- A transshipment connection is missed.
- The carrier revises the arrival estimate or omits the discharge port.
- The cargo is not loaded as booked.

### KPIs that could later be analyzed

- On-time departure against the confirmed booking
- On-time arrival against the original estimated arrival
- Actual transit time compared with the planned transit time
- Number of arrival-estimate revisions per shipment
- Roll rate

## 6. Arrival and destination handling

### Purpose

Take control of the arrived shipment and prepare it for customs clearance and delivery.

### Main operational activities

- Receive the arrival notice and confirm the cargo is on the manifest.
- Notify the consignee and confirm the documents required for release.
- Confirm when the cargo or container becomes available.
- Watch last free day and storage so destination delay is visible before charges accumulate.

### Key data captured

- Arrival-notice reference and consignee notification
- Terminal, warehouse, or cargo-availability status
- House and master release status
- Last free day and whether storage has started
- Outstanding arrival document or payment block

### Important dates/milestones

- Arrival notice received
- Consignee notified
- Cargo available
- Last free day
- Destination warehouse receipt, when cargo is deconsolidated

### Potential operational exceptions

- The arrival notice is late or the cargo is not available after arrival.
- The consignee does not respond with delivery or customs instructions.
- Freight or charges remain unpaid, so the transport document is not released.
- Less-than-container-load cargo is waiting on deconsolidation.
- The shipment passes the last free day and starts storage.

### KPIs that could later be analyzed

- Time from arrival notice to consignee notification
- Time from actual arrival to cargo availability
- Free-time breach rate
- Share of arrived shipments blocked for documents or unpaid charges

## 7. Import customs clearance

### Purpose

File the import entry and obtain customs release so the cargo can be delivered.

### Main operational activities

- Prepare and file the import entry from the commercial documents.
- Arrange duty and tax payment when payment is required.
- Respond to a customs exam or a request for more information.
- Record the hold, the release, and the reason for any delay.

### Key data captured

- Entry or declaration reference
- Importer and broker
- Duty and tax status
- Exam or hold type and reason
- Customs release status

### Important dates/milestones

- Entry filed
- Duties and taxes paid, when required
- Exam or hold started
- Exam or hold cleared
- Customs released

### Potential operational exceptions

- Importer, classification, or value information is incomplete.
- Customs examines the cargo or requests additional documents.
- A permit or other government agency requirement blocks release.
- Duties are unpaid, so release cannot be completed.

### KPIs that could later be analyzed

- Time from entry filed to customs release
- Time from actual arrival to customs release
- Exam rate and hold rate
- Hold duration
- First-time release rate, with no exam or document query

## 8. Final delivery

### Purpose

Deliver the released cargo to the consignee and capture proof that delivery happened.

### Main operational activities

- Book the delivery appointment and dispatch the truck.
- Deliver the cargo and collect proof of delivery.
- Record a failed attempt and book the next attempt.
- For ocean full-container loads, arrange the empty-container return before detention starts.

### Key data captured

- Delivery location and appointment
- Trucker and dispatch reference
- Proof-of-delivery reference and delivery condition
- Number of delivery attempts and the reason for any failure
- Empty-return location and detention exposure, when a container must be returned

### Important dates/milestones

- Delivery requested
- Delivery appointment
- Actual delivery
- Proof of delivery received
- Empty container returned

### Potential operational exceptions

- The consignee is closed, refuses the cargo, or has no appointment slot.
- The trucker misses the appointment.
- Delivery is attempted and fails, so the cargo returns or waits.
- Damage or shortage is found at delivery.
- The empty container is returned late and incurs detention.

### KPIs that could later be analyzed

- On-time delivery against the promised delivery date
- Time from cargo released to actual delivery
- Failed-delivery rate
- Time from delivery to proof of delivery captured
- Detention rate on returned containers

## 9. Invoicing and settlement

### Purpose

Bill the completed work and close the shipment financially once the expected charges are known.

### Main operational activities

- Collect the buy charges from carriers and vendors and the sell charges agreed with the customer.
- Check that expected charges are present before the invoice is issued.
- Issue the customer invoice.
- Record a dispute or credit and close the job when billing is complete.

### Key data captured

- Charge type, buy amount, sell amount, and currency
- Customer invoice number and status
- Dispute reason and credit amount, when a bill is challenged
- Financial close status
- Whether expected charges are still missing

### Important dates/milestones

- Cost invoice received
- Customer invoice issued
- Invoice due
- Dispute opened and resolved
- Shipment financially closed

### Potential operational exceptions

- Delivered work remains unbilled.
- A carrier or vendor cost invoice is missing, so the job cannot be closed.
- The customer disputes a charge.
- The invoice is issued long after delivery.
- A credit is required because the billed amount does not match the agreed rate.

### KPIs that could later be analyzed

- Time from actual delivery to customer invoice
- Count of delivered shipments still unbilled
- Invoice dispute rate
- Time from delivery to financial close
- Buy-to-sell margin per shipment

## How the stages support later analysis

Each stage answers the same operating questions: where the shipment is, which date slipped, which exception is open, and how long the handoff took. A later dataset should record stage milestones and exceptions as events, so cycle time, on-time performance, and exception frequency can be compared across customers, lanes, modes, and carriers.
