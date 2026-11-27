Status: brainstorm
Topics: openchart-clinical-delta-marley
Date: 2026-11-27

# Clinical Deltas Synthesis — Combined Read for openChart

Recombination of the clinical deltas into themes that shape openChart
scope and sequencing. Prescribing-side synthesis lives in OpenRx-spec
(`openrx-eprescribing-delta-marley`); the themes below assume the
split is in force.

## Theme 1 — Interoperability is the foundation, not a feature

C3 (CCDA, SMART on FHIR, Direct) undergirds both C1 (CDS inputs need
standardized data) and OpenRx's E1 (prescribing data is
FHIR-formalized). openChart's data model should be FHIR-shaped from
day one — FHIR-first internally, not as an export adapter bolted on
later. Marley's FHIR-influenced design without conformance tooling
shows the half-way result: principled but unverifiable.

## Theme 2 — CDS is safety-critical content, buy-not-build

C1 depends on external knowledge vendors (drug-interaction libraries,
eCQM measures). Building the interactions engine greenfield is
liability without payoff. The openChart contribution is the rules
framework, alert UX, and the versioned safety contract that OpenRx
(E2) and openPractice dispensing both consume. Note the boundary
flip: interaction evaluation lives here; transmission lives in OpenRx.

## Theme 3 — Regulated US scope is one umbrella decision

C1/C3 plus OpenRx's E1 and openPractice's A9 are all
ONC-certification criteria or payer-prerequisites. If the products
ever pursue US markets demanding certification, they arrive together —
it is a program, not four features. For private-pay / non-US markets,
C1 collapses to allergies + basic interactions, sharply cheaper than
full certification scope. Milestone gating should treat certification
as a single epic spanning all three repos.

## Theme 4 — Specialty modules are the counter-attack

C5 (rehab) shows Marley winning clinical depth where OpenEMR never
bothered. openChart can pick one or two specialty domains that fit its
launch market and out-execute generalized EHRs there, rather than
matching OpenEMR across the whole clinical surface. Rehab, lab-heavy
diagnostic centers, and nutrition are candidates worth scoring against
the launch segment.

## Theme 5 — Imaging and ophthalmology are deferrable

C4 is real but niche: DICOM viewing + eye-clinic documentation matter
only to specific launch customers. Defer unless a target launch
customer is an eye practice or imaging center; otherwise treat as an
integration contract (PACS/viewer embeds) rather than built scope.

## Open questions to resolve before staging

- Is openChart FHIR-first internally, or FHIR-as-adapter? (Theme 1)
- Which drug-knowledge vendor feeds the safety contract, under what
  licensing? (Theme 2; consumed by OpenRx)
- Launch-market certification scope: none, partial, or ONC? (Theme 3)
- First specialty module beyond core charting? (Theme 4)
