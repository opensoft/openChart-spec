Status: brainstorm
Topics: openchart-clinical-delta-marley
Date: 2026-11-27

# openChart Clinical Deltas — Marley Health vs OpenEMR (Overview)

Whole-system lens over the clinical capability deltas between Marley
Health (Frappe/ERPNext health app, formerly Frappe Health) and
OpenEMR, captured from the 2026-11-27 competitive analysis. Each delta
was classified strictly administrative or clinical; clinical deltas
live in this packet, the administrative counterpart packet lives in
openPractice-spec at anchor `openpractice-admin-delta-marley`.

Prescribing-side deltas (formerly delta C2) live in OpenRx-spec at
anchor `openrx-eprescribing-delta-marley` after the 2026-11-27
product split that spun OpenRx out as the dedicated
pharmacy/prescribing product.

All deltas are unverified working claims — research notes from a survey
of upstream documentation, not staged requirements. Verify against
upstream before any document leaves `Status: brainstorm`.

## Delta inventory

| # | Delta | Lead | Doc |
|---|-------|------|-----|
| C1 | Clinical decision support rules & CQM reporting | OpenEMR | [cds-rules-cqm](openchart-clinical-delta-marley-cds-rules-cqm.md) |
| C3 | Clinical interoperability (CCDA, SMART on FHIR, Direct) | OpenEMR | [clinical-interoperability](openchart-clinical-delta-marley-clinical-interoperability.md) |
| C4 | Ophthalmology module & DICOM image viewer | OpenEMR | [ophthalmology-dicom](openchart-clinical-delta-marley-ophthalmology-dicom.md) |
| C5 | Rehabilitation & physiotherapy module | Marley | [rehab-physiotherapy](openchart-clinical-delta-marley-rehab-physiotherapy.md) |

## Pattern

OpenEMR's clinical lead is regulatory-driven maturity: certification
requirements (CCDA, eRx, CDS) that have been hardened for a decade by
US payer and government pressure. Marley's single clinical lead
(rehab) is a genuinely differentiated module that OpenEMR has never
bothered to build — a hint that focused specialty modules are where an
ecosystem product can beat incumbents on clinical depth rather than on
compliance breadth.

## Cross-references

- OpenRx packet: `openrx-eprescribing-delta-marley` — prescribing
  networks (E1) and the medication-safety boundary contract (E2).
- Administrative packet: openPractice-spec, anchor
  `openpractice-admin-delta-marley` — especially A4 (pharmacy boundary)
  and A9 (ONC certification umbrella → C1/C3).

## Primary sources

- OpenEMR feature inventory: https://open-emr.org
- Marley Health: https://marley.health and https://github.com/earthians/marley
