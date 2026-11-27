Status: brainstorm
Topics: openchart-clinical-delta-marley
Date: 2026-11-27

# Delta C1 — Clinical Decision Support Rules & CQM Reporting (OpenEMR's Lead)

## What the capability is

Two related capabilities: (a) a clinical decision support (CDS) rules
engine that fires at point of care — drug-drug, drug-allergy, and
disease-interaction warnings plus pre-emptive "care gap" alerts; and
(b) Clinical Quality Measure (CQM) reporting that scores the practice
against evidence-based measures from the recorded encounter data.

## How the leader implements it

OpenEMR ships both. Its CDS engine runs filter-target-action rules
(evaluate conditions, aim at a patient cohort, present warnings or
checklists); safety rules run inline during prescribing. CQM/eCQM
reporting supports automated measure calculation for meaningful-use
style programs, long a certification requirement.

## Where the other system stands

Marley has allergic-history data capture but no rules engine, no
point-of-care safety-checking framework, and no quality-measure
reporting. Any CDS capability would be a greenfield build.

## Implication for openChart

CDS is the clinical feature whose absence a patient notices; its
mechanism is generic (evaluate conditions → trigger alert) but the
*content* (interaction pairs, measure definitions) is vendor data.
openChart's build is the rules framework and alert UX; the sources
(First Databank, Medispan, eCQI measures) are licences and contracts.
Design implication: rules must be data-driven, versioned, and
auditable — every alert with provenance, because clinical alert
design causes harm whether it is missing or wrong. Since OpenRx now
owns transmission (E1 in OpenRx-spec), the prescribing safety gate is
expressed as the cross-repo safety interface defined there (E2), with
evaluation implemented here.

## Build / adopt options

- v1 (private-pay market): implement allergy + drug-drug interaction
  checks only via a vendor library; no CQM.
- Later: general rule engine + eCQM only when certification scope
  (Synthesis Theme 3) justifies it.

## Verification links

- OpenEMR CDS/CQM: https://open-emr.org/wiki and ONC certification criteria
