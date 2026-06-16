# NematodeLedgr
> Soil biology compliance tracking that makes organic certifiers actually trust your data

NematodeLedgr turns raw nematode population data into an unbreakable audit trail that moves with your certification cycle. It ingests lab reports, detects anomalies before they sink your NOP inspection, and spits out exactly the PDFs that inspectors actually want to see. This is the software I built because the alternative was watching another organic farmer lose their certification over a spreadsheet.

## Features
- Parcel-level nematode population tracking with species ratio indexing across full crop rotations
- Flags 47 distinct anomaly signatures that have historically triggered failed USDA NOP audits
- Direct integration with NEMS lab report ingestion pipeline — zero manual data entry
- Auto-generates Section 205.203-compliant soil biology summaries on demand
- Certification renewal workflow engine that tracks deadlines, outstanding lab orders, and inspector correspondence. All in one place.

## Supported Integrations
Ag-Analytics, SoilVision, LabArchives, CDFA Organic Input Materials Registry, EarthOptics, Conservis, AgWorld, NutriNet API, USDA LIMS Gateway, SoilRight, FarmLogs, BioTrackr

## Architecture
NematodeLedgr is built as a set of decoupled microservices — a report ingestion worker, an anomaly detection engine, a workflow state machine, and a PDF rendering service — all communicating over a hardened internal message bus. Lab report data is stored in MongoDB because the schema flexibility lets me model species-ratio documents exactly the way soil biology demands without fighting a rigid table structure. The PDF generation pipeline runs in its own isolated container so a bad render job never touches live compliance data. I know exactly where every byte goes.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.