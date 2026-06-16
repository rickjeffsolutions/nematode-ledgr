# CHANGELOG

All notable changes to NematodeLedgr are noted here. I try to keep this up to date but no promises.

---

## [2.4.1] - 2026-05-30

- Hotfix for the PDF export regression that was mangling the species ratio tables on multi-parcel summaries (#441) — sorry about that, caught it within a day but still
- Fixed an edge case where bacterivore/fungivore ratio calculations would silently divide by zero if a lab report came in with no fungivore count (apparently some labs just omit that column entirely)
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Added support for ingesting lab reports from Earthfort and Soil Food Web Inc. in addition to the existing Ward Labs parser — this was the most-requested feature by a lot and took longer than expected because their column headers are not consistent between report versions (#892)
- Cert renewal workflow now surfaces a "risk score" per parcel based on population trend deltas over the trailing 3 seasons; the threshold values are configurable in settings but the defaults should be sensible for most NOP audit contexts
- Reworked the anomaly flagging logic so it stops crying wolf on healthy population swings during cover crop turnover periods (#1337)
- Performance improvements

---

## [2.3.2] - 2026-01-28

- The USDA NOP inspector PDF template was updated to match the revised summary format that started showing up in audits late last year — if you're still on 2.3.1 and have an audit before you can update, the old format still passes but inspectors have mentioned the new one is preferred
- Fixed parcel boundary data not persisting correctly after a session timeout

---

## [2.3.0] - 2025-08-14

- Initial release of the soil health index dashboard — aggregates nematode trophic group ratios, enrichment index, and structure index into a single view per parcel instead of making you flip between three separate screens
- Organic cert renewal deadlines can now be tracked inside the app with configurable reminder windows; syncs with the parcel registry so you always know which fields are coming up for re-inspection
- Improved how the app handles malformed or incomplete lab report uploads instead of just throwing a generic parse error and giving up