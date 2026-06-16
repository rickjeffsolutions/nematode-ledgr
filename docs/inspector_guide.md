# NematodeLedgr — Inspector Reference Guide
**For USDA NOP Certifying Agents and Third-Party Inspectors**
*Last updated: sometime in April 2025 (I'll put a real date when we stop changing things every week)*

---

## Overview

This guide explains how to read the PDF summary exports from NematodeLedgr and interpret the population dashboards. If you're a certifying agent doing an on-site visit and the grower hands you a printed NematodeLedgr report, this tells you what you're looking at.

If something in the report doesn't make sense, ask the grower to pull up the web dashboard — the PDFs truncate a lot of the longitudinal data that's actually useful. We're working on fixing that. (TODO: ask Renata about the PDF pagination issue, it's been broken since #441 was "closed" and it definitely wasn't fixed)

---

## Report Structure

A standard NematodeLedgr PDF export has four sections:

### 1. Cover Page

The cover page will show:

- **Operation Name** and NOP certificate number (if the grower entered it — not everyone does, don't blame us)
- **Report period** — this is the date range the data covers, NOT the date the PDF was generated. These can be very different.
- **Field IDs** included in this report. One report can cover multiple fields. If a field is missing, the grower may have excluded it on export or it was added to the system after the last sync.
- **Lab partner** — which soil testing lab submitted the nematode counts. Currently supported: Ward Labs, Earthfort, Regen Ag Lab, and three others that Dmitri added in March that I haven't fully tested yet.

> ⚠️ **Important**: The report generation timestamp in the footer is UTC. If you're in a timezone that matters for compliance windows, convert accordingly. I know, I know. It's on the roadmap.

---

### 2. Population Summary Table

This is the main table. Each row is one sample event. Columns are:

| Column | What it means |
|---|---|
| Sample ID | Internal ID, format `NL-{fieldID}-{YYYYMMDD}-{seq}`. The seq resets per field per day so `NL-F03-20240815-001` and `NL-F03-20240815-002` are two samples from the same field on the same day. |
| Depth (cm) | Sampling depth. Most labs default to 0-15cm. If this shows something weird like 0-30, that was probably a manual entry. |
| Beneficial : Parasitic Ratio | This is the big one — see section below. |
| Fungivore % | Percentage of total nematode population that are fungivores. Higher = better fungal decomposition pathway activity. |
| Bacterivore % | Same idea for bacterial pathway. |
| Plant Parasitic Index (PPI) | Ferris et al. methodology. Lower is better. Below 30 is good. Above 100 is a conversation starter. |
| Enrichment Index (EI) | Also Ferris. Above 50 generally indicates a system responding well to organic inputs. |
| Maturity Index (MI) | Stability indicator. Higher = more stable food web. Low MI in isolation isn't necessarily bad — young systems or recently disturbed soils will show this. |
| Flag | See flags section. |

---

### 3. Understanding the Beneficial : Parasitic Ratio

Okay this is the part where I need to write more but it's 2am and I'm tired. Basics:

The ratio compares beneficial nematodes (fungivores, bacterivores, omnivores, predators) to plant-parasitic nematodes. A ratio above 3:1 is what we consider baseline healthy. Below 1:1 is a red flag. Between 1:1 and 3:1 is the gray zone that most operations actually live in and it doesn't automatically mean anything is wrong.

**For NOP compliance purposes**: NematodeLedgr is not making compliance determinations. We are presenting data. The threshold at which a soil biology indicator becomes relevant to an NOP inspection is still a gray area in the regulations and varies by certifier. We've had conversations with CCOF and Oregon Tilth about this. No hay consensus todavía.

The trend over time matters more than any single reading. If you see the ratio declining across three consecutive seasons, that's meaningful. If you see one anomalous low reading surrounded by healthy ones, it could be a sampling artifact, a localized disturbance, or the grower hit that corner of the field with something. Look at the timeline chart in the dashboard.

---

### 4. Reading the Dashboard (Web Interface)

If you have dashboard access (growers can grant inspector read-only access via Settings → Access → Inspector Portal), the main view shows:

**Top bar**: Field selector, date range picker, lab filter. Make sure the date range covers the full certification period you care about.

**Main chart**: Population indices over time. The colored bands are:
- Green band = EI above 50 AND PPI below 30
- Yellow band = one of those conditions not met
- Red band = PPI above 100 OR ratio below 1:1
- Gray = insufficient data for that period (less than 2 samples in a 90-day window)

There's a known rendering bug where the bands don't display correctly in Safari. Use Chrome or Firefox. I'm sorry. CR-2291 is open.

**Sample Event drill-down**: Click any point on the chart to see the raw lab data, the photo of the sample collection (if the grower uploaded one), and the chain of custody document if the lab provided one.

**Export options**: Bottom right. You can export what you're seeing as a fresh PDF or as CSV. The CSV includes columns that aren't in the PDF — particularly the raw genus-level counts if the lab provided them, which is actually the most useful thing for serious evaluation. The PDF is a summary document.

---

### 5. Flags Reference

Flags appear in the last column of the population summary table. Multiple flags can appear on one row, separated by commas.

| Flag | Meaning |
|---|---|
| `LAB_VERIFIED` | Lab submitted data directly via API integration. Chain of custody is intact. |
| `MANUAL_ENTRY` | Grower or operator entered this data by hand. Treat with appropriate skepticism, same as any self-reported data. |
| `OUTLIER_AUTO` | Our system flagged this as a statistical outlier relative to this field's history. It might be correct. It might be a data entry error. It's flagged so you notice it. |
| `DEPTH_MISMATCH` | Sample depth doesn't match the field's standard protocol. Could be intentional (deep sample for a specific reason) or an entry error. |
| `LAB_RERUN` | Lab reran the sample. The displayed values are from the rerun. Original values accessible in sample detail view. |
| `PERIOD_GAP` | There's a gap of more than 120 days before this sample where no data exists for this field. Gap is noted, not penalized. |
| `CERT_WINDOW` | This sample falls within a certification period that's been marked in the system. Just a visual indicator. |

---

### 6. Common Questions We Get From Inspectors

**"The grower's ratio looks good but I don't trust the data source."**

That's a valid concern and we can't resolve it for you. What we can tell you is whether the lab submitted directly (LAB_VERIFIED) or whether it was entered manually. If it's manual, you're evaluating the grower's recordkeeping honesty, which is your job anyway. We just show the numbers.

**"Why are some fields missing several months of data?"**

Gaps happen. Growers get busy. Labs have processing delays — Earthfort had a backlog in late 2023 that caused a lot of operators to have gaps they couldn't explain. PERIOD_GAP flag will mark these but the system doesn't penalize or interpret them.

**"The PDF dates don't match what the grower told me verbally."**

The PDF shows when the data was collected, not when it was entered into our system. Sometimes growers batch-enter old lab results. The entry date is visible in the sample detail view on the dashboard. If there's a discrepancy that concerns you, that's worth discussing with the grower.

**"I can't log into the inspector portal."**

The grower has to grant you access. We don't manage inspector credentials centrally. If the grower granted access and it's still not working, have them email support@nematodeledgr.com. Verónica handles support and she's usually responsive within a day or two.

---

### 7. Known Limitations (being honest here)

- Genus-level identification accuracy depends entirely on the lab. We display what labs give us. Some labs do full genus ID, some give you functional group counts only. The dashboard handles both but the detail level varies.

- We currently don't support soil type normalization. A sandy loam and a clay loam are going to have very different baseline populations and we're not adjusting for that. This is a known gap. 아직 구현 안 됨, sorry.

- The Maturity Index calculation follows Bongers 1990 with the cp-value table updated to the 2004 revision. If you're using a different cp table, numbers will differ. This is documented in the methodology appendix (PDF page 2, or the `/methodology` page on the web).

- Historical data before a grower's account creation date cannot be imported retroactively in bulk. They can enter it manually, sample by sample. It's annoying. JIRA-8827 is the bulk import ticket and it has been "in progress" for four months.

---

### 8. Contact and Support

For technical issues with the platform: support@nematodeledgr.com

For questions about how to interpret soil biology data in the context of NOP regulations: honestly, talk to your certifier's technical staff, not us. We're software people. We are not making agronomic recommendations.

For pressing issues during an active inspection where the platform is behaving wrong: there's an emergency contact in the grower's account under Settings → Support → Urgent. It goes to my phone. Please only use it if it's genuinely urgent, I have a toddler.

---

*NematodeLedgr v2.3 — this doc applies to report format v2.x. If you're looking at a report that says v1.x in the footer, some column names are different. See legacy doc in /docs/legacy/ (TODO: actually write that doc before v1 reports start showing up in inspections, which will happen this fall)*