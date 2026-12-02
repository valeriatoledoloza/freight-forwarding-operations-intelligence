# Freight Forwarding Operations Intelligence System

A portfolio project that models freight forwarding operations and turns shipment activity into operational intelligence.

## Project purpose

Build a technology and business-intelligence system for freight forwarding operations. Later stages will generate a realistic operational dataset, store it in PostgreSQL, process and analyze it with Python, expose selected results through a FastAPI service, and present performance and exceptions in Power BI.

The system is meant to show how a forwarder can see a shipment from first booking through final delivery, measure how work actually moves, and spot the exceptions that need attention.

## Problem being addressed

Freight forwarding work is spread across bookings, documents, carrier milestones, customs events, and customer updates. Teams often track that activity in email, spreadsheets, and separate carrier or customs portals.

That fragmentation makes it hard to answer basic operating questions with one consistent view:

- Where is each shipment in its lifecycle?
- Which shipments are delayed, missing documents, or held?
- How long do origin handling, main carriage, customs, and delivery actually take?
- How often do shipments meet the planned delivery commitment?

This project will organize those questions around one operational dataset and a small set of measures, instead of leaving them in disconnected files.

## Planned technology stack

- **Python** for data generation, processing, and analytics
- **PostgreSQL** for the operational database
- **FastAPI** for a small read-oriented API
- **Power BI** for the operations dashboard
- **Git and GitHub** for version control and project history

No packages are installed in this step. [requirements.txt](requirements.txt) only lists the Python libraries planned for later work.

## Operational lifecycle

The dataset and later analysis will follow a standard forwarding lifecycle. A shipment can be ocean or air; the stages below are the shared operating path.

1. **Inquiry and quotation.** The customer requests a move. The forwarder prices the lane, mode, and service.
2. **Booking.** The customer accepts. The forwarder creates the shipment and books space with the carrier.
3. **Origin pickup and cargo receipt.** Cargo is collected or received at the warehouse, CFS, or terminal, and the receipt milestone is recorded.
4. **Export documentation and origin customs.** Commercial documents, the transport document, and any export filing are prepared and lodged.
5. **Main carriage.** The shipment moves by ocean or air from origin to destination.
6. **Arrival and destination handling.** The forwarder receives arrival notice, checks documents, and prepares destination handling.
7. **Import customs clearance.** The entry is filed, duties and inspections are resolved, and customs releases the cargo.
8. **Final delivery.** Cargo is delivered to the consignee and proof of delivery is captured.
9. **Invoicing and settlement.** Charges are invoiced and the job is closed financially.

Exceptions can appear at any stage: missed cutoffs, document gaps, carrier delays, customs holds, and failed delivery appointments. Later analytics will treat those exceptions as first-class operational events, not as notes buried in a file.

## High-level project structure

```text
data/raw/                 Source and generated inputs, unchanged
data/processed/           Cleaned tables ready for loading or analysis
database/                 Future PostgreSQL schema and load scripts
docs/images/              Diagrams and screenshots
src/data_generation/      Future synthetic operational data
src/data_processing/      Future cleaning and transformation
src/analytics/            Future operational measures and exception logic
src/api/                  Future FastAPI application
tests/                    Future tests
dashboard/                Future Power BI dashboard files
```

## Current project status

Initial structure only.

- Folder layout and starter files are in place.
- No synthetic data has been created.
- No SQL schema or load scripts exist yet.
- The FastAPI application has not been started.
- The Power BI dashboard has not been started.
- Python dependencies are listed only. Nothing has been installed.
